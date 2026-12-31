Blood Browser is worth adding as a first choice for public SEO articles and simple JavaScript pages, with Chromium kept as a fallback. It is not a full replacement.

**Setup.** Blood Browser 0.1.13 installed with `npm install -g @context-dot-dev/blood-browser` in 1.02 seconds, with no errors, using 28 MB on disk. Docker is not installed on this box and was not needed. Playwright 1.66.1 plus Chromium 161 took 13 seconds; chrome-headless-shell alone is 292 MB. All tests used public pages, without logins.

**Method.** Each of 10 URLs was run sequentially, once per engine, for three separate outputs (60 runs), on a shared Linux box. Chromium's comparable text output was visible body text, not Markdown. Chromium waited for load and then up to 3 seconds for network idle. Memory below is the sampled peak PSS across the whole process tree, which shares memory between Chromium processes. I also recorded `/usr/bin/time -v`; its maximum RSS reflects a single process and substantially understates Chromium totals. B = Blood, C = Chromium.

| Page | Markdown/text, s (B / C) | HTML, s (B / C) | Screenshot, s (B / C) | Markdown memory PSS, MiB (B / C) | Screenshot memory PSS, MiB (B / C) | Content OK (B / C) | Notes |
|---|---:|---:|---:|---:|---:|---|---|
| Wikipedia SEO article | 1.54 / 1.48 | 0.43 / 1.57 | 0.64 / 3.61 | 94 / 358 | 144 / 565 | Yes / Yes | Both obtained the full article; identical HTML text length (39,509 chars). |
| Ahrefs SEO article | 2.13 / 1.84 | 2.09 / 1.82 | 2.47 / 2.85 | 365 / 455 | 634 / 852 | Yes / Yes | Both obtained the article (32,656 chars each). Cloudflare served it without a challenge. |
| Kompas news | 27.93 / 15.93 | 24.24 / 14.72 | 29.07 / 14.96 | 533 / 680 | 800 / 884 | Yes / Yes | Both obtained the article. Blood was slower on this ad-heavy page. |
| Amazon Sony headphones | 18.90 / 5.00 | 26.60 / 6.15 | 30.44 / 5.25 | 419 / 301 | 557 / 315 | Yes / No | Blood got the product and price, IDR 3,858,360.58. Chromium got an HTTP 200 "Continue shopping" interstitial. |
| Tokopedia Anker product | 15.97 / 3.27 | 10.99 / 4.13 | 20.32 / 2.95 | 198 / 286 | 399 / 285 | Partial / No | Blood HTML and screenshot had the Rp425.000 price (out of stock); first Markdown omitted the product. Chromium failed all 3 runs with ERR_HTTP2_PROTOCOL_ERROR. |
| Shopee Logitech product | 7.44 / 8.41 | 6.43 / 10.68 | 6.67 / 10.59 | 428 / 570 | 401 / 584 | No / No | Both were sent to login/traffic-verification pages; no price. |
| Quotes to Scrape (JS) | 2.86 / 4.19 | 2.97 / 4.00 | 3.00 / 3.87 | 23 / 315 | 38 / 316 | Yes / Yes | Both rendered all 10 JavaScript-generated quotes. |
| React TodoMVC | 0.21 / 1.12 | 0.21 / 1.23 | 0.21 / 1.23 | 18 / 306 | 18 / 309 | Yes / Yes | Both rendered the React app. |
| G2 SEO category | 6.66 / 8.92 | 6.48 / 9.26 | 8.85 / 9.01 | 134 / 340 | 183 / 340 | No / No | A DataDome challenge behind Cloudflare blocked both. |
| Google search | 1.50 / 2.28 | 1.28 / 2.40 | 2.37 / 2.41 | 98 / 434 | 132 / 426 | No / No | Both got Google's unusual-traffic reCAPTCHA page. |

Blood was faster in 18 of 30 paired runs, but the totals were 270.9 seconds for Blood and 165.1 seconds for Chromium. Those totals are not equivalent work because Chromium quickly loaded several block pages.

**Additional pages.** A genuine Cloudflare challenge (scrapingcourse.com/cloudflare-challenge) blocked both: Blood Markdown 3.57 s / 170 MiB, Chromium 3.90 s / 515 MiB. ScrapingCourse's JavaScript product page worked in both: 0.43 s / 56 MiB for Blood, 1.59 s / 448 MiB for Chromium. On the public X profile x.com/ahrefs, Blood returned the profile content in 7.01 s / 225 MiB, while Chromium received HTTP 403 in 1.12 s / 288 MiB.

**Extract.** On books.toscrape.com, Blood extracted all 20 products with name, price, availability, and absolute URL in 3.38 seconds (about 46 MiB by GNU time). On Amazon, the first spec used the hidden `.a-offscreen` price element and returned an empty price, although name, stock, and review count were correct (25.68 s). That element was also empty in the saved Blood HTML. Extracting the visible price container worked, returning IDR 3,864,213.17, but took 30.07 seconds.

**CDP.** `blood-browser serve --cdp` worked with playwright-core `connectOverCDP`. Connecting, opening a page, goto, reading titles, evaluating JavaScript, adding a task in React TodoMVC, and clicking to mark it completed all worked and changed the page as expected. The Wikipedia screenshot taken over CDP looked correct. One Wikipedia link click timed out in both Blood and Chromium because my test selector was wrong.

**Notable issues and rendering.**
- Blood exits with code 0 even when it returns a block, captcha, or incomplete page. Scrapers need to validate the extracted content.
- Tokopedia Markdown was inconsistent: the first run returned only navigation and warned that the page did not settle. A default retry and a retry with an explicit wait both returned the product and price, taking 18.26 and 18.69 seconds.
- Memory is far below Chromium on light pages, but heavy pages used hundreds of MiB: Kompas screenshot peaked at 800 MiB PSS.
- Reading Kompas with `--wait-until load` did not help; it took 25.55 seconds and returned the article.
- I viewed the screenshots. Wikipedia, Quotes, and React looked nearly identical. Ahrefs was readable, with minor layout differences and a different top banner. On Kompas, Blood actually captured the main article image that Chromium left blank (likely a lazy-loaded image), but Blood showed an unfinished top widget. On Amazon, the delivery notice in Blood overlapped the product carousel near the top.

**Verdict for this user.** Use Blood first for bulk collection of competitor articles, SEO audits, and simple public product listings, then retry failed or incomplete pages in Chromium. It is also reasonable to try Blood on Amazon and Tokopedia price checks, since it retrieved both test products when default Chromium did not, but it is slow there and one product per marketplace is not proof of reliability. Do not rely on either browser for Shopee without login, Google SERPs, or Cloudflare/captcha-protected sites; use Google Search Console, a SERP API, or marketplace APIs instead. Keep all logged-in browsing on Chromium because Blood is pre-alpha and its TLS is unaudited.

**Screenshot comparisons** (Blood on the left, Chromium on the right):
- blood-test/comparisons/04-amazon.top.jpg
- blood-test/comparisons/05-tokopedia.top.jpg
- blood-test/comparisons/01-wikipedia.top.jpg

Raw data and URLs: blood-test/measurements.jsonl, blood-test/summary.json, blood-test/urls.json.
