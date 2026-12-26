# blood-link-preview

`link-preview` shows what a link will look like when someone shares it. Give it a URL or a local HTML file and it prints the page title, meta description, canonical URL, Open Graph tags and Twitter card tags. It also shows the share preview most apps will build from them and lists anything missing. It is one small native binary written in [Blood](https://github.com/anomalyco/blood), and it never runs the page's JavaScript.

> [!WARNING]
> **Blood is pre-alpha.** The language, its standard library and its packages change between releases with no backward compatibility, and Blood's TLS and cryptography are unaudited. This tool only reads public pages, but treat it as an early v1.

## Build

You need:

- Blood **0.0.24**, the version this project pins in `package.blood` and is tested with
- Clang 16 or newer
- Linux x86-64 (Haswell, Zen or newer), Linux arm64 or macOS 15+ on Apple Silicon

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/tools/install/install.sh
sh install.sh --version 0.0.24
export PATH="$HOME/.blood/bin:$PATH"

git clone https://github.com/coreyhaines31/blood-link-preview
cd blood-link-preview
blood pkg fetch
blood test
blood build -o link-preview
```

`blood build` writes a single binary, `./link-preview`. It depends on Blood's own `http` and `html` packages, pinned in `package.lock`.

## Run

```sh
./link-preview https://example.com/pricing
./link-preview --json https://example.com/pricing
./link-preview path/to/page.html
```

For a local file the report has no "Fetched" section, and relative URLs stay as written unless the page has an absolute `<base href>`.

```text
$ ./link-preview fixtures/full.html
Link preview for fixtures/full.html

Page
  Title         Acme Rockets – Launch faster
  Description   Acme builds reusable rockets for small teams. Book a launch in minutes.
  Canonical     https://acme.example/rockets

Open Graph (9)
  og:type          website
  og:site_name     Acme
  og:title         Acme Rockets
  og:description   Reusable rockets for small teams.
  og:url           https://acme.example/rockets
  og:image         https://acme.example/img/og-rockets.png
  og:image:width   1200
  og:image:height  630
  og:image:alt     A rocket lifting off at dawn

Twitter card (4)
  twitter:card   summary_large_image
  twitter:site   @acme
  twitter:title  Acme Rockets on X
  twitter:image  https://acme.example/img/x-rockets.png

Share preview
  Title         Acme Rockets
  Description   Reusable rockets for small teams.
  Image         https://acme.example/img/og-rockets.png
  URL           https://acme.example/rockets
  Site name     Acme
  Card type     summary_large_image

Warnings: none
```

For a URL, a "Fetched" section comes first. It shows the final URL after redirects, the status code, each redirect hop with its status, and the `Content-Type`.

### What it reads

- **Title:** the first `<title>`. Titles inside inline SVG or MathML are tooltips and are skipped.
- **Description:** the first `<meta name="description">`.
- **Canonical URL:** the first `<link rel="canonical">`, made absolute against the final URL and any `<base href>`.
- **Open Graph:** every `<meta property="og:…">` in document order, duplicates included, so all `og:image` tags appear.
- **Twitter card:** every `<meta name="twitter:…">` (or `property="twitter:…"`), in order.
- **Share preview:** for each field, the Open Graph tag, then the Twitter tag, then the plain HTML value. For example, the title is `og:title`, else `twitter:title`, else `<title>`. Image and URL fields are made absolute. Each app has its own rules, so treat this as the most likely result, not a guarantee.
- **Warnings:** missing title, description, canonical, `og:title`, `og:description`, `og:image`, `og:url` or `twitter:card`; a relative `og:image`; a title over 60 characters or a description over 160; a redirect from `https://` to `http://`; a declared charset other than UTF-8.

Comments and the contents of `<script>`, `<style>`, `<template>`, `<textarea>` and similar elements are skipped. A tag that only exists after JavaScript runs is not found, which matches what most link-preview crawlers see. Entities such as `&amp;` are decoded, whitespace is collapsed, and control characters become spaces so a page can't send escape codes to your terminal.

### JSON

`--json` prints the same report. Missing values are `null`, and lists are always present:

```json
{
  "source": "https://example.com/old",
  "final_url": "https://example.com/new",
  "status": 200,
  "redirects": [{ "url": "https://example.com/old", "status": 301 }],
  "content_type": "text/html; charset=utf-8",
  "title": "…",
  "description": "…",
  "canonical": "…",
  "open_graph": [{ "property": "og:title", "content": "…" }],
  "twitter": [{ "property": "twitter:card", "content": "summary_large_image" }],
  "preview": { "title": "…", "description": "…", "image": "…", "url": "…", "site_name": "…", "card": "…" },
  "warnings": ["…"]
}
```

When the page can't be read, `--json` prints `{ "source": "…", "error": "…" }` and the command still exits 1.

### Exit codes

| Code | Meaning |
|---|---|
| 0 | The page was read. Missing tags are warnings, not failures. |
| 1 | The page could not be read: a network or TLS error, a status outside 200–299, a redirect loop, more than 10 redirects, a response that isn't HTML, a page over 5 MiB, or a file that can't be opened. |
| 2 | Usage error, such as a missing argument or an unknown flag. |

## Tests

`blood test` runs 32 tests. None of them use the public internet:

- The extractor tests read the HTML fixtures in [`fixtures/`](fixtures/), which cover a complete page, a page with no metadata, relative URLs with `<base href>`, and a page full of traps such as tags in comments, scripts, templates and SVG.
- The fetch and command tests start a small HTTP server inside the test on a random `127.0.0.1` port. It serves the fixture page, redirect chains, a redirect loop, a 404 and a JSON response, and the tests run the real command against it.

[CI](.github/workflows/ci.yml) installs the pinned Blood toolchain, fetches packages, checks, lints, tests, builds the binary and runs it on the fixtures.

## Limits of v1

- **No JavaScript.** Pages that add their tags in the browser, as some single-page apps do, show up without them.
- **UTF-8 only.** Pages in other encodings are read as UTF-8, invalid bytes become `�`, and the report warns about it.
- **GET over HTTP/1.1, one request per hop.** There are no cookies, no logins, no custom headers and no retries. Each request times out after 60 seconds. `<meta http-equiv="refresh">` redirects are not followed.
- **IPv4 only** for fetching, a limit of Blood's HTTP client today.
- **Reads, doesn't judge images.** It doesn't download `og:image` to check its size or whether it loads.
- **Local and private addresses are allowed**, along with plain `http://`, because you run this against pages you choose, including your own staging server. Don't expose it as a service that fetches URLs for other people.
- **No compression.** It doesn't ask servers for compressed responses, so pages download uncompressed, up to 5 MiB.

There are no accounts, no hosted service, no analytics and no tracking: the only network request is the one to the page you name, sent with the user agent `blood-link-preview/0.1`.

## Related

For marketing work beyond link previews, [Marketing Skills](https://marketing-skills.com) by Corey Haines is an open library of skills that AI agents load for SEO, copywriting, conversion and other marketing tasks. [Magister](https://magistermarketing.com/) is a marketing agent platform.

## Other Blood primitives

Other small open-source tools in the same set of Blood primitives:

- [blood-analytics](https://github.com/coreyhaines31/blood-analytics): a small self-hosted collector for pageviews and custom events
- [blood-seo-crawler](https://github.com/coreyhaines31/blood-seo-crawler): crawls a site and reports SEO problems
- [blood-forms](https://github.com/coreyhaines31/blood-forms): a single-binary endpoint that stores HTML form submissions
- [blood-links](https://github.com/coreyhaines31/blood-links): a short-link and UTM redirector with click reports
- [blood-email-verifier](https://github.com/coreyhaines31/blood-email-verifier): checks whether an email address can receive mail
- [blood-sitemap](https://github.com/coreyhaines31/blood-sitemap): checks sitemaps and robots.txt, and generates sitemaps
- [blood-structured-data](https://github.com/coreyhaines31/blood-structured-data): checks a page's JSON-LD structured data
- [blood-og-image](https://github.com/coreyhaines31/blood-og-image): writes 1200x630 Open Graph PNG images
- [blood-uptime](https://github.com/coreyhaines31/blood-uptime): checks a site's status, response time, and TLS certificate expiry
- [blood-webhooks](https://github.com/coreyhaines31/blood-webhooks): stores incoming webhooks and forwards them with retries
- [blood-invoice](https://github.com/coreyhaines31/blood-invoice): renders an invoice PDF from JSON
- [blood-email-auth](https://github.com/coreyhaines31/blood-email-auth): checks a domain's SPF, DMARC, and DKIM records
- [blood-llms-txt](https://github.com/coreyhaines31/blood-llms-txt): checks that a site's llms.txt exists and has the usual shape

## License

[MIT](LICENSE)
