# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-19 05:25 UTC · **Health:** ⚠️ 21 checks passed, **1 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 252 | 160,596 |
| New since the previous run | 1 | 8,631 |
| Added in the last 24 hours | 3 | 8,626 |
| Added in the last 7 days | 252 | 44,189 |
| Online right now | – | 136,889 (85%) |
| Period the export covers | 96.8 h | 30.7 days |
| Newest entry | 12.1 h ago | 0 min ago |

_URL data refreshed 2026-12-18 17:44 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 76 | ▲ +2 | `▁█▁▁▁▁▁` | 12-14 16:30 | 95% | ZStealer |
| 2 | **DarkComet** | 51 | 🆕 new | `▁▁▁▁█▁▁` | 12-17 16:28 | 95% | Breut, Fynloski, klovbot |
| 3 | **AsyncRAT** | 17 | ▲ +12 | `▁▁▆▁█▂▁` | 12-15 15:34 | 94% | – |
| 4 | **GCleaner** | 14 | 🆕 new | `▁▂▁▁█▁▁` | 12-14 16:30 | 95% | – |
| 5 | **DanaBot** | 10 | 🆕 new | `▁▁█▁▁▁▁` | 12-15 15:34 | 95% | DanaTools |
| 6 | **Coinminer** | 5 | ▼ -71 | `▁██▁▅▁▁` | 12-14 16:31 | 95% | – |
| 7 | **Formbook** | 5 | ▲ +3 | `▁▁▆▁█▁▁` | 12-15 15:34 | 95% | win.xloader |
| 8 | **Stealc** | 5 | ▲ +2 | `▁▁█▁▁▁▁` | 12-15 15:34 | 95% | – |
| 9 | **Vidar** | 5 | ▼ -6 | `▁▆█▁▁▁▁` | 12-14 16:31 | 95% | – |
| 10 | **Amadey** | 4 | 🆕 new | `▁▁█▁▁▁▁` | 12-15 15:34 | 95% | – |
**New hashes per day, last 14 days:** `█▁▃▂▅▇▁▁█▆▁▇▁▁` (today 0, busiest day 95).

**Threat types:** payload 252  
**Reporter confidence in the latest export:** 75–100% (average 95%)  
**Tags (7 d):** rat 2, APT 1, DGA 1, HeraldWerewolf 1, lnk 1, Telegram 1, Telemancon 1, TMCShell 1  

_Archive: 4,087 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▂██▆▄▂▁▁▄▂▃▃▃▃` (last 24 h: 8,626, last 7 d: 44,189).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 129,792 | 129,096 |
| `DEVPOPPER` | 120,879 | 120,383 |
| `js` | 119,991 | 119,416 |
| `TxDataHiding` | 92,593 | 92,236 |
| `VSCode` | 34,537 | 34,377 |
| `Mozi` | 10,588 | – |
| `py` | 6,667 | 6,659 |
| `mirai` | 6,314 | – |

_4,809 URLs (3%) carry no tag and are not counted above._

**Fastest growing this week:** `py` 5,420 (▲ +4173), `DEVBOX` 2,077 (▲ +1964), `SalatStealer` 1,449 (▲ +1254), `exe` 721 (▲ +456), `ua-wget` 683 (▲ +260), `SmartLoader` 269 (▲ +126)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 82,844, `DEVPOPPER + github + js + VSCode` 24,884, `DEVPOPPER + github + py + TxDataHiding` 6,667, `Mozi` 5,359, `github + js + VSCode` 3,583

**Where it is hosted:** 14% of URLs sit on a bare IP address; 7,465 different hosts, 1,050 serving malware right now.  
**Abused platforms:** 84% of URLs sit on shared platforms: GitHub 133,836, Dropbox 134, GitLab 112, Google Drive 93, Discord 83, Cloudflare R2 55  
**File types:** (none) 72,945, ttf 19,522, js 18,031, woff2 12,034, mjs 8,590, py 6,688, sh 5,144, exe 3,516  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,133 | 5,656 |
| New since the previous run | 75 | 293 |
| First reported, last 24 h | 223 | 739 |
| First reported, last 7 days | 2,629 | 5,227 |
| …of them command-and-control | 1,385 | 5,145 |
| …delivery and other | 1,244 | 82 |


**Domains, top families (7 days):** IClickFix 535, AsyncRAT 479, Unknown malware 385, ClearFake 348, Vidar 313  
**Domains, top command-and-control families:** AsyncRAT 479, Vidar 310, Unknown malware 277, XMRIG 50, Agent Tesla 31  

**IP addresses, top families (7 days):** Unknown malware 4,325, Mirai 115, VShell 91, Sliver 86, Quasar RAT 49  
**IP addresses, top command-and-control families:** Unknown malware 4,311, VShell 91, Sliver 86, Mirai 67, Quasar RAT 49  
**Most reported ports:** 443 (1,694), 8787 (1,124), 80 (529), 8080 (243), 8443 (236), 9119 (153), 9999 (127), 2096 (121)  

**Also serving malware in URLhaus:** 192 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6719 KB in 13.9 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 252 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 252 rows (last time 251) |
| ✅ | `threatfox: freshness` | newest hash is 12.1 h old |
| ✅ | `threatfox: freshness` | export file is 1.1 h old |
| ⚠️ | `threatfox: new items` | 1 new far below the recent average of 33 |
| ✅ | `urlhaus: refresh` | not due: refreshed 2026-12-18 17:44 UTC (once a day) |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2133 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2133 rows (last time 2113) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.3 h old |
| ✅ | `threatfox domains: freshness` | export file is 1.1 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 6800 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 5656 rows (last time 5880) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.1 h old |
| ✅ | `threatfox ips: freshness` | export file is 1.1 h old |
| ✅ | `output safety` | 12 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
