# crack-128-big-numbers

[![make.fun · u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/liufuyan18-maker/crack-128-big-numbers/rank.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/liufuyan18-maker/crack-128-big-numbers/reward.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

Entry for the Make.fun bounty "Crack 128 Big Numbers: Fastest Python Factorer":
https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb

`main.py` (Python) reads the single file in `/input` — a count `N`
(1..128) followed by `N` integers `X` with `2 <= X < 2^62` — and
writes `/output/<id>.out` with one line per `X`: its prime factors in
non-decreasing order, separated by single spaces. It combines
small-prime trial division, deterministic Miller-Rabin for `< 2^64`,
and Brent's variant of Pollard's rho with batched gcd.

Run: `python3 main.py` (locally, with no `/input`, it reads stdin and
writes stdout)
