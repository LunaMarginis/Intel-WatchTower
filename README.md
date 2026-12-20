# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-20 05:15 UTC · **Health:** ⚠️ 20 checks passed, **2 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 252 | 166,848 |
| New since the previous run | 0 | 7,664 |
| Added in the last 24 hours | 0 | 8,407 |
| Added in the last 7 days | 252 | 50,524 |
| Online right now | – | 143,113 (86%) |
| Period the export covers | 96.8 h | 30.7 days |
| Newest entry | 36.0 h ago | 0 min ago |

_URL data refreshed 2026-12-19 17:10 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 76 | ▲ +3 | `█▁▁▁▁▁▁` | 12-14 16:30 | 95% | ZStealer |
| 2 | **DarkComet** | 51 | 🆕 new | `▁▁▁█▁▁▁` | 12-17 16:28 | 95% | Breut, Fynloski, klovbot |
| 3 | **AsyncRAT** | 17 | ▲ +13 | `▁▆▁█▂▁▁` | 12-15 15:34 | 94% | – |
| 4 | **GCleaner** | 14 | 🆕 new | `▂▁▁█▁▁▁` | 12-14 16:30 | 95% | – |
| 5 | **DanaBot** | 10 | 🆕 new | `▁█▁▁▁▁▁` | 12-15 15:34 | 95% | DanaTools |
| 6 | **Coinminer** | 5 | ▼ -60 | `██▁▅▁▁▁` | 12-14 16:31 | 95% | – |
| 7 | **Formbook** | 5 | ▲ +3 | `▁▆▁█▁▁▁` | 12-15 15:34 | 95% | win.xloader |
| 8 | **Stealc** | 5 | ▲ +2 | `▁█▁▁▁▁▁` | 12-15 15:34 | 95% | – |
| 9 | **Vidar** | 5 | ▼ -2 | `▆█▁▁▁▁▁` | 12-14 16:31 | 95% | – |
| 10 | **Amadey** | 4 | 🆕 new | `▁█▁▁▁▁▁` | 12-15 15:34 | 95% | – |
**New hashes per day, last 14 days:** `▁▃▂▆▇▁▁█▆▁█▁▁▁` (today 0, busiest day 93).

**Threat types:** payload 252  
**Reporter confidence in the latest export:** 75–100% (average 95%)  
**Tags (7 d):** rat 2, APT 1, DGA 1, HeraldWerewolf 1, lnk 1, Telegram 1, Telemancon 1, TMCShell 1  

_Archive: 4,087 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `██▆▄▂▁▁▄▂▃▃▃▄▂` (last 24 h: 8,407, last 7 d: 50,524).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 135,845 | 135,152 |
| `DEVPOPPER` | 126,942 | 126,447 |
| `js` | 126,005 | 125,430 |
| `TxDataHiding` | 96,617 | 96,261 |
| `VSCode` | 36,166 | 36,007 |
| `Mozi` | 10,659 | – |
| `py` | 6,798 | 6,790 |
| `mirai` | 6,245 | – |

_4,720 URLs (3%) carry no tag and are not counted above._

**Fastest growing this week:** `PolinRider` 5,344 (🆕 new), `py` 5,551 (▲ +4304), `SalatStealer` 1,452 (▲ +1258), `DEVBOX` 1,712 (▲ +1240), `SmartLoader` 942 (▲ +809), `exe` 740 (▲ +517)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 83,476, `DEVPOPPER + github + js + VSCode` 25,203, `DEVPOPPER + github + py + TxDataHiding` 6,700, `Mozi` 5,502, `github + js + VSCode` 3,583

**Where it is hosted:** 14% of URLs sit on a bare IP address; 7,499 different hosts, 1,082 serving malware right now.  
**Abused platforms:** 84% of URLs sit on shared platforms: GitHub 140,186, Dropbox 134, GitLab 106, Discord 77, Google Drive 72, Cloudflare R2 53  
**File types:** (none) 75,455, js 20,668, ttf 19,591, woff2 11,786, mjs 9,251, py 6,819, sh 5,184, zip 3,890  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,274 | 6,120 |
| New since the previous run | 72 | 293 |
| First reported, last 24 h | 187 | 538 |
| First reported, last 7 days | 2,765 | 5,670 |
| …of them command-and-control | 1,380 | 5,581 |
| …delivery and other | 1,385 | 89 |


**Domains, top families (7 days):** IClickFix 535, AsyncRAT 474, Unknown malware 444, ClearFake 377, Vidar 317  
**Domains, top command-and-control families:** AsyncRAT 474, Vidar 314, Unknown malware 281, XMRIG 51, Agent Tesla 31  

**IP addresses, top families (7 days):** Unknown malware 4,751, Mirai 119, VShell 99, Sliver 89, Quasar RAT 50  
**IP addresses, top command-and-control families:** Unknown malware 4,737, VShell 99, Sliver 89, Mirai 60, Quasar RAT 50  
**Most reported ports:** 443 (2,046), 8787 (1,143), 80 (567), 8080 (254), 8443 (241), 9119 (143), 9999 (137), 2096 (114)  

**Also serving malware in URLhaus:** 227 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6772 KB in 13.9 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 252 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 252 rows (last time 252) |
| ⚠️ | `threatfox: freshness` | newest hash is 36.0 h old |
| ✅ | `threatfox: freshness` | export file is 0.6 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 21 |
| ✅ | `urlhaus: refresh` | not due: refreshed 2026-12-19 17:10 UTC (once a day) |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2274 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2274 rows (last time 2251) |
| ✅ | `threatfox domains: freshness` | newest entry is 0.6 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.6 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 7438 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 6120 rows (last time 5992) |
| ✅ | `threatfox ips: freshness` | newest entry is 0.9 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.6 h old |
| ✅ | `output safety` | 11 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
