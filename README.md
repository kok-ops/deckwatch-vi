# DeckWatch VI

[Open the tracker](https://kok-ops.github.io/deckwatch-vi/) · [Submit a report](https://github.com/kok-ops/deckwatch-vi/issues/new?title=Deck+report&body=Port+and+build%3A%0ADeck+model%3A%0AOS+and+runtime%3A%0AResolution+and+settings%3A%0AFrame+generation%3A%0AGameplay+FPS+range%3A%0AAverage+and+1%25+low%3A%0ARAM+and+crashes%3A%0APublic+evidence+URL%3A) · [Browse the data](reports.json)

DeckWatch VI tracks how unofficial **Grand Theft Auto VI** ports run locally on Steam Deck LCD and OLED models. Each entry links to the original community report or gameplay video. Streaming sessions and desktop performance estimates are excluded.

## Reading the tracker

Filter by Deck model or frame generation (FG), then open a report to see the settings, gameplay notes and source. **Highest floor** sorts by the lower end of each reported FPS range. That number is distinct from a measured 1% low.

| Display | Meaning |
| --- | --- |
| Mint bar | Frame generation off |
| Amber bar | Frame generation on |
| Gray bar | Frame generation status unknown |
| Video only | Gameplay footage without a confirmed FPS range |

Bars use a 0–30 FPS scale. For a useful comparison, look for similar builds, resolutions and scenes. Walking through a quiet area can give very different results from driving through traffic. With FG enabled, the displayed FPS may include generated frames.

## Share a Steam Deck test

[Open a report](https://github.com/kok-ops/deckwatch-vi/issues/new?title=Deck+report) and include as much of the following as you can. Leave unknown values marked as unknown.

- **Setup** — port and build, LCD or OLED, OS version and runtime
- **Graphics** — resolution, preset, upscaling and frame generation
- **Gameplay** — scene or route, observed FPS range, average and 1% low if measured
- **Stability** — memory use, crashes and visual glitches
- **Evidence** — a public link to the original test or video

If you tested with FG both on and off, report the two ranges separately.

## Run locally

From the repository root, start a local web server with Python 3.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/). The page fetches its data over HTTP. No build step or package installation is required.

## Update the data

[HTML, styles and JavaScript](index.html) live in one file. To add a test, edit [reports.json](reports.json). Set `checked` to the date the sources were reviewed and add an array to `reports` in this order.

```text
[date, port, model, fpsMin, fpsMax, frameGeneration, resolution, settings, notes, sourceUrl]
```

Use `YYYY-MM-DD` dates, `LCD`, `OLED` or `Unknown` for the model, and `On`, `Off` or `Unknown` for frame generation. Use numbers for FPS bounds or JSON `null` for both when only video is available. Link to the original source over HTTPS.

Preview the page locally and check the new entry, filters and source link before submitting a pull request.

---

Independent community project. No affiliation with Valve or Rockstar Games.
