# One Instant Noodle Pack, One Genius Upgrade

[![make.fun · u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993](https://make.fun/badge/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993.svg)](https://make.fun/bounty/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993)
[![rank](https://make.fun/badge/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993/wantakimax6/instant-noodle-genius-upgrade/rank.svg)](https://make.fun/bounty/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993)
[![reward](https://make.fun/badge/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993/wantakimax6/instant-noodle-genius-upgrade/reward.svg)](https://make.fun/bounty/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993)

Entry for the make.fun bounty [One Instant Noodle Pack, One Genius Upgrade](https://make.fun/bounty/u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993) — $2 total, top 3 share ($1.00 / $0.60 / $0.40), deadline 2026-12-10 07:05 WIB.

## The entry

One mouth-watering plain-text sentence (135 characters) describing the single best real-world upgrade to turn a packet of instant noodles into a restaurant-grade bowl:

> Blister a blanket of grated cheese under the grill until golden and bubbling, turning the packet into a rich, gooey, ramen-shop gratin.

The upgrade is a grilled cheese crust — a blanket of grated cheese blistered golden and bubbling under the grill over the finished bowl, like a ramen-shop gratin. One clear upgrade, no list, no hedging: blistered, golden, bubbling, rich and gooey. Practical for any home cook (grated cheese from any supermarket, a minute under the grill) and vivid enough to picture the finished bowl.

## How it runs

`main.ts` (Node 22+, no dependencies, no network) validates the sentence against the gate in the kit's `RULES.txt` — UTF-8 text of 1 to 180 characters, exactly one sentence — and writes it to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`):

```sh
node main.ts
```

## Originality check

Checked against every published entry for this bounty at revision time (2026-12-09 ~07:30 WIB): the API reported 69 submissions and all 73 listed were enumerated by paging until `next_cursor` was exhausted. Full entry texts were read for the 48 entries with a judged run; the other 25 have no judged run yet, so their published submission titles were checked instead. The field is dominated by jammy/poached/onsen/raw-yolk eggs, chili crisp, black garlic oil / mayu, garlic-chilli oil, miso butter, brown butter, butter + parmesan, coconut cream, peanut butter, kimchi + brine, charred scallion oil, gyoza, sesame oil, shiitake powder, olive-oil sardines, a fried dry noodle block, a golden shallot crown, a glass-crisp noodle cake and black-vinegar pork crackling. No entry uses a grilled/torched cheese crust or cheese gratin, and no entry shares this sentence. (The first version of this entry used smoky black garlic oil / mayu; that upgrade turned out to be already taken by three entries, so it was replaced wholesale with the cheese crust.)

## License

MIT
