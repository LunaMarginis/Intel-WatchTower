# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-11-30 08:38 UTC · **Health:** ⚠️ 21 checks passed, **1 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 565 | 35,514 |
| New since the previous run | 0 | 1,908 |
| Added in the last 24 hours | 89 | 708 |
| Added in the last 7 days | 565 | 6,710 |
| Online right now | – | 16,782 (47%) |
| Period the export covers | 143.0 h | 30.8 days |
| Newest entry | 18.2 h ago | 0 min ago |

_URL data refreshed 2026-11-29 20:39 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 248 | ▲ +135 | `█▆▁▅▅▁▁` | 11-24 17:36 | 95% | ZStealer |
| 2 | **Raven Stealer** | 44 | ▼ -41 | `▃▅█▁▃▁▁` | 11-23 15:30 | 95% | – |
| 3 | **Vidar** | 29 | ▲ +11 | `▁█▃▂▁▆▁` | 11-23 15:30 | 95% | – |
| 4 | **Coinminer** | 24 | ▲ +19 | `▁▁▁▁▂█▁` | 11-23 15:30 | 95% | – |
| 5 | **Formbook** | 22 | ▲ +4 | `▂▂█▂▁▁▁` | 11-23 15:29 | 95% | win.xloader |
| 6 | **Agent Tesla** | 21 | ▲ +5 | `▁▁█▁▁▁▁` | 11-23 15:29 | 95% | AgenTesla, AgentTesla, Negasteal |
| 7 | **SalatStealer** | 19 | ▲ +8 | `▁▁▁▁▂█▁` | 11-23 15:30 | 95% | – |
| 8 | **NjRAT** | 18 | ▼ -6 | `▁▁█▃▂▅▁` | 11-23 15:30 | 95% | Bladabindi, Lime-Worm |
| 9 | **WannaCryptor** | 17 | ▲ +6 | `▁▂▆▁█▅▁` | 11-25 17:36 | 95% | Wana Decrypt0r, WannaCry, WannaCrypt |
| 10 | **Quasar RAT** | 12 | ▲ +11 | `▁▁▂▁▁█▁` | 11-26 18:39 | 95% | CinaRAT, QuasarRAT, Yggdrasil |
**New hashes per day, last 14 days:** `▄▄▃▁█▁█▆▅▅▃▄▅▁` (today 0, busiest day 155).

**Threat types:** payload 565  
**Reporter confidence in the latest export:** 95–95% (average 95%)  

_Archive: 3,188 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▃▃▆▅▄▆▄▃▃▃▃▅█▃` (last 24 h: 708, last 7 d: 6,710).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 16,508 | 12,714 |
| `SalatStealer` | 9,536 | 7,062 |
| `zapret` | 8,030 | 5,843 |
| `Mozi` | 5,725 | – |
| `mirai` | 5,218 | – |
| `elf` | 4,021 | – |
| `zip` | 3,432 | 2,251 |
| `exe` | 2,882 | 1,804 |

_2,971 URLs (8%) carry no tag and are not counted above._

**Fastest growing this week:** `heyiwei` 1,242 (🆕 new), `botnetdomain` 1,156 (▲ +1151), `SmartLoader` 707 (▲ +631), `zip` 794 (▲ +609), `mirai` 1,544 (▲ +546), `luajit` 379 (🆕 new)

**Most common tag combinations:** `github + SalatStealer + zapret` 5,937, `Mozi` 3,451, `mirai` 2,749, `exe + github + SalatStealer` 2,681, `DEVPOPPER + github + js + TxDataHiding + VSCode` 1,606

**Where it is hosted:** 43% of URLs sit on a bare IP address; 6,688 different hosts, 809 serving malware right now.  
**Abused platforms:** 49% of URLs sit on shared platforms: GitHub 16,456, Discord 242, Google Drive 113, Dropbox 108, GitLab 107, Cloudflare Workers 60  
**File types:** (none) 10,925, bat 5,631, zip 5,328, sh 4,451, exe 3,048, woff2 1,807, rar 767, bin 354  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,262 | 8,502 |
| New since the previous run | 69 | 178 |
| First reported, last 24 h | 125 | 381 |
| First reported, last 7 days | 2,262 | 8,006 |
| …of them command-and-control | 561 | 7,938 |
| …delivery and other | 1,701 | 68 |


**Domains, top families (7 days):** ClearFake 761, IClickFix 496, Unknown Loader 267, Vidar 226, Unknown malware 150  
**Domains, top command-and-control families:** Vidar 226, Unknown malware 98, WARDENStealer 93, Unknown Stealer 35, Unknown RAT 19  

**IP addresses, top families (7 days):** Unknown malware 7,419, Cobalt Strike 65, VShell 61, Sliver 59, Mirai 56  
**IP addresses, top command-and-control families:** Unknown malware 7,402, Cobalt Strike 65, VShell 61, Sliver 59, PureRAT 41  
**Most reported ports:** 8787 (3,231), 443 (1,678), 8080 (642), 80 (418), 8443 (369), 3000 (344), 8444 (258), 8666 (237)  

**Also serving malware in URLhaus:** 100 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 5527 KB in 1.5 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 565 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 565 rows (last time 650) |
| ✅ | `threatfox: freshness` | newest hash is 18.2 h old |
| ✅ | `threatfox: freshness` | export file is 1.1 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 54 |
| ✅ | `urlhaus: refresh` | not due: refreshed 2026-11-29 20:39 UTC (once a day) |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2264 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2262 rows (last time 2282) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.5 h old |
| ✅ | `threatfox domains: freshness` | export file is 1.1 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 10054 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 8502 rows (last time 8377) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.6 h old |
| ✅ | `threatfox ips: freshness` | export file is 1.1 h old |
| ✅ | `output safety` | 11 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
