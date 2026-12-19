# Christion Kirkley — portfolio

Static personal site for Christion Kirkley. After he approves it, this repository is meant to become his GitHub Pages user site at [https://christionk9-del.github.io/](https://christionk9-del.github.io/).

This branch does not make the repository public and does not turn GitHub Pages on.

The pages are plain HTML and CSS, with a cover banner and a portrait. There is no backend, no sign-in, and no form that collects information. Home is `index.html`. About is `about.html`. The arbitrage desk page is `arbdesk/`.

Copy on the home page follows the December 6, 2026 project brief: eleven projects, dated results including zeros and losses, and the public links that brief names. Private repositories are not linked. Trading-agent profit and loss is not on the page.

## Preview locally

From the repository root:

```bash
python3 -m http.server 8080
```

Open [http://127.0.0.1:8080/](http://127.0.0.1:8080/) for the home page and [http://127.0.0.1:8080/about.html](http://127.0.0.1:8080/about.html) for About. There is no install and no build step.

## Enable GitHub Pages later

Do this only after the site is approved and merged to `main`.

1. Make the repository public. A user site at `username.github.io` is reachable by the public only when the repository is public.
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch **main** and folder **/ (root)**, then save.
5. GitHub will serve the repository root at [https://christionk9-del.github.io/](https://christionk9-del.github.io/).

Merging this branch does not publish the site. There is no GitHub Actions workflow. The empty `.nojekyll` file tells Pages to serve the files as they are, without running them through Jekyll.

## Cover, portrait, and fonts

`assets/cover-banner.jpg` (with WebP copies) is the full-width page cover. `assets/headshot.jpg` (with a WebP copy) is the professional headshot: dark suit, blue tie, light blue shirt. Newsreader and Public Sans are self-hosted under the SIL Open Font License. See `assets/fonts/OFL.txt`.
