# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-16 05:59 UTC · **Health:** ✅ all 22 checks passed

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 313 | 138,055 |
| New since the previous run | 69 | 6,005 |
| Added in the last 24 hours | 69 | 4,370 |
| Added in the last 7 days | 313 | 47,560 |
| Online right now | – | 114,992 (83%) |
| Period the export covers | 151.3 h | 30.4 days |
| Newest entry | 14.4 h ago | 0 min ago |

_URL data refreshed 2026-12-15 10:08 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 133 | ▲ +115 | `▁▆▁▁█▁▁` | 12-11 00:31 | 95% | ZStealer |
| 2 | **NjRAT** | 16 | ▲ +14 | `█▄▁▁▁▁▁` | 12-10 03:30 | 95% | Bladabindi, Lime-Worm |
| 3 | **SalatStealer** | 14 | ▲ +10 | `█▁▁▁▂▁▁` | 12-10 03:31 | 95% | – |
| 4 | **Vidar** | 12 | ▲ +5 | `█▂▁▁▃▅▁` | 12-10 03:31 | 95% | – |
| 5 | **AsyncRAT** | 11 | ▲ +8 | `▃▃▁▁▁█▁` | 12-10 03:30 | 95% | – |
| 6 | **DanaBot** | 10 | 🆕 new | `▁▁▁▁▁█▁` | 12-15 15:34 | 95% | DanaTools |
| 7 | **NetWire RC** | 8 | ▼ -1 | `█▁▁▁▁▅▁` | 12-10 03:30 | 95% | NetWeird, NetWire, Recam |
| 8 | **Quasar RAT** | 8 | ▲ +5 | `█▅▁▁▁▅▁` | 12-10 03:31 | 95% | CinaRAT, QuasarRAT, Yggdrasil |
| 9 | **Stealc** | 8 | 🆕 new | `▅▁▁▁▁█▁` | 12-10 03:31 | 95% | – |
| 10 | **Agent Tesla** | 7 | ▼ -1 | `█▃▁▁▁█▁` | 12-10 03:31 | 95% | AgenTesla, AgentTesla, Negasteal |
**New hashes per day, last 14 days:** `█▁▆█▁▃▂▅▇▁▁█▆▁` (today 0, busiest day 95).

**Threat types:** payload 313  
**Reporter confidence in the latest export:** 50–100% (average 95%)  
**Tags (7 d):** Android 6, APT-C-50 6, FurBall 6, PrivaraUnmask 6, APT 1, DGA 1, HeraldWerewolf 1, lnk 1  

_Archive: 3,997 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▁▁▂▂██▆▄▂▁▁▄▂▁` (last 24 h: 4,370, last 7 d: 47,560).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 111,367 | 110,644 |
| `js` | 101,322 | 100,760 |
| `DEVPOPPER` | 100,508 | 100,022 |
| `TxDataHiding` | 78,926 | 78,575 |
| `VSCode` | 29,823 | 29,664 |
| `Mozi` | 10,407 | – |
| `mirai` | 6,272 | – |
| `elf` | 5,094 | – |

_4,053 URLs (3%) carry no tag and are not counted above._

**Fastest growing this week:** `py` 4,272 (🆕 new), `DEVBOX` 1,349 (▲ +1340), `SalatStealer` 1,360 (▲ +1183), `exe` 607 (▲ +322), `ua-wget` 469 (▲ +176), `P2Pinfect` 47 (🆕 new)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 71,597, `DEVPOPPER + github + js + VSCode` 20,990, `Mozi` 4,983, `DEVPOPPER + github + py + TxDataHiding` 4,272, `github + js + VSCode` 3,583

**Where it is hosted:** 16% of URLs sit on a bare IP address; 7,200 different hosts, 984 serving malware right now.  
**Abused platforms:** 82% of URLs sit on shared platforms: GitHub 112,328, Dropbox 141, Discord 106, Google Drive 96, GitLab 90, Cloudflare R2 58  
**File types:** (none) 64,218, ttf 17,934, js 13,366, woff2 9,954, mjs 7,063, sh 5,032, py 4,289, exe 3,379  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 1,372 | 6,085 |
| New since the previous run | 407 | 706 |
| First reported, last 24 h | 356 | 702 |
| First reported, last 7 days | 1,370 | 5,419 |
| …of them command-and-control | 761 | 5,357 |
| …delivery and other | 609 | 62 |


**Domains, top families (7 days):** Vidar 309, ClearFake 297, Unknown malware 296, StrelaStealer 122, Astaroth 30  
**Domains, top command-and-control families:** Vidar 309, Unknown malware 237, Astaroth 30, WARDENStealer 27, Unknown RAT 19  

**IP addresses, top families (7 days):** Unknown malware 4,356, Cobalt Strike 186, VShell 120, Mirai 104, Sliver 97  
**IP addresses, top command-and-control families:** Unknown malware 4,345, Cobalt Strike 186, VShell 120, Sliver 97, Potassium 74  
**Most reported ports:** 443 (1,380), 8787 (1,199), 80 (701), 9119 (399), 8080 (263), 8443 (245), 2096 (83), 31337 (61)  

**Also serving malware in URLhaus:** 126 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6537 KB in 19.4 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 313 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 313 rows (last time 269) |
| ✅ | `threatfox: freshness` | newest hash is 14.4 h old |
| ✅ | `threatfox: freshness` | export file is 0.4 h old |
| ✅ | `threatfox: new items` | 69 new (recent average 36) |
| ✅ | `urlhaus: refresh` | not due: refreshed 2026-12-15 10:08 UTC (once a day) |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 1372 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 1372 rows (last time 1089) |
| ✅ | `threatfox domains: freshness` | newest entry is 0.8 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.4 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 7262 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 6085 rows (last time 6323) |
| ✅ | `threatfox ips: freshness` | newest entry is 0.7 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.4 h old |
| ✅ | `output safety` | 12 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
