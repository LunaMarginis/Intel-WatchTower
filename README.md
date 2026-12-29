# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-29 07:21 UTC · **Health:** ⚠️ 27 checks passed, **2 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 298 | 201,170 |
| New since the previous run | 0 | 99,574 |
| Added in the last 24 hours | 55 | 10,801 |
| Added in the last 7 days | 298 | 122,821 |
| Online right now | – | 177,797 (88%) |
| Period the export covers | 142.1 h | 19.0 days |
| Newest entry | 13.8 h ago | 0 min ago |

_URL data refreshed 2026-12-29 07:21 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 71 | 🆕 new | `▁▁▁▁▁█▁` | 12-22 19:30 | 95% | ZStealer |
| 2 | **NjRAT** | 19 | ▲ +13 | `▄▃▁█▁▄▁` | 12-23 17:32 | 95% | Bladabindi, Lime-Worm |
| 3 | **stealler** | 19 | ▲ +15 | `▂▂▁█▁▇▁` | 12-22 19:30 | 95% | – |
| 4 | **NetWire RC** | 17 | ▲ +12 | `▇█▁▃▁▃▁` | 12-23 17:32 | 95% | NetWeird, NetWire, Recam |
| 5 | **Raven Stealer** | 17 | ▲ +6 | `▅█▁▄▁▅▁` | 12-22 19:30 | 95% | – |
| 6 | **ValleyRAT** | 17 | ▲ +11 | `█▅▁▂▁▄▁` | 12-23 17:33 | 95% | Winos |
| 7 | **VShell** | 16 | ▲ +13 | `▇▁▁█▁▄▁` | 12-23 17:32 | 95% | – |
| 8 | **Coinminer** | 10 | ▲ +2 | `█▅▁▃▁▃▁` | 12-22 19:30 | 95% | – |
| 9 | **SalatStealer** | 9 | ▲ +2 | `▁▄▁█▁▄▁` | 12-24 16:34 | 95% | – |
| 10 | **Slocker** | 8 | 🆕 new | `▁▁▁█▁▁▁` | 12-26 18:32 | 95% | Jisut, Simple Locker |
**New hashes per day, last 14 days:** `▁█▁▁▆▁█▆▄▁▆▁▅▁` (today 0, busiest day 87).

**Threat types:** payload 298  
**Reporter confidence in the latest export:** 50–100% (average 95%)  
**Tags (7 d):** elf 1, pumakit 1, STRU 1, asyncrat 1, c2 1, rat 1  

_Archive: 4,451 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▃▂▄▃▃▃▄▄██▅▅▄▂` (last 24 h: 10,801, last 7 d: 122,821).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `DEVPOPPER` | 158,841 | 158,567 |
| `github` | 130,750 | 130,452 |
| `js` | 113,541 | 113,210 |
| `TxDataHiding` | 88,221 | 88,021 |
| `PolinRider` | 82,232 | 82,018 |
| `VSCode` | 29,844 | 29,778 |
| `py` | 8,590 | 8,572 |
| `elf` | 6,599 | – |

_9,282 URLs (5%) carry no tag and are not counted above._

**Fastest growing this week:** `DEVPOPPER` 103,831 (▲ +64404), `PolinRider` 64,810 (▲ +47388), `github` 72,191 (▲ +31267), `js` 62,916 (▲ +25085), `TxDataHiding` 48,554 (▲ +22267), `opendir` 4,791 (🆕 new)

**Most common tag combinations:** `DEVPOPPER + github + js + PolinRider + TxDataHiding` 57,419, `DEVPOPPER` 32,464, `DEVPOPPER + github + js + TxDataHiding` 21,098, `DEVPOPPER + github + js + PolinRider + VSCode` 20,120, `DEVPOPPER + github + js + VSCode` 6,075

**Where it is hosted:** 12% of URLs sit on a bare IP address; 6,061 different hosts, 1,232 serving malware right now.  
**Abused platforms:** 87% of URLs sit on shared platforms: GitHub 170,223, Surge 3,777, AWS 140, GitLab 91, Dropbox 61, Cloudflare Pages 38  
**File types:** (none) 86,224, js 42,840, zip 11,373, py 10,827, mjs 10,204, ttf 9,314, woff2 7,702, exe 3,873  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,990 | 5,255 |
| New since the previous run | 40 | 124 |
| First reported, last 24 h | 289 | 335 |
| First reported, last 7 days | 2,987 | 4,597 |
| …of them command-and-control | 1,182 | 4,516 |
| …delivery and other | 1,805 | 81 |


**Domains, top families (7 days):** Unknown malware 1,905, ClearFake 301, Vidar 297, Unknown Loader 76, magecart 64  
**Domains, top command-and-control families:** Unknown malware 659, Vidar 295, Phorpiex 36, AdaptixC2 34, XWorm 20  

**IP addresses, top families (7 days):** Unknown malware 4,046, Mirai 72, VShell 62, ValleyRAT 44, Sliver 43  
**IP addresses, top command-and-control families:** Unknown malware 4,031, VShell 62, ValleyRAT 44, Sliver 43, PureRAT 39  
**Most reported ports:** 443 (1,866), 8787 (1,126), 80 (510), 8080 (359), 8443 (84), 3000 (64), 31337 (39), 8888 (28)  

**Also serving malware in URLhaus:** 164 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 7070 KB in 13.4 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 298 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 298 rows (last time 298) |
| ✅ | `threatfox: freshness` | newest hash is 13.8 h old |
| ✅ | `threatfox: freshness` | export file is 0.8 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 25 |
| ✅ | `urlhaus: download` | 51161 KB in 97.2 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ⚠️ | `urlhaus: lines read` | 1 of 201171 lines skipped (0.0) |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 201170 rows (last time 101626) |
| ✅ | `urlhaus: freshness` | export file is 0.3 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.3 h old |
| ✅ | `urlhaus: indicators` | 13237 new URLs and 749 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 3008 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2990 rows (last time 3224) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.3 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.8 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 6219 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 5255 rows (last time 5408) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.0 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.8 h old |
| ✅ | `output safety` | 14 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
