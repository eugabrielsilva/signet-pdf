# 0136: The floor is PHP 8.2

**Status:** implemented.

## Context

The package required `>=8.4.1 <8.6`, and that cut out every host still on 8.2
or 8.3. The request was for PHP 8.0, and the first thing measured was whether
that was reachable at all. It was not, and the reason decides where the floor
can go.

**The floor is set by the dependency that builds the signature.**
`tecnickcom/tc-lib-pdf-sign` assembles the CMS (`Signing\Cades\CadesBuilder`),
and it is there because `openssl_pkcs7_sign()` cannot emit the ESS
`signing-certificate-v2` attribute PAdES requires. **Every release it has ever
published requires PHP 8.2 or later.** There is no older line to fall back to,
so anything below 8.2 means replacing the CMS encoder with one written here,
which is the part of the package where a defect corrupts a signature without
the suite noticing.

What each runtime dependency allows, read off Packagist on 2026-12-03:

| Dependency | Was | Lowest PHP of the newest line that reaches 8.2 |
|---|---|---|
| `tecnickcom/tc-lib-pdf-sign` | `^2.0` | 8.2, every release |
| `symfony/console`, `process`, `uid`, `http-client` | `^8` (8.4) | 7.4 LTS: 8.2 |
| `intervention/image` | `^4.3` (8.3) | 3.11: 8.1 |
| `symfony/http-client-contracts`, `psr/log` | unchanged | 8.1, 8.0 |

And the development stack, where the same question has a different answer:

| Tool | Lowest PHP |
|---|---|
| Pest 5 + type-coverage 5 | 8.4 |
| Pest 4 + type-coverage 4 | 8.3 |
| Pest 3 + type-coverage 3 | 8.2 |
| Pint 1.30.4 | 8.2 |
| PHPStan 2, composer-normalize, dependency-analyser | below 8.2 |

Below the dependencies, the source used three constructs newer than 8.2, and
nothing else. A sweep for 8.3, 8.4 and 8.5 functions (`array_find`, `mb_trim`,
`json_validate`, `str_increment`, `RoundingMode`, property hooks, asymmetric
visibility, the pipe operator) found none:

| Construct | Since | Occurrences |
|---|---|---|
| `new Reader()->parse()` without wrapping parentheses | 8.4 | across 76 files of `src/`, `tests/`, `samples/` and `bin/` |
| Typed class constants | 8.3 | 36 in `src/` |
| `#[\Override]` | 8.3 | 47, and harmless below 8.3: an attribute is only resolved when it is reflected, and nothing reflects this one |

## Decision

**`>=8.2 <8.6`.** Symfony `^7.4 || ^8.0`, Intervention Image `^3.11 || ^4.3`,
and Pest `^3.8 || ^4.0 || ^5.0`. Composer picks the newest line the platform
allows, so an 8.4 or 8.5 install resolves exactly what it did before, and the
widening only changes what an older platform gets.

**The two newer constructs are rewritten, not polyfilled.** `new X()->` becomes
`(new X())->`, and a typed constant loses its type, which PHPStan still infers
from the value. `#[\Override]` stays.

**Two gates keep the floor, because the suite alone would not.** CI's quality
job runs on 8.5, where every one of those constructs is valid, so without them
the only thing refusing an 8.4 idiom would be the 8.2 leg failing to compile:

- `phpstan.neon` sets `phpVersion` to `80200`–`80599`, so the analyser holds
  every file to the floor whatever PHP it runs on.
- `pint.json` sets `new_expression_parentheses` with `use_parentheses: true`.
  That is the PER-CS rule that removed the parentheses in the first place, and
  it is the one that now requires them.

**Intervention Image is accepted on both majors, and that reverses the
reasoning of docs/decisions/0125-the-seal-renders-on-intervention-image-4.md
on its own terms.** 0125 refused `^3.11 || ^4.0` because the 3.x branch would
never execute: the matrix was 8.4 and 8.5, both of which resolve 4.x. With an
8.2 leg that resolves 3.x, the branch executes on every pull request. The one
call that differs (`read()` in 3.x, `decode()` in 4.x) is chosen by asking the
manager which it has, in `Seal\InterventionSealRenderer`, and invoked through
reflection, because PHPStan sees one major installed and refuses both a direct
and a variable call to the other.

**Three Pest majors are accepted, which is the split 0005 existed to avoid.**
It is accepted because the alternative is worse in both directions: Pest 3
everywhere pins 8.4 and 8.5 to an old PHPUnit for the benefit of one leg, and
Pest 5 everywhere is the 8.4 floor. The suite needed one change to run on all
three (a seal decoded through Intervention, now read with
`getimagesizefromstring()`), and PHPStan one scoped ignore, for a dataset type
Pest 3 declares more narrowly than 4 and 5.

## Alternatives rejected

| | Why not |
|---|---|
| PHP 8.0, as first asked | Below `tc-lib-pdf-sign`'s floor, so it means writing a CAdES encoder here, plus Intervention Image 2, Symfony 5.4 and Pest 1, and removing every enum and `readonly` class from a package whose conventions require them. A fork, on components nobody patches |
| PHP 8.3 | Keeps Intervention Image on 4.x alone and Pest to two majors, and was the cheaper move. 8.2 was asked for, it is reachable without touching the signature path, and it costs one reflective call and one more Pest major |
| Polyfill `new` dereferencing or typed constants | Neither can be polyfilled: both are syntax, and an 8.2 parser refuses the file before any polyfill loads |
| Pest 3 on every leg | One test stack, at the price of PHPUnit 11 on 8.5 forever, and the type-coverage and mutation plugins on their oldest supported line |
| Leave the gates to the 8.2 leg | Catches it, but as a compile failure on one leg after the quality job has passed, which reads as a flaky cell rather than as a style rule |

## Consequences

- **PHP 8.2 leaves security support on 2026-12-31**, four weeks after this
  record. The floor is there for hosts that cannot move yet. It is not a
  recommendation, and the next minor that needs an 8.3 construct is free to
  raise it again; this record is what such a change would revise.
- The matrix grows from two legs to four: 8.2, 8.3, 8.4, 8.5. 8.2 and 8.3 are
  the only legs that exercise Intervention 3.x and Pest 3 and 4.
- `composer check` on 8.2 runs Pest 3, which `.docker/mutate.sh` and the type
  coverage gate were not written against. The nightly mutation run and the
  type coverage gate stay on the newest PHP, where they were.
- The code style no longer reads as 8.4: `(new Reader())->parse($der)` is the
  form, in `src/` and in every example in the guide, because a reader on 8.2
  copies the guide.
- The constraints are wider without being looser for anyone already installed:
  an 8.4 platform still resolves Symfony 8, Intervention 4 and Pest 5. This is a
  minor release, not a major.
