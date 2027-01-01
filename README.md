# Awesome Free SEO Tools

![Awesome Free SEO Tools: free SEO and webmaster tools grouped by job](assets/banner.png)

A curated list of **free** SEO and webmaster tools: things you can use without paying, grouped by the job you need done. Every entry is free to use (some have paid upgrades; the free part is what is listed).

> **Disclosure:** this list is maintained by [Nadeem Akram](https://seopeck.com/page/about-us), who also builds [SEOpeck](https://seopeck.com). SEOpeck tools are marked **(SEOpeck)** so you can tell them apart. Suggestions for other free tools are welcome; see [Contributing](#contributing).

⭐ **Find this list useful?** [Star the repo](https://github.com/Nadeem035/awesome-free-seo-tools) so you can find it again and other people can discover it.

## Contents

- [Search engine consoles](#search-engine-consoles)
- [Page audits and on-page SEO](#page-audits-and-on-page-seo)
- [Titles, descriptions and social previews](#titles-descriptions-and-social-previews)
- [Structured data](#structured-data)
- [Crawling, robots.txt and AI crawlers](#crawling-robotstxt-and-ai-crawlers)
- [Redirects, status codes and headers](#redirects-status-codes-and-headers)
- [Speed and Core Web Vitals](#speed-and-core-web-vitals)
- [Security and SSL](#security-and-ssl)
- [DNS and domains](#dns-and-domains)
- [Keyword research](#keyword-research)
- [Backlinks](#backlinks)
- [Content and text](#content-and-text)
- [Images](#images)
- [Analytics](#analytics)
- [Learning resources](#learning-resources)
- [Contributing](#contributing)
- [License](#license)

## Search engine consoles

The first two tools every site should set up. They show how search engines see your site, straight from the source.

- [Google Search Console](https://search.google.com/search-console): search queries, clicks and impressions, indexing status, sitemaps, Core Web Vitals and manual actions for Google.
- [Bing Webmaster Tools](https://www.bing.com/webmasters): the same for Bing, whose index also feeds Copilot and other AI search tools. You can import your sites from Google Search Console.

## Page audits and on-page SEO

- [Google Lighthouse](https://developer.chrome.com/docs/lighthouse/overview): built into Chrome DevTools; audits performance, accessibility, best practices and basic SEO.
- [Screaming Frog SEO Spider](https://www.screamingfrog.co.uk/seo-spider/): desktop crawler for finding broken links, redirects, missing titles and duplicate content (free up to 500 URLs).
- [SERPilot](https://serpilot.com/en): free website analysis tools for technical SEO, page performance, image SEO, multilingual website checks and social media previews.
- [SEOAudit](https://seoaudit.com.ua/en/scanner): checks one page's titles, headings, canonical, robots.txt, sitemap and structured data, plus security headers, SSL and email DNS records, with a fix for each issue.
- [On-Page SEO Checker](https://seopeck.com/tool/seo-checker) **(SEOpeck)**: audits one URL's title, meta description, headings, image alt text, links, canonical, robots directives, Open Graph and JSON-LD, with a score and advice per check.
- [Word Density Counter](https://seopeck.com/tool/word-density-counter) **(SEOpeck)**: shows how often each word appears in a piece of text.
- [SEOpeck SEO Checker extension](https://chromewebstore.google.com/detail/seopeck-seo-checker-websi/pfnejidgfmndnhdibchdfplfjoohhcip) **(SEOpeck)**: Chrome and Edge extension that audits the page you are on: score and issue list, headings, schema, technologies and robots.txt.
- [Wappalyzer](https://www.wappalyzer.com/apps/): browser extension that shows the CMS, frameworks and other technologies a site uses (the extension is free).
- [CMS Detector](https://seopeck.com/tool/cms-detector) **(SEOpeck)**: shows which CMS, ecommerce platform, framework and analytics a website is built with, without installing anything.
- [Sitewalk for ChatGPT](https://sitewalkseo.com/): technical SEO audit of a site from inside ChatGPT, with problems ranked by what to fix first (5 free audits a month, sign in with an email code).
- [SEOskop meta tag checker](https://seoskop.ru/proverka-metategov/): inspects page titles, meta descriptions, headings and canonical/robots declarations (Russian interface, rate-limited free checks).
- [SEO MCP](https://github.com/CancelYourSaas/seo-mcp): free MIT-licensed MCP server that runs on your own computer; connects an AI assistant to Google Search Console, GA4, Bing Webmaster and IndexNow, crawls sites, and runs AI-readiness and AI-visibility checks.
- [Web Growth Guard](https://autominhlinh.github.io/web-growth-guard/check/): compares two versions of a page's HTML head in the browser and highlights changes to canonical, hreflang and robots tags, so you can check a page before publishing it.
- [Click Tool Suite Internal Link Finder](https://clicktoolsuite.com/internal-link-finder): scans up to 80 pages from a site's sitemap and lists sentences that mention another page without linking to it, plus pages no other page links to in its text (no account).

## Titles, descriptions and social previews

- [SERP Snippet Preview](https://seopeck.com/tool/serp-preview) **(SEOpeck)**: previews a title and meta description as a Google result and measures their width in pixels, which is how Google truncates them.
- [SEO Tags Generator](https://seopeck.com/tool/seo-tags-generator) **(SEOpeck)**: generates title, meta description and Open Graph tags.
- [Twitter Card Generator](https://seopeck.com/tool/twitter-card-generator) **(SEOpeck)**: generates the meta tags for link previews on X.
- [Saavos Meta Tag Generator](https://saavos.com/tools/meta-tag-generator): loads the title, description, robots, Open Graph and X card tags a page has now, lists what is missing, and writes an edited set to copy (no account).

## Structured data

- [Rich Results Test](https://search.google.com/test/rich-results): Google's test for whether a page's structured data is eligible for rich results.
- [Schema Markup Validator](https://validator.schema.org/): validates any schema.org markup (JSON-LD, Microdata, RDFa), not only the types Google uses.
- [Schema Markup Generator](https://seopeck.com/tool/schema-markup-generator) **(SEOpeck)**: builds JSON-LD for FAQ, Article, Organization, LocalBusiness and BreadcrumbList from a form.
- [Event Schema Generator](https://digitalscholar.in/event-schema-generator/): builds Event JSON-LD from a form with the event's name, dates, venue and tickets, with no account needed.
- [Basklee Product Schema Generator & Checker](https://basklee.com/en/tools/seo-check): checks Product and Offer structured data against Google and Yandex requirements, and generates product JSON-LD, with no account needed.

## Crawling, robots.txt and AI crawlers

- [AI Crawler Checker](https://seopeck.com/tool/ai-crawler-checker) **(SEOpeck)**: reads a site's robots.txt and shows which AI crawlers (GPTBot, ClaudeBot, Google-Extended, PerplexityBot and more) are allowed or blocked.
- [ai-crawlers-robots-txt](https://github.com/Nadeem035/ai-crawlers-robots-txt): a maintained list of AI crawler user agents with ready-to-use robots.txt templates (same maintainer).
- [Robots.txt Generator](https://seopeck.com/tool/robotstxt-generator) **(SEOpeck)**: builds a robots.txt with per-crawler rules, crawl delay and a sitemap line.
- [Robots.txt Tester](https://seopeck.com/tool/robots-txt-tester) **(SEOpeck)**: tests whether robots.txt allows or blocks a URL for Googlebot, Bingbot, GPTBot or any other crawler, and shows which rule decides.
- [Qilivo Robots.txt Tester](https://qilivo.com/en/web-seo/robots/): tests a URL and crawler name against robots.txt rules you paste in, so you can check a draft before publishing it.
- [LifeEaseTools Robots.txt Generator](https://lifeeasetools.com/robots-txt-generator/): builds a robots.txt with separate Allow and Disallow rules for any crawler name, multiple paths and multiple sitemaps, to copy or download (no account).
- [llms.txt Checker](https://seopeck.com/tool/llms-txt-checker) **(SEOpeck)**: checks whether a site has an llms.txt file and whether it follows the format.
- [llmstxt.org](https://llmstxt.org/): the proposal that defines the llms.txt format.
- [XML-Sitemaps.com](https://www.xml-sitemaps.com/): generates an XML sitemap for small sites (free up to 500 pages).
- [Enfect Sitemap Extractor](https://www.enfect.com/url-tools/sitemap-extractor): extracts the URLs from an XML sitemap or sitemap index and exports them to CSV.
- [WebDecoy for WordPress](https://wordpress.org/plugins/webdecoy/): counts AI crawler requests that reach WordPress, and optionally generates category-based robots.txt rules and llms.txt without an account or API key.
- [AEO Inspector](https://aeoinspector.com/for-agencies): checks whether AI crawlers can access a site and what text is visible without JavaScript (one free check per browser per day, up to 10 pages).
- [Staila AI Crawler Checker](https://staila.app/ai-crawler-checker): checks whether robots.txt, a firewall or a noindex tag blocks GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended or CCBot, and says what to fix (no account).
- [Staila llms.txt Generator](https://staila.app/llms-txt-generator): builds an llms.txt file in the llmstxt.org format from a site's sitemap, page titles and meta descriptions, ready to copy or download (no account).
- [Rise Peak llms.txt Generator](https://risepeakdigital.com/tools/llms-txt-generator/): builds an llms.txt from pasted URLs or sitemap snippets, and checks an existing file for format problems, line by line (no account).
- [GEO Audit llms.txt Checker](https://ai.xyc.skin/tools/llms-txt-checker): checks an llms.txt draft you paste in, shows where its relative links lead, and flags links that go to the same page (no account).
- [Salience AI Crawler Impact Report](https://salience.com/tools/ai-crawler-impact-report/): reads an uploaded Apache, Nginx or CloudFront access log in the browser and shows which AI crawlers read the site, how many requests they made and how much bandwidth they used.
- [Release Crawl Check](https://crawlmark.firebaseapp.com/check.html): compares a release time with the last crawl dates you enter from Search Console, and shows which pages Google has crawled since.
- [VladZ.ai SSR & Hydration Checker](https://www.vladz.ai/tools/ssr-hydration-checker): compares raw server HTML against rendered page text to check whether search and AI crawlers can read a JavaScript site, with no sign-up required.
- [Sigzen AI Crawler Check](https://sigzenai.com/free-tools/ai-crawler-check): reads a site's live robots.txt and shows, crawler by crawler, whether sixteen named AI and search crawlers are allowed, with the rule that decides each one (no account).
- [Robots.txt Checker](https://thevisibilitybureau.com/tools/robots-checker/): shows which `*` rules a crawler stops following once robots.txt gives it a group of its own (no account).
- [AI Crawler Access Checker](https://thevisibilitybureau.com/tools/ai-crawler-access-checker/): compares what robots.txt allows with what the server returns to requests carrying six AI crawler names (no account).

## Redirects, status codes and headers

- [Redirect Checker](https://seopeck.com/tool/redirect-checker) **(SEOpeck)**: follows a URL's redirect chain hop by hop, with the status code and time of each step.
- [HTTP Status Code Checker](https://seopeck.com/tool/http-status-code-checker) **(SEOpeck)**: shows the status code a URL returns.
- [HTTP Headers Parser](https://seopeck.com/tool/http-headers-parser) **(SEOpeck)**: shows every response header, including caching and security headers.
- [.htaccess Redirect Generator](https://seopeck.com/tool/htaccess-generator) **(SEOpeck)**: writes Apache redirect rules.
- [Redirect Desk](https://kit.chcbz.net/redirect-desk/check.html): checks a Shopify redirect CSV for loops, extra hops and conflicting targets before import, without uploading the file.
- [301 Receipt](https://boosad96.github.io/shopify-redirect-checker/): compares approved and final Shopify redirect CSVs in the browser and ranks missing or changed redirects by Google Search Console clicks.
- [Shopify redirect map builder](https://quicksummit.net/shopify-redirect-map-builder/): matches old product paths to Shopify handles by SKU in the browser, and exports draft redirects plus a list of products to check by hand (no account).
- [Redirect Map Checker](https://seogeoranked.com/redirect-map-checker/): checks up to 200 old and new path pairs for duplicate sources, chains and loops before launch, without visiting the URLs.
- [Route Ledger](https://proofwork-desk.pages.dev/route-ledger/): compares old and new catalogue CSVs by market, page type and ID to find missing destinations and duplicate matches before you write a redirect map.
- [MDN: HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status): the reference for what each code means.

## Speed and Core Web Vitals

- [PageSpeed Insights](https://pagespeed.web.dev/): Google's lab test plus real-user Core Web Vitals data for any URL.
- [WebPageTest](https://www.webpagetest.org/): detailed waterfall tests from different locations, browsers and connection speeds.
- [GZIP Compression Test](https://seopeck.com/tool/gzip-test) **(SEOpeck)**: checks whether a server compresses its responses.
- [Web Vitals on web.dev](https://web.dev/articles/vitals): what LCP, INP and CLS measure and what good scores are.

## Security and SSL

- [SSL Labs Server Test](https://www.ssllabs.com/ssltest/): in-depth grade of a server's TLS configuration.
- [Security Headers](https://securityheaders.com/): grades a site's HTTP security headers.
- [SSL Checker](https://seopeck.com/tool/ssl-checker) **(SEOpeck)**: quick check of a certificate's issuer, domain and expiry date.

## DNS and domains

- [DNS Lookup](https://seopeck.com/tool/dns-lookup) **(SEOpeck)**: A, AAAA, MX, TXT and CNAME records for a domain.
- [MX Lookup](https://seopeck.com/tool/mx-lookup) **(SEOpeck)**: the mail servers for a domain, in priority order.
- [Domain WHOIS](https://seopeck.com/tool/domain-whois) **(SEOpeck)**: registrar and expiry date of a domain.
- [Website Status Checker](https://seopeck.com/tool/website-status-checker) **(SEOpeck)**: is a site down for everyone or just for you.
- [SPF, DKIM & DMARC Checker](https://seopeck.com/tool/spf-dkim-dmarc-checker) **(SEOpeck)**: checks a domain's email authentication records and explains what is missing.
- [MxToolbox SuperTool](https://mxtoolbox.com/SuperTool.aspx): DNS, MX, blacklist and email-health lookups in one place.
- [Domain Age Checker](https://scrapingrabbit.com/free-tools/domain-age-checker): the date a domain was first registered and its age, from the registry's RDAP record (WHOIS where there is no RDAP).

## Keyword research

- [Google Trends](https://trends.google.com/): relative search interest over time and by region, and rising related queries.
- [Google Keyword Planner](https://business.google.com/en-all/ad-tools/keyword-planner/): search volume ranges and keyword ideas (free with a Google Ads account; no ad spend needed).
- [Google Autocomplete Keyword Tool](https://scrapingrabbit.com/free-tools/google-autocomplete): the searches Google suggests for the start of a query, with a copy-all button.
- Google Search Console's Performance report is the best free keyword tool for an existing site: it shows the real queries you already appear for.

## Backlinks

- [Ahrefs Webmaster Tools](https://ahrefs.com/webmaster-tools): free backlink and site audit data for sites you can verify you own.
- [Dofollow Link Checker](https://findly.tools/free-tools/dofollow-link-checker): checks whether a page that links to you (a directory listing, a launch page, an article) gives your site a followed link, from the link's rel, meta robots, X-Robots-Tag, robots.txt and redirects. No sign-up.
- Google Search Console's Links report lists the sites that link to you most.
- Bing Webmaster Tools has a free Backlinks report too, and lets you compare your links with other domains.

## Content and text

- [Word Count](https://seopeck.com/tool/word-count) **(SEOpeck)**: word and character counts as you type.
- [Text to Slug](https://seopeck.com/tool/text-to-slug) **(SEOpeck)**: turns a title into a clean URL slug.

## Images

- [Image Compressor](https://seopeck.com/tool/image-compressor) **(SEOpeck)**: compresses images in the browser with a quality slider and a before/after size comparison.
- [iOnlineTools Image Resizer](https://ionlinetools.com/image-resizer): resizes PNG, JPEG and WebP images to set pixel dimensions in the browser, with no account.
- [ThumbGlance YouTube Thumbnail Resizer](https://thumbglance.com/youtube-thumbnail-resizer): resizes or crops an image to YouTube video and Shorts thumbnail sizes in the browser, and shows the file size before you download it.
- [Click Tool Suite Image Alt Text Checker](https://clicktoolsuite.com/image-alt-text-checker): lists every image on a page with its alt text, with missing and weak ones first (no account).

## Analytics

- [Google Analytics](https://analytics.google.com/): traffic, sources and engagement.
- [Vaneform](https://vaneform.com/): check monthly visit estimates and traffic sources from Similarweb. Daily limit for new lookups: 3 as a guest or 10 with a free account.
- [QueryMint](https://querymint.pages.dev/): analyzes Google Search Console CSV/TSV exports in the browser to find keyword cannibalization, striking-distance queries (positions 4-20) and topic clusters, with no upload or sign-up (free up to 2,500 rows).
- [Search Console CTR calculator](https://quicksummit.net/ctr-device-mix): shows how much of a click-through rate change came from the mix of devices and how much from the rates themselves, with no login.
- [LifeEaseTools AI Traffic Tracker](https://lifeeasetools.com/ai-traffic-tracker/): reads an analytics CSV export in the browser and shows how many visits came from ChatGPT, Perplexity, Gemini, Claude and Copilot, with each one's share (no account).

## Learning resources

- [Google Search Central documentation](https://developers.google.com/search/docs): Google's own guidance on crawling, indexing, ranking and structured data.
- [Bing Webmaster Guidelines](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a): Bing's equivalent.
- [SEOpeck blog](https://seopeck.com/blog) **(SEOpeck)**: plain-language guides, such as the [on-page SEO checklist](https://seopeck.com/blog/on-page-seo-checklist) and [how to write title tags and meta descriptions](https://seopeck.com/blog/how-to-write-title-tags-and-meta-descriptions).

## Contributing

Know a genuinely free SEO tool that belongs here? Open a pull request or an issue. Rules:

1. The tool must be **free to use** for its core job, without a trial that expires.
2. One line per tool: link, then what it does, in plain words. No marketing language.
3. Put it in the section that matches the job it does.
4. Paid-only tools, link-selling services and "instant backlinks" products are not accepted.
5. Standalone tools only. AI skills, prompts and prompt packs are not accepted.

## License

[CC0 1.0](LICENSE): public domain.
