# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-21 21:09 UTC · **Health:** ⚠️ 28 checks passed, **1 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 225 | 183,417 |
| New since the previous run | 1 | 7,715 |
| Added in the last 24 hours | 1 | 6,433 |
| Added in the last 7 days | 225 | 53,189 |
| Online right now | – | 157,806 (86%) |
| Period the export covers | 143.8 h | 30.9 days |
| Newest entry | 11.5 h ago | 0 min ago |

_URL data refreshed 2026-12-21 21:09 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **DarkComet** | 51 | 🆕 new | `▁▁█▁▁▁▁` | 12-17 16:28 | 95% | Breut, Fynloski, klovbot |
| 2 | **AsyncRAT** | 18 | ▲ +14 | `▆▁█▂▁▂▁` | 12-15 15:34 | 94% | – |
| 3 | **GCleaner** | 13 | ▲ +12 | `▁▁█▁▁▁▁` | 12-17 16:27 | 95% | – |
| 4 | **Raven Stealer** | 11 | ▲ +8 | `▂▁▁▁▁█▁` | 12-15 15:35 | 95% | – |
| 5 | **DanaBot** | 10 | 🆕 new | `█▁▁▁▁▁▁` | 12-15 15:34 | 95% | DanaTools |
| 6 | **Exile RAT** | 10 | 🆕 new | `▂▁▂▁▁█▁` | 12-15 15:34 | 95% | – |
| 7 | **Coinminer** | 8 | ▲ +3 | `▄▁▂▁▁█▁` | 12-15 15:33 | 95% | – |
| 8 | **SalatStealer** | 7 | ▼ -7 | `▁▁▂▁▁█▁` | 12-17 16:27 | 95% | – |
| 9 | **NjRAT** | 6 | ▼ -10 | `▁▁▁▁▁█▁` | 12-20 18:32 | 95% | Bladabindi, Lime-Worm |
| 10 | **ValleyRAT** | 6 | ▬ 0 | `▂▁▁▁▁█▁` | 12-15 15:34 | 95% | Winos |
**New hashes per day, last 14 days:** `▃▂▆▇▁▁█▆▁█▁▁▆▁` (today 1, busiest day 93).

**Threat types:** payload 225  
**Reporter confidence in the latest export:** 50–100% (average 94%)  
**Tags (7 d):** rat 2, APT 1, DGA 1, HeraldWerewolf 1, lnk 1, Telegram 1, Telemancon 1, TMCShell 1  

_Archive: 4,153 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `█▅▃▁▁▅▃▃▃▃▅▄▄▃` (last 24 h: 6,433, last 7 d: 53,189).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 147,025 | 146,324 |
| `DEVPOPPER` | 137,348 | 136,847 |
| `js` | 135,613 | 135,025 |
| `TxDataHiding` | 102,962 | 102,606 |
| `VSCode` | 38,947 | 38,787 |
| `PolinRider` | 16,026 | 16,021 |
| `Mozi` | 10,770 | – |
| `py` | 7,525 | 7,517 |

_7,145 URLs (4%) carry no tag and are not counted above._

**Fastest growing this week:** `PolinRider` 16,026 (🆕 new), `SmartLoader` 3,996 (▲ +3831), `lua` 2,424 (🆕 new), `elf` 1,753 (▲ +741), `arm` 645 (▲ +538), `honeypot` 611 (▲ +534)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 83,475, `DEVPOPPER + github + js + VSCode` 25,203, `DEVPOPPER + github + js + PolinRider + TxDataHiding` 9,828, `DEVPOPPER + github + py + TxDataHiding` 6,700, `Mozi` 5,750

**Where it is hosted:** 14% of URLs sit on a bare IP address; 8,051 different hosts, 1,308 serving malware right now.  
**Abused platforms:** 84% of URLs sit on shared platforms: GitHub 152,981, Dropbox 138, GitLab 118, AWS 93, Discord 62, Cloudflare R2 51  
**File types:** (none) 81,260, js 24,320, ttf 19,938, woff2 11,243, mjs 9,953, py 7,547, zip 6,963, sh 5,352  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,367 | 5,558 |
| New since the previous run | 161 | 417 |
| First reported, last 24 h | 193 | 485 |
| First reported, last 7 days | 2,859 | 5,183 |
| …of them command-and-control | 1,407 | 5,081 |
| …delivery and other | 1,452 | 102 |


**Domains, top families (7 days):** IClickFix 547, AsyncRAT 478, Unknown malware 467, ClearFake 395, Vidar 291  
**Domains, top command-and-control families:** AsyncRAT 478, Vidar 288, Unknown malware 271, XMRIG 80, Agent Tesla 31  

**IP addresses, top families (7 days):** Unknown malware 4,350, Mirai 124, VShell 87, Sliver 64, AdaptixC2 49  
**IP addresses, top command-and-control families:** Unknown malware 4,332, VShell 87, Sliver 64, Mirai 60, AdaptixC2 49  
**Most reported ports:** 443 (2,200), 8787 (998), 80 (503), 8443 (207), 8080 (202), 9999 (141), 2096 (51), 8084 (48)  

**Also serving malware in URLhaus:** 260 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6844 KB in 97.8 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 225 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 225 rows (last time 317) |
| ✅ | `threatfox: freshness` | newest hash is 11.5 h old |
| ✅ | `threatfox: freshness` | export file is 0.5 h old |
| ⚠️ | `threatfox: new items` | 1 new far below the recent average of 26 |
| ✅ | `urlhaus: download` | 46107 KB in 5.0 s after 2 attempts |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 183417 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 183417 rows (last time 176788) |
| ✅ | `urlhaus: freshness` | export file is 0.1 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.1 h old |
| ✅ | `urlhaus: indicators` | 7715 new URLs and 1324 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2367 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2367 rows (last time 2397) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.1 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.5 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 6780 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 5558 rows (last time 5545) |
| ✅ | `threatfox ips: freshness` | newest entry is 0.7 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.5 h old |
| ✅ | `output safety` | 15 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
