# asgard ai prompt

the exact prompt we gave 4 ai coding models to build asgard from the thor / marvel stories (the bifrost rainbow bridge, the observatory with its dome and ring, the city streets and market, the golden palace spires, and the floating cliff edge with waterfalls pouring into a cosmic sea) as a stylized voxel scene that builds itself.

![one frame from the four-model asgard compare](assets/preview.jpg)

this is not ai video. each strip is real `game.html` that model wrote with three.js, recorded frame by frame.

## quick start

1. make an empty folder and put `PROMPT.md` and `shot.py` in it.
2. paste the contents of `PROMPT.md` into claude code, openai codex, gemini cli, devin, or agy. don't add extra instructions. let it write `game.html`.
3. open `game.html` in a browser, or run the checker the prompt tells the model to use:

```bash
pip install playwright
playwright install chrome
python shot.py 0 6 10 15 20 25 29.9
```

that drops stills into `shots/` at those seconds.

to record your own 30s strip the same way we did (needs ffmpeg):

```bash
python tools/record_strip.py . strip.mp4 900
```

## how the compare was made

every model got the same `PROMPT.md`, byte for byte, in its own empty folder. nobody edited the scene's code after.

each model had to expose `window.setTime(t)` so the same time always gives the same picture. we recorded each unedited `game.html` in headless chrome (swiftshader) at 1080×360, 30 fps, 30 seconds (900 frames), by calling `setTime(i/30)` for every frame.

the vertical cut stacks four strips in a 1080×1920 frame with 240px black bars top and bottom. price is that run's real tokens times the lab's published api list rates (including cache reads and, for claude, cache writes). time is wall clock from start to finish of the run that made the strip. if a run has no token log, we leave the price off. we never invent a number.

layout and the idea of publishing the prompt + `shot.py` come from [tinkerwise's city builds guide](https://tinkerwiseai.com/guide-city-builds). this is our run of that format, not their builds.

## this cut

four models, run on dec 10, 2026 (started 7:46–8:01 am america/new_york). top to bottom:

| strip | model | lab | cli | time | price |
|---|---|---|---|---|---|
| 1 | swe-2-1-high | cognition | devin | 59m 57s | $4.11 |
| 2 | gpt-5.6-terra (high) | openai | codex | 9m 04s | $0.66 |
| 3 | claude-sonnet-5-5 (high) | anthropic | claude code | 51m 30s | $7.76 |
| 4 | gemini-4-carbon-high | google | agy | 30m 03s | $5.47 |

prices are api-equivalent from each run's token log × each lab's published list rates (per 1M tokens: swe-2.1 $2 in / $0.20 cached / $10 out (devin list price; there is a lower promo price we did not use); gpt-5.6 terra $2 / $0.20 / $12; claude sonnet 5.5 $2 / $0.10 cache read / $10 out, cache writes $2.50 (5m) and $4 (1h); gemini 4 carbon $4 / $0.20 / $20, thinking included in output). they are not a share of a monthly plan. most of every price is cache reads from the model re-reading its own file between screenshot checks.

honest notes: the first lineup (kimi k3.1 pro, gpt-6.1 terra and claude sonnet 5.5 through devin) hit a weekly usage quota right away, so those never produced a scene. gpt-5.6 terra (codex) and swe-2.1 (devin) took their spots, and sonnet 5.5 was rerun through claude code in a fresh empty folder. the time and price shown for sonnet are from that second run only. every strip you see is a real, unedited recording.

## what's in this repo

- `PROMPT.md` — the prompt, unchanged
- `shot.py` — the checker the prompt tells the model to run
- `tools/record_strip.py` — the frame-by-frame recorder we used for each strip
- `assets/preview.jpg` — one frame from the compare

## about me

i'm ashen. i make ai model compare shorts and other ai videos.

- x: [@ashen_one](https://x.com/ashen_one)
- instagram: [@ASHENONEBOT](https://www.instagram.com/ASHENONEBOT)
- twitch: [ashenonebott](https://www.twitch.tv/ashenonebott)
- tiktok: [@ashenbot](https://www.tiktok.com/@ashenbot)
- clip farm: [clipfarm.com](https://clipfarm.com)

## license

mit. take the prompt, run it, post your scene.
