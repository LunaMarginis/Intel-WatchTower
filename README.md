# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-19 17:10 UTC · **Health:** ⚠️ 28 checks passed, **1 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 252 | 166,848 |
| New since the previous run | 0 | 7,664 |
| Added in the last 24 hours | 1 | 8,407 |
| Added in the last 7 days | 252 | 50,524 |
| Online right now | – | 143,113 (86%) |
| Period the export covers | 96.8 h | 30.7 days |
| Newest entry | 23.9 h ago | 0 min ago |

_URL data refreshed 2026-12-19 17:10 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 76 | ▲ +3 | `▁█▁▁▁▁▁` | 12-14 16:30 | 95% | ZStealer |
| 2 | **DarkComet** | 51 | 🆕 new | `▁▁▁▁█▁▁` | 12-17 16:28 | 95% | Breut, Fynloski, klovbot |
| 3 | **AsyncRAT** | 17 | ▲ +13 | `▁▁▆▁█▂▁` | 12-15 15:34 | 94% | – |
| 4 | **GCleaner** | 14 | 🆕 new | `▁▂▁▁█▁▁` | 12-14 16:30 | 95% | – |
| 5 | **DanaBot** | 10 | 🆕 new | `▁▁█▁▁▁▁` | 12-15 15:34 | 95% | DanaTools |
| 6 | **Coinminer** | 5 | ▼ -60 | `▁██▁▅▁▁` | 12-14 16:31 | 95% | – |
| 7 | **Formbook** | 5 | ▲ +3 | `▁▁▆▁█▁▁` | 12-15 15:34 | 95% | win.xloader |
| 8 | **Stealc** | 5 | ▲ +2 | `▁▁█▁▁▁▁` | 12-15 15:34 | 95% | – |
| 9 | **Vidar** | 5 | ▼ -2 | `▁▆█▁▁▁▁` | 12-14 16:31 | 95% | – |
| 10 | **Amadey** | 4 | 🆕 new | `▁▁█▁▁▁▁` | 12-15 15:34 | 95% | – |
**New hashes per day, last 14 days:** `█▁▃▂▅▇▁▁█▆▁▇▁▁` (today 0, busiest day 95).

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
| In the latest export | 2,251 | 5,992 |
| New since the previous run | 209 | 499 |
| First reported, last 24 h | 280 | 787 |
| First reported, last 7 days | 2,742 | 5,556 |
| …of them command-and-control | 1,382 | 5,467 |
| …delivery and other | 1,360 | 89 |


**Domains, top families (7 days):** IClickFix 535, AsyncRAT 474, Unknown malware 420, ClearFake 365, Vidar 316  
**Domains, top command-and-control families:** AsyncRAT 474, Vidar 313, Unknown malware 279, XMRIG 51, WARDENStealer 31  

**IP addresses, top families (7 days):** Unknown malware 4,627, Mirai 122, VShell 99, Sliver 92, Quasar RAT 50  
**IP addresses, top command-and-control families:** Unknown malware 4,613, VShell 99, Sliver 92, Mirai 63, Quasar RAT 50  
**Most reported ports:** 443 (1,879), 8787 (1,178), 80 (573), 8080 (249), 8443 (234), 9119 (149), 9999 (134), 2096 (121)  

**Also serving malware in URLhaus:** 232 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6764 KB in 11.2 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 252 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 252 rows (last time 252) |
| ✅ | `threatfox: freshness` | newest hash is 23.9 h old |
| ✅ | `threatfox: freshness` | export file is 0.5 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 33 |
| ✅ | `urlhaus: download` | 41993 KB in 101.3 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 166848 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 166848 rows (last time 160596) |
| ✅ | `urlhaus: freshness` | export file is 0.5 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.5 h old |
| ✅ | `urlhaus: indicators` | 7664 new URLs and 765 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2251 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2251 rows (last time 2133) |
| ✅ | `threatfox domains: freshness` | newest entry is 0.5 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.5 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 7339 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 5992 rows (last time 5656) |
| ✅ | `threatfox ips: freshness` | newest entry is 0.5 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.5 h old |
| ✅ | `output safety` | 14 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
