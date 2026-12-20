# date

Proleptic Gregorian calendar math for [NEXA](https://github.com/NEXA-New-Language/nexa):
leap years, day counts, weekdays, date arithmetic. Exact integer math
(Hinnant's algorithms), day 0 = 1970-01-01.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

## Usage

```sh
nexa add date
```

```nexa
import date

print(date_days_from_civil(2000, 1, 1))   // 10957
print(date_weekday(2026, 12, 20))         // 0 (Sunday)
var c = date_add_days(2024, 2, 28, 1)
print(c[0])  // 2024
print(c[1])  // 2
print(c[2])  // 29
```

`import date` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## API

Dates are `(year, month, day)` Ints; results come back as an
`[Int]` array `[year, month, day]`. Weekdays are 0 = Sunday .. 6 =
Saturday.

| Action | Notes |
| --- | --- |
| `date_is_leap(year)` | Gregorian rule, negative years OK |
| `date_days_in_month(year, month)` | Month 1..12 |
| `date_is_valid(year, month, day)` | Bool, never aborts |
| `date_days_from_civil(y, m, d)` | Days since 1970-01-01; asserts valid |
| `date_civil_from_days(z)` | `[year, month, day]` |
| `date_weekday(y, m, d)` / `date_weekday_from_days(z)` | 0 = Sunday |
| `date_days_between(y1,m1,d1, y2,m2,d2)` | Signed, second - first |
| `date_add_days(y, m, d, n)` | n may be negative |
| `date_day_of_year(y, m, d)` | 1..366 |
| `date_floor_div/mod(a, b)`, `date_self_check()` | Helpers |

## Failure behavior and honest limits

- **Calendar only**: no time of day, time zones, parsing, or
  formatting (NEXA has no number-to-string conversion yet).
- **Proleptic Gregorian** with astronomical year numbering (year 0
  exists, negative years allowed). Historical Julian/Gregorian
  cutover dates are not modeled.
- Invalid dates passed to `date_days_from_civil` (and friends that
  call it) abort via assert; check with `date_is_valid` first if the
  input is untrusted.

## Development

```sh
nexa check   # type/syntax check of the library itself
nexa test    # assert-based tests in tests/test_date.nexa
```

Verified against NEXA 1.7.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
