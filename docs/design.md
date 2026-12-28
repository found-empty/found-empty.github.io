# Found Empty website design

Status: initial design, for review. Nothing here is built yet. Each proposal gives its reason; the ones marked **to review** are choices for the maintainer.

## Decided

From [issue #1](https://github.com/found-empty/found-empty.github.io/issues/1):

- **A statically generated site,** with a clean, simple structure and easy theming.
- **One theme for every project** in the found-empty organization.
- **emptyproof validates the site.**

## Proposed

### Address (**to review**)

Serve this repository at found-empty.com, which the tool READMEs already link to (today it points to a parking service). GitHub Pages then uses [that domain for every project site of the organization](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages), so emptyproof's site moves from `found-empty.github.io/emptyproof/` to `found-empty.com/emptyproof/`. emptyproof hard-codes the old address (`SITE` in `project_validator/addresses.py`, the badge endpoints of the project reports, README and docs links), so the switch needs one emptyproof change, and a check that published badges still resolve. The alternative is to start at `found-empty.github.io` and move later; the same change is then needed later, with more links out in the wild.

### Generator: Hugo (**to review**)

| | Deploys on Pages | Theming | What it adds to the repository | emptyproof reads it as |
| --- | --- | --- | --- | --- |
| **Hugo** | Actions workflow | layouts and assets; a theme is a folder, a git submodule or a [Hugo Module](https://gohugo.io/hugo-modules/use-modules/) (which needs Go) | one binary, no packages to lock or audit | a documentation site: `hugo build`, `--panicOnWarning` |
| Jekyll | built in, or Actions | gem themes, or [`remote_theme`](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll) from any GitHub repository | Ruby, a Gemfile and its lock | a documentation site: `jekyll build`, `--strict_front_matter` |
| MkDocs | Actions workflow | a theme package (Python) | Python packages to lock and audit | a documentation site: `mkdocs build`, `--strict` |
| emptyproof's own builder, made shared | Actions workflow | its template and CSS | a Python package the org maintains | Python code, asked every check |

Hugo, because it is the least to own: a single binary, plain Markdown content, templates only where the theme needs them, a feed per section built in. MkDocs keeps the tools' Python toolchain, but it is a documentation layout, and a family home page fights it. Jekyll's `remote_theme` is the neatest sharing story, at the cost of a Ruby toolchain no other repository uses.

Deployment as emptyproof's today: `actions/upload-pages-artifact` then `actions/deploy-pages`, Pages source "GitHub Actions", pull requests build without deploying.

### Structure

```text
/                 home: what "found empty" means, the tools as cards with their status
/tools/<tool>/    one page per tool
/news/            short dated posts, with a feed
/about/           who maintains it, licence, security policy, how to give feedback
```

Each tool's own documentation stays with the tool: `found-empty.com/emptyproof/` for emptyproof, each repository's README for the rest until they have a site. Tool pages link there; they don't copy it.

The tools' facts (name, tagline, status, repository, docs, design link) live in one data file, `data/tools.toml`, which the home cards and the tool pages both read, so a status changes in one place.

### News

A post per event worth telling: a release, a tool changing stage, a design open for review. A release post links the tool's CHANGELOG or GitHub release instead of copying it. Hugo builds the feed. Built from GitHub releases at build time instead (**to review**): never stale, but the build needs the network and, for rate limits, a token.

### One theme across the org

A new repository, `found-empty/theme` (name **to review**), holds the look, independent of any generator:

- `tokens.css`: colours (the status colours included), type, spacing, both themes.
- `base.css`: elements, top bar, footer, cards, status badges.
- `logo.svg` and the favicon.
- The header and footer markup, as an HTML example and as Hugo partials.
- An optional `theme.js`: the light/dark toggle emptyproof has today.

It is versioned by tag, and gated like a tool: stylelint, axe-core in Chromium, Firefox and WebKit on a sample page, emptyproof strict.

Each project pins a tag and keeps a copy; none loads the theme from found-empty.com at run time:

- **This site:** a git submodule in `themes/found-empty`, updated by Dependabot (`gitsubmodule`). Needs no Go, unlike a Hugo Module.
- **emptyproof:** its HTML report must stay one offline file, so it embeds the CSS as it does now. `project_validator/views/assets/theme.css` becomes the theme's `tokens.css` and `base.css`, copied from the pinned tag, with a test that the copy matches; `site.css` keeps only what emptyproof alone has (the Checks page, the support matrix, the reports). `tests/build_site.py` follows the shared header and footer, says "emptyproof" instead of "project_validator" in titles, and adds the family links (Found Empty, the other tools).
- **The other tools,** when they get a site: whatever generator suits them, with the same copied assets.

Rejected: one reusable workflow that builds every site (the sites differ: emptyproof generates pages from its own code), and a stylesheet linked from found-empty.com (breaks the offline report, and a theme change reaches every site untested). A reusable workflow for the shared checks (links, accessibility) can come later.

### Visual design (**to review**: taste calls)

The theme is the subject: gates that look in place and hold nothing. The look is calm and exact, like a good report, not alarmist. Its motif is the empty outline: a box with nothing in it.

- **Type:** the system UI and monospace stacks emptyproof uses. No font files to ship, check or fetch. Alternative: one self-hosted typeface for headings, which adds font files that `file-soundness` then asks a checker for.
- **Colour:** emptyproof's tokens, which pass WCAG AA today (accent 5.6:1 on the light background and 6.9:1 on the dark one, muted text 5.5:1 and 7.6:1, body text 15:1 and 16:1). The status colours (pass, warn, fail, error, skip) move into the theme, since every tool reports statuses. Alternatives: monochrome ink with the accent for links and focus only; or one accent hue per tool on the same neutrals, each held to the same contrast.
- **Layout:** one column of prose at most 50rem wide inside a 72rem frame; a top bar with the wordmark, Tools, News and GitHub, and on a tool's site its own pages after a divider; a footer with the family links, the licence and the commit the page was built from (emptyproof prints it already).
- **Logo:** a wordmark, "found empty" in lower case, beside an empty box drawn in outline: an unchecked checkbox. Each tool gets the same mark with its own name. One monochrome SVG, legible as a 16px favicon. Alternatives: an open gate outline; the wordmark alone. mutant_strain has its own picture logo: keep it beside the family mark, or redraw it (**to review**).
- **Light and dark:** follow `prefers-color-scheme`. This site ships no toggle: any JavaScript here is product code, which emptyproof asks every check of (tests, coverage, mutation testing, two browser engines: seen on a prototype). emptyproof keeps its toggle from `theme.js`. The cost is that the two sites differ on this one control (**to review**).
- **Accessibility:** WCAG 2.2 AA. Text contrast at least 4.5:1, large text and controls 3:1; a status never told by colour alone (a word or a shape too); a visible focus ring; a skip link first; links in text underlined; navigation that works by keyboard and without JavaScript; motion only when `prefers-reduced-motion` allows; alt text on every image.

### Validating with emptyproof

A Hugo prototype run through emptyproof `--strict` (commit 440e79a6) shows what it judges here. With no recognised language, the code checks (coverage, mutation testing, platform matrix, ...) are skipped, and these apply:

| Check | What CI needs |
| --- | --- |
| `ci-present`, `tests-run` | `hugo build` on every pull request |
| `warnings-as-errors` | `hugo build --panicOnWarning` |
| `static-analysis` | markdownlint-cli2 with a `.markdownlint.yaml` (one-line paragraphs allowed) |
| `link-check` | lychee on the built pages, offline with `--include-fragments` on each pull request, and online weekly, as emptyproof does |
| `vcs-ignore`, `committed-artifacts` | `.gitignore` holds `public/` and `.hugo_build.lock`; nothing built is committed |
| `data-wellformed` | `hugo.toml` and `data/tools.toml` checked in CI: `taplo check`, or the `check-toml` pre-commit hook run in CI |
| `ci-lint` | actionlint or zizmor |
| `action-pinning` | every action pinned to a full commit SHA |
| `dependency-updates` | Dependabot for `github-actions` and `gitsubmodule` |
| `secret-scanning` | gitleaks |
| `security-policy` | a `SECURITY.md` pointing to private vulnerability reporting |
| `license` | the existing `LICENSE` (Unlicense) passes |
| `file-soundness` | once the logo and favicon are committed: a checker for each kind (ClamAV, or a decoder such as pngcheck) |
| `repository-hygiene`, `large-files` | nothing to do |

The site's CI also runs emptyproof itself: `project_validator --strict .`, from a pinned commit of found-empty/emptyproof until it is released.

emptyproof judges the repository's gates, not the site's output: it has no HTML or CSS ecosystem, so HTML validity, CSS lint and accessibility count for nothing in its report. Proposal: run them anyway (an HTML validator and axe-core on the built pages, from configuration files rather than scripts, so this repository holds no JavaScript), and open emptyproof issues for a web ecosystem so that they count (**to review**).

The prototype also showed JavaScript under Hugo's `static/` judged as product code, where `docs/rules.md` treats code a site's configuration loads as the site's (auxiliary). Whether Hugo's `static/` and `assets/` should count as the site's is a question for emptyproof (**to review**).

### Content per tool

Each tool page has, from `data/tools.toml` and a short hand-written body:

- the tagline (the bold line of its README) and its status: design stage, alpha, or a released version;
- the problem it answers, in three bullets at most;
- where it sits in the family: what emptyproof judges from the files, and what this tool adds;
- links: repository, documentation or design, issues for feedback.

A design-stage tool's page says so first, in the README's words ("Nothing here is released yet"), and links its design pull request: [emptywatch#2](https://github.com/found-empty/emptywatch/pull/2), [one_more_warning#2](https://github.com/found-empty/one_more_warning/pull/2), [found_silent#2](https://github.com/found-empty/found_silent/pull/2). It shows no commands as if they worked.

- **emptyproof:** the main tool; links its site, the browser app and the project reports.
- **mutant_strain:** alpha, 0.1.0. Its README still names `cpp-best-practices/mutant_strain` in its links and install commands, and lacks the family line the other READMEs have; both want fixing in that repository first.
- **emptywatch, One More Warning, Found Silent:** design stage.

The home page says the tools are one family. It says they share one engine only once [emptyproof#975](https://github.com/found-empty/emptyproof/issues/975) (the public library API) is in.

## Not decided yet

- When the design-stage tools get sites of their own, and whether they start from a shared Hugo setup.
- Search: none proposed for a site this size.
- Analytics: none proposed.
