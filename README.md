# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-17 06:04 UTC · **Health:** ⚠️ 20 checks passed, **2 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 244 | 148,174 |
| New since the previous run | 0 | 11,145 |
| Added in the last 24 hours | 0 | 7,542 |
| Added in the last 7 days | 244 | 37,593 |
| Online right now | – | 124,600 (84%) |
| Period the export covers | 111.1 h | 30.9 days |
| Newest entry | 38.5 h ago | 0 min ago |

_URL data refreshed 2026-12-16 21:12 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 133 | ▲ +116 | `▆▁▁█▁▁▁` | 12-11 00:31 | 95% | ZStealer |
| 2 | **DanaBot** | 10 | 🆕 new | `▁▁▁▁█▁▁` | 12-15 15:34 | 95% | DanaTools |
| 3 | **AsyncRAT** | 9 | ▲ +5 | `▃▁▁▁█▁▁` | 12-11 00:31 | 95% | – |
| 4 | **Coinminer** | 7 | ▼ -67 | `█▁▁▆▆▁▁` | 12-11 00:31 | 95% | – |
| 5 | **Vidar** | 6 | ▼ -7 | `▃▁▁▆█▁▁` | 12-11 00:32 | 95% | – |
| 6 | **NjRAT** | 5 | ▼ -8 | `█▁▁▁▁▁▁` | 12-11 00:31 | 95% | Bladabindi, Lime-Worm |
| 7 | **Stealc** | 5 | ▲ +2 | `▁▁▁▁█▁▁` | 12-15 15:34 | 95% | – |
| 8 | **Agent Tesla** | 4 | ▼ -2 | `▃▁▁▁█▁▁` | 12-11 00:31 | 95% | AgenTesla, AgentTesla, Negasteal |
| 9 | **Amadey** | 4 | 🆕 new | `▁▁▁▁█▁▁` | 12-15 15:34 | 95% | – |
| 10 | **Luca Stealer** | 4 | 🆕 new | `▁▁▁▁█▁▁` | 12-15 15:34 | 95% | – |
**New hashes per day, last 14 days:** `▁▆█▁▃▂▅▇▁▁█▆▁▁` (today 0, busiest day 95).

**Threat types:** payload 244  
**Reporter confidence in the latest export:** 75–100% (average 95%)  
**Tags (7 d):** rat 1, APT 1, DGA 1, HeraldWerewolf 1, lnk 1, Telegram 1, Telemancon 1, TMCShell 1  

_Archive: 3,997 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▁▂▂██▆▄▂▁▁▄▂▃▃` (last 24 h: 7,542, last 7 d: 37,593).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 120,357 | 119,643 |
| `js` | 108,830 | 108,259 |
| `DEVPOPPER` | 108,760 | 108,265 |
| `TxDataHiding` | 85,581 | 85,223 |
| `VSCode` | 31,914 | 31,755 |
| `Mozi` | 10,565 | – |
| `mirai` | 6,335 | – |
| `py` | 5,691 | 5,683 |

_4,674 URLs (3%) carry no tag and are not counted above._

**Fastest growing this week:** `py` 5,691 (🆕 new), `DEVBOX` 1,967 (▲ +1903), `SalatStealer` 1,446 (▲ +1247), `exe` 707 (▲ +426), `ua-wget` 548 (▲ +127), `SmartLoader` 340 (▲ +100)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 76,803, `DEVPOPPER + github + js + VSCode` 22,376, `DEVPOPPER + github + py + TxDataHiding` 5,691, `Mozi` 5,185, `github + js + VSCode` 3,583

**Where it is hosted:** 15% of URLs sit on a bare IP address; 7,420 different hosts, 1,018 serving malware right now.  
**Abused platforms:** 83% of URLs sit on shared platforms: GitHub 121,802, Dropbox 141, GitLab 109, Discord 101, Google Drive 96, Cloudflare R2 57  
**File types:** (none) 68,196, ttf 18,671, js 14,500, woff2 11,311, mjs 7,636, py 5,710, sh 5,107, exe 3,602  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 1,406 | 6,215 |
| New since the previous run | 54 | 393 |
| First reported, last 24 h | 255 | 991 |
| First reported, last 7 days | 1,408 | 5,455 |
| …of them command-and-control | 765 | 5,397 |
| …delivery and other | 643 | 58 |


**Domains, top families (7 days):** Unknown malware 355, Vidar 303, ClearFake 296, StrelaStealer 131, IClickFix 39  
**Domains, top command-and-control families:** Vidar 303, Unknown malware 266, WARDENStealer 23, AsyncRAT 17, Coinminer 16  

**IP addresses, top families (7 days):** Unknown malware 4,342, Cobalt Strike 193, VShell 135, Sliver 119, Mirai 101  
**IP addresses, top command-and-control families:** Unknown malware 4,331, Cobalt Strike 193, VShell 135, Sliver 119, Potassium 80  
**Most reported ports:** 443 (1,367), 8787 (1,226), 80 (701), 9119 (332), 8443 (265), 8080 (252), 2096 (119), 31337 (73)  

**Also serving malware in URLhaus:** 154 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6577 KB in 15.5 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 244 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 244 rows (last time 305) |
| ⚠️ | `threatfox: freshness` | newest hash is 38.5 h old |
| ✅ | `threatfox: freshness` | export file is 0.5 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 28 |
| ✅ | `urlhaus: refresh` | not due: refreshed 2026-12-16 21:12 UTC (once a day) |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 1406 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 1406 rows (last time 1384) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.0 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.5 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 7276 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 6215 rows (last time 6264) |
| ✅ | `threatfox ips: freshness` | newest entry is 0.5 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.5 h old |
| ✅ | `output safety` | 11 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
