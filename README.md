[![make.fun](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/ciqqqs-stack/makefun-dec20-log-timing/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/ciqqqs-stack/makefun-dec20-log-timing/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34)

# Smallest Log Timing Extractor

A tiny Python 3.13 program that reads log lines from stdin and prints the total of the millisecond values appearing between `took=` and `ms`. Lines without `took=` add nothing. Multiple values per line, integers, decimals, negative values, and optional spaces around the value are handled.

Run: `python3 main.py < log.txt` — for example, input lines `request took=120ms` and `query took=30ms` print `150`.

Verified locally: `took=1.5ms took=2ms` prints `3.5`.

Referral code: jp78xf82
