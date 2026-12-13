# Semantic SEO Games

Free browser games that teach semantic SEO, from beginner to pro. Each game teaches one skill, explains every answer and links to its source.

Built by [Dil Bahadur B.K.](https://dilbdrbk.com.np/), a semantic SEO consultant in Nepal.

**Play it live:** [dilbdrbk.com.np/games/](https://dilbdrbk.com.np/games/). The site uses the same scripts from `assets/js/`. Only its page layout differs.

## Roadmap

| Level | Theme | Games | Status |
|---|---|---|---|
| 1 · Beginner | Speak Entity | Entity or Keyword?, Glossary Match, Triple Builder | Live |
| 2 · Learner | Read the Searcher | Intent Sprint, Answer First, Snippet Fit | Planned |
| 3 · Practitioner | Structure the Page | Heading Ladder, Filler Hunter, Schema Snap | Planned |
| 4 · Advanced | Map the Topic | Attribute Hunter, Page or Section?, Link the Map | Planned |
| 5 · Pro | Win the AI Answer | Fan-out Forecast, Knowledge Panel Builder, Boss Level: The Project | Planned |

Score 70% or more to pass a game. Pass every game in a level to earn its badge.

## Structure

```
index.html                     hub and roadmap
<game-slug>/index.html         one page per game
assets/css/games.css           all styles
assets/js/engine.js            shared engine: levels, progress, results, badges
assets/js/data-level1.js       Level 1 question banks (with Wikidata IDs and sources)
assets/js/<game-slug>.js       one script per game
```

Plain HTML, CSS and JavaScript. No framework, no build step, no dependencies. Paths are relative, so the site works at any base URL.

## Run it locally

```
python -m http.server 8767
```

Then open http://localhost:8767/.

## Add a game

1. Add its question bank to a `data-levelN.js` file. Every answer needs a source.
2. Copy a game folder (such as `triple-builder/`) and a game script from `assets/js/`.
3. Register the game in `LEVELS` in `assets/js/engine.js` and add its card to `index.html`.
4. End the game with `SSG.results(stage, { id, score, total, onRetry })`.

## Content rules

- Every fact, definition and explanation links to a source (Wikidata, Google Search Central, Schema.org, W3C).
- Level 1 Wikidata IDs and values were checked on 14 December 2026.
- Original games and wording only.

## Privacy

Scores and badges are saved only in the visitor's browser (localStorage key `ssg-progress-v1`). No accounts, no cookies, no analytics. The Archivo font loads from Google Fonts.
