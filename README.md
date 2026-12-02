# COST KGELL — Working Group 4

Hugo site for Working Group 4. The text of Mini Challenge 1 is the brief from `project.zip` (`data/MiniChallenge-1-c2439c.docx`). Colours follow the original page: white in light mode, black in dark mode, zinc for secondary text.

## Run

```sh
hugo server
```

The site is served at <http://localhost:1313>. `hugo` writes the static site to `public/`. Do not commit `public/`; GitHub Actions builds it.

## Edit

Challenge text lives in `content/challenges/`. The home page lists every page in that section.

Add a challenge:

```sh
hugo new content challenges/mini-challenge-2.md
```

That uses `archetypes/challenges.md` and starts as a draft. Remove `draft: true`, fill in `summary` (shown on the home card), and write the brief in Markdown.

Ambassadors are listed in `data/ambassadors.yaml`. Each entry has a `name`, a `country`, and optional `links` (LinkedIn, Google Scholar, DBLP). The home page renders them in that order.

The speaker series is `data/speakers.yaml`. Set `date` to the first of the month and `date_known: false` when the day is not fixed; the page still shows the month.

A new top-level page is a Markdown file under `content/`. Add it to the header by appending a `[[menus.main]]` entry in `hugo.toml`.

## Publish

The live site is <https://cost-kgell-wg4.github.io/>. That hostname belongs to a GitHub user or organization named `cost-kgell-wg4`, and the repository must be named exactly `cost-kgell-wg4.github.io`. `baseURL` in `hugo.toml` is already set to that address.

1. Create the repository `cost-kgell-wg4.github.io` and push this project to its `main` branch.
2. In the repository, open Settings → Pages and set Source to GitHub Actions.
3. The workflow in `.github/workflows/hugo.yaml` builds the site and deploys it. It runs on every push to `main`.
