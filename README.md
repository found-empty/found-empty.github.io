# found-empty.com

The website of the [Found Empty](https://github.com/found-empty) tools, at <https://found-empty.com>. Every push to `main` publishes it.

## Changing it

- **A tool's name, tagline, status or links:** `data/tools.toml`. The home page and the tool's page both read it.
- **A tool's text:** `content/tools/<tool>.md`.
- **The home and About pages:** `content/_index.md` and `content/about.md`.
- **The look:** `assets/css/site.css` and `layouts/`.

To see it, install [Hugo](https://gohugo.io/) 0.173 and run `hugo server`. The fonts are downloaded by the Pages workflow; without them your system's fonts show.

The [design](docs/design.md) says what is planned: news from the tools' releases, a theme shared by every tool's site, and a light and dark switch.
