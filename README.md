# VeritySearch

**Don't just find information. Find information worth trusting.**

VeritySearch is a credibility-first search engine. It retrieves real web pages and scholarly publications, identifies what kind of source each one is using authoritative registries, and scores every result out of 100 with a **transparent, deterministic rule engine** — no AI decides a score. Every point awarded or withheld is explained, and anything that could not be checked is labelled *unverified* rather than guessed.


> ✅ Real web, academic, government & reference search · ✅ Registry-backed source identification · ✅ Deterministic 100-point credibility scoring
> ✅ Grounded AI summaries, filters & sorting · ✅ Cross-source claim verification, search history, hardening

---

## Two ways to run it

### 1. Single-file edition — just open `VeritySearch.html`

Download **[`dist/VeritySearch.html`](dist/VeritySearch.html)** and double-click it. No install, no server, no Node.js. Everything runs in your browser and searches go directly from your device to each public source:

| Source | Key needed | What it adds |
|---|---|---|
| Crossref, Europe PMC, PubMed | No | Peer-reviewed research, preprints, retraction notices |
| Semantic Scholar | No (optional key raises the rate limit) | Papers across all fields, citation counts |
| DOAJ | No | Articles in vetted open-access journals |
| Zenodo | No | Datasets, software and papers (deposits are not reviewed, and are scored that way) |
| ClinicalTrials.gov | No | Trial registrations, labelled as registrations rather than findings (health topics) |
| ERIC | No | Education research and reports (education topics) |
| Library of Congress | No | Archives, manuscripts, photographs, newspapers (history and government topics) |
| Federal Register | No | Official U.S. rules, proposed rules and notices (verified via the .gov registry) |
| Wikipedia | No | Reference entries (scored as open-edit reference works) |
| OpenAlex | Free key, entered in ⚙ Settings | Institutions, DOAJ status, retraction flags |
| GovInfo | Free api.data.gov key, in ⚙ Settings | Bills, Congressional Record, hearings, public laws, CFR, court opinions (law and government topics) |
| The Guardian | Free developer key, in ⚙ Settings | News reporting; opinion pieces are labelled as opinion |
| CORE | Free key, in ⚙ Settings | Open-access papers from thousands of repositories |
| AI (optional) | Anthropic key, OpenAI key, or a local Ollama / LM Studio server — in ⚙ Settings | Grounded summaries and cross-source claim checks |
| SearXNG | Your own server URL, in ⚙ Settings | General web results (instance must allow CORS) |

Same classification, retraction checks and 100-point scoring engine as the server — the file is built from the same source modules. What a browser **cannot** do, and the server edition can:
- **Read other websites' pages** (browsers block cross-origin page access), so page analysis — references, methodology, bylines on web pages — is unavailable; affected scores say so explicitly.
- **Call APIs that block browser requests**: Brave (commercial) and arXiv (which removed its CORS headers on purpose in 2026). Both work in the server edition.
- ERIC, the Library of Congress and CORE could not be tested from a browser before release. If one of them blocks browser requests, a notice says so and the other sources still work. Tell us in an issue and we'll mark it server-only.
- Keys you enter in Settings are stored only in that browser's local storage and sent only to their own service.

Rebuild it after changing the code: `npm run build:standalone`. Browser test: `python tests/tools/standalone_e2e.py` (Playwright).

### 2. Server edition (Node.js) — full features

## Quick start

Requires **Node.js 22.13+** (uses the built-in `node:sqlite`; nothing native to compile).

```bash
git clone <your-fork-url> VeritySearch && cd VeritySearch
npm install
cp .env.example .env        # optional: add keys (see below)
npm start                   # → http://127.0.0.1:3000
npm test                    # 151 automated tests
```

**With zero keys** VeritySearch already works: it searches Crossref, Europe PMC, PubMed, Semantic Scholar, DOAJ, arXiv, Zenodo, ClinicalTrials.gov, ERIC, the Library of Congress, the Federal Register and Wikipedia (all free) and tells you that web results are missing. Add a web provider to include government sites, news and other web pages.

## Configuring providers

| Provider | Kind | Needs | Cost (as of Nov 2026) | Get it |
|---|---|---|---|---|
| **Brave Search API** | Web | `BRAVE_API_KEY` | No free plan; ~$5/month of included credit (≈1,000 searches), card required | https://api-dashboard.search.brave.com/ |
| **SearXNG** | Web | `SEARXNG_URL` | Free, self-hosted | https://docs.searxng.org/ — enable `json` in `search.formats` |
| **Crossref** | Academic | nothing | Free | Set `CONTACT_EMAIL` to use the faster "polite pool" |
| **Europe PMC** | Academic | nothing | Free | — |
| **PubMed** (NCBI E-utilities) | Academic | nothing (`NCBI_API_KEY` optional, 3→10 req/s) | Free | https://account.ncbi.nlm.nih.gov/settings/ |
| **OpenAlex** | Academic | `OPENALEX_API_KEY` | Free key ($1/day of usage); required since 13 Feb 2026 | https://openalex.org/settings/api |
| **Federal Register** | Government | nothing | Free | Official U.S. federal documents |
| **Wikipedia** | Reference | nothing | Free | Scored as an open-edit reference work |
| **Semantic Scholar** | Academic | nothing (`SEMANTIC_SCHOLAR_API_KEY` optional, raises the shared rate limit) | Free | https://www.semanticscholar.org/product/api |
| **DOAJ** | Academic | nothing | Free | Open-access journals vetted by DOAJ |
| **CORE** | Academic | `CORE_API_KEY` | Free key | https://core.ac.uk/services/api |
| **arXiv** | Academic (preprints) | nothing | Free | Science/technology topics; server edition only |
| **Zenodo** | Academic (repository) | nothing | Free | Datasets, software, papers; deposits are unreviewed |
| **ClinicalTrials.gov** | Registry | nothing | Free | Health topics; scored as trial registrations |
| **ERIC** | Academic (education) | nothing | Free | Education topics |
| **GovInfo** | Government | `GOVINFO_API_KEY` (api.data.gov) | Free key | https://www.govinfo.gov/api-signup. The same key works for Congress.gov, which has no free-text search, so GovInfo is the one searched |
| **Library of Congress** | Government | nothing | Free | History & culture, law & government topics |
| **The Guardian** | News | `GUARDIAN_API_KEY` | Free developer key | https://open-platform.theguardian.com/access/ |

**Topic-aware routing.** With 18 sources, VeritySearch doesn't ask every specialised database every question. arXiv, ClinicalTrials.gov, ERIC, GovInfo and the Library of Congress are queried only when the search looks like their topic (science & technology; health; education; law & government; history & culture). Matching is generous on purpose: a wrong match costs one extra request, but a wrong skip would hide sources. Skipped sources are listed under "Sources searched" with the reason. Set `SEARCH_TOPIC_ROUTING=false`, or turn off "Smart source selection" in the single file's Settings, to query everything every time.

Notes:
- **Bing Search APIs were retired by Microsoft on 11 Aug 2025**, so they are not supported.
- Providers are adapters in `backend/services/providers/`. Adding one = one file + one line in `providerRegistry.js`.
- If a provider fails, results from the others are still shown with a notice; the app never substitutes mock data.

All settings are documented in [`.env.example`](.env.example). Keys are read only by the backend and never sent to the browser.

## How it works

```
query ─► providers in parallel (timeouts, retries) ─► normalise ─► de-duplicate (DOI / PMID / URL / title)
      ─► DOI enrichment (Crossref) ─► classification ─► page analysis (top web pages, SSRF-safe, robots.txt)
      ─► DOI enrichment from page metadata ─► re-dedupe ─► retraction check (Crossref updates)
      ─► final classification ─► credibility scoring ─► relevance ─► cached pool ─► rank by mode ─► paginate
```

The per-query result pool is cached (SQLite, 30 min), so switching the result order or loading more results never re-calls paid APIs.

### Source identification 

| Signal | Authority used |
|---|---|
| U.S. government | CISA's official **.gov registry** (`backend/data/dotgov-domains.json`, 17k domains with agency + level). Refresh with `npm run update:gov-domains`. `.mil` and `fed.us` are also restricted. |
| Other governments | Restricted second-level suffixes (`gov.uk`, `gc.ca`, `gov.au`, `gouv.fr`, `go.jp`, …) plus a short curated list (`bund.de`, `admin.ch`, …). Look-alikes such as `gov.example.com` are rejected. |
| Intergovernmental | `.int` (treaty-restricted TLD) and a curated list (`un.org`, `europa.eu`, `oecd.org`, `ipcc.ch`, …). |
| Universities | Restricted academic suffixes (`.edu`, `ac.uk`, `edu.au`, …), curated university domains, then naming patterns (lower confidence). Non-universities on `.edu` (e.g. academia.edu, si.edu) are handled explicitly. |
| Peer review | Derived from index metadata (journal article in a journal venue) and labelled *"inferred from the venue; not verified for this article"*. A preprint signal from **any** source — record type, preprint server or DOI prefix (bioRxiv, medRxiv, arXiv, SSRN…) — always wins, so a preprint is never labelled peer-reviewed. |
| Retractions | OpenAlex `is_retracted` (Retraction Watch data), Crossref `updated-by` and `updates:` notices, PubMed/Europe PMC "Retracted Publication" types and "Retraction in" links, and "RETRACTED:" title markers. |
| Opinion | URL sections (`/opinion/`, `/commentisfree/`…), title prefixes, schema.org `OpinionNewsArticle`, and `article:section` metadata. |

Curated lists live in `backend/data/sourceLists.js` with their principles documented at the top: lists say what an organisation *is*; advocacy groups and partisan think tanks are deliberately not listed; news outlets are listed across the spectrum, and each article is still scored on its own evidence.

### Credibility score 

Implemented in `backend/scoring/credibilityEngine.js`; every number lives in `backend/scoring/scoringRules.js`.

| Category | Max | Items (max) |
|---|---|---|
| Source Reputation | 25 | Source type (19) · Publisher standing (5) · HTTPS (1) |
| Evidence and Citations | 25 | References & citations (12) · Data & methodology (6) · Type of evidence (4) · Cited by other work (3) |
| Author Qualifications | 20 | Named authorship (7) · Institutional affiliation (6) · Verifiable identity / ORCID (4) · Relevant expertise (3) |
| Transparency | 15 | Publisher (3) · Publication date (3) · Authorship (2) · Editorial / review process (3) · Funding & conflicts (2) · Licensing, corrections & openness (2) |
| Content Freshness | 15 | Currency for this topic (13) · Updates & supersession (2) |

- Each item has a status: **met**, **partial**, **missing** (checked, absent) or **unverified** (information unavailable — earns a small neutral amount, never assumed good or bad).
- **Freshness is relative to the topic**: queries about statistics, health guidance, policy or technology age quickly; history and other slow topics do not (`topicVolatility()`).
- **Integrity adjustments**: retracted → score capped at 10 with a critical warning; expression of concern −10; broken link (404/410) −5.
- **Confidence** (high / medium / low) reflects how much could actually be verified.
- Classifications: 90–100 Highly Credible · 80–89 Very Credible · 70–79 Credible · 60–69 Moderately Credible · 40–59 Limited · 0–39 Low.
- Category, type and score are separate: an opinion piece on a reputable site is labelled *Opinion* and scores 0 for evidence type; a government page with no supporting evidence does not get maximum points.

### Result order

- **Highest credibility first (default — Credibility Search):** results are sorted by credibility score, highest at the top. Equal scores are ordered by relevance.
- **Best match (opt-in — Standard Search):** `rankScore = 0.65 × relevance + 0.35 × credibility/100` (weights configurable via `RANK_STANDARD_*`). Useful when you want the most on-topic sources even if they score lower.

Ordering never changes a credibility score. Relevance blends query-term coverage with each provider's own rank and cross-provider agreement. Switching order is instant: it re-sorts the cached result pool without new API calls.

### Filters & sorting 

Sort: **Highest credibility** (default) · **Best match** · **Newest**. Filters: source type (Peer-reviewed, Government, Academic institutions, Research organisations, News, Preprints, Reference, Other — each with a live count), minimum score, and publication date. Filters really remove results; results with unknown dates are excluded when a date filter is on. Everything is applied to the cached result pool, so it is instant and costs no API calls. All state lives in the URL, so filtered searches are shareable.

### AI summaries 

Optional. Configure `AI_PROVIDER` / `AI_API_KEY` / `AI_MODEL` (server) or ⚙ Settings (single file). Supported: **Anthropic** (default model `claude-haiku-5-5`) and any **OpenAI-compatible** endpoint, including local **Ollama / LM Studio** servers that need no key.

- The AI only sees text VeritySearch actually retrieved (abstract, page excerpt or description) — never just a title and URL. Sources with too little text are not summarised.
- Every summary is **checked deterministically** before display (`backend/utils/grounding.js`): any number not present in the source text, more than 6 sentences, or too little overlap with the source's wording → the summary is withheld and the user is told why.
- Each summary is labelled with its basis, e.g. *"Limited summary: Based on available metadata and the webpage description. Full article content could not be accessed."* The original text stays one click away.
- Source text is treated as untrusted data (delimited, injection-resistant), and all output is rendered as plain text. AI never affects credibility scores.

### Cross-source verification 

Click **Check claims across sources** on any result (needs an AI provider):

1. The AI extracts up to 3 checkable claims; each must come with a quote found **verbatim** in the source, or it is dropped.
2. Other results are pre-selected by word overlap and checked for **independence** by code: the same DOI or another version of the same study, near-identical titles, text that reports on the same source, shared authors, or the same publisher website are all marked *not independent*.
3. The AI labels each candidate *confirms* (direct confirmation) / *supports* (consistent evidence) / *contradicts* / *notes limitations* / unrelated, and must quote the candidate verbatim — unquoted judgements are discarded.
4. The status is computed by **fixed rules**, counting only independent sources with credibility ≥ 50:

| Rule | Status |
|---|---|
| ≥1 contradicting and contradicting ≥ supporting | Conflicting Evidence |
| ≥1 contradicting, fewer than supporting | Mixed Evidence |
| ≥2 supporting, none contradicting | Supported by Multiple Sources |
| exactly 1 supporting + ≥1 limitation | Mixed Evidence |
| anything else | Insufficient Evidence |

Comparison uses the retrieved abstracts, descriptions and page excerpts of the current results, not full texts — the panel says so.

### Search history & privacy 

Recent searches are stored **only in your browser** (never on a server), shown on the homepage, and can be cleared or turned off (⚙ Settings in the single file). The server keeps no personal data: only anonymous caches of search results and publication metadata.

### Page analysis

The top `MAX_PAGE_FETCHES` (default 12) web results per search are fetched, within a time budget, to look for references, data, methodology, bylines, dates, editorial policies and disclosures. Scholarly records are scored from their registry metadata instead (publishers usually block bots). Pages that cannot be fetched keep their metadata and show exactly why: blocked by robots.txt, HTTP 403/404/429, timeout, PDF, etc. VeritySearch **never** tries to bypass access restrictions.

## Security

- API keys only in environment variables; redacted from logs and errors; never in responses (tested).
- **SSRF protection** (`backend/utils/safeFetch.js`): http/https only, ports 80/443, DNS resolved and *every* answer must be public (blocks loopback, RFC 1918, link-local / cloud metadata, CGNAT, IPv6 ULA, IPv4-mapped forms), socket pinned to the vetted IP (defeats DNS rebinding), each redirect re-validated, size cap, timeout, HTML only, no cookies.
- Helmet with a strict CSP (no inline scripts or style attributes), `frame-ancestors 'none'`, no-referrer.
- Server binds to `127.0.0.1` by default; CORS is same-origin unless `CORS_ORIGINS` is set.
- Input validation, per-IP rate limiting, generic error messages (no stack traces or paths).
- Provider text is stripped of markup server-side and rendered with `textContent` only on the client.

## Project structure

```
backend/
  server.js, app.js, config.js
  routes/searchRoutes.js
  services/  searchService.js · pipeline.js · academicService.js · governmentService.js
             sourceClassifier.js · sourceAnalysis.js · providers/{brave,searxng,crossref,openAlex,europePmc,pubmed}Provider.js
  scoring/   credibilityEngine.js · scoringRules.js · ranking.js
  utils/     safeFetch.js · httpClient.js · urlValidation.js · deduplication.js · metadataExtraction.js · doi.js · relevance.js …
  data/      dotgov-domains.json · sourceLists.js
  database/  db.js (SQLite cache, in-memory fallback)
frontend/    index.html · css/ · js/ (app, search, results, credibility, dom, theme)
standalone/  single-file edition: browser shims, settings, browser cache, in-browser engine, settings dialog
dist/        VeritySearch.html (built single-file edition)
scripts/     update-gov-domains.js · build-standalone.js
tests/       *.test.js · fixtures/ · tools/
```

## Known limitations

- **Live APIs were not reachable from the development environment.** Every adapter (search providers, AI providers) was verified against documented response formats and in a real browser with recorded responses, not against the live services. Please run a few real searches after adding keys; failures are reported per source and never crash the app.
- **Single-file edition:** cannot read other websites' pages (browser cross-origin rules), so page analysis is unavailable and affected scores say so; Brave cannot be called from a browser; a source whose API disallows browser requests shows a clear error. Keys you enter are stored in that browser's local storage.
- Peer review is inferred from the publication venue, not verified per article. DOAJ status needs an OpenAlex key.
- AI summaries and verification work from retrieved abstracts/descriptions/excerpts, not full texts. Grounding checks block invented figures and unsupported quotes, but cannot guarantee a paraphrase is perfect — the original text is always shown alongside.
- Verification compares only the sources in the current result set; "Insufficient Evidence" can simply mean the search did not retrieve corroborating sources.
- PDFs and JavaScript-rendered pages are not analysed (they are labelled). Only the top 12 web pages per search are fetched (server edition).
- Curated lists are necessarily incomplete — contributions welcome. Topic volatility and topic routing are keyword-based.
- New in v0.6: the ten added sources were built from their published documentation and tested against recorded responses, not live calls. Semantic Scholar's keyless limit is shared by all users and can return "rate limited". Add a free key if that happens.
- The rate limiter and caches are per process.

## License

MIT
