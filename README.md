<a id="readme-top"></a>

<div align="center">

[![CI Status][ci-shield]][ci-url]
[![Version][version-shield]][repo-url]
[![Python 3.9+][python-shield]][python-url]
[![Pydantic v2][pydantic-shield]][pydantic-url]
[![GBP APIs][gbp-shield]][gbp-url]
[![Ruff Checked][ruff-shield]][ruff-url]
[![Pytest 40 Passing][pytest-shield]][tests-url]
[![Modularity Guard][modularity-shield]][modularity-url]
[![License: MIT][license-shield]][license-url]

<h1>google-business-profile-toolkit</h1>

<p>
  <strong>Domain-agnostic, modular Python SDK and <code>--json</code>-first CLI (<code>gbp</code>) for Google Business Profile automation: pre-linted local posts, 90-day SHA-256 deduplication, non-destructive holiday hours, NAP audits, review management, and Performance API telemetry.</strong>
</p>

<p>
  <a href="#production-case-study-bilingual-local-laundromat"><strong>Production Results »</strong></a>
  ·
  <a href="#architecture">Architecture</a>
  ·
  <a href="#full-cli-reference">Full CLI Reference</a>
  ·
  <a href="graph/GRAPH_REPORT.md">Knowledge Graph</a>
  ·
  <a href="index.md">Wiki Index</a>
  ·
  <a href="https://github.com/rojasdali/google-business-profile-toolkit/issues">Report Bug</a>
  ·
  <a href="https://github.com/rojasdali/google-business-profile-toolkit/issues">Request Feature</a>
</p>

</div>

---

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#about-the-project">About The Project</a></li>
    <li><a href="#production-case-study-bilingual-local-laundromat">Production Case Study (Bilingual Local Laundromat)</a></li>
    <li><a href="#architecture">Architecture</a></li>
    <li><a href="#setup">Setup</a></li>
    <li>
      <a href="#usage">Usage</a>
      <ul>
        <li><a href="#quickstart-laundromat-example">Quickstart (Laundromat Example)</a></li>
        <li><a href="#verification--quality-gates">Verification &amp; Quality Gates</a></li>
        <li><a href="#full-cli-reference">Full CLI Reference</a></li>
        <li><a href="#python-sdk--exports">Python SDK &amp; Exports</a></li>
      </ul>
    </li>
    <li><a href="#stack">Stack</a></li>
    <li><a href="#folder-structure">Folder Structure</a></li>
    <li><a href="#knowledge-graph--wiki">Knowledge Graph &amp; Wiki</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
  </ol>
</details>

---

## About The Project

**`google-business-profile-toolkit`** unifies Google Business Profile (`GMB v4`, `Business Information v1`, and `Business Profile Performance v1`) operations behind a clean, dependency-light Python SDK and `--json`-first CLI (`gbp`). Built to eliminate silent async post rejections, duplicate local updates, overwritten holiday schedules, and manual review bottlenecks, it ships with deterministic dry-run safeguards and strict AST modularity guarantees.

| Service Layer | Capabilities & Safety Guards (`src/gbp_toolkit/` verified) |
| :--- | :--- |
| **OAuth2 Transport & Dry-Run Guard** | `GBPClient` automates OAuth2 refresh-token exchange with a 60s token expiry buffer, intercepts all `POST`/`PUT`/`PATCH`/`DELETE` mutations under `--dry-run`, and surfaces typed `GBPClientError` / `GBPQuotaExceededError` (`HTTP 429` allowlist checks) |
| **Local Posts & Pre-Publish Linter** | `PostsService` + `post_policy.py` enforce Google's `1,500`-char limit, block inline URLs, inline phone numbers, and `>= 4`-letter ALL-CAPS shouting words before network dispatch, warn on elevated-rejection link CTAs vs `CALL`, and audit `LIVE` vs `REJECTED` history |
| **Zero-Repeat SHA-256 Dedup Ledger** | `PostDeduplicationLedger` normalizes copy, computes a 16-char SHA-256 digest into `data/processed/gbp_posts_history.json`, and blocks identical text or repeated `topic_slug` submissions inside a configurable cooldown window (default `90` days) |
| **Non-Destructive Holiday Hours** | `HoursService.set_holiday_hours()` performs a read-merge-`PATCH` upsert keyed by `(startDate, endDate)` so scheduling new closed or modified holiday hours never wipes previously saved dates |
| **Canonical NAP Auditing** | `LocationService.verify_nap_consistency()` strips US `+1` prefixes on phone numbers, normalizes 17 street suffix/directional abbreviations (`street ↔ st`, `boulevard ↔ blvd`, `west ↔ w`, etc.), and checks ZIP5 + locality parity against live profile metadata |
| **Customer Reviews & Escalation Guard** | `ReviewsService` lists reviews (`--unanswered`), summarizes `averageRating` / `totalReviews`, enforces `<= 4,096`-char owner replies, and provides `batch_reply_unanswered(hold_below=4)` to auto-reply to 4–5★ reviews while holding `< 4★` reviews for human escalation |
| **Local Search & Maps Performance** | `PerformanceService` queries `fetchMultiDailyMetricsTimeSeries` (`gbp actions --days N`) and monthly discovery keywords (`gbp keywords --months M`) across Mobile/Desktop Maps, Search, Directions, Calls, and Website Clicks |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Production Case Study: Bilingual Local Laundromat

The telemetry below reflects live production API readouts from an **anonymized single-location bilingual neighborhood laundromat** in South Florida managed with **`google-business-profile-toolkit`** across `2026-06-14` – `2026-12-10`.

### 1. 180-Day & Quarter-over-Quarter GBP Performance (`gbp actions`)

| Metric (Live Performance API v1) | Prior 90d (`Jun 14 – Sep 11, 2026`) | Recent 90d (`Sep 12 – Dec 10, 2026`) | Period Change | 180-Day Total |
| :--- | :---: | :---: | :---: | :---: |
| **Total Profile Impressions** | `2,461` | **`2,794`** | **`+13.5%`** | **`5,255`** (`88.8%` mobile) |
| **Mobile Search Impressions** | `875` | **`1,233`** | **`+40.9%`** | `2,108` |
| **Mobile Maps Impressions** | `1,296` | `1,260` | `-2.8%` | `2,556` |
| **Desktop Search Impressions** | `146` | **`192`** | **`+31.5%`** | `338` |
| **Desktop Maps Impressions** | `144` | `109` | `-24.3%` | `253` |
| **Total Customer Actions** | `365` | **`404`** | **`+10.7%`** | **`769`** (**`14.6%`** action rate) |
| **Get Directions Taps** | `303` | **`349`** | **`+15.2%`** | **`652`** (`84.8%` of actions) |
| **Phone Calls** | `34` | `26` | `-23.5%` | `60` (`7.8%` of actions) |
| **Website Clicks** | `28` | **`29`** | **`+3.6%`** | `57` (`7.4%` of actions) |

### 2. Operational Compliance & Customer Review Coverage (`gbp posts audit` & `gbp reviews`)

| Operational Surface | Live Production Verification | What Powered It |
| :--- | :--- | :--- |
| **Local Post Approval Rate** | **`4 / 4` (`100%`) `LIVE`** (`0.0%` rejection rate, `0` policy flags) | Pre-publish linting (`validate_post_policy`), `cta_type="CALL"` enforcement, real store media attachments, and 90-day SHA-256 dedup ledger |
| **Aggregate Review Score & Volume** | **`4.5 ★`** across **`129` total reviews** | Active bilingual escalation & response workflow via `ReviewsService` |
| **Owner Reply Coverage (Trailing 50)** | **`50 / 50` (`100%`) replied** (`0` unanswered; `43 / 50` = `86%` 5-star share) | Bilingual templates + `batch_reply_unanswered(hold_below=4)` human triage |
| **Bilingual Non-Branded Discovery (3-Month)** | Top non-branded terms: `"laundry"` (`179`), `"laundry near me"` (`82`), `"laundromat"` (`76`), `"laundromat near me"` (`74`), `"laundry cerca de mi"` (`68`), `"coin laundry"` (`19`), plus Spanish long-tail `"lavandería"`, `"lavadoras"`, and `"lavanderia cerca de mi"` | Consistent bilingual ES + EN GBP updates matching Maps & Search intent |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Architecture

```mermaid
flowchart LR
    CLI["gbp CLI (--json / --dry-run) & GBPToolkit Façade"] --> GUARD["Policy & Safety Guards (post_policy, SHA-256 Dedup Ledger, NAP Normalizer, hold_below)"]
    GUARD --> SVC["Domain Services (Posts, Hours, Locations, Reviews, Performance)"]
    SVC --> CLIENT["GBPClient (Auto-Refresh OAuth2 + Dry-Run Interceptor)"]
    CLIENT --> APIS["Google APIs (GMB v4 Posts/Reviews, Business Info v1, Performance v1)"]
```

- **Strict Modularity & Complexity Contract (`tests/test_modularity.py`)**: Every source file under `src/gbp_toolkit/` is enforced to stay strictly `< 120` lines with cyclomatic complexity `<= 10`.
- **Pre-Publish Policy Guard**: Catches inline URLs (`http://`, `wa.me/`), inline phone numbers, and shouting uppercase tokens locally before Google's async moderation pipeline rejects the post.
- **Safe Non-Destructive Hours Upsert**: Reading existing `specialHourPeriods` and merging keyed tuples before `PATCH` prevents accidentally clearing future holiday closures.
- **Zero-Repeat 90-Day Ledger**: Tracks normalized SHA-256 hashes and topic slugs in `gbp_posts_history.json` to protect engagement and suppress spam flags.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Setup

### Prerequisites

- **Python `3.9+`** (GitHub Actions CI matrix verified on `3.10`, `3.11`, `3.12`)
- **Google Cloud OAuth2 credentials** (`client_id`, `client_secret`, `refresh_token`) with Google Business Profile APIs enabled (`mybusinessaccountmanagement`, `mybusinessbusinessinformation`, `businessprofileperformance`, `mybusiness` v4)

### Installation

```bash
git clone https://github.com/rojasdali/google-business-profile-toolkit.git
cd google-business-profile-toolkit
pip install -e ".[dev]"
```

Generate a refresh token locally if needed:

```bash
python3 examples/get_refresh_token.py
```

<details>
  <summary>Environment Configuration (<code>.env</code>)</summary>

Copy `.env.example` to `.env` in your project root:

| Variable | Required | Description |
| :--- | :---: | :--- |
| `GBP_OAUTH_CLIENT_ID` | Yes | Google Cloud OAuth2 Web/Desktop Client ID |
| `GBP_OAUTH_CLIENT_SECRET` | Yes | Google Cloud OAuth2 Client Secret |
| `GBP_OAUTH_REFRESH_TOKEN` | Yes | Offline OAuth2 Refresh Token with `business.manage` scope |
| `GBP_ACCOUNT_ID` | Recommended | Account resource name (e.g. `accounts/12345678901234567890`) |
| `GBP_LOCATION_ID` | Yes | Location resource name (e.g. `locations/9876543210987654321`) |
| `GBP_BUSINESS_PROFILE_ID` | No | Numeric profile reference ID |
| `GBP_STORE_CODE` | No | Multi-location store code identifier |
| `GBP_BUSINESS_NAME` | Optional | Default expected title used by `gbp audit` when `--title` is omitted |
| `GBP_BUSINESS_PHONE` | Optional | Default expected canonical phone used by `gbp audit` |
| `GBP_BUSINESS_ADDRESS` | Optional | Default expected canonical address used by `gbp audit` |

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Usage

### Quickstart (Laundromat Example)

All mutation commands accept `--dry-run` (logs the full payload without writing to Google) and `--json` for structured agent pipelines:

```bash
# 1. Verify OAuth credentials and configured account/location IDs
gbp doctor --json

# 2. Simulate publishing a policy-compliant bilingual laundromat post (CALL CTA + no inline URL/phone)
gbp posts publish \
  --summary "Same-day wash and fold drop-off plus 65-lb heavy-duty washers for king comforters. Clean, air-conditioned store with front parking." \
  --topic "wash-fold-comforters" \
  --cta-type CALL \
  --dry-run

# 3. Audit live vs rejected posts & pull 90-day Maps/Search actions + keywords
gbp posts audit --limit 50 --json
gbp actions --days 90 --json
gbp keywords --months 3 --limit 25 --json

# 4. Schedule holiday hours without overwriting existing dates
gbp hours close --date 2026-12-25 --dry-run
gbp hours modify --date 2026-11-26 --open 08:00 --close 14:00 --dry-run

# 5. Audit Name/Address/Phone consistency & inspect unanswered reviews
gbp audit --title "Sunset Wash & Fold" --phone "(305) 555-0100" --address "4820 Sunset Palm Blvd, Miami, FL 33143"
gbp reviews --unanswered --limit 20 --json
```

### Verification & Quality Gates

| Command | Scope (`Makefile` / `.github/workflows/ci.yml` verified) |
| :--- | :--- |
| `make lint` | `ruff check src/ tests/` (CI also checks `examples/`) |
| `make format` | `ruff format src/ tests/` |
| `make test` | `pytest tests/ -v` (**`40` unit & modularity tests**) |
| `make graph` | `python3 scripts/build_graph.py` (**`6` nodes, `18` edges, `0` orphans**) |
| `make check` | Full local verification (`lint` + `test`), matching GitHub Actions CI across Python `3.10`, `3.11`, `3.12` |

> [!IMPORTANT]
> **Preventing Silent GBP Post Rejections**: Google's moderation filter routinely rejects local posts containing raw inline URLs (including shortlinks), phone numbers inside body copy, ALL-CAPS words (`>= 4` letters), or missing media. Always validate locally with `validate_post_policy()` and default to `--cta-type CALL` with real store photography for brick-and-mortar retail.

<details id="full-cli-reference">
  <summary>Full CLI Reference (All <code>gbp</code> Subcommands &amp; Flags)</summary>

```text
gbp [--dry-run] [--json] <subcommand> [options]
```

- **`gbp doctor [--json]`** — Validates presence of all 5 required `GBP_*` credentials and prints account/location readiness.
- **`gbp posts publish --summary TEXT [--topic SLUG] [--cta-type CALL|LEARN_MORE|BOOK|ORDER|SHOP|SIGN_UP] [--cta-url URL] [--media-url URL] [--dry-run] [--json]`** — Lints content policy, enforces 90-day SHA-256 deduplication, omits URL automatically when CTA is `CALL`, and publishes (or simulates under `--dry-run`).
- **`gbp posts list [--limit INT] [--json]`** — Fetches recent local posts parsed with policy rejection indicators and media flags.
- **`gbp posts audit [--limit INT] [--json]`** — Summarizes `LIVE` vs `REJECTED` post counts, overall `rejectionRate`, and specific rejection reasons per post.
- **`gbp hours close --date YYYY-MM-DD [--dry-run] [--json]`** — Marks a holiday date closed while preserving all other saved `specialHourPeriods`.
- **`gbp hours modify --date YYYY-MM-DD --open HH:MM --close HH:MM [--dry-run] [--json]`** — Sets modified operating hours for a holiday date via non-destructive read-merge-`PATCH`.
- **`gbp audit [--title TEXT] [--phone TEXT] [--address TEXT] [--json]`** — Audits live Business Information v1 NAP fields against canonical constants (falling back to `GBP_BUSINESS_NAME` / `GBP_BUSINESS_PHONE` / `GBP_BUSINESS_ADDRESS`).
- **`gbp keywords [--limit INT] [--months INT] [--json]`** — Queries monthly search keyword impression counts over the trailing `months` window (`default: 3`).
- **`gbp actions [--days INT] [--json]`** — Queries multi-daily Maps/Search impressions, Get Directions, Calls, Website Clicks, and action totals across the trailing `days` window (`default: 90`).
- **`gbp reviews [--unanswered] [--limit INT] [--json]`** — Lists customer reviews, optionally filtered strictly to reviews missing an owner reply.

</details>

<details id="python-sdk--exports">
  <summary>Python SDK &amp; Public Exports (<code>src/gbp_toolkit/__init__.py</code>)</summary>

#### Public Package Exports (`__all__`)

- **Versioning & Façade**: `__version__` (`"0.3.0"`), `GBPToolkit`
- **Transport & Exceptions**: `GBPClient`, `GBPClientError`, `GBPQuotaExceededError`
- **Services**: `PostsService`, `HoursService`, `LocationService`, `LocationsService`, `ReviewsService`, `ReviewsManager`, `PerformanceService`
- **Policy & Contracts**: `validate_post_policy`, `CallToAction`, `LocalPostPayload`, `LocalPostResult`, `LocationDetails`, `PostActionType`, `PostPolicyReport`, `PostTopicType`, `ReviewItem`, `SpecialHoursDay`

#### End-to-End Python Example (Laundromat Automation)

```python
from datetime import date
from gbp_toolkit import GBPToolkit, PostActionType, validate_post_policy

# Initialize from .env (pass dry_run=True to simulate mutations safely)
toolkit = GBPToolkit.from_env(dry_run=False)

# 1. Pre-lint copy locally before publishing with 90-day dedup protection
copy = "Fresh, air-conditioned self-service laundromat with 65-lb washers for king comforters and same-day wash & fold drop-off."
policy = validate_post_policy(copy, cta_type=PostActionType.CALL)
assert policy.valid, policy.violations

post = toolkit.posts.publish(
    summary=copy,
    topic_slug="king-comforters-wash-fold",
    cta_type=PostActionType.CALL,
    media_url="https://example-laundry.com/images/washers-65lb.webp",
)

# 2. Merge holiday hours safely without overwriting prior saved dates
toolkit.hours.set_holiday_closure(date(2026, 12, 25))

# 3. Audit NAP consistency & query 90-day Map/Search telemetry
nap_issues = toolkit.locations.verify_nap_consistency(
    expected_title="Sunset Wash & Fold",
    expected_phone="(305) 555-0100",
    expected_address="4820 Sunset Palm Blvd, Miami, FL 33143",
)
actions = toolkit.performance.get_customer_actions(days=90)
keywords = toolkit.performance.get_search_keywords(months_back=3, page_size=25)

# 4. Auto-reply to 4-5★ reviews while holding <4★ reviews for human follow-up
outcomes = toolkit.reviews.batch_reply_unanswered(
    reply_fn_or_template=lambda r: f"Thank you for visiting us, {r.reviewer_name}!",
    hold_below=4,
    dry_run=True,
)
```

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Stack

| Layer | Technologies (`pyproject.toml` verified) |
| :--- | :--- |
| **Runtime & Packaging** | Python **3.9+** (CI verified `3.10`, `3.11`, `3.12`), `setuptools` (`src/` layout) |
| **HTTP, Config & Schemas** | `requests>=2.28.0`, `pydantic>=2.0.0`, `python-dotenv>=1.0.0` |
| **Google APIs Integrated** | GMB v4 (`localPosts`, `reviews`), Business Information v1 (`locations`, `specialHours`), Business Profile Performance v1 (`fetchMultiDailyMetricsTimeSeries`, `searchkeywords/impressions/monthly`) |
| **Quality & Dev Tooling** | `pytest` (`40` unit & modularity tests), `ruff` (linting + formatting), GitHub Actions CI + local `githooks/pre-commit` |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Folder Structure

```text
├── src/gbp_toolkit/
│   ├── client.py              # OAuth2 token refresh, dry-run guard, typed HTTP error handling
│   ├── posts.py               # PostsService (publish, list, live/rejected audit)
│   ├── post_policy.py         # Pre-publish compliance linter & state/rejection parser
│   ├── post_payload.py        # GMB v4 payload & CTA builder
│   ├── dedup.py               # Normalized SHA-256 zero-repeat ledger (`gbp_posts_history.json`)
│   ├── hours.py               # Non-destructive specialHourPeriods read-merge-PATCH service
│   ├── locations.py           # Canonical NAP normalizer & address/phone/title auditor
│   ├── reviews.py             # Review stream, summary & guarded batch reply engine
│   ├── performance.py         # Business Profile Performance v1 metrics & keywords service
│   ├── performance_parser.py  # Multi-daily time series & published-day rollup parser
│   ├── types.py               # Pydantic / dataclass contracts & enums
│   └── cli.py & cli_handlers.py # `--json` / `--dry-run` `gbp` CLI entrypoint
├── examples/                  # Interactive OAuth2 refresh-token generator
├── scripts/                   # Deterministic Knowledge Graph generator (`build_graph.py`)
├── wiki/ & graph/             # Architecture wiki (`entities/`, `concepts/`, `systems/`) & Graph report
└── tests/                     # 40 Pytest specs incl. `test_modularity.py`
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Knowledge Graph & Wiki

Architecture notes and API contracts are maintained as a traversable Markdown wiki and knowledge graph:

- **Knowledge Graph Index**: [`index.md`](index.md) and [`graph/GRAPH_REPORT.md`](graph/GRAPH_REPORT.md) (`6` nodes, `18` edges, `0` orphans).
- **Wiki Concepts & Systems**: [`zero-repeat-hashing.md`](wiki/concepts/zero-repeat-hashing.md), [`nap-consistency.md`](wiki/concepts/nap-consistency.md), [`holiday-hours-automation.md`](wiki/systems/holiday-hours-automation.md), [`gbp-cli.md`](wiki/systems/gbp-cli.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Roadmap

- [x] OAuth2 `GBPClient` with auto-refresh & global `--dry-run` mutation protection
- [x] Pre-publish `post_policy` compliance linter + `LIVE` / `REJECTED` post audit
- [x] 90-day SHA-256 `PostDeduplicationLedger` & non-destructive `HoursService` upsert
- [x] Canonical NAP consistency auditing (`17` street abbreviations + `+1` phone normalization)
- [x] `PerformanceService` multi-daily impression/action rollups & monthly search keywords
- [x] Guarded `ReviewsService.batch_reply_unanswered(hold_below=4)` workflow
- [ ] First-class PyPI release & optional multi-location batch sync runner

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contributing

1. Fork or branch off `main` (`feat/<scope>`, `fix/<scope>`, `docs/<scope>`).
2. Ensure every source module stays strictly `< 120` lines with cyclomatic complexity `<= 10`.
3. Run `make check` (`ruff check src/ tests/ && pytest tests/ -v`) and verify all `40+` tests pass before opening a Pull Request.

---

## License

Distributed under the MIT License. Created by [Dali Rojas](https://github.com/rojasdali).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- REFERENCE BADGE LINKS -->
[ci-shield]: https://img.shields.io/github/actions/workflow/status/rojasdali/google-business-profile-toolkit/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI
[ci-url]: https://github.com/rojasdali/google-business-profile-toolkit/actions/workflows/ci.yml
[version-shield]: https://img.shields.io/badge/version-0.3.0-C2325D?style=for-the-badge
[repo-url]: https://github.com/rojasdali/google-business-profile-toolkit
[python-shield]: https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white
[python-url]: https://www.python.org/downloads/
[pydantic-shield]: https://img.shields.io/badge/Pydantic-v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white
[pydantic-url]: https://docs.pydantic.dev/
[gbp-shield]: https://img.shields.io/badge/GBP%20APIs-v1%20%2B%20v4-4285F4?style=for-the-badge&logo=google&logoColor=white
[gbp-url]: https://developers.google.com/my-business
[ruff-shield]: https://img.shields.io/badge/Ruff-checked-D7FF64?style=for-the-badge&logo=ruff&logoColor=black
[ruff-url]: https://docs.astral.sh/ruff/
[pytest-shield]: https://img.shields.io/badge/Pytest-40%20passing-10B981?style=for-the-badge&logo=pytest&logoColor=white
[tests-url]: tests/
[modularity-shield]: https://img.shields.io/badge/Modularity-%3C120%20LoC%20%C2%B7%20CC%E2%89%A410-14B8A6?style=for-the-badge
[modularity-url]: tests/test_modularity.py
[license-shield]: https://img.shields.io/badge/License-MIT-181525?style=for-the-badge
[license-url]: pyproject.toml
