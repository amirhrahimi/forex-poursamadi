# Forex Trading Course Handouts · جزوه‌های دوره آموزش فارکس

**Read online: <https://forex-poursamadi.computer-school.workers.dev>**

Persian study handouts for the forex course taught by Eng. Mohammad Ali Poursamadi (مهندس محمدعلی پورصمدی):

- **59 handouts**: 55 lessons from the Comprehensive Trading Course and 4 trading strategies, covering about 35 h 44 min of video.
- **A Persian–English glossary** of 1,116 terms collected from all handouts, each with a short explanation.
- **Click-to-explain terms**: technical terms inside the handouts open a short explanation when clicked.
- **A home page** for finding handouts and tracking what you have read.

## Getting started

To read online, open the [website](https://forex-poursamadi.computer-school.workers.dev). To read offline:

1. Clone or download this repository. GitHub shows `.html` files as source code, so open them on your computer.
2. Open [`index.html`](index.html) in any modern browser.

Everything works offline straight from the folder: no server, internet connection or installation needed. Each handout has its images built in. The Persian font is in the `fonts/` folder; a handout copied elsewhere on its own still works, with your device's font.

## What's inside

```
handouts/
├── index.html                       Home page (generated)
├── glossary.html                    Persian–English glossary (generated)
├── search-index.js                  Text of all handouts, for the search (generated)
├── fonts/                           Vazirmatn, the font of every page
├── Comprehensive Trading Course/    Lessons 0–54 + _glossary_master.tsv
├── Trading Strategies/              4 strategy handouts + _glossary_master.tsv
└── tools/build_index.py             Builds the two pages, the search data and the in-handout navigation
```

## Using the pages

**Home page ([`index.html`](index.html))**

- **Search** looks in the titles and in the full text of the handouts as you type, in Persian or English. Text results show the section, its time in the video and the matching sentence, and open the handout at that place. Search also follows the topic and *unread only* filters. It still finds results if you type Persian or Latin digits, Arabic letter forms (ي / ك), or leave out the half-space (for example `پرایساکشن`).
- **Two views**: lessons in course order (0 → 54), or grouped by topic.
- **Filters**: by topic, or *unread only*.
- **Reading progress**: tick the circle on a card to mark it as read. The progress bar at the top shows how far you are and links to the last handout you opened.

**Glossary ([`glossary.html`](glossary.html))**

- Search in Persian or English, sort by the Persian or English alphabet, jump to a letter, and filter by topic.
- Each term has a short explanation and links to the glossary section of the handouts it appears in. Numbers are course lessons; yellow labels are strategies.

**Inside every handout**

- A bar at the top links to the home page and the glossary and has a *mark as read* button.
- Technical terms can be clicked (or reached with <kbd>Tab</kbd> and opened with <kbd>Enter</kbd>) to see their Persian and English names and a short explanation; click elsewhere or press <kbd>Esc</kbd> to close it. Terms have no underline or background highlight; a focus outline remains for keyboard navigation. Only the first mention of each term in a section is clickable. For a term explained in another handout, the tooltip links to that handout, and every tooltip links to the term in the glossary.
- Previous / next links at the bottom follow the course order.
- A *report a mistake* link at the bottom of every page opens a new GitHub issue with the page already filled in (it needs a GitHub account).
- The bottom of every page credits the developer, with links to LinkedIn and this repository.
- All of these are hidden when you print.

**Phones and tablets**: every page fits screens down to 320 px wide. On a phone, glossary entries are shown as blocks instead of a wide table, and other wide tables scroll sideways, with a shadow on the side that has more.

**Keyboard**: <kbd>/</kbd> jumps to the search box; <kbd>Esc</kbd> clears it.

> Reading progress is saved in your browser (`localStorage`). It is separate for each browser and device, and clearing the browser's site data resets it. The *Reset* button on the home page clears it too.

## Course contents

### Comprehensive Trading Course (55 lessons, 30 h 30 min)

| Topic | موضوع | Handouts | Lessons |
| --- | --- | :-: | --- |
| Intro | مقدمه دوره | 1 | 0 |
| Fundamental Analysis | تحلیل فاندامنتال | 5 | 1, 3, 8, 31, 41 |
| Definitions | تعاریف | 7 | 2, 4–7, 10, 11 |
| Softwares | نرم‌افزارها | 4 | 9, 12–14 |
| Price Action | پرایس اکشن | 21 | 15–24, 27–30, 34–40 |
| Trading Psychology | روانشناسی معامله‌گری | 6 | 25, 26, 46–49 |
| Money Management | مدیریت سرمایه | 4 | 32, 33, 42, 43 |
| Time Analysis | تحلیل زمانی | 2 | 44, 45 |
| How To Trade | چگونه معامله کنیم | 5 | 50–54 |

Fundamental Analysis has parts 1, 2, 3, 5 and 6. Part 4 does not exist in the course, so nothing is missing.

### Trading Strategies (4 handouts, 5 h 14 min)

1. SP2L Strategy (Spike – 2 Leg)
2. Pro BTB Strategy (Professional Back To Breakeven)
3. MicroMap Strategy
4. Time Strategy

## Updating

`index.html`, `glossary.html`, `search-index.js` and the navigation and term tooltips inside the handouts are all generated by [`tools/build_index.py`](tools/build_index.py). It needs Python 3.8 or later and nothing else. After adding, renaming or editing handouts, run it from the repository root:

```
python tools/build_index.py              # rebuild everything
python tools/build_index.py --dry-run    # show what would change, write nothing
python tools/build_index.py --remove-nav # remove the navigation and tooltips from every handout
```

Running it again only rewrites files that actually change. `--remove-nav` returns every handout to exactly its original content.

The developer credit and tab icon are set near the top of the script (`DEVELOPER`, `LINKEDIN_URL`, `REPO_URL`, `FAVICON_SVG`), and so are the site address (`SITE_URL`), the two notes on the home page (`ABOUT_NOTE`, `RISK_NOTICE`) and the visit counter (`ANALYTICS_TOKEN`). If the site address changes, update `SITE_URL` and run the script again, because link previews, search engines and the visit counter depend on it.

### Adding a handout

- **Course lesson**: name the file `<lesson number>-<Topic>(Part<n>)-<Subject>.html`, for example `55-PriceAction(Part22)-Example.html`. The number sets the order and the topic sets the group. A new topic name creates a new group automatically, with its labels taken from the handout titles.
- **Strategy**: add the file to `Trading Strategies/`, then add its file name (without `.html`) to the `order` list in `COLLECTIONS` at the top of the script. Otherwise it is placed at the end.
- **Template**: new handouts should follow the existing handout layout, because the script reads these parts of it:
  - `<h1>` with the Persian title
  - `<div class="h1en">` with the English subtitle
  - the `مدت:` (duration) chip inside `<div class="meta">`
  - `<main class="wrap">` and `<div class="foot">`, where the navigation is placed
  - `<div class="box takeaways">`, whose first list item becomes the description in search results and link previews
  - `<h2 class="sec" id="…">` section headings, which the search results link to
  - an `id="glossary"` section, which the glossary links point to, containing a `<table class="gloss">` with the columns فارسی, English and توضیح کوتاه (short explanation)

  The script prints a warning if any of these are missing.
- **Glossary terms**: add rows to the folder's `_glossary_master.tsv`. It is tab-separated with the columns `فارسی`, `English` and `video`, where `video` is the handout's file name without `.html`. The same term in several handouts is merged into one entry.
- **Term tooltips**: these come from each handout's own `gloss` table, so to add a term or change its explanation, edit that table. A handout's own explanation is used for its terms first. Terms explained only in other handouts are matched by their English label and use the explanation from the first handout that has them. The glossary page takes each term's explanation from the `gloss` table of the first handout listed for it.

Then run the script again.

### Don'ts

- Don't edit `index.html`, `glossary.html` or `search-index.js` by hand. The next run overwrites them.
- Inside a handout, don't edit anything between the `<!-- handouts-nav:… -->` markers. Everything else in a handout can be edited freely.

## Publishing

The site is set up to be published on [Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/) as static files, open to everyone. The repository itself can stay private. The course material belongs to its instructor and is published with his permission.

- [`wrangler.jsonc`](wrangler.jsonc) holds the site's settings. Its `name` is also the first part of the web address (`forex-poursamadi.computer-school.workers.dev`; the middle part is the account subdomain, set in the Cloudflare dashboard) and must match the Worker's name in the Cloudflare dashboard.
- [`.assetsignore`](.assetsignore) publishes only `.html` files, `search-index.js`, the font and [`og-image.png`](og-image.png), the picture shown when a link is shared. The README, glossary source files and `tools/` are not reachable on the site.
- [`_headers`](_headers) lets browsers keep the font for a year. If you replace the font, give the new file a new name and update `FONT_FILE` in the script.

Visits are counted with [Cloudflare Web Analytics](https://developers.cloudflare.com/web-analytics/), which uses no cookies. The numbers are in the Cloudflare dashboard under **Web Analytics**. Only the public site is counted, not copies opened offline.

To connect it the first time, open **Workers & Pages** in the Cloudflare dashboard, choose **Create application**, then **GitHub**, and pick this repository. Leave the build command empty and keep the default deploy command (`npx wrangler deploy`). After that, every push to `main` updates the site.

To preview the published version on your own computer (needs Node.js), run `npx wrangler dev`.

## Credits and license

Developed by **Amir Hossein Rahimi** ([LinkedIn](https://www.linkedin.com/in/amir-h-rahimi/)). The course is taught by Eng. Mohammad Ali Poursamadi.

- **Code**: the build script and the HTML, CSS and JavaScript of the site are released under the [MIT License](LICENSE).
- **Course material**: the MIT License does not cover the handouts' text and images or the glossary. They are based on the instructor's course, belong to him, and are published here with his permission. Ask him before reusing them elsewhere.
- **Font**: [Vazirmatn](https://github.com/rastikerdar/vazirmatn) 33.0.3, © The Vazirmatn Project Authors, under the [SIL Open Font License 1.1](fonts/OFL.txt).
- **Icons**: the tab icon was drawn for this site and is covered by the MIT License. The LinkedIn and GitHub icons are from [Bootstrap Icons](https://icons.getbootstrap.com/) (MIT License, © The Bootstrap Authors).
