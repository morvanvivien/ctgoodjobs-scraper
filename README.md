# How to Scrape CTgoodjobs: Hong Kong Job Vacancies (職位) with Company, District, Salary in HKD, Contract, Hybrid or WFH and Full Text (CTgoodjobs API)

> **Run it now, no code: [ctgoodjobs-jobs-scraper on the Apify Store](https://apify.com/bibian/ctgoodjobs-jobs-scraper)** &nbsp;|&nbsp; $0.002 per job vacancy ($2.00 per 1,000) &nbsp;|&nbsp; no login, no browser, no proxy to set up

CTgoodjobs scraper: jobs in Hong Kong (職位, vacancies) from jobs.ctgoodjobs.hk with company, district, salary in HKD, contract, hybrid or work from home and the full text, by keyword or URL, as JSON, CSV or Excel, with no login. [CTgoodjobs](https://jobs.ctgoodjobs.hk/) is one of Hong Kong's main job boards: according to the Actor's documentation it listed about 25,000 vacancies on 11 December 2026. The site shows its vacancies as a searchable list, not as a file you can download. This guide shows how to export them as a clean dataset instead of writing a scraper: one row per vacancy with the employer and its CTgoodjobs page, the district and region, the salary range in Hong Kong dollars as numbers when the employer states it (per month or per hour), the contract type, the experience asked, the job functions, the publication and closing dates and, with the full text, the industry, the skills, the education levels, the work model and the description. It filters by keyword (English or Chinese), district, job function, industry, contract type, work mode, minimum salary and publication date, or reads any search address copied from the site. It uses a free-to-try Apify Actor, from the console or from code, with nothing to configure.

Searches this page answers: CTgoodjobs scraper, CTgoodjobs API, jobs.ctgoodjobs.hk scraper, Hong Kong jobs dataset, Hong Kong job vacancies data, 職位 data, how to scrape CTgoodjobs, jobs in Kowloon data, salaries in Hong Kong in HKD, HKD salary benchmark, hybrid and work from home jobs in Hong Kong, monitor new Hong Kong jobs daily.

## What you get from the CTgoodjobs scraper

- **Filter like on the site, or paste a search.** Type keywords (English or Chinese: `accountant`, `sales`, `客戶服務`) and a district or region (`Central`, `Kwun Tong`, `Tsim Sha Tsui`, `Kowloon`, `New Territories`), pick job functions (the 28 of the site) or employer industries (the 36), a contract type, a work mode, a minimum salary and a publication window, or paste the address of any search on jobs.ctgoodjobs.hk (`https://jobs.ctgoodjobs.hk/jobs?q=sales&location=005`, also the Chinese pages and an employer's page of vacancies). Several keywords in one run are merged without duplicates. With nothing typed in, the run reads the newest vacancies of the whole site.
- **The salary as numbers, in Hong Kong dollars.** `salaryMin` and `salaryMax` are numbers in `HKD`, per `month` or per `hour`, and the pay as the site writes it stays in `salaryLabel`. A single figure ("25,000") fills both fields with it. Vacancies with no pay have no figures: nothing is converted or invented.
- **Hybrid or work from home as a field.** The site tells two work models apart, "On-site" and "Hybrid / WFH"; `remote` is `hybrid`, `onsite` or `unknown`, and the **Work mode** filter keeps only the one you want. The work model sits on the page of each vacancy, which is read only with **Include full descriptions**.
- **The full text.** With **Include full descriptions** the Actor opens the page of each vacancy and adds the text as plain text, the industry, the skills, the education levels, the benefits, the work model and the application link of the site. It costs one more page per vacancy, read two seconds after the previous one, as the site's robots.txt asks. From the API the option is on unless you turn it off; the console form is pre-filled with it off.
- **More than the first 3,000.** The site stops a search after 100 pages of about 30 vacancies. According to the Actor's documentation a run that asks for more is cut by job function by itself, and the parts are merged without duplicates.
- **A daily watch that charges only for what is new.** Tick `onlyNew`, set `publishedWithin` and schedule the Actor: each run delivers, and bills, only the vacancies no earlier run of that search delivered.
- **No contact data.** Phone numbers, e-mail addresses and the names of contact persons are removed from the texts, and an employer named like a private person is left out. Only job vacancies are collected: never CVs or candidates.

Export the dataset as JSON, CSV or Excel, or read it through the Apify API. A real sample (the first five vacancies of a live run on 17 December 2026, 00:38 UTC, the long texts shortened to 300 characters, no personal data) is in [`sample-output.json`](sample-output.json). It comes from the input of `examples/run.js`: sales jobs in Kowloon paying at least HK$20,000 a month.

## Output fields

The unified job fields (the same names as the other job scrapers in this series, following schema.org `JobPosting`) come first; the CTgoodjobs fields come after them. The fields marked * need **Include full descriptions**.

| Field | What it is |
|---|---|
| `id`, `sourceId`, `source` | Stable identifier (`ctgoodjobs.hk:<number>`), the number of the vacancy on the site, and `ctgoodjobs.hk`; the same from one run to the next |
| `url`, `title` | The public page of the vacancy and its title as the employer published it (English, Chinese or both) |
| `companyName`, `confidentialCompany`, `companyUrl`, `companyId`, `logoUrl` | The employer as the site shows it (English and Chinese names together), its page and number on the site and its logo; `companyName` is `null` with `confidentialCompany: true` when the site hides it or when it is named like a private person |
| `locationLabel`, `city`, `region`, `country` | The district or districts as the site shows them (`Kwun Tong`, `Tsim Sha Tsui, Yau Tsim Mong District`), `Hong Kong`, the region (`Hong Kong Island`, `Kowloon`, `New Territories`, `Outlying Islands`) when the vacancy is in one region only, and `HK` |
| `remote` | `hybrid` ("Hybrid / WFH" on the site), `onsite`, or `unknown` when the full text was not read and no work mode filter was used |
| `employmentType`, `employmentTypes` | The most specific contract type the employer ticked (`full_time`, `part_time`, `contract`, `temporary`, `freelance`, `internship`) and every one ticked |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryLabel` | Numbers in `HKD` per `month` or `hour`, and the pay as the site writes it; all empty when the vacancy states no pay |
| `datePosted`, `validThrough` | The publication time and the closing time, ISO 8601, in UTC (the site writes Hong Kong time, 8 hours ahead) |
| `experienceLevel`, `experienceYearsMin`, `experienceYearsMax`, `careerLevel` | The experience asked as the site writes it (`3 years - 5 years`) and as years, and the career level (`Entry level`, `Middle management level`) |
| `industry`*, `skills`*, `jobFunctions`, `highlights`, `benefits`*, `educationLevels`*, `freshGraduate` | The employer's industry, the skills listed, the job functions (`Sales / CS / Business Devpt - Customer Service`), the highlights the employer put first, the benefits ticked, the education levels accepted, and whether the site marks the vacancy as open to fresh graduates |
| `description`*, `applyUrl`* | The text of the vacancy as plain text, and the application page of the site |
| `searchUrl`, `scrapedAt` | The pasted address the vacancy came from, and the extraction time |
| `postalCode` | Part of the common schema; CTgoodjobs does not publish it, so it stays empty |

Five real rows from the test run (sales jobs in Kowloon paying at least HK$20,000 a month; the dates are UTC):

| Title | Employer | District | Contract | Work mode | Salary (HKD per month) | Posted | Closes |
|---|---|---|---|---|---|---|---|
| Pre-sales and delivery Manager | China Unicom (Hong Kong) Operations Limited | Tsim Sha Tsui | full time | onsite | 30,000 to 40,000 | 2026-12-11 | 2027-01-10 |
| 美容儀器銷售經理 (行街Sales, 必須有美容儀器銷售經驗) | Go Ahead Beauty Technology (HK) Holdings Limited | Lai Chi Kok | full time | onsite | 25,000 to 35,000 | 2026-12-10 | 2027-01-09 |
| 美容儀器銷售員 (行街Sales) | Go Ahead Beauty Technology (HK) Holdings Limited | Lai Chi Kok | full time | onsite | 25,000 | 2026-12-10 | 2027-01-09 |
| Graduate Trainee – Enterprise Sales (English Market & Korean) | Green Price Limited | Kwun Tong | full time | onsite | 32,665 to 37,333 | 2026-12-01 | 2026-12-31 |
| Customer Service Officer – Contact Centre (Non-Sales \| HK$20,000 – $28,000) | WallStone Partners & Company Limited | Kowloon City District | full time | onsite | 20,000 to 28,000 | 2026-12-16 | 2027-01-15 |

The third row states one figure, so `salaryMin` and `salaryMax` are both 25,000. The last row is a customer service job that matched the keyword because "Non-Sales" is in its title: the keyword search is the site's own and reads the text. Two of the titles are in Chinese: the Actor delivers them as the employer wrote them.

## Use cases

- **Benchmark salaries in Hong Kong.** The range in Hong Kong dollars per month (or per hour) on the vacancies that state one, by title, district, job function, industry or employer, with the contract, the experience and the career level next to it.
- **Watch who is hiring.** The employer, its industry, the district, the job functions and the date of every vacancy, newest first.
- **Feed a job alert or an aggregator.** A stable `id`, the publication date (`datePosted`), the closing date (`validThrough`) and the vacancy page (`url`) on every row, and `onlyNew` so each scheduled run only pays for fresh vacancies.
- **Follow hybrid and work from home.** `remote` says `hybrid`, `onsite` or `unknown`, and the work mode filter keeps the one you want.
- **Copy a search from the site.** Search jobs.ctgoodjobs.hk (keyword, district, job function, contract, salary, date), copy the address bar into **Search URLs** and get what the page lists, not just its first screen.

## Input

| Field | What it does |
|---|---|
| `searchUrls` | Search pages of jobs.ctgoodjobs.hk (`https://jobs.ctgoodjobs.hk/jobs?q=sales&location=005`, `.../jobs/jobs-in-accounting-auditing/accountant`, `.../jobs?emp_type=002&post_date=3`, the Chinese pages `.../zh/jobs?...` and the pages of an employer `.../company-jobs/<number>/<name>`). The Actor asks the site for the same page, page after page, so the site applies its own filters; any parameter it does not know is named in the log and left out. |
| `keywords` | A job title or skill, in English or Chinese: `accountant`, `sales`, `客戶服務`. Several keywords: separate them with a comma, the vacancies that match any of them are kept. |
| `location` | A district or area (`Central`, `Kwun Tong`, `Tsim Sha Tsui`, `Sha Tin`, `Tuen Mun`...) or a region: `Hong Kong Island`, `Kowloon`, `New Territories`, `Outlying Islands`. Several: separate them with a comma. Empty means all of Hong Kong. |
| `categories` | The 28 job functions of the site, by name: `Accounting / Auditing`, `Banking / Finance`, `Information Technology`, `Retail`, `Sales / CS / Business Devpt`, `Travel / Tourism`... |
| `industries` | The 36 employer industries of the site, by name: `Banking`, `Education / Training`, `Food & Beverage`, `Government / Public Sector / Public Utilities`... |
| `employmentTypes` | `full_time` (or permanent), `part_time`, `temporary`, `contract`, `freelance`, `internship`. A vacancy can offer several. |
| `workMode` | `any`, `hybrid_or_remote` or `onsite`. |
| `minSalary` | Keep the vacancies whose monthly salary reaches this many Hong Kong dollars (the top of the range, or the figure). Vacancies with no figure or a pay per hour are left out. `0` for no filter. |
| `publishedWithin` | `any`, `1` (last 24 hours), `3`, `7`, `14` or `30` days. Applies to pasted addresses too. |
| `maxItems` | The run stops once this many vacancies are saved (default 50, at most 30,000). |
| `onlyNew` | For scheduled runs: skip vacancies an earlier run of this same search already delivered. The memory is a key-value store in your own Apify account. |
| `includeDescriptions` | On by default through the API (the console form is pre-filled with it off): add the text of each vacancy, with the industry, skills, education levels, benefits, work model and application link. It costs one more page per vacancy, two seconds apart. |

The fields make a search of their own when you fill them in next to a pasted address; they do not narrow it (except work mode, minimum salary and `publishedWithin`, which always apply). Leave everything empty to read the newest vacancies of the whole site.

Ready-to-copy inputs. The first one was run on the Apify cloud on 17 December 2026 (00:38 UTC, with `maxItems` at 10, 1 GB of memory): it is the input of `examples/run.js` and `examples/run.py`. The others come from the Actor's documentation and were not run for this guide.

Sales jobs in Kowloon that pay at least HK$20,000 a month, with the full text. The test returned 10 vacancies in 25 seconds (the Python example, started 90 seconds later, returned the same 10 in 28 seconds), at $0.0225 at the free-plan price (one start event and 10 vacancies). All 10 stated a salary, which is what the filter asks for: from 14,000 to 44,999 Hong Kong dollars a month, all per month, 2 with one figure only. The filter looks at the top of the range, so three rows start below 20,000 (14,000 to 30,000). They came from 8 employers, 7 `full_time` and 3 `part_time` (those three also ticked full time), all `onsite`; 6 titles carried Chinese characters; 5 gave `region: "Kowloon"` and 5 named districts in more than one region, and so had no `region`; every one came with its text (about 700 to 4,600 characters) and its application link. The Actor peaked at 86 MB of memory.

```json
{
  "keywords": "sales",
  "location": "Kowloon",
  "minSalary": 20000,
  "maxItems": 100
}
```

A daily alert for well-paid hybrid IT jobs, charged only for what is new, without the full text:

```json
{
  "categories": ["Information Technology"],
  "workMode": "hybrid_or_remote",
  "minSalary": 40000,
  "publishedWithin": "3",
  "onlyNew": true,
  "includeDescriptions": false
}
```

Two searches pasted from the site:

```json
{
  "searchUrls": [
    "https://jobs.ctgoodjobs.hk/jobs?q=nurse&location=005",
    "https://jobs.ctgoodjobs.hk/jobs/jobs-in-accounting-auditing/accountant"
  ],
  "maxItems": 500
}
```

Every vacancy of the site as a salary dataset, without the full text (a very large run takes a long time: one page every 2 seconds):

```json
{
  "maxItems": 30000,
  "includeDescriptions": false
}
```

## Three ways to use it

### 1. Apify console, no code

1. Open [the Actor page](https://apify.com/bibian/ctgoodjobs-jobs-scraper) and click **Try for free** (a free Apify account is enough). The form is already filled with the newest 50 vacancies of the site, without the full text, so that it answers in seconds. Switch **Include full descriptions** on for the text.
2. Add keywords, a district, job functions, a contract type, a work mode or a minimum salary, or paste a CTgoodjobs search address, then click **Start**.
3. When the run finishes, open the **Output** tab, then **Export** as CSV, Excel or JSON.
4. For a daily watch, open **Schedules**, create a daily schedule for the Actor, and tick **Only new results** with **Published within** set in the input.

### 2. Apify API with JavaScript

Nothing to install: Node 18 or later has `fetch`.

```bash
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
node examples/run.js
```

```js
// Minimal example: run the ctgoodjobs-jobs-scraper Actor on the Apify API and print five job vacancies.
// Usage: APIFY_TOKEN=... node run.js   (Node 18 or later, no dependency: it uses the built-in fetch)
const token = process.env.APIFY_TOKEN;
if (!token) {
    console.error('Set the APIFY_TOKEN environment variable first.');
    process.exit(1);
}

const API = 'https://api.apify.com/v2';
const ACTOR = 'bibian~ctgoodjobs-jobs-scraper'; // the API writes owner~name
const headers = { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' };

// Sales jobs in Kowloon that pay at least HK$20,000 a month, with the full text of each posting. Ten vacancies keep this test short and cheap: raise maxItems for a real export.
const input = {
    keywords: 'sales',
    location: 'Kowloon',
    minSalary: 20000,
    maxItems: 10,
};

async function api(path, options = {}) {
    const response = await fetch(`${API}${path}`, { headers, ...options });
    if (!response.ok) {
        throw new Error(`Apify API answered ${response.status} for ${path}: ${(await response.text()).slice(0, 200)}`);
    }
    return response.json();
}

async function main() {
    // 1024 MB is plenty: the Actor opens no browser. Each GB of run memory is one start event.
    let { data: run } = await api(`/acts/${ACTOR}/runs?memory=1024`, { method: 'POST', body: JSON.stringify(input) });
    console.log(`Run ${run.id} started`);

    // The API holds each of these requests for up to 60 seconds while the run is going.
    const finished = ['SUCCEEDED', 'FAILED', 'ABORTED', 'TIMED-OUT'];
    while (!finished.includes(run.status)) {
        ({ data: run } = await api(`/actor-runs/${run.id}?waitForFinish=60`));
    }
    if (run.status !== 'SUCCEEDED') {
        throw new Error(`Run ${run.id} ended with status ${run.status}`);
    }

    const jobs = await api(`/datasets/${run.defaultDatasetId}/items?clean=true&limit=5`);
    console.log(`${jobs.length} vacancies`);
    for (const job of jobs) {
        // The salary is in Hong Kong dollars, per month or per hour. It stays null when the employer states none; salaryMax is empty when only one figure is given.
        const pay = job.salaryMin ? `${job.salaryMin}-${job.salaryMax ?? '?'} ${job.salaryCurrency}/${job.salaryPeriod}` : 'pay not stated';
        const posted = job.datePosted ? job.datePosted.slice(0, 10) : 'date not stated';
        console.log(`${job.title} | ${job.companyName ?? 'employer hidden'} | ${job.locationLabel ?? 'place not stated'} | ${job.employmentType} | ${job.remote} | ${pay} | posted ${posted}`);
    }
}

main().catch((error) => {
    console.error(error.message);
    process.exitCode = 1;
});
```

The same file is [`examples/run.js`](examples/run.js). If you prefer a client library, the official `apify-client` package does the start and the wait in one call.

### 3. Apify API with Python

```bash
pip install requests
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
python examples/run.py
```

```python
"""Minimal example: run the ctgoodjobs-jobs-scraper Actor on the Apify API and print five job vacancies.

Usage: APIFY_TOKEN=... python run.py   (pip install requests)
"""
import os
import sys

import requests

token = os.environ.get("APIFY_TOKEN")
if not token:
    sys.exit("Set the APIFY_TOKEN environment variable first.")

API = "https://api.apify.com/v2"
ACTOR = "bibian~ctgoodjobs-jobs-scraper"  # the API writes owner~name
HEADERS = {"Authorization": f"Bearer {token}"}

# Titles and employer names can be in Chinese, which the Windows console code page may not print: write UTF-8.
sys.stdout.reconfigure(encoding="utf-8")

# Sales jobs in Kowloon that pay at least HK$20,000 a month, with the full text of each posting. Ten vacancies keep this test short and cheap: raise maxItems for a real export.
run_input = {
    "keywords": "sales",
    "location": "Kowloon",
    "minSalary": 20000,
    "maxItems": 10,
}


def api(path, **kwargs):
    response = requests.request(headers=HEADERS, url=f"{API}{path}", timeout=90, **kwargs)
    response.raise_for_status()
    return response.json()


# 1024 MB is plenty: the Actor opens no browser. Each GB of run memory is one start event.
run = api(f"/acts/{ACTOR}/runs?memory=1024", method="POST", json=run_input)["data"]
print(f"Run {run['id']} started")

# The API holds each of these requests for up to 60 seconds while the run is going.
while run["status"] not in ("SUCCEEDED", "FAILED", "ABORTED", "TIMED-OUT"):
    run = api(f"/actor-runs/{run['id']}?waitForFinish=60", method="GET")["data"]
if run["status"] != "SUCCEEDED":
    sys.exit(f"Run {run['id']} ended with status {run['status']}")

jobs = api(f"/datasets/{run['defaultDatasetId']}/items?clean=true&limit=5", method="GET")
print(f"{len(jobs)} vacancies")
for job in jobs:
    # The salary is in Hong Kong dollars, per month or per hour. It stays None when the employer states none; salaryMax is empty when only one figure is given.
    if job.get("salaryMin"):
        pay = f"{job['salaryMin']}-{job.get('salaryMax') or '?'} {job.get('salaryCurrency')}/{job.get('salaryPeriod')}"
    else:
        pay = "pay not stated"
    posted = (job.get("datePosted") or "date not stated")[:10]
    print(f"{job['title']} | {job.get('companyName') or 'employer hidden'} | {job.get('locationLabel') or 'place not stated'} | {job.get('employmentType')} | {job.get('remote')} | {pay} | posted {posted}")
```

The same file is [`examples/run.py`](examples/run.py). Never put your token in the code: read it from the `APIFY_TOKEN` environment variable as above. On Windows, the file switches the console output to UTF-8, because titles and employer names can be in Chinese, which the default code page may not print.

## Pricing

Pay per result: **$0.002 per job vacancy** ($2.00 per 1,000 vacancies), plus a start fee of $0.0025 per GB of run memory, with no monthly subscription. These are the free-plan prices; the higher paid Apify plans get lower ones (the price list the API returned goes down to $0.0016 per vacancy, $1.60 per 1,000, and $0.002 per GB; the Store page shows the one for your plan). Platform usage is part of that price, including the Hong Kong address the Actor uses when the site shows its verification page. A run that saves 100 vacancies costs about $0.20 plus the start fee. The Actor's default memory is 4 GB, which counts four start events ($0.01) when you start it from the console without changing it; the API examples above ask for 1 GB, one start event, and the test runs peaked at 86 MB and 85 MB, because the Actor opens no browser. Apify's free plan includes monthly credits, enough to try it. Prices are those the Apify API returned when this guide was written (17 December 2026); the [Store page](https://apify.com/bibian/ctgoodjobs-jobs-scraper) is the reference.

## Limits and honest notes

- **Most vacancies state no pay.** The Actor's documentation counts about four vacancies in five with no pay (the site writes "N/A"), and the Actor never invents a number: the columns stay empty. The ten test rows all have one only because the test asked for a minimum salary. Use **Minimum salary** to keep only the vacancies that state a monthly figure.
- **Hourly wages and the filter.** `salaryPeriod` is `month` or `hour`; the **Minimum salary** filter compares monthly figures only (the top of the range, or the figure) and leaves hourly wages out.
- **`remote` needs the full text.** The work model is on the page of each vacancy. Without **Include full descriptions** and without a **Work mode** filter, `remote` is `unknown`. The site does not tell hybrid from work from home, so both are `hybrid`. All 10 test rows were `onsite`.
- **Dates are UTC.** The site writes Hong Kong time and the Actor converts it: `2026-12-15T16:00:00.000Z` is midnight on 16 December in Hong Kong, and three of the test rows have that value.
- **`region` can be empty.** The site gives no district for some vacancies, and a vacancy placed in several regions names none: 5 of the 10 test rows listed districts in more than one region. `locationLabel` keeps all of them.
- **Chinese and English, never translated.** Titles, employer names and texts are as the employer wrote them: 6 of the 10 test titles carry Chinese characters. A pasted `/zh/` page only changes the language of the site's own labels (the career level, for example).
- **The keyword search is the site's own.** It reads the text of the vacancy, not only its title ("Non-Sales" matched `sales`), and keeps the vacancies that match any of the words.
- **Promoted vacancies.** The site shows a few promoted vacancies at the top of every page and changes them from one request to the next; the Actor saves each vacancy once.
- **A moving list.** While a long run reads, employers publish vacancies and the list moves: a vacancy published after the run passed its page is missed until the next run.
- **Speed.** The site shows about 30 vacancies per page and its robots.txt asks for one request every 2 seconds; with the full text, one more page per vacancy. The 10 vacancies of the tests took 25 and 28 seconds. The Actor's documentation gives 19 seconds for 150 vacancies without the text, and about 2 minutes for 45 with it.
- **A verification page for most automated traffic.** The Actor's documentation says the site shows a human verification page to most automated traffic and that the Actor handles it by itself through a Hong Kong residential address that Apify provides, which is part of the price. A block is reported, not passed for "no results".
- **Private persons are left out.** An employer named like a private person (an honorific and a name) is returned with `companyName: null` and `confidentialCompany: true`, and its name is removed from the title and the text. A company named after its owner stays named.
- **Contacts.** Phone numbers (8 digits, +852), e-mail addresses and contact names that an employer writes in a text are removed on a best-effort basis: a name in a sentence with no contact word around it cannot be told from any other proper noun. The five rows of the sample were checked by hand and by pattern, and hold none.
- **Credit.** CTgoodjobs is a site of its own operator. The `url` field is the link to the vacancy on the site.
- This is an unofficial tool, not affiliated with CTgoodjobs. Check the site's terms and the laws that apply to your use of the data, for example the Hong Kong Personal Data (Privacy) Ordinance.

## FAQ

**Do I need an account, cookies or a proxy?**
No. The Actor reads publicly visible vacancies, with no login, and brings its own Hong Kong address when the site asks for verification.

**Can I scrape a single search I made on the site?**
Yes: paste the address of the results page (`jobs.ctgoodjobs.hk/jobs?...`, also the `/zh/` pages) into `searchUrls`. The Actor reads page after page.

**Why do most rows have no salary?**
About four vacancies in five state no pay. The Actor never invents a number: the columns stay empty. Use `minSalary` to keep only the vacancies that state a monthly figure.

**Why is `remote` `unknown`?**
The work model is on the page of each vacancy, which is read only with `includeDescriptions`. A search made with the `workMode` filter marks every row it returns.

**Why is `industry` or `skills` empty?**
They come from the page of the vacancy too. Switch **Include full descriptions** on.

**Why is `salaryMax` the same as `salaryMin` on some rows?**
The employer stated one figure ("25,000"), which fills both.

**Why is `region` empty?**
The site gives no district for some vacancies, and a vacancy placed in several regions names none.

**How do I get only new vacancies every day?**
Set `publishedWithin` to a short window, tick `onlyNew` and schedule the Actor daily. Each run delivers, and charges, only what no earlier run of the same search already delivered.

**Can I contact the employer through the data?**
No contact person, e-mail address or phone number is collected. Open the vacancy `url` or `applyUrl` to apply.

**Does it return candidates or CVs?**
Never. Only the public job vacancies are read.

**Which formats can I export?**
JSON, CSV, Excel, XML, HTML table or RSS, from the dataset page or through the API, or integrations such as Google Sheets, webhooks and Zapier.

## Related Actors

- [Foundit Scraper · Singapore, Malaysia & HK Jobs](https://apify.com/bibian/foundit-jobs-scraper): job postings from foundit.sg, foundit.my and foundit.hk with company, place, experience range, skills, industry, salary when published, dates and full description.
- [Taiwan Jobs Scraper · 518, yes123 & Yourator](https://apify.com/bibian/taiwan-jobs-scraper): Taiwan jobs from 518, yes123 and Yourator in one run, one schema, deduplicated across sources, with salary in TWD and the Traditional Chinese text untouched.
- [MyCareersFuture Scraper: SG Jobs, No Login](https://apify.com/bibian/mycareersfuture-jobs-scraper): job postings from MyCareersFuture, Singapore's official job portal, with title, salary, company, skills and full description.

## Feedback

Need another site, filter or field? Open an issue in the Issues tab of the Actor on Apify and say what you need: requests are read, and the most asked ones are built next.
