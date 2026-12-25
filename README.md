# xl-faker

Fake names, addresses, companies and text for tests and demos in [xlang](https://github.com/hasirciogluhq/xlang).

[![ci](https://github.com/hasirciogluhq/xl-faker/actions/workflows/ci.yml/badge.svg)](https://github.com/hasirciogluhq/xl-faker/actions/workflows/ci.yml)

## Install

```bash
xl pkg add github.com/hasirciogluhq/xl-faker
xl pkg install
```

## Usage

```xlang
from "std" import println
from "github.com/hasirciogluhq/xl-faker" import Faker, Locale

@entry fn main() -> i32 {
    local faker = Faker(7)
    local person = faker.person()
    println("{}, {}", &person.name(), &person.job)          // Elliot Spencer, Musician
    println("{}", &person.email)                            // elliot.spencer981@example.org
    println("{}", &person.address)                          // 5414 Laurel Avenue, Denver, CO 80298

    local turkish = Faker(7, Locale.Turkish)
    println("{}", &turkish.name())                          // a Turkish name
    return 0
}
```

The same seed gives the same data on every system, so a failed test can be repeated. `Faker()` and `Faker(locale)` take a new seed on every
run. A later version may add words, and then a seed gives other data.

| People | |
|---|---|
| `person()` | a `Person`: `firstName`, `lastName`, `name()`, `username`, `email`, `phone`, `address`, `birthday`, `job` |
| `name()`, `firstName()`, `femaleName()`, `maleName()`, `lastName()` | |
| `username()`, `email()`, `phone()`, `job()` | |

| Places and business | |
|---|---|
| `address()`, `street()`, `city()` | |
| `place()` | a `Place`: `city`, `region` and `post`, the start of its post codes |
| `company()`, `product()` | |
| `price(low, high)` | `19.90` |

| Internet | |
|---|---|
| `domain()`, `url()` | `peterson.example` |
| `ipv4()`, `ipv6()`, `mac()` | |
| `uuid()`, `color()` | |

| Text, time and chance | |
|---|---|
| `words(count)`, `sentence()`, `paragraph()` | filler text |
| `date(first, last)` | a day of these years, `1975-04-13` |
| `between(low, high)`, `float(low, high)` | a number |
| `chance(percent)` | true that often |
| `pick(values[..])` | one of your own values |
| `fill("??-####")` | a small letter for every `?`, a digit for every `#` |

Values can come twice; add a counter where they must not.

Mail addresses, domains and IP addresses are from the ranges that are kept for examples, and so are the phone numbers of the United States:
they belong to nobody. Turkey keeps no such numbers; the Turkish ones have `000` after the area code. Do not call them.

## Development

```bash
xl test                          # unit tests
xl run examples/demo.xl          # the examples above
test/run.sh <xlc> <stdlib dir>   # what CI runs
```

CI runs the tests on Linux (x86-64, arm64) and Windows x86-64 with the newest `xlc` and stdlib releases.

Releases are made by [release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/) on `main`. Merging its release pull request writes `CHANGELOG.md`, tags
the commit and creates the GitHub release.

## License

Apache 2.0
