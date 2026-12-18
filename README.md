# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-18 05:34 UTC · **Health:** ⚠️ 21 checks passed, **1 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 249 | 152,649 |
| New since the previous run | 0 | 5,009 |
| Added in the last 24 hours | 87 | 5,681 |
| Added in the last 7 days | 249 | 36,346 |
| Online right now | – | 128,953 (84%) |
| Period the export covers | 72.0 h | 30.7 days |
| Newest entry | 13.1 h ago | 0 min ago |

_URL data refreshed 2026-12-17 17:57 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 76 | ▲ +2 | `▁▁█▁▁▁▁` | 12-14 16:30 | 95% | ZStealer |
| 2 | **DarkComet** | 51 | 🆕 new | `▁▁▁▁▁█▁` | 12-17 16:28 | 95% | Breut, Fynloski, klovbot |
| 3 | **AsyncRAT** | 16 | ▲ +11 | `▁▁▁▆▁█▁` | 12-15 15:34 | 95% | – |
| 4 | **GCleaner** | 14 | 🆕 new | `▁▁▂▁▁█▁` | 12-14 16:30 | 95% | – |
| 5 | **DanaBot** | 10 | 🆕 new | `▁▁▁█▁▁▁` | 12-15 15:34 | 95% | DanaTools |
| 6 | **Coinminer** | 5 | ▼ -71 | `▁▁██▁▅▁` | 12-14 16:31 | 95% | – |
| 7 | **Formbook** | 5 | ▲ +3 | `▁▁▁▆▁█▁` | 12-15 15:34 | 95% | win.xloader |
| 8 | **Stealc** | 5 | ▲ +2 | `▁▁▁█▁▁▁` | 12-15 15:34 | 95% | – |
| 9 | **Vidar** | 5 | ▼ -6 | `▁▁▆█▁▁▁` | 12-14 16:31 | 95% | – |
| 10 | **Amadey** | 4 | 🆕 new | `▁▁▁█▁▁▁` | 12-15 15:34 | 95% | – |
**New hashes per day, last 14 days:** `▆█▁▃▂▅▇▁▁█▆▁▇▁` (today 0, busiest day 95).

**Threat types:** payload 249  
**Reporter confidence in the latest export:** 75–100% (average 95%)  
**Tags (7 d):** rat 1, APT 1, DGA 1, HeraldWerewolf 1, lnk 1, Telegram 1, Telemancon 1, TMCShell 1  

_Archive: 4,084 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▂▂██▆▄▂▁▁▄▂▃▃▂` (last 24 h: 5,681, last 7 d: 36,346).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 123,627 | 122,930 |
| `DEVPOPPER` | 113,071 | 112,574 |
| `js` | 112,729 | 112,156 |
| `TxDataHiding` | 88,087 | 87,729 |
| `VSCode` | 32,793 | 32,632 |
| `Mozi` | 10,550 | – |
| `mirai` | 6,268 | – |
| `py` | 6,176 | 6,168 |

_4,736 URLs (3%) carry no tag and are not counted above._

**Fastest growing this week:** `py` 4,929 (▲ +3682), `DEVBOX` 2,126 (▲ +2062), `SalatStealer` 1,448 (▲ +1249), `exe` 703 (▲ +418), `ua-wget` 550 (▲ +136), `TAJAPPS` 95 (🆕 new)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 78,795, `DEVPOPPER + github + js + VSCode` 23,067, `DEVPOPPER + github + py + TxDataHiding` 6,176, `Mozi` 5,272, `github + js + VSCode` 3,583

**Where it is hosted:** 15% of URLs sit on a bare IP address; 7,428 different hosts, 1,017 serving malware right now.  
**Abused platforms:** 83% of URLs sit on shared platforms: GitHub 126,186, Dropbox 140, GitLab 119, Google Drive 96, Discord 91, Cloudflare R2 57  
**File types:** (none) 69,889, ttf 19,140, js 15,200, woff2 11,712, mjs 7,865, py 6,197, sh 5,117, exe 3,550  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,490 | 5,578 |
| New since the previous run | 637 | 194 |
| First reported, last 24 h | 1,186 | 680 |
| First reported, last 7 days | 2,493 | 5,154 |
| …of them command-and-control | 1,287 | 5,092 |
| …delivery and other | 1,206 | 62 |


**Domains, top families (7 days):** IClickFix 535, AsyncRAT 481, Unknown malware 365, ClearFake 330, Vidar 305  
**Domains, top command-and-control families:** AsyncRAT 481, Vidar 303, Unknown malware 265, Agent Tesla 31, WARDENStealer 23  

**IP addresses, top families (7 days):** Unknown malware 4,079, Cobalt Strike 187, VShell 132, Sliver 106, Mirai 104  
**IP addresses, top command-and-control families:** Unknown malware 4,066, Cobalt Strike 187, VShell 132, Sliver 106, Potassium 65  
**Most reported ports:** 443 (1,400), 8787 (1,134), 80 (586), 8080 (251), 8443 (251), 9119 (220), 2096 (121), 9999 (91)  

**Also serving malware in URLhaus:** 159 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6670 KB in 10.1 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 249 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 249 rows (last time 331) |
| ✅ | `threatfox: freshness` | newest hash is 13.1 h old |
| ✅ | `threatfox: freshness` | export file is 1.0 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 35 |
| ✅ | `urlhaus: refresh` | not due: refreshed 2026-12-17 17:57 UTC (once a day) |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2490 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2490 rows (last time 1894) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.2 h old |
| ✅ | `threatfox domains: freshness` | export file is 1.0 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 6511 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 5578 rows (last time 5988) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.1 h old |
| ✅ | `threatfox ips: freshness` | export file is 1.0 h old |
| ✅ | `output safety` | 11 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
