# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-28 22:39 UTC · **Health:** ✅ all 22 checks passed

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 298 | 101,626 |
| New since the previous run | 55 | 46,252 |
| Added in the last 24 hours | 55 | 15,684 |
| Added in the last 7 days | 298 | 101,626 |
| Online right now | – | 94,844 (93%) |
| Period the export covers | 142.1 h | 5.2 days |
| Newest entry | 5.1 h ago | 0 min ago |

_URL data refreshed 2026-12-28 06:53 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 71 | 🆕 new | `█▁▁▁▁▁▁` | 12-22 19:30 | 95% | ZStealer |
| 2 | **NjRAT** | 19 | ▲ +13 | `▁▄▃▁█▁▄` | 12-23 17:32 | 95% | Bladabindi, Lime-Worm |
| 3 | **stealler** | 19 | ▲ +15 | `▃▂▂▁█▁▇` | 12-22 19:30 | 95% | – |
| 4 | **NetWire RC** | 17 | ▲ +12 | `▁▇█▁▃▁▃` | 12-23 17:32 | 95% | NetWeird, NetWire, Recam |
| 5 | **Raven Stealer** | 17 | ▲ +6 | `▇▅█▁▄▁▅` | 12-22 19:30 | 95% | – |
| 6 | **ValleyRAT** | 17 | ▲ +11 | `▁█▅▁▂▁▄` | 12-23 17:33 | 95% | Winos |
| 7 | **VShell** | 16 | ▲ +13 | `▁▇▁▁█▁▄` | 12-23 17:32 | 95% | – |
| 8 | **Coinminer** | 10 | ▲ +2 | `▅█▅▁▃▁▃` | 12-22 19:30 | 95% | – |
| 9 | **SalatStealer** | 9 | ▲ +2 | `▁▁▄▁█▁▄` | 12-24 16:34 | 95% | – |
| 10 | **Slocker** | 8 | 🆕 new | `▁▁▁▁█▁▁` | 12-26 18:32 | 95% | Jisut, Simple Locker |
**New hashes per day, last 14 days:** `▇▁█▁▁▆▁█▆▄▁▆▁▅` (today 55, busiest day 87).

**Threat types:** payload 298  
**Reporter confidence in the latest export:** 50–100% (average 95%)  
**Tags (7 d):** elf 1, pumakit 1, STRU 1, asyncrat 1, c2 1, rat 1  

_Archive: 4,451 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▁▁▁▁▁▁▁▁▄██▅▅▁` (last 24 h: 15,684, last 7 d: 101,626).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `DEVPOPPER` | 88,757 | 88,545 |
| `github` | 60,542 | 60,323 |
| `PolinRider` | 53,296 | 53,088 |
| `js` | 51,637 | 51,416 |
| `TxDataHiding` | 39,409 | 39,265 |
| `VSCode` | 11,976 | 11,917 |
| `opendir` | 4,673 | 3,480 |
| `censys` | 4,211 | 3,088 |

_1,883 URLs (2%) carry no tag and are not counted above._

**Fastest growing this week:** `DEVPOPPER` 88,757 (🆕 new), `github` 60,542 (🆕 new), `PolinRider` 53,296 (🆕 new), `js` 51,637 (🆕 new), `TxDataHiding` 39,409 (🆕 new), `VSCode` 11,976 (🆕 new)

**Most common tag combinations:** `DEVPOPPER + github + js + PolinRider + TxDataHiding` 37,794, `DEVPOPPER` 28,817, `DEVPOPPER + github + js + PolinRider + VSCode` 11,957, `DEVPOPPER + github` 5,793, `censys + CoinMiner + opendir + worm` 2,949

**Where it is hosted:** 10% of URLs sit on a bare IP address; 2,084 different hosts, 818 serving malware right now.  
**Abused platforms:** 88% of URLs sit on shared platforms: GitHub 89,803, AWS 36, Cloudflare Pages 24, Dropbox 15, Fly.io 10, GitLab 6  
**File types:** (none) 49,830, js 25,256, mjs 5,808, ttf 5,239, py 3,620, scr 2,359, woff2 1,597, i 1,385  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 3,224 | 5,408 |
| New since the previous run | 252 | 212 |
| First reported, last 24 h | 284 | 304 |
| First reported, last 7 days | 3,223 | 4,765 |
| …of them command-and-control | 1,188 | 4,679 |
| …delivery and other | 2,035 | 86 |


**Domains, top families (7 days):** Unknown malware 1,910, ClearFake 310, Vidar 301, IClickFix 249, Unknown Loader 76  
**Domains, top command-and-control families:** Unknown malware 662, Vidar 299, Phorpiex 36, AdaptixC2 34, WARDENStealer 19  

**IP addresses, top families (7 days):** Unknown malware 4,209, Mirai 79, VShell 60, ValleyRAT 44, PureRAT 39  
**IP addresses, top command-and-control families:** Unknown malware 4,194, VShell 60, ValleyRAT 44, PureRAT 39, Cobalt Strike 33  
**Most reported ports:** 443 (1,984), 8787 (1,145), 80 (538), 8080 (359), 8443 (84), 3000 (64), 31337 (29), 5252 (28)  

**Also serving malware in URLhaus:** 121 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 7073 KB in 18.7 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 298 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 298 rows (last time 244) |
| ✅ | `threatfox: freshness` | newest hash is 5.1 h old |
| ✅ | `threatfox: freshness` | export file is 1.6 h old |
| ✅ | `threatfox: new items` | 55 new (recent average 20) |
| ✅ | `urlhaus: refresh` | not due: refreshed 2026-12-28 06:53 UTC (once a day) |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 3242 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 3224 rows (last time 3095) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.6 h old |
| ✅ | `threatfox domains: freshness` | export file is 1.6 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 6447 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 5408 rows (last time 5467) |
| ✅ | `threatfox ips: freshness` | newest entry is 2.6 h old |
| ✅ | `threatfox ips: freshness` | export file is 1.6 h old |
| ✅ | `output safety` | 12 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
