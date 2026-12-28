# Found Empty website design

Status: design, for review. Nothing here is built yet. Each proposal gives its reason; the ones marked **to review** are choices for the maintainer.

## Decided

From [issue #1](https://github.com/found-empty/found-empty.github.io/issues/1):

- **A statically generated site,** with a clean, simple structure and easy theming.
- **One theme for every project** in the found-empty organization.
- **emptyproof validates the site.**

From the review of [PR #2](https://github.com/found-empty/found-empty.github.io/pull/2):

- **Colour leans green,** consistent with Jason Turner's other sites.
- **Fonts:** Source Code Pro for code, Source Sans for text.
- **Logos:** the maintainer supplies the Found Empty logo; mutant_strain keeps its own picture logo.
- **News is built from GitHub releases.**
- **Light and dark follow the system, with an override,** the same on every site, emptyproof's included.
- **emptyproof should check that every data and documentation file is linted.** It doesn't fully yet: [emptyproof#978](https://github.com/found-empty/emptyproof/issues/978).

## Proposed

### Structure

```text
/                 home: what "found empty" means, the tools as cards with their status
/tools/<tool>/    one page per tool, with its releases
/news/            every release of every tool, newest first, with a feed
/about/           who maintains it, licence, security policy, how to give feedback
```

Each tool's own documentation stays with the tool: emptyproof's site for emptyproof, each repository's README for the rest until they have a site. Tool pages link there; they don't copy it.

The tools' facts (name, tagline, status, repository, docs, design link) live in one data file, `data/tools.toml`, which the home cards and the tool pages both read, so a status changes in one place.

Deployment as emptyproof's today: `actions/upload-pages-artifact` then `actions/deploy-pages`, Pages source "GitHub Actions", pull requests build without deploying.

### News from GitHub releases

Before the build, a step of the Pages workflow lists the organization's public, unarchived repositories (`GET /orgs/found-empty/repos`) and each one's releases (`GET /repos/{owner}/{repo}/releases`) with the workflow's own `GITHUB_TOKEN` (`contents: read`: the data is public, the token only lifts the rate limit). It writes them to `data/releases.json`, which is ignored by git and never committed. The generator renders `/news/`, the feed, and each tool page's releases from that file. Release notes are rendered as Markdown with raw HTML off.

- **When it runs:** on every push to main, daily (a release elsewhere doesn't trigger this repository), and by hand. A tool's release workflow could trigger it at once, but that needs a token with write access here, so not at first.
- **When the API fails:** the build fails, so nothing is deployed and Pages keeps serving the last good site. No stale or half-empty news is published, and the failed run shows.
- **A repository with no releases** shows none: its tool page says "No releases yet" and links the repository. Pre-releases are shown and marked.

### One theme across the org

A new repository (name not decided, `found-empty/theme` below) holds the look, independent of any generator:

- `tokens.css`: the palette (status colours included), type and spacing, light and dark.
- `base.css`: elements, top bar, footer, cards, status badges.
- `fonts/`: the WOFF2 files and their licence.
- `theme.js`: the light/dark override (below).
- The header and footer markup, as an HTML example and as partials for this site's generator.
- A placeholder for the Found Empty logo and favicon, until the maintainer's logo is uploaded.

It is versioned by tag. It is also a composite GitHub Action that copies its files into a folder the caller names, so a project pins it like any action (`uses: found-empty/theme@<full SHA> # v1.2.0`) and Dependabot's `github-actions` updates bump it. No copy of the theme is committed here, so this repository holds none of its code.

- **This site:** the Pages workflow runs the action into `themes/found-empty/` (ignored by git) before the build. A git submodule or a Hugo Module would do the same job, but a prototype showed emptyproof judging both badly here: the submodule's `theme.js` as this site's product code, asked every JavaScript check, and a Hugo Module's `go.mod` as a Go project with no Go code.
- **emptyproof:** its HTML report must stay one offline file, so it keeps a committed copy in `project_validator/views/assets/`, as now. `theme.css` and `theme.js` become the theme's files, and a CI job runs the action at the pinned SHA and fails if the copy differs, so a Dependabot bump fails until the copy is refreshed. `site.css` keeps only what emptyproof alone has (the Checks page, the support matrix, the reports). `tests/build_site.py` follows the shared header and footer, says "emptyproof" instead of "project_validator" in titles, and adds the family links (Found Empty, the other tools). Its report colours move to the shared palette, so every tool shows a pass, a warning or a failure alike.
- **The other tools,** when they get a site: whatever generator suits them, with the same action.

Rejected: one reusable workflow that builds every site (the sites differ: emptyproof generates pages from its own code), and a stylesheet linked from found-empty.com (breaks the offline report, and a theme change reaches every site untested).

### Colour

Green-led, from the greens Jason Turner's EmptyCrate site uses ([its `colors.css`](https://articles.emptycrate.com/colors.css): `#2d7a3a`, darker `#246330`, darkest `#1a3a1a`), on neutrals tinted slightly green. Contrast measured as WCAG 2 ratios against the page background and the card surface:

| Token | Light | Ratio (page / card) | Dark | Ratio (page / card) |
| --- | --- | --- | --- | --- |
| page | `#f7f9f7` | | `#0f1411` | |
| card | `#ffffff` | | `#161d18` | |
| text | `#1a2a1c` | 14.3 / 15.1 | `#e3ece5` | 15.4 / 14.2 |
| muted text | `#56635a` | 6.0 / 6.3 | `#9aaa9e` | 7.6 / 7.1 |
| accent (links, focus) | `#2d7a3a` | 5.0 / 5.3 | `#5cc272` | 8.3 / 7.7 |
| pass | `#1d6f42` | 5.8 / 6.2 | `#4cc38a` | 8.4 / 7.8 |
| warn | `#8a5a00` | 5.6 / 5.9 | `#d9a53a` | 8.3 / 7.7 |
| fail | `#c42b2b` | 5.3 / 5.6 | `#ff6b63` | 6.7 / 6.2 |
| error | `#6f42c1` | 6.2 / 6.5 | `#b392ff` | 7.5 / 6.9 |
| skip | `#5f6b63` | 5.3 / 5.6 | `#8d9a91` | 6.4 / 5.9 |

Every pair passes AA for body text (4.5:1), and each status colour also passes on its own soft badge background (4.7:1 or more). White on the light accent, for buttons, is 5.3:1. Links differ from body text by only 2.8:1 (light) and 1.9:1 (dark), so links in text are underlined. Pass and the accent are both green: a status always carries its word, so neither is told by colour alone. The exact values are a starting point (**to review**); any change is re-measured in the theme repository's CI.

### Fonts

Source Sans 3 for text: the current release of Source Sans Pro, whose files are named Source Sans 3 from version 3 on (Adobe's `source-sans-pro` repository now redirects to `source-sans`), and Source Code Pro for code, both under the SIL Open Font License 1.1 from [adobe-fonts/source-sans](https://github.com/adobe-fonts/source-sans) and [adobe-fonts/source-code-pro](https://github.com/adobe-fonts/source-code-pro). The variable WOFF2 files of Adobe's releases, upright and italic, are self-hosted in the theme repository and served from each site with `font-display: swap`. No Google Fonts or other third-party request.

The font stacks name the fonts first and fall back to the system stacks (`system-ui, ...` and `ui-monospace, ...`). emptyproof's single-file HTML report doesn't embed the fonts, which would add the font data to every report: it uses the same stacks, so it shows Source Sans and Source Code Pro where they are installed and system fonts elsewhere.

### Layout

One column of prose at most 50rem wide inside a 72rem frame. A top bar with the logo, Tools, News and GitHub, and on a tool's site its own pages after a divider. A footer with the family links, the licence and the commit the page was built from (emptyproof prints it already).

### Light and dark

The page follows `prefers-color-scheme` until the visitor picks light or dark with the toggle in the top bar. `theme.js`, one small file in the theme repository, does three things:

- **Before first paint** it sets the saved choice on `<html>`; it is inlined in `<head>`, ahead of the stylesheet, so there is no flash of the other theme.
- **It remembers the choice** in `localStorage`, under one key on every site. All the sites share one origin (found-empty.github.io, or the custom domain once set), so one choice holds on all of them. Where storage is refused, the choice lasts until the page is left.
- **Without JavaScript** the page follows the system setting, and the toggle stays hidden: the script reveals it.

emptyproof judges `theme.js` as product JavaScript wherever it is committed, so the theme repository meets the whole JavaScript bar for it: eslint with `--max-warnings 0`, prettier, tests in Chromium, Firefox and WebKit (Playwright), branch coverage, StrykerJS with a break threshold, and the rest, as emptyproof's own `web/` does. In emptyproof it is the committed copy, judged by emptyproof's existing gates. Here it is never committed.

### Accessibility

WCAG 2.2 AA. Text contrast at least 4.5:1, large text and controls 3:1; a status never told by colour alone; a visible focus ring; a skip link first; links in text underlined; navigation that works by keyboard and without JavaScript; the toggle a real button with its state announced; motion only when `prefers-reduced-motion` allows; alt text on every image. The theme repository checks its sample page with axe-core in all three browser engines, as emptyproof's `tests/web/accessibility.spec.mjs` does.

### Validating with emptyproof

A prototype site run through emptyproof `--strict` (commit 440e79a6) shows what it judges here. With no code of a recognised language in the repository, the code checks (coverage, mutation testing, platform matrix, ...) are skipped, and these apply (the commands assume Hugo):

| Check | What CI needs |
| --- | --- |
| `ci-present`, `tests-run` | the site built on every pull request (`hugo build`) |
| `warnings-as-errors` | the build's strict switch (`--panicOnWarning`) |
| `static-analysis` | markdownlint-cli2 with a `.markdownlint.yaml` (one-line paragraphs allowed) |
| `link-check` | lychee on the built pages, offline with `--include-fragments` on each pull request, and online weekly, as emptyproof does |
| `vcs-ignore`, `committed-artifacts` | `.gitignore` holds the built site, the copied theme and `data/releases.json`; nothing built is committed |
| `data-wellformed` | the TOML files checked in CI: `taplo check`, or the `check-toml` pre-commit hook run in CI |
| `ci-lint` | actionlint or zizmor |
| `action-pinning` | every action, the theme included, pinned to a full commit SHA |
| `dependency-updates` | Dependabot for `github-actions`, which covers the theme |
| `secret-scanning` | gitleaks |
| `security-policy` | a `SECURITY.md` pointing to private vulnerability reporting |
| `license` | the existing `LICENSE` (Unlicense) passes |
| `file-soundness` | once the logo and favicon are committed: a checker for each kind (ClamAV, or a decoder such as pngcheck) |
| `repository-hygiene`, `large-files` | nothing to do |

The site's CI also runs emptyproof itself, `project_validator --strict .`, from a pinned commit of found-empty/emptyproof until it is released.

Two gaps in what emptyproof asks. Formatting of data and Markdown files, and linting of data files beyond parsing, are [emptyproof#978](https://github.com/found-empty/emptyproof/issues/978); until it lands, this site runs them anyway (prettier or taplo for formatting, markdownlint for Markdown). And it has no HTML or CSS ecosystem, so the built pages' validity and accessibility count for nothing in its report (see Not decided yet).

### Content per tool

Each tool page has, from `data/tools.toml` and a short hand-written body:

- the tagline (the bold line of its README) and its status: design stage, alpha, or a released version;
- the problem it answers, in three bullets at most;
- where it sits in the family: what emptyproof judges from the files, and what this tool adds;
- its releases, from the news data;
- links: repository, documentation or design, issues for feedback.

A design-stage tool's page says so first, in the README's words ("Nothing here is released yet"), and links its design pull request: [emptywatch#2](https://github.com/found-empty/emptywatch/pull/2), [one_more_warning#2](https://github.com/found-empty/one_more_warning/pull/2), [found_silent#2](https://github.com/found-empty/found_silent/pull/2). It shows no commands as if they worked.

- **emptyproof:** the main tool; links its site, the browser app and the project reports.
- **mutant_strain:** alpha, 0.1.0, shown with its own picture logo. Its README still names `cpp-best-practices/mutant_strain` in its links and install commands, and lacks the family line the other READMEs have; both want fixing in that repository first.
- **emptywatch, One More Warning, Found Silent:** design stage.

The home page says the tools are one family. It says they share one engine only once [emptyproof#975](https://github.com/found-empty/emptyproof/issues/975) (the public library API) is in.

## Not decided yet

- **The address.** found-empty.com, which the tool READMEs link to (today it points to a parking service), now or later. GitHub Pages uses an organization site's custom domain [for all its project sites](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages), so emptyproof's site would move from `found-empty.github.io/emptyproof/` to `found-empty.com/emptyproof/`. emptyproof hard-codes the old address (`SITE` in `project_validator/addresses.py`, the project reports' badge endpoints, README and docs links): the switch needs one emptyproof change, and a check that published badges still resolve. Later means the same change with more old links out there. emptyproof.com, also mentioned, doesn't resolve in DNS today; if it is to serve emptyproof's site, that repository would set it as its own custom domain, which overrides the organization's.
- **The generator.** Proposed: Hugo, the least to own.

  | | Deploys on Pages | Theming | What it adds to the repository | emptyproof reads it as |
  | --- | --- | --- | --- | --- |
  | **Hugo** | Actions workflow | layouts and assets; the theme copied into `themes/` | one binary, no packages to lock or audit | a documentation site: `hugo build`, `--panicOnWarning` |
  | Jekyll | built in, or Actions | gem themes, or [`remote_theme`](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll) from a GitHub repository | Ruby, a Gemfile and its lock | a documentation site: `jekyll build`, `--strict_front_matter` |
  | MkDocs | Actions workflow | a theme package (Python) | Python packages to lock and audit | a documentation site: `mkdocs build`, `--strict` |
  | emptyproof's own builder, made shared | Actions workflow | its template and CSS | a Python package the org maintains | Python code, asked every check |

  MkDocs keeps the tools' Python toolchain, but it is a documentation layout, and a family home page fights it. Jekyll shares themes neatly, at the cost of a Ruby toolchain no other repository uses.
- **The theme repository's name.**
- **Checks of the built pages.** An HTML validator and axe-core on the built pages, from configuration files rather than scripts, so this repository holds no JavaScript; and an emptyproof issue for a web ecosystem (HTML, CSS) so that they count.
- **emptyproof's reading of site themes.** On the prototype, JavaScript under Hugo's `static/` or in a theme submodule was judged as product code, where `docs/rules.md` treats code a site's configuration loads as the site's; and a Hugo Module's `go.mod` made the site a Go project. Both may be emptyproof issues.
- When the design-stage tools get sites of their own.
- Search and analytics: none proposed.
