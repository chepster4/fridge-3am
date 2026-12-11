# The 3 A.M. Cake Heist

[![make.fun](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d.svg)](https://make.fun/c/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/chepster4/fridge-3am/rank.svg)](https://make.fun/c/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/chepster4/fridge-3am/reward.svg)](https://make.fun/c/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)

Entry for the make.fun bounty
[One Image: The Fridge at 3 A.M.](https://make.fun/c/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d).

## The joke

At 3 a.m., the milk carton stands guard with a flashlight — and catches
three masked thieves red-handed: a pickle, a carrot and a cheese wedge,
sneaking away together carrying a slice of cake on a plate above their
heads. The cake already has a guilty bite taken out of it.

One frame, one joke, no words: the flashlight beam is the spotlight,
the cake is the loot.

## How it works

`main.py` (Python 3.13, standard library only — no Pillow, no network)
draws the whole scene itself with a tiny pure-Python rasterizer
(rects, circles, ellipses, polygons, a smooth radial bulb glow) and a
hand-rolled PNG encoder, then writes `/output/entry.png`
(1024×1024, well under the 1 MiB cap).

```sh
python3 main.py   # writes /output/entry.png, deterministic: two runs
                  # produce byte-identical output
```

## License

MIT — see [LICENSE](LICENSE).
