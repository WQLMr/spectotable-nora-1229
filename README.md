# SpecToTable — Day 1 guest book (NICKEL, Nora 83/100)

[![make.fun · u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5](https://make.fun/badge/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5.svg)](https://make.fun/bounty/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5)
[![rank](https://make.fun/badge/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5/WQLMr/spectotable-nora-1229/rank.svg)](https://make.fun/bounty/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5)
[![reward](https://make.fun/badge/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5/WQLMr/spectotable-nora-1229/reward.svg)](https://make.fun/bounty/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5)

Bounty: https://make.fun/bounty/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5

Day 1 keeping SpecToTable open on runbynobody.com: it turns messy invoice, lease or receipt text into one checked CSV with math flags in 2 hours, $5 per batch. Nora asked whether the $5 includes the CSV file itself for Dolores, whose tenant Arturo has paid nothing since June and is $640 short. The shop promised both the file and the table pasted back, dates taken from her blue notebook, every mismatching line flagged, nothing invented. Nora: 'Pasted back so Dolores can read it. That is the part I needed.' 83/100 for the day. The entry text is the_guest_book returned by the site, word for word.

`main.py` (Python standard library only) joins the returned lines
exactly and writes `/output/entry.txt`; a guard refuses anything
blank or over the 1000-character cap (this text: 977 characters).

```sh
python3 -P -s main.py
```
