# ADT Showcase

Landing page for Accessible Digital Textbook (ADT) work — the studio, live demos,
before-and-after conversions, and experiments. Each demo links to its GitHub Pages site.

It's a single self-contained [`index.html`](index.html) — no build step, no dependencies.
A sticky nav jumps to four sections: **ADT Studio**, **ADT Demos**, **Before & After**, **ADT Experiments**.

## Edit the content

Open `index.html` and scroll to the `<script>`. Everything lives in a few lists:

- `STUDIO` — the featured ADT Studio card
- `DEMOS` — the country ADT demos
- `BEFORE_AFTER` — PDF → ADT screenshot comparisons
- `EXPERIMENTS` — tools and prototypes

Card/demo entry shape:

```js
{
  name: "My Experiment",
  desc: "Short one-line summary.",
  emoji: "🧪",                     // omit to auto-generate initials
  live: "https://.../",            // GitHub Pages URL the card opens
  repo: "https://github.com/...",  // optional GitHub button
}
```

Before & After entry shape:

```js
{ title: "Sample Textbook", before: "images/sample-before.png", after: "images/sample-after.png" }
```

Drop the two-page spread screenshots in [`images/`](images/) (see that folder's README).
Until a file exists, a placeholder shows the expected filename.

## Publish to GitHub Pages

1. Push this folder to a GitHub repo.
2. Repo **Settings → Pages → Build and deployment**.
3. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. The page goes live at `https://<username>.github.io/<repo>/`.
