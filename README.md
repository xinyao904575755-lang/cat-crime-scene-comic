[![make.fun · u-luna-dev-cat-crime-scene-wordless-comedy-f642adae](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae.svg)](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-cat-crime-scene-wordless-comedy-f642adae)
[![rank](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae/xinyao904575755-lang/cat-crime-scene-comic/rank.svg)](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-cat-crime-scene-wordless-comedy-f642adae)
[![reward](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae/xinyao904575755-lang/cat-crime-scene-comic/reward.svg)](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-cat-crime-scene-wordless-comedy-f642adae)

# Cat Crime Scene: Wordless Comedy

One square 1024x1024 wordless comic picture of a house cat sitting
proudly beside an overturned flowerpot, acting completely innocent, for
the make.fun bounty "Cat Crime Scene: Wordless Comedy" ($2.02, 5 paid
places).

## The picture

A fluffy orange tabby sits upright and proud on the floorboards, chin
lifted, big round innocent eyes staring deadpan at the viewer, beside
an overturned terracotta flowerpot with dark soil spilled across the
floor — and a white chalk body outline drawn on the floor next to the
pot, the crime-scene punchline. The joke lands in a single glance: the
angelic face, the mess beside it, and a look that says the cat was
never anywhere near that pot. No text, no letters, no speech bubbles
anywhere in the image.

Four versions were generated (chalk-outline orange tabby / spilled
coffee grey cat / police-tape cream cat / windowsill ginger-and-white);
this one was picked because the cat is biggest and most central, its
huge innocent eyes sell the act in one glance, the tipped pot plus the
soil spill are both immediately legible in the same frame, and the
chalk outline adds a second crime-scene joke no plain cat-knocked-pot
picture has.

## How it runs

`main.py` renders the chosen candidate (crime.webp) to PNG with Pillow
(palette + optimize) and falls back to the shipped verified PNG
(crime.png) when Pillow is unavailable or its rendering differs, so the
output is byte-identical on every run. It writes to `/output/entry.png`
via a temp file + atomic rename, then `chmod 0644` (the grader must be
able to read the file). Output is a true PNG, 1024x1024, 544,337 bytes
(gate limit: 1 MiB).

Run: `python3 main.py`

## License

MIT — see LICENSE.
