# Ice Breakers

A browser app for team meetings and workshops. Pick a pack, choose how you want to play, and get people talking.

No accounts, no server. It runs entirely in the browser and keeps your sessions in local storage.

## Run it

Open `index.html`, or serve the folder locally:

```bash
cd IceBreakers
python3 -m http.server 8080
```

Then go to `http://localhost:8080`.

## What you get

**Card packs** — questions and tasks, from light icebreakers to more personal ones, plus a collaboration pack for team exercises.

**Play modes** — wheel of fortune, questions one after another, pick from three cards, or a memory game that pairs people up for tasks.

**Philosopher's Stone** — flags, Latin proverbs, and a Unicorn company logo quiz.

Languages: SK, CZ, EN. Dark mode. Session history if you want to continue later.

## Structure

```
IceBreakers/
  index.html
  src/app.js       # game logic
  src/data/        # cards, i18n, images
  src/styles/
```

Plain HTML, CSS, and JavaScript. No build step.
