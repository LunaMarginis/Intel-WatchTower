# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-20 17:24 UTC · **Health:** ⚠️ 27 checks passed, **2 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 252 | 176,788 |
| New since the previous run | 0 | 11,152 |
| Added in the last 24 hours | 0 | 10,612 |
| Added in the last 7 days | 252 | 52,595 |
| Online right now | – | 152,335 (86%) |
| Period the export covers | 96.8 h | 30.7 days |
| Newest entry | 2.0 days ago | 0 min ago |

_URL data refreshed 2026-12-20 17:24 UTC._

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
| 6 | **Coinminer** | 5 | ▲ +2 | `██▁▅▁▁▁` | 12-14 16:31 | 95% | – |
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

**Added per day, last 14 days:** `█▆▄▂▁▁▄▂▃▃▃▄▃▃` (last 24 h: 10,612, last 7 d: 52,595).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 142,349 | 141,656 |
| `DEVPOPPER` | 132,523 | 132,026 |
| `js` | 131,298 | 130,719 |
| `TxDataHiding` | 100,121 | 99,766 |
| `VSCode` | 37,644 | 37,486 |
| `PolinRider` | 11,183 | 11,181 |
| `Mozi` | 10,694 | – |
| `py` | 7,272 | 7,264 |

_7,044 URLs (4%) carry no tag and are not counted above._

**Fastest growing this week:** `PolinRider` 11,183 (🆕 new), `SmartLoader` 2,565 (▲ +2396), `py` 4,757 (▲ +2242), `lua` 1,209 (🆕 new), `DEVBOX` 1,499 (▲ +813), `elf` 1,496 (▲ +368)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 83,475, `DEVPOPPER + github + js + VSCode` 25,203, `DEVPOPPER + github + js + PolinRider + TxDataHiding` 6,953, `DEVPOPPER + github + py + TxDataHiding` 6,700, `Mozi` 5,625

**Where it is hosted:** 15% of URLs sit on a bare IP address; 7,905 different hosts, 1,380 serving malware right now.  
**Abused platforms:** 84% of URLs sit on shared platforms: GitHub 147,088, Dropbox 136, GitLab 107, AWS 72, Discord 71, Google Drive 65  
**File types:** (none) 78,768, js 22,501, ttf 19,751, woff2 11,580, mjs 9,579, py 7,293, zip 5,552, sh 5,250  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,381 | 5,935 |
| New since the previous run | 188 | 201 |
| First reported, last 24 h | 238 | 482 |
| First reported, last 7 days | 2,874 | 5,524 |
| …of them command-and-control | 1,419 | 5,423 |
| …delivery and other | 1,455 | 101 |


**Domains, top families (7 days):** IClickFix 535, Unknown malware 483, AsyncRAT 478, ClearFake 384, Vidar 316  
**Domains, top command-and-control families:** AsyncRAT 478, Vidar 313, Unknown malware 287, XMRIG 74, Agent Tesla 31  

**IP addresses, top families (7 days):** Unknown malware 4,628, Mirai 122, VShell 88, Sliver 76, AdaptixC2 49  
**IP addresses, top command-and-control families:** Unknown malware 4,609, VShell 88, Sliver 76, Mirai 60, AdaptixC2 49  
**Most reported ports:** 443 (2,096), 8787 (1,101), 80 (565), 8443 (228), 8080 (209), 9999 (139), 9119 (106), 2096 (94)  

**Also serving malware in URLhaus:** 276 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6802 KB in 9.5 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 252 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 252 rows (last time 252) |
| ⚠️ | `threatfox: freshness` | newest hash is 48.1 h old |
| ✅ | `threatfox: freshness` | export file is 0.8 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 21 |
| ✅ | `urlhaus: download` | 44389 KB in 83.9 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 176788 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 176788 rows (last time 166848) |
| ✅ | `urlhaus: freshness` | export file is 0.3 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.3 h old |
| ✅ | `urlhaus: indicators` | 11152 new URLs and 745 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2381 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2381 rows (last time 2274) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.0 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.8 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 7231 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 5935 rows (last time 6120) |
| ✅ | `threatfox ips: freshness` | newest entry is 0.8 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.8 h old |
| ✅ | `output safety` | 14 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
