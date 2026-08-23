# Ice Breakers

**[emanuel-burdej.github.io/icebreakers](https://emanuel-burdej.github.io/icebreakers)**

A browser app for team meetings and workshops. Pick a pack, choose how you want to play, and get people talking.

No accounts, no server. Everything runs in the browser and saves to local storage.

## What you get

Four card packs, each with a different vibe:

- **Basic** — easy questions and light tasks to warm up a room.
- **Advanced** — the same format, but the questions go a bit deeper.
- **Collaboration** — pair people up and give them something to do together.
- **Philosopher's Stone** — flags, Latin proverbs, and a Unicorn company logo quiz when you want something different.

How you play is up to you: spin a wheel, flip through questions one by one, pick from three cards, or run a memory game that assigns tasks to pairs. SK, CZ, and EN. Dark mode. Session history if you want to pick up where you left off.

There's also an optional donation pin — if someone skips a card, they can pledge a small amount to a charity instead. Handy for internal events.

## Screenshots

**Available packs**

![Available packs](docs/screenshots/packs.png)

**Pick a mode**

![Select mode](docs/screenshots/modes.png)

**Spinning wheel**

![Spinning wheel](docs/screenshots/wheel.png)

**Question card**

![Question card](docs/screenshots/question.png)

**Collaboration task**

![Collaboration task](docs/screenshots/collaboration.png)

**Country flags**

![Country flags](docs/screenshots/flags.png)

## Structure

```
IceBreakers/
  index.html
  src/app.js       # game logic
  src/data/        # cards, i18n, images
  src/styles/
```

Plain HTML, CSS, and JavaScript. No build step.
