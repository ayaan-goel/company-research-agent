# Company Research Agent

A single-page tool that takes any company name and returns a one-page brief:

1. **What the company does** — summary from Wikipedia
2. **Key facts** — founded year, headquarters, founders, CEO, website, employees, industry (from Wikidata)
3. **Decision-makers & contact** — founders/CEO and official website
4. **Talking points** for a first meeting (generated from the company's data)
5. **Sources** — links to Wikipedia, Wikidata, the official site, and Google News
6. **Export** — Export to PDF (browser print) or copy the brief

## How it works
Plain HTML/CSS/JavaScript in one file — no build step, no server, no API key.
It calls two free, public, CORS-enabled APIs from the browser:
- Wikipedia (search + page summary)
- Wikidata (structured company facts)

## Run locally
Open `index.html` through a local web server (needed so the browser allows the API calls):
```
python -m http.server 8777
```
Then visit `http://127.0.0.1:8777/index.html`.

## Live
Deployed via GitHub Pages — see the repository's Pages URL.

## Limitations (honest)
- Direct emails/phone numbers aren't in open data; the tool points you to the official site and LinkedIn instead.
- Wikidata lists historical values too, so some fields (e.g. CEO, employee count) may show past entries alongside current ones.
- Obscure or very new companies may have no Wikipedia page.
