---
name: "blood-browser-scraping"
description: "Use when scraping or rendering public web pages (articles, product pages, JS sites) to Markdown, HTML, JSON or screenshots with the lightweight Blood Browser, with Chromium as fallback."
---
# Blood Browser scraping

Blood Browser is an open-source (MIT) headless browser from Context.dev, written from scratch with no Chromium inside. It's a single file of about 26–28 MB. Repo: https://github.com/context-dot-dev/blood-browser. npm package: `@context-dot-dev/blood-browser`.

## When to use it
- **Good fit:** bulk scraping of public SEO articles and competitor pages, SEO audits, light JavaScript or React pages, and simple public product listings. On light pages it uses roughly 4–15x less memory than Chromium and is often faster.
- **Worth trying:** Amazon and Tokopedia price checks. In testing it got the product and price where default headless Chromium was blocked, but it took 16–30 seconds per page.
- **Don't rely on it (or on Chromium) for:** Shopee without a login, Google SERPs, G2/DataDome, or Cloudflare challenge pages. All of these blocked both browsers. Use a SERP API, Google Search Console, or the marketplace's API instead.
- **Use Chromium instead for:** anything that needs a login, audio or video, pixel-exact visual tests, and very JS-heavy pages.

## Install
```bash
npm install -g @context-dot-dev/blood-browser   # Node 20+, Linux x64/arm64 or macOS 15+ on Apple silicon
# or: npx -y @context-dot-dev/blood-browser html example.com
# or: docker run --rm ghcr.io/context-dot-dev/blood-browser html example.com
```

## Core commands
```bash
blood-browser markdown <url>                         # article text for AI/LLM
blood-browser html <url>                             # HTML after JS runs
blood-browser text <url>                             # visible text
blood-browser screenshot <url> --full-page -o page.png
blood-browser pdf <url> -o page.pdf
blood-browser render --outputs markdown,html <url>   # one load, several formats as JSON
```

## Structured extraction
```bash
blood-browser extract "<url>" --wait-for '<ready-selector>' \
  --spec '{"products":{"selector":"li","all":true,"fields":{
    "name":"a",
    "price":{"selector":"b","regex":"USD ","replace":"","type":"number"},
    "url":{"selector":"a","attr":"href","absolute":true}
  }}}' -o products.json
```
- Scope fields inside each item (`all` + `fields`) rather than collecting names and prices in separate lists, or prices get matched to the wrong products.
- Wait for a selector that means the page is finished (`--wait-for`), not just for the container to appear.
- Store a missing value as `null`, never as 0.
- Point at the price that's **visible** on the page. On Amazon, the hidden `.a-offscreen` element came back empty; the visible price container worked.

## Playwright / Puppeteer / Selenium
```bash
blood-browser serve --cdp          # CDP on http://127.0.0.1:9222 (keep it private)
blood-browser serve --webdriver    # Selenium
blood-browser serve                # HTTP worker pool for batches of URLs
```
```js
import { chromium } from 'playwright-core';
const browser = await chromium.connectOverCDP('http://127.0.0.1:9222');
```
In testing, goto, title, evaluate, typing and clicking all worked. Only part of CDP is implemented, though, so run a test you already trust against both browsers first.

## Recommended workflow
1. Try Blood Browser first.
2. **Validate the output** (see below).
3. If it's blocked or incomplete, retry once with an explicit `--wait-for`.
4. If it still fails, fall back to Playwright Chromium.
5. If both are blocked (captcha, Cloudflare, login wall), stop and use an official API or a SERP API. Don't hammer the site.

## Watch out
- **Exit code 0 on failure.** It reports success even when it only got a captcha, block or login page. Always check the content: title, minimum text length, that the price or field is present, and no strings like "captcha", "unusual traffic", "verify", "Continue shopping", or "sign in".
- **Inconsistent first loads.** On Tokopedia, the first Markdown run returned only the navigation (with a "did not settle" warning); a retry got the product. Retry pages that come back incomplete.
- **Slow on heavy, ad-filled pages.** On a news site (Kompas) it was about 2x slower than Chromium, and `--wait-until load` didn't help.
- **Memory isn't always small.** Heavy pages can still use hundreds of MB; one screenshot peaked around 800 MB.
- **No anti-bot bypass.** Cloudflare challenges, DataDome, Google reCAPTCHA and Shopee verification block it.
- **Pre-alpha, unaudited TLS.** Never log in, enter credentials, or send sensitive data through it. Keep CDP and WebDriver listeners on localhost only.
- **Partial CDP/WebDriver support.** Some commands may return success without doing anything. Verify side effects, and open downloaded files to check them.
- **Small rendering differences.** Screenshots can show overlapping banners or unfinished widgets (seen on Amazon and Kompas). Don't use it for pixel-exact visual regression tests.
- **Benchmarks are self-reported.** Context.dev claims 3.8x the speed of Chromium, but that was on a light local site. Real-world gains depend on the pages, so test on a sample of your own target pages.

## Managed option
Context.dev offers a hosted scraping API (`https://api.context.dev/v1/web/scrape`) with batches and change monitors, for running checks at scale without managing workers.

See [references/test-report.md](references/test-report.md) for the hands-on benchmark behind this guidance.
