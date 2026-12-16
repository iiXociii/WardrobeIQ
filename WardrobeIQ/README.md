# WardrobeIQ | Projeto I proof of concept

Open `index.html` in a current desktop browser. Keep `app.js` and `engine.js` in the same folder. No installation, account, API key or internet connection is required. The demo uses 19 synthetic garments, illustrative vector drawings, simulated weather and one in-memory session. Refreshing resets the collection. This is not the final Next.js/C#/PostgreSQL application.

## Demonstration
1. Browse/filter the wardrobe or add an item manually.
2. Open Style me. Choose University, Gym, Dinner or Work, temperature, rain and optional preferred style. Generate an outfit.
3. Open Purchase assistant. Analyse a sample candidate or rank potential gaps. Both use the current styling context. The candidate is never added to the wardrobe automatically.

## Tests
With Node.js 22 or compatible installed, run `node test.js` from this folder. This executes the engine checks and repeats the benchmark, writing `results.json`. Timings vary with hardware and runtime. The included JSON contains the run used for the report. Open the folder in Cursor to inspect source. `engine.js` implements constraint filtering, weighted scoring and beam search. Purchase counts use exhaustive enumeration for the small demo. No real user validation has been conducted.


## Provenance and repeat checks
ChatGPT assisted with generating the browser interface, illustrative garment SVGs, JavaScript engine, and test scripts. The production backend and Figma interface design remain future work. Original benchmark evidence is preserved in results.json. The separate verification folder contains a repeat run on 16 December 2026; the candidate counts and best scores match the original run, while timing differs. To run browser smoke checks, install Python Playwright, install Chromium (`python -m playwright install chromium`), then run `python browser_test.py`. The test writes screenshots and browser_checks.json. Run tests on a copy if you want to preserve the original evidence.
