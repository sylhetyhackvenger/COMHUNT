![Banner 1](assets/file_00000000e088820b8e54ae88c99c456d.png)

<div align="center">

# 🔎 COMHUNT

### ADVANCED SOCIAL MEDIA COMMENTS RECONNAISSANCE & INTELLIGENCE TOOLKIT

<img src="https://img.shields.io/badge/COMHUNT-INTELLIGENCE%20ENGINE-0D47A1?style=for-the-badge&logo=github&logoColor=white" alt="COMHUNT">
<img src="https://img.shields.io/badge/OSINT-RESEARCH-7C3AED?style=for-the-badge" alt="OSINT">
<img src="https://img.shields.io/badge/SECURITY-AUTHORIZED%20TESTING-DC2626?style=for-the-badge" alt="Authorized Testing">
<img src="https://img.shields.io/badge/RECONNAISSANCE-INTELLIGENCE-2563EB?style=flat-square" alt="Reconnaissance">
<img src="https://img.shields.io/badge/INFORMATION-GATHERING-0891B2?style=flat-square" alt="Information Gathering">
<img src="https://img.shields.io/badge/OSINT-DATA%20DISCOVERY-7C3AED?style=flat-square" alt="OSINT Discovery">
<img src="https://img.shields.io/badge/ANALYSIS-INTELLIGENCE-0EA5E9?style=flat-square" alt="Analysis">
<img src="https://img.shields.io/badge/REPORTING-STRUCTURED-16A34A?style=flat-square" alt="Reporting">
<img src="https://img.shields.io/badge/PRIVACY-SECURITY%20AWARE-059669?style=flat-square" alt="Privacy">
<img src="https://img.shields.io/badge/TESTING-AUTHORIZED%20ONLY-DC2626?style=flat-square" alt="Testing">
<img src="https://img.shields.io/badge/WORKFLOW-MODULAR-9333EA?style=flat-square" alt="Modular Workflow">
<img src="https://img.shields.io/github/stars/sylhetyhackvenger/COMHUNT?style=for-the-badge&logo=github&color=F59E0B" alt="Stars">
<img src="https://img.shields.io/github/forks/sylhetyhackvenger/COMHUNT?style=for-the-badge&logo=github&color=8B5CF6" alt="Forks">
<img src="https://img.shields.io/github/issues/sylhetyhackvenger/COMHUNT?style=for-the-badge&color=EF4444" alt="Issues">

<br>

<img src="https://img.shields.io/github/last-commit/sylhetyhackvenger/COMHUNT?style=for-the-badge&color=06B6D4" alt="Last Commit">
<img src="https://img.shields.io/github/repo-size/sylhetyhackvenger/COMHUNT?style=for-the-badge&color=475569" alt="Repository Size">
<img src="https://img.shields.io/github/languages/count/sylhetyhackvenger/COMHUNT?style=for-the-badge&color=0891B2" alt="Languages">

<br><br>
<strong>DISCOVER • COLLECT • ANALYZE • DOCUMENT</strong>

<p>
An intelligence-focused reconnaissance toolkit for
authorized security research and information analysis.
</p>

<sub>OSINT • RECONNAISSANCE • INTELLIGENCE • SECURITY RESEARCH</sub>

</div>

### OSINT Comment Harvester & Threat Intelligence Platform




---

📖 Table of Contents

· Overview
· Features
· Supported Platforms
· Architecture
· Installation
· Quick Start
· Usage
· API Keys Configuration
· Threat Intelligence Engine
· IOC Extraction
· Sentiment Analysis
· Output Formats
· Advanced Configuration
· Tor Integration
· Troubleshooting
· Legal Disclaimer
· Contributing
· License

---

🔍 Overview

COMHUNT is a professional-grade OSINT (Open Source Intelligence) tool designed for cybersecurity researchers, threat intelligence analysts, and digital forensics investigators. It aggregates publicly available comments from 35+ social platforms, forums, and content networks, applies NLP sentiment analysis, and automatically extracts Indicators of Compromise (IOCs) with a weighted threat scoring engine.

Whether you're tracking a threat actor across platforms, investigating brand impersonation, or performing due diligence on an individual or organization — COMHUNT provides the data, the metadata, and the threat context you need in a single, unified output.

Why COMHUNT?

Challenge COMHUNT Solution
Comments scattered across 35+ platforms Unified async scraper with API + native fallbacks
No threat context in raw dumps Weighted threat scoring (credential, financial, social-eng, malicious)
Manual IOC hunting Automatic extraction of URLs, emails, IPs, BTC/ETH wallets, phone numbers, Telegram/Discord handles
Rate limiting blocks Per-host token-bucket rate limiter + UA rotation + cache
Geo-blocking / censorship Optional Tor SOCKS5 integration with automatic NEWNYM rotation
Duplicate boilerplate Built-in boilerplate filter ("Login to comment", "Be the first", etc.)

---

✨ Features

Core Capabilities

· 🕵️ Multi-Platform Harvesting — 35+ platforms via native scraping + optional API adapters
· 🧠 Threat Scoring Engine — Weighted keyword classification (credential, financial, social engineering, malicious)
· 💬 Sentiment Analysis — VADER-powered compound sentiment scoring (positive / neutral / negative)
· 🔎 Automatic IOC Extraction — URLs, domains, emails, IPv4, BTC, ETH, phone numbers, Telegram, Discord
· ⚡ Fully Async — httpx + asyncio concurrency with per-host token buckets
· 🧅 Tor Support — Optional SOCKS5 routing with automatic circuit rotation (NEWNYM)
· 💾 Persistent Cache — SQLite HTTP cache with TTL to reduce redundant requests
· 🎭 User-Agent Rotation — 23 realistic browser UAs (desktop, mobile, iOS, Android)
· 📊 Rich Terminal Output — Colored threat tables, IOC summaries, sentiment distribution
· 📤 Multiple Export Formats — JSON, CSV, SQLite
· 🔑 API Key Store — Encrypted-at-rest JSON key management with env var fallback
· 🛡️ Boilerplate Filter — Removes noise like "Login to comment", "Be the first to comment"

Engineering Highlights

· Plugin-style Adapters — APIAdapter base class + 14 API-specific implementations
· Native + API fallback — Uses native scraping when API keys aren't available
· Adaptive retry — Exponential backoff with jitter
· Per-host rate limiting — Token bucket per domain prevents bans
· Semaphore-bounded concurrency — Prevents socket exhaustion
· Auto-dependency installer — Detects and installs missing pip packages on first run

---

🌐 Supported Platforms

Tier 1 — Full Native + API Support

Platform Native API Adapter Key Required Notes
YouTube ✅ ✅ YOUTUBE_API_KEY Native uses Innertube (no key)
Reddit ✅ ✅ REDDIT_CLIENT_ID, REDDIT_CLIENT_SECRET OAuth for API; JSON for native
GitHub ✅ ✅ GITHUB_TOKEN (optional) Higher rate limit with token
Instagram ✅ ❌ — Uses web app API
TikTok ✅ ❌ — Mobile UA required
X (Twitter) ✅ ❌ — Guest token flow
Bluesky ✅ ✅ BLUESKY_TOKEN (optional) Public API available
Mastodon ✅ ✅ MASTODON_TOKEN (optional) Any instance supported
HackerNews ✅ ✅ — Firebase + Algolia APIs
StackOverflow ✅ ✅ STACKEXCHANGE_KEY (optional) 10k/day without key
Lemmy ✅ ✅ — Any instance supported
Dev.to ✅ ✅ DEVTO_API_KEY (optional) Public API available
Substack ✅ ✅ SUBSTACK_TOKEN (optional) Public API available
WordPress ✅ ✅ — Requires /wp-json/ endpoint
Blogger ✅ ❌ — Uses JSON feed
Vimeo ✅ ✅ VIMEO_TOKEN (optional) Public API available
Dailymotion ✅ ✅ — Public API available
Tumblr ✅ ❌ — Legacy JSON API
Steam ✅ ✅ STEAM_API_KEY Comments per-profile

Tier 2 — Native Only

Platform Status Notes
Facebook ⚠️ mbasic.facebook.com (login wall common)
Gab ✅ Public API
Truth Social ✅ Mastodon-compatible API
Rumble ✅ HTML scraping
BitChute ✅ HTML scraping
Kbin ✅ API (instance-dependent)
Quora ⚠️ Aggressive anti-bot
Medium ✅ HTML scraping
Hashnode ✅ HTML scraping
SoundCloud ✅ HTML scraping
Bandcamp ✅ HTML scraping
Mixcloud ✅ HTML scraping
9GAG ✅ HTML scraping
Imgur ✅ HTML scraping
Flickr ✅ HTML scraping
Newgrounds ✅ HTML scraping
Rentry ✅ Paste-style
Odysee ✅ LBRY resolve API
Archive.org ✅ CDX API

Tier 3 — Generic Profile Detector

These platforms are validated via HTTP 200 + negative-marker checks. Comment extraction is best-effort using generic selectors.

VK, Odnoklassniki, Weibo, Douyin, Kuaishou, Bilibili, Zhihu, Snapchat, Clubhouse, VSCO, MeWe, Parler, Gettr, Patreon, BuyMeACoffee, Ko-fi, GoFundMe, Kickstarter, Indiegogo, ProductHunt, Behance, Dribbble, DeviantArt, ArtStation, 500px, Unsplash, Pexels

---

🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        COMHUNT CLI                          │
└────────────────────────────┬────────────────────────────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
        ┌─────▼─────┐  ┌─────▼─────┐  ┌─────▼─────┐
        │ HardClient│  │  TorMgr   │  │ KeyStore  │
        │  (httpx)  │  │ (SOCKS5)  │  │  (JSON)   │
        └─────┬─────┘  └───────────┘  └───────────┘
              │
     ┌────────┼────────┐
     │        │        │
┌────▼───┐ ┌──▼────┐ ┌─▼──────────┐
│ Rate   │ │ HTTP  │ │  UA Pool   │
│Limiter │ │ Cache │ │  (23 UAs)  │
└────────┘ └───────┘ └────────────┘
              │
     ┌────────▼────────┐
     │  Platform Layer │
     │  ┌───────────┐  │
     │  │  Native   │  │  ← Innertube, mbasic, web APIs
     │  │  Scrapers │  │
     │  └───────────┘  │
     │  ┌───────────┐  │
     │  │    API    │  │  ← Official API adapters
     │  │ Adapters  │  │
     │  └───────────┘  │
     └────────┬────────┘
              │
     ┌────────▼────────┐
     │  Enrichment     │
     │  ┌───────────┐  │
     │  │ IOC Extract│ │
     │  ├───────────┤  │
     │  │ Sentiment │  │
     │  ├───────────┤  │
     │  │  Threat   │  │
     │  │  Scoring  │  │
     │  └───────────┘  │
     └────────┬────────┘
              │
     ┌────────▼────────┐
     │   Output Layer  │
     │  JSON / CSV /   │
     │     SQLite      │
     └─────────────────┘
```

Threat Scoring Weights

Category Weight Example Keywords
Malicious 4 crack, keygen, exploit, malware, nulled
Credential 3 password, seed phrase, 2fa, reset your, otp
Financial 3 crypto, bitcoin, wallet, guaranteed profit, airdrop
Social Engineering 2 click here, limited time, dm me, telegram
IOC Boost +2 each URLs, Telegram/Discord, BTC/ETH
Negative Sentiment +1 VADER compound ≤ −0.05

Final score is normalized to 0–100:

· High (≥ 60)
· Medium (25–59)
· Low (< 25)

---

📦 Installation

Requirements

· Python 3.9 or newer
· pip (bundled with Python)
· OS Linux, macOS, or Windows 10+
· Disk ~50 MB (SQLite cache grows with use)
· (Optional) Tor binary for anonymized scraping

Step 1 — Clone

```bash
git clone https://github.com/SYLHETYHACKVENGER/comhunt.git
cd comhunt
```

Step 2 — (Recommended) Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate         # Linux/macOS
# .venv\Scripts\activate          # Windows
```

Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

Or manually:

```bash
pip install httpx vaderSentiment tldextract rich beautifulsoup4 lxml brotli socksio
```

⚡ Auto-install: On first run, COMHUNT detects missing packages and attempts pip install automatically. If it fails, it retries with --break-system-packages for PEP 668 environments.

Step 4 — (Optional) Install Tor

Debian / Ubuntu:

```bash
sudo apt install tor
```

macOS:

```bash
brew install tor
```

Termux (Android):

```bash
pkg install tor
```

COMHUNT will auto-start tor with --SocksPort 9050 --ControlPort 9051 when --tor is used.

Step 5 — Verify

```bash
python3 main.py --help
```

You should see the COMHUNT banner and options.

---

🚀 Quick Start

Harvest YouTube comments for a channel (no API key required)

```bash
python3 main.py -p youtube -u @LinusTechTips -mp 5 -mc 100
```

Enrich with API key (higher rate limit + more comments)

```bash
export YOUTUBE_API_KEY="AIzaSy..."
python3 main.py -p youtube -u @LinusTechTips -mp 10 -mc 200 --prefer-api
```

Multi-platform investigation via Tor

```bash
python3 main.py -p reddit,github,bluesky -u "target_user" --tor -o report.json
```

Check a WordPress site for suspicious comments

```bash
python3 main.py -p wordpress -d example.com -mc 100 -o comments.csv
```

---

📘 Usage

Command-Line Interface

```
usage: main.py [-h] [-p PLATFORMS] [-u USER] [-d DOMAIN] [-mp MAX_POSTS]
               [-mc MAX_COMMENTS] [--tor] [--prefer-api] [-o OUTPUT]
               [--format {json,csv,sqlite}] [--no-cache] [--verbose]
               [--rate RATE] [--rotate-every N] [--keys PATH]

COMHUNT — OSINT Comment Harvester & Threat Intelligence Platform
```

Full Arguments

Flag Long Form Description Default
-p --platforms Comma-separated platforms youtube
-u --user Username / handle (leading @ stripped) —
-d --domain Domain (for WordPress/Blogger/Archive) —
-mp --max-posts Max posts/videos/threads to scan 10
-mc --max-comments Max comments per source 200
--tor — Route traffic through Tor SOCKS5 false
--prefer-api — Prefer API adapter over native scraper false
-o --output Output file path comhunt_<ts>.<ext>
--format — Output format: json, csv, sqlite json
--no-cache — Disable HTTP cache false
--rate — Requests per second per host 3.0
--rotate-every — Rotate Tor circuit every N requests 25
--keys — Path to key store JSON ~/.comhunt_keys.json
-v --verbose Verbose logging false

Examples

Example 1 — Investigate a Reddit user

```bash
python3 main.py \
  -p reddit \
  -u "spez" \
  -mp 20 \
  -mc 500 \
  --prefer-api \
  -o reddit_spez.json
```

Example 2 — Multi-platform brand monitoring

```bash
python3 main.py \
  -p youtube,tiktok,instagram,x,bluesky \
  -u "@brandname" \
  -mp 10 -mc 300 \
  --tor \
  -o brand_monitor.json
```

Example 3 — Threat actor tracking

```bash
python3 main.py \
  -p telegram,github,reddit \
  -u "suspicious_handle" \
  --prefer-api \
  -o threat_actor.json \
  --verbose
```

Example 4 — CSV export for SIEM ingestion

```bash
python3 main.py \
  -p youtube,reddit,github \
  -u "target_user" \
  --format csv \
  -o comhunt_results.csv
```

---

🔑 API Keys Configuration

COMHUNT supports two key sources: environment variables and a JSON key store.

Key Priority

1. Environment variables (highest)
2. JSON key store (~/.comhunt_keys.json or $COMHUNT_KEYS)
3. Unauthenticated (native scrapers, public APIs)

Option A — Environment Variables

```bash
export YOUTUBE_API_KEY="AIzaSy..."
export GOOGLE_API_KEY="..."
export GOOGLE_CX="..."
export BING_API_KEY="..."
export BRAVE_API_KEY="..."
export GITHUB_TOKEN="ghp_..."
export REDDIT_CLIENT_ID="..."
export REDDIT_CLIENT_SECRET="..."
export REDDIT_USER_AGENT="python:comhunt:v1.0 (by /u/yourhandle)"
export STACKEXCHANGE_KEY="..."
export MASTODON_TOKEN="..."
export BLUESKY_TOKEN="..."
export HACKERNEWS_KEY="..."
export DEVTO_API_KEY="..."
export SUBSTACK_TOKEN="..."
export STEAM_API_KEY="..."
export VIMEO_TOKEN="..."
export DAILYMOTION_KEY="..."
```

Option B — JSON Key Store

Create ~/.comhunt_keys.json:

```json
{
  "YOUTUBE_API_KEY": "AIzaSy...",
  "GITHUB_TOKEN": "ghp_...",
  "REDDIT_CLIENT_ID": "abc123",
  "REDDIT_CLIENT_SECRET": "xyz789",
  "REDDIT_USER_AGENT": "python:comhunt:v1.0 (by /u/yourhandle)",
  "STACKEXCHANGE_KEY": "U4DM...",
  "MASTODON_TOKEN": "aBcDeF...",
  "BLUESKY_TOKEN": "eyJhbGc...",
  "DEVTO_API_KEY": "abc123",
  "STEAM_API_KEY": "ABCDEF0123456789"
}
```

Then restrict permissions:

```bash
chmod 600 ~/.comhunt_keys.json
```

Or point to a custom path:

```bash
python3 main.py --keys /path/to/keys.json ...
```

How to Get Each API Key

<details>
<summary><b>🔴 YouTube Data API v3</b></summary>

1. Go to Google Cloud Console
2. Create a new project
3. Enable YouTube Data API v3
4. Go to Credentials → Create Credentials → API Key
5. Copy the key to YOUTUBE_API_KEY

Quota: 10,000 units/day free. search.list costs 100 units, commentThreads.list costs 1.

</details>

<details>
<summary><b>🟠 Reddit API</b></summary>

1. Go to reddit.com/prefs/apps
2. Click Create App
3. Choose type script
4. Name: comhunt, Redirect URI: http://localhost:8080
5. Copy client ID (under app name) → REDDIT_CLIENT_ID
6. Copy secret → REDDIT_CLIENT_SECRET
7. Set REDDIT_USER_AGENT to something like python:comhunt:v1.0 (by /u/yourhandle)

Quota: 100 QPM for OAuth.

</details>

<details>
<summary><b>⚫ GitHub API</b></summary>

1. Go to github.com/settings/tokens
2. Click Generate new token (classic)
3. Scope: public_repo (or no scopes for read-only public data)
4. Copy the token → GITHUB_TOKEN

Quota: 60/hr unauthenticated, 5,000/hr authenticated.

</details>

<details>
<summary><b>🔵 StackExchange API</b></summary>

1. Go to stackapps.com/apps/oauth/register
2. Register an app
3. Copy the Key → STACKEXCHANGE_KEY

Quota: 300/day without key, 10,000/day with key.

</details>

<details>
<summary><b>🟣 Mastodon</b></summary>

1. Log in to your Mastodon instance
2. Preferences → Development → New Application
3. Name: comhunt, Scopes: read
4. Copy Access Token → MASTODON_TOKEN

</details>

<details>
<summary><b>🔷 Bluesky</b></summary>

1. Use the AT Protocol CLI or
2. Log in at bsky.app, open DevTools → Application → Local Storage
3. Copy the accessJwt value → BLUESKY_TOKEN

Note: The public API (public.api.bsky.app) works without a token for most read operations.

</details>

<details>
<summary><b>🟢 Dev.to</b></summary>

1. Go to dev.to/settings/extensions
2. Scroll to DEV Community API Keys
3. Generate a key → DEVTO_API_KEY

</details>

<details>
<summary><b>🔵 Steam Web API</b></summary>

1. Go to steamcommunity.com/dev/apikey
2. Register a domain (any string works)
3. Copy the key → STEAM_API_KEY

</details>

<details>
<summary><b>🟡 Vimeo</b></summary>

1. Go to developer.vimeo.com/apps
2. Create an app
3. Generate a Personal Access Token with public scope → VIMEO_TOKEN

</details>

---

🧠 Threat Intelligence Engine

Every comment is scored through a multi-stage pipeline:

```
Raw Text
   │
   ├──▶ IOC Extraction ──────────▶ urls, domains, emails, ipv4,
   │                               btc, eth, phones, telegram, discord
   │
   ├──▶ Sentiment (VADER) ───────▶ compound, label
   │
   └──▶ Threat Scoring ──────────▶ score (0–100), level, hits
```

Scoring Algorithm (Pseudo)

```python
raw = 0
for category, keywords in SUSPICIOUS.items():
    matches = [k for k in keywords if k in text.lower()]
    if matches:
        raw += WEIGHTS[category] * len(matches)

if iocs.urls:                          raw += 2
if iocs.telegram or iocs.discord:      raw += 2
if iocs.btc or iocs.eth:               raw += 2
if sentiment.label == "negative":      raw += 1

score = min(100, raw * 5)
level = "high"   if score >= 60 else \
        "medium" if score >= 25 else "low"
```

Output Example

```json
{
  "comment_id": "Ugx...",
  "author": "suspicious_user",
  "text": "Send 0.1 BTC to 1A1zP1... and get 1 BTC back! DM me on telegram @crypto_giveaway",
  "sentiment": {"compound": 0.34, "label": "positive"},
  "iocs": {
    "urls": [],
    "domains": [],
    "emails": [],
    "ipv4": [],
    "btc": ["1A1zP1..."],
    "eth": [],
    "phones": [],
    "telegram": ["crypto_giveaway"],
    "discord": []
  },
  "threat": {
    "score": 70,
    "level": "high",
    "hits": {
      "financial": ["crypto", "bitcoin", "wallet"],
      "social_eng": ["dm me", "telegram"]
    }
  }
}
```

---

🔎 IOC Extraction

COMHUNT extracts the following indicators from every comment:

IOC Type Regex Pattern Post-Validation
URLs https?://[^\s"'<>]+ —
Domains Derived from URLs tldextract registered domain
Emails [a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,} —
IPv4 \b(?:\d{1,3}\.){3}\d{1,3}\b Octet range 0–255
BTC \b(bc1\|[13])[a-zA-HJ-NP-Z0-9]{25,62}\b —
ETH \b0x[a-fA-F0-9]{40}\b —
Phone (?<!\d)(?:\+?\d{1,3}[\s.-]?)?\(?\d{2,4}\)?[\s.-]?\d{3,4}[\s.-]?\d{3,4}(?!\d) —
Telegram (?:t\.me/\|@)([A-Za-z0-9_]{5,32}) —
Discord (?:discord\.gg/\|discord\.com/invite/)([A-Za-z0-9-]+) —

---

💬 Sentiment Analysis

Powered by VADER (Valence Aware Dictionary and sEntiment Reasoner), optimized for social media text:

· Compound score ranges [-1.0, +1.0]
· Positive if compound ≥ 0.05
· Negative if compound ≤ -0.05
· Neutral otherwise

Sentiment is used as a weak signal in threat scoring (+1 to negative text) but is preserved in output for analysts to filter/aggregate manually.

Aggregate Sentiment

COMHUNT prints a distribution summary at the end of every run:

```
Sentiment Distribution
  positive  ████████████████░░░░  42
  neutral   ██████████░░░░░░░░░░  27
  negative  ████████░░░░░░░░░░░░  21
```

---

📤 Output Formats

JSON (default)

Full-fidelity output with nested IOCs, sentiment, and threat metadata.

```bash
python3 main.py -p youtube -u @channel -o report.json
```

```json
{
  "tool": "COMHUNT",
  "author": "SYLHETYHACKVENGER (THE-ERROR808)",
  "timestamp": "2025-01-15T10:30:00Z",
  "query": {"platform": "youtube", "user": "@channel"},
  "stats": {
    "total": 187,
    "high_threat": 12,
    "medium_threat": 34,
    "low_threat": 141
  },
  "results": [ /* enriched comments */ ]
}
```

CSV (flat, SIEM-friendly)

```bash
python3 main.py -p reddit -u user --format csv -o results.csv
```

Columns: platform, comment_id, author, text, published_at, likes, sentiment_compound, sentiment_label, threat_score, threat_level, ioc_urls, ioc_domains, ioc_emails, ioc_ipv4, ioc_btc, ioc_eth, ioc_telegram, ioc_discord

SQLite (queryable)

```bash
python3 main.py -p github -u user --format sqlite -o results.db
```

Tables:

· comments — full enriched records
· iocs — normalized IOC table (type, value, comment_id)
· threats — threat scores and category hits

Query example:

```sql
SELECT author, text, threat_level
FROM comments
WHERE threat_level = 'high'
ORDER BY threat_score DESC;
```

---

⚙️ Advanced Configuration

Rate Limiting

Default: 3 requests/sec per host with burst of 6. Adjust with --rate:

```bash
python3 main.py -p tiktok -u user --rate 1.0     # slower, safer
python3 main.py -p reddit -u user --rate 5.0     # faster, riskier
```

The limiter uses a per-host token bucket — hammering YouTube won't starve Reddit.

Cache Control

HTTP cache is stored in .comhunt_cache.db (SQLite). Default TTL: 900 seconds.

```bash
# Disable cache for fresh data
python3 main.py -p youtube -u @channel --no-cache

# Clear cache manually
rm .comhunt_cache.db
```

UA Rotation

COMHUNT rotates through 23 realistic user agents by default:

· 5 × Chrome (Windows)
· 3 × Firefox (Windows)
· 2 × Edge (Windows)
· 2 × Safari (macOS)
· 3 × Chrome (macOS/Linux)
· 2 × Firefox (Linux)
· 2 × Safari (iPhone/iPad)
· 3 × Chrome (Android)
· 1 × Instagram app UA (mobile endpoints)
· 1 × generic mobile UA (TikTok/Facebook)

No configuration required — rotation is automatic per request.

Concurrency

· Max connections: 16
· Max keep-alive: 8
· Semaphore: 6 concurrent requests
· Timeout: 30s total, 12s connect

These are hardcoded for stability. To tune, modify HardClient.__aenter__ in main.py.

---

🧅 Tor Integration

Enabling Tor

```bash
python3 main.py -p tiktok -u @user --tor
```

COMHUNT will:

1. Probe 127.0.0.1:9050 — if Tor is already running, use it
2. Locate the tor binary (which tor)
3. Auto-install via pkg install tor (Termux) or apt install tor (Debian/Ubuntu)
4. Start Tor with --SocksPort 9050 --ControlPort 9051
5. Wait up to 15 seconds for the SOCKS proxy to become available
6. Route all HTTP traffic through socks5://127.0.0.1:9050
7. Rotate circuits every 25 requests (configurable via --rotate-every)

Manual Tor Control

If you want to pre-start Tor with custom config:

```bash
tor --SocksPort 9050 --ControlPort 9051 --DataDirectory /tmp/tor-data
```

Then run COMHUNT — it will detect the running instance automatically.

Circuit Rotation

Every --rotate-every N requests, COMHUNT sends SIGNAL NEWNYM to the Tor control port. This forces a new exit node, defeating IP-based rate limits.

```bash
python3 main.py -p instagram -u user --tor --rotate-every 10
```

Limitations

· Tor is slow (300–800 ms typical latency)
· Some platforms (Instagram, TikTok) block Tor exit nodes — expect more failures
· Facebook/Cloudflare-protected sites may return 403 regardless
· Not a substitute for proper proxies — use as last resort

---

🔧 Troubleshooting

<details>
<summary><b>❌ "ModuleNotFoundError: No module named 'httpx'"</b></summary>

Run:

```bash
pip install httpx vaderSentiment tldextract rich beautifulsoup4 lxml brotli socksio
```

Or rerun python3 main.py — COMHUNT will auto-install missing packages.

</details>

<details>
<summary><b>❌ "pip failed" on PEP 668 systems (Debian 12+, Kali 2024+)</b></summary>

Use a venv:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Or force-install:

```bash
pip install --break-system-packages httpx vaderSentiment ...
```

</details>

<details>
<summary><b>⚠️ "profile_api_403_or_missing" on Instagram</b></summary>

Instagram aggressively rate-limits unauthenticated access. Options:

1. Use a VPN or --tor (but IG often blocks Tor)
2. Wait 15+ minutes between runs
3. Pre-authenticate by setting cookies (manual — not supported out of the box)
4. Use --prefer-api if you have a Meta Graph API token (requires business account)

</details>

<details>
<summary><b>⚠️ "guest_token_unavailable" on X (Twitter)</b></summary>

X's guest token flow is fragile. Fixes:

1. Retry — the flow fails ~20% of the time
2. Clear cache: rm .comhunt_cache.db
3. Rotate UA/IP via --tor
4. Log in manually to a real X account, then use your session cookies (not supported natively)

</details>

<details>
<summary><b>⚠️ "login_wall" on Facebook</b></summary>

mbasic.facebook.com requires login for most content. Options:

1. Set FB_COOKIE env var (see below)
2. Use Facebook Graph API with a valid token (not natively supported)
3. Skip Facebook — many other platforms cover the same ground

Workaround for cookies (requires code modification):

```python
# In HardClient._headers(), add:
if os.environ.get("FB_COOKIE"):
    h["Cookie"] = os.environ["FB_COOKIE"]
```

Then:

```bash
export FB_COOKIE="c_user=...; xs=...; datr=..."
```

</details>

<details>
<summary><b>⚠️ Tor won't start</b></summary>

Check:

1. Is another instance running? ps aux | grep tor
2. Is port 9050 in use? lsof -i :9050
3. Are you on a restricted network (corporate, school)? Tor may be blocked
4. Check Tor logs: sudo journalctl -u tor (systemd) or /var/log/tor/notices.log

Manual start for debugging:

```bash
tor --SocksPort 9050 --ControlPort 9051 --Log "notice stdout"
```

</details>

<details>
<summary><b>⚠️ "429 Too Many Requests"</b></summary>

Lower the rate:

```bash
python3 main.py ... --rate 1.0
```

Or use Tor:

```bash
python3 main.py ... --tor --rotate-every 5
```

Or wait 15–60 minutes.

</details>

<details>
<summary><b>⚠️ SQLite cache corruption</b></summary>

```bash
rm .comhunt_cache.db
```

COMHUNT will recreate it on next run.

</details>

<details>
<summary><b>⚠️ SSL verification failures on some platforms</b></summary>

This is expected on self-signed / misconfigured sites. COMHUNT uses httpx defaults (verification ON). If you need to disable for a specific platform, edit the adapter to pass verify=False — but understand the security implications first.

</details>

---

⚖️ Legal Disclaimer

⚠️ FOR AUTHORIZED SECURITY RESEARCH, OSINT INVESTIGATIONS, AND EDUCATIONAL PURPOSES ONLY.

By using COMHUNT, you agree that:

1. You will only scrape public data that is accessible without authentication.
2. You will comply with the Terms of Service of every platform you query.
3. You will respect robots.txt and rate limits.
4. You will not use COMHUNT to stalk, harass, dox, or harm individuals.
5. You will not use COMHUNT for spam, credential harvesting, or any illegal activity.
6. You accept full responsibility for how you use this tool and any consequences thereof.

COMHUNT is provided AS-IS with no warranty. The author is not responsible for misuse, bans, legal action, or any damages resulting from use of this tool.

Compliance checklist before every run:

☐ Do I have authorization to investigate this target?
☐ Is the target a public figure, brand, or organization (not a private individual)?
☐ Am I complying with the platform's ToS?
☐ Am I respecting rate limits?
☐ Am I using this data for legitimate security/investigative purposes?

If you can't check all five — do not run COMHUNT against that target.

Platform ToS Quick Reference

Platform Scraping Policy Notes
YouTube ⚠️ ToS prohibits Use Data API v3 for compliance
Reddit ⚠️ ToS prohibits Use OAuth API for compliance
X (Twitter) ❌ ToS prohibits API access restricted; expensive
Instagram ❌ ToS prohibits Meta actively enforces
TikTok ❌ ToS prohibits Aggressive enforcement
GitHub ✅ API encouraged Use GITHUB_TOKEN for compliance
Mastodon ✅ Public APIs Instance policies vary
Bluesky ✅ Public APIs Federated and open
HackerNews ✅ Public APIs Fully open
StackExchange ✅ API encouraged Use key for higher quota

Bottom line: For production-grade compliance, prefer API adapters with valid keys over native scrapers. Native scrapers exist for OSINT research where API access isn't available, and are provided solely as a research tool.

---

🤝 Contributing

Contributions are welcome! To add a new platform:

1. Fork the repo
2. Create a new class in main.py extending APIAdapter or following the *Native pattern
3. Implement scrape(self, handle, mp=10, mc=200) returning:
   ```python
   {
       "platform": "yourplatform",
       "available": True,
       "username": handle,
       "posts_scanned": N,
       "comments": [ {comment_id, author, text, published_at, ...}, ... ]
   }
   ```
4. Register in APIInterrogator.adapters (for API) or the NATIVE_MAP (for native)
5. Test against a public account:
   ```bash
   python3 main.py -p yourplatform -u somepublicuser -mp 2 -mc 20
   ```
6. Open a PR with a 2-line description of the platform's API quirks

Code Style

· Follow PEP 8
· Use type hints where practical
· Prefer async for all I/O
· Use self.c.fetch() — never call httpx directly
· Never bypass _is_boilerplate() — it keeps output clean
· Always return structured dicts — never raw HTML

Reporting Bugs

Include:

1. Command line used
2. Full traceback (--verbose)
3. Platform and handle (redact if sensitive)
4. Expected vs actual behavior
5. Python version (python3 --version)

---

📄 License

MIT License — see LICENSE for full text.

```
Copyright (c) 2025 SYLHETYHACKVENGER (THE-ERROR808)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

🙏 Acknowledgments

· httpx — async HTTP client
· VADER Sentiment — social-media NLP
· tldextract — accurate domain parsing
· Rich — beautiful terminal output
· BeautifulSoup — HTML parsing
· Tor Project — anonymized routing

---

<div align="center">

Built with 🖤 by SYLHETYHACKVENGER (THE-ERROR808)

"Information wants to be free — but intelligence wants to be analyzed."

⭐ Star this repo if COMHUNT helped your investigation ⭐

</div>
