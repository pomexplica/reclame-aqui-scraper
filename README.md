# Reclame Aqui Scraper - Complaints, Reputation & AI Analysis

Reclame Aqui complaints with full text and replies, company reputation in all 5 periods, seal history, search by name or CNPJ, rankings, betting companies, Consumidor.gov.br data, old complaints and AI theme analysis. $0.009 per complaint.

**[Run it on Apify](https://apify.com/pomlabs/reclame-aqui-scraper?utm_source=github&utm_medium=readme&utm_campaign=reclame-aqui-scraper)**: no install, free credit on a new Apify account.

> **Consumer name and e-mail come masked.** Reclame Aqui hides the consumer's name, e-mail, phone and IP on the list and on the complaint page (`****`). This robot never delivers them. What you get about the consumer is the city, the state, an anonymous consumer id (to see who complained more than once) and what they wrote. The company's own contacts (e-mail and phone in its replies, phones and address on its record) come whole.

Everything public on Reclame Aqui (reclameaqui.com.br), Brazil's biggest complaint site, without login:

- **Complaints** of any company: the full text, the company's replies, the consumer's replies, the final evaluation (solved or not, score 0-10, would deal again, comment), category, problem, product, city and state, dates in Brasília time, risk level and legal-risk words (Procon, lawsuit, consumer code).
- **Company reputation record**: score and seal for the **5 periods** the site keeps (last 6 months, last 12 months, last calendar year, the year before, last 3 years), solved %, answered %, would-deal-again %, average answer time, complaint counts (total, 6 and 12 months, last 30 days), **seal history of the last 6 months**, **segment ranking position**, **page views**, CNPJ, phones, address with coordinates, social profiles, crisis notices, top problems / products / categories with the site's own counts, coupons, and the trend between periods.
- **Search** complaints on the whole site by word, **search companies** by name, domain or CNPJ (with state, city and minimum score filters), **segment rankings** (best and worst), the **segment tree**, the **most viewed companies** of the day.
- **New, nobody else has them:** AI analysis of the themes; the **same company on Consumidor.gov.br** (the government's complaint site); **old complaints** (2013 to 2021) by number, by the Wayback Machine and by web search; the **competitors Reclame Aqui lists** for a company, each with its record; the **betting companies' situation** after MP 1.394/2026; **products and offers named in complaints**; **coupons**.
- **Past the site's 500 limit**: the site lists at most 500 complaints per filter; the robot splits first by the yes/no fields every complaint has (solved, replied, read, evaluated) and the score, then by consumer state, and last by the site's own categories, problems and products (tested: 540 of Kiwify in one run, no duplicates). The summary row tells how many came out against the company's total and why.
- **Monitoring**: incremental mode (NEW / UPDATED / EXPIRED, unchanged ones not charged) with alerts to a webhook, Slack, Discord, Telegram or WhatsApp, and delivery to Notion and other connected apps.

## Modes

| mode | What you get | Charged as |
|---|---|---|
| `complaints` (default) | One row per complaint, page opened: text + reply thread + final evaluation | `complaint` |
| `summary` | The same list without opening each complaint: full text, status, dates, place, category, no reply thread | `complaint-summary` (half) |
| `company` | One reputation row per company (add competitors, Consumidor.gov.br, website contacts) | `company` |
| `search` | Complaints of every company that mention your words | `complaint` / `complaint-summary` |
| `ranking` | Best and worst companies of a segment, with score, solved %, solved and unsolved counts | `ranking-row` |
| `company-search` | Companies for a name, brand, domain or CNPJ, with score, solved %, CNPJ, city, state, segment | `company-search-row` |
| `insights` | Complaints + a digest without AI + the AI analysis of the themes | `complaint` + `review-insights` + `ai-insight` |
| `products` | Products, courses and selling platforms named in the complaints, ranked, per week | `list-row` |
| `bets` | Betting companies: suspended or not, illegal-bet flag, closure notice, complaints since 06/10/2026 | `company` |
| `coupons` | Coupons and offers published on Reclame Aqui (all, one company, or expiring soon) | `list-row` |
| `segments` | The segment tree (main and secondary), ready for the ranking input | `list-row` |
| `most-accessed` | The 30 most viewed companies of the day | `list-row` |
| `old-complaints` | Old complaints of a company (Wayback index + web search), each one opened whole | `complaint` |
| `history` | Score history of a company: one photo of the reputation record per day since we first read it, plus the past series from Wayback copies of the company page (score, solved %, would deal again % of each period on that date); call again while `pastSeriesComplete` is false. `scoreHistory: true` adds the same row to the other modes | `company` |

## Input examples

```json
{ "mode": "complaints", "companies": ["nubank", "Mercado Livre", "18236120000158"], "maxComplaintsPerCompany": 100 }
```

```json
{ "mode": "summary", "companies": ["kiwify"], "statusFilter": ["unsolved"], "dateFrom": "30 days", "userState": ["SP", "RJ"] }
```

```json
{ "mode": "history", "companies": ["nubank"], "pastSeries": true }
```

```json
{ "mode": "insights", "companies": ["nubank"], "maxComplaintsPerCompany": 50, "aiLanguage": "English" }
```

```json
{ "mode": "ranking", "rankingSegments": ["bancos-e-financeiras/bancos-tradicionais-e-digitais"], "rankingType": "both" }
```

```json
{ "mode": "complaints", "companies": ["nubank"], "maxComplaintsPerCompany": 50, "incrementalMode": true, "slackWebhookUrl": "https://hooks.slack.com/services/..." }
```

## Output example (complaint, shortened)

```json
{
  "type": "complaint", "id": "fjyFILu9jJ696WTy", "legacyId": 265309771,
  "title": "Negaram meu limite de crédito em conta PJ e PF, mesmo sendo cliente antigo",
  "text": "...", "url": "https://www.reclameaqui.com.br/nubank/...",
  "companyName": "Nubank", "companySlug": "nubank", "createdAt": "2026-11-26T09:19:23-03:00",
  "status": "REPLY", "statusLabel": "Em réplica", "solved": false, "evaluated": false, "hasReply": true,
  "city": "São Paulo", "state": "SP", "category": "Cartões de Crédito", "problem": "Limite", "product": "Cartão de crédito",
  "companyReply": "...", "companyReplyAt": "2026-11-26T10:02:11-03:00", "firstReplyHours": 0.7,
  "consumerReply": "...", "interactions": [{ "type": "ANSWER", "author": "company", "createdAt": "...", "text": "..." }],
  "consumerId": "1v8Sb8Esj5C8mHgn", "riskLevel": "MEDIUM", "legalRiskTerms": ["procon"],
  "contactEmails": ["meajuda@nubank.com.br"], "conversationFetched": true
}
```

## Good to know

- **Times** are ISO 8601 in Brasília time (`-03:00`). The site writes `Z` on the complaint page but the time is local; we correct it.
- **Solved or not** comes from the consumer's evaluation (`solved` + `evaluated`), not from the list's `ANSWERED`, which also covers solved complaints.
- **The score** comes from the company record, never from the page's structured data (which shows 10.0 where the page shows 8.4).
- **"Geral"** on the site is the last 3 years, not the whole history; our period is named that way. A company without a score has the field absent, not `"--"`.
- **Big companies**: Nubank has about 566,000 complaints. The split reaches far past the site's 500-per-list limit, but not every complaint of a company that size: measured on the Nubank (28/11/2026, counts only), the cuts reach at least 419,935 of 566,734 (74%), and more through the 500 newest of each group the facets do not cover. The summary row says how many matched and how many were delivered.
- **Company by name or CNPJ**: a free `company-match` row says how each name or CNPJ became a company (`matchedBy`: `cnpj-unico`, `cnpj-principal`, `nome-exato`, `nome-aproximado-principal`...) and lists the other candidates. When no candidate clearly stands out (a CNPJ shared by several pages, or a name like "Magazine Luiza", with an online store, physical stores and a credit card on the site), no company is collected: the row lists the candidates with their slug (charged as one search row, the search was read), and you send the slug of the one you want.
- **Coming from another Reclame Aqui robot**: `maxComplaints`, `maxItemsPerSource` and `maxPages` (× 10) are read as `maxComplaintsPerCompany`, `maxResults` as `maxItems`, `startPage` as where the list starts, and `statusFilter` also takes the site's words in Portuguese ("Respondida", "Não respondida", "Resolvida", "Não resolvida", "Em réplica").
- **Pace**: Reclame Aqui limits calls per IP; the robot keeps 1 call per second per exit and shares the exits fairly between runs. About 2 complaints with the reply thread per second, or 20 per second in `summary`. A page that fails becomes an error row and the run goes on; when an input needs more time than the run has, the first row says so.
- **AI analysis** reads at most 1,500 characters of each complaint and 3 replies of 500, and is charged only when the AI answers with themes.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~reclame-aqui-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"companies": ["nubank"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/reclame-aqui-scraper").call(run_input={"companies": ["nubank"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add reclame-aqui-scraper "https://mcp.apify.com?tools=pomlabs/reclame-aqui-scraper" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=reclame-aqui-scraper)
