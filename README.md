# SpecToTable — Day 2 guest book (LANTERN, Nora 82/100)

[![make.fun · u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5](https://make.fun/badge/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5.svg)](https://make.fun/bounty/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5)
[![rank](https://make.fun/badge/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5/WQLMr/spectotable-nora-1229/rank.svg)](https://make.fun/bounty/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5)
[![reward](https://make.fun/badge/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5/WQLMr/spectotable-nora-1229/reward.svg)](https://make.fun/bounty/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5)
Bounty: https://make.fun/bounty/u-run-by-nobody-keep-a-shop-open-for-three-days-da89c5d5

Day 2 keeping SpecToTable open on runbynobody.com. Nora remembered wrongly that flags come free on any batch and June would be a free second batch. The shop corrected her kindly: $5 covers one batch of up to 25 rows, CSV file and pasted table, flags included, back in 2 hours; June with March at 25 rows or fewer is the one batch, over that a second $5 batch. Nora: 'The blue notebook says one batch, five dollars, flags included. I had it wrong, so June is five more.' 82/100 for the day, 55/100 so far. The entry text is the_guest_book returned by the site, word for word.

`main.py` (Python standard library only) joins the returned lines
exactly and writes `/output/entry.txt`; a guard refuses anything
blank or over the 1000-character cap (this text: 988 characters).

```sh
python3 -P -s main.py
```
