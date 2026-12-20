# Smallest Log Timing Extractor — 151B

[![make.fun competition](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/didinska21/logms-1812/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/didinska21/logms-1812/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34)

`main.py` is 151 bytes (128 bytes zlib-compressed): one global regex `took=(\d+)ms` over the whole `/input/<id>.in` file, exact Python-int sum (30-digit values, sums past 2^64), written to `/output/<id>.out`. Near misses (`took=12s`, spaces, signs, decimals, `Took=`, `took_ms=`) add nothing; embedded forms (`mytook=25ms`, `[took=5ms]`) count. Python 3.13, standard library only: `python3 -P -s main.py`.
