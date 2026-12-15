# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-15 10:08 UTC · **Health:** ✅ all 29 checks passed

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 269 | 138,055 |
| New since the previous run | 93 | 6,005 |
| Added in the last 24 hours | 93 | 4,370 |
| Added in the last 7 days | 269 | 47,560 |
| Online right now | – | 114,992 (83%) |
| Period the export covers | 146.1 h | 30.4 days |
| Newest entry | 17.6 h ago | 0 min ago |

_URL data refreshed 2026-12-15 10:08 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 149 | ▲ +147 | `▁▁▆▁▁█▁` | 12-08 15:33 | 95% | ZStealer |
| 2 | **NjRAT** | 16 | ▲ +14 | `▁█▄▁▁▁▁` | 12-10 03:30 | 95% | Bladabindi, Lime-Worm |
| 3 | **SalatStealer** | 14 | ▲ +10 | `▁█▁▁▁▂▁` | 12-10 03:31 | 95% | – |
| 4 | **Vidar** | 9 | ▲ +2 | `▁█▂▁▁▃▁` | 12-10 03:31 | 95% | – |
| 5 | **Agent Tesla** | 6 | ▼ -4 | `▁█▃▁▁▁▁` | 12-08 15:33 | 95% | AgenTesla, AgentTesla, Negasteal |
| 6 | **FurBall** | 6 | 🆕 new | `█▁▁▁▁▁▁` | 12-09 08:15 | 100% | – |
| 7 | **Quasar RAT** | 6 | ▲ +3 | `▁█▅▁▁▁▁` | 12-10 03:31 | 95% | CinaRAT, QuasarRAT, Yggdrasil |
| 8 | **ValleyRAT** | 6 | ▼ -2 | `▁█▁▁▁▁▁` | 12-10 03:30 | 95% | Winos |
| 9 | **Coinminer** | 5 | ▼ -71 | `▁▁█▁▁▆▁` | 12-11 00:31 | 95% | – |
| 10 | **NetWire RC** | 5 | ▼ -5 | `▁█▁▁▁▁▁` | 12-10 03:30 | 95% | NetWeird, NetWire, Recam |
**New hashes per day, last 14 days:** `█▇▁▆▇▁▃▂▅▆▁▁▇▁` (today 0, busiest day 107).

**Threat types:** payload 269  
**Reporter confidence in the latest export:** 50–100% (average 95%)  
**Tags (7 d):** Android 8, PrivaraUnmask 8, APT-C-50 6, FurBall 6, Aberebot 1, 888RAT 1  

_Archive: 3,928 hashes collected so far (kept up to 400 days)._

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
| In the latest export | 1,089 | 6,323 |
| New since the previous run | 268 | 1,088 |
| First reported, last 24 h | 118 | 512 |
| First reported, last 7 days | 1,087 | 5,701 |
| …of them command-and-control | 537 | 5,646 |
| …delivery and other | 550 | 55 |


**Domains, top families (7 days):** Vidar 311, ClearFake 246, StrelaStealer 135, Unknown malware 92, IClickFix 40  
**Domains, top command-and-control families:** Vidar 311, Unknown malware 49, Astaroth 30, WARDENStealer 27, Unknown RAT 19  

**IP addresses, top families (7 days):** Unknown malware 4,717, Cobalt Strike 184, VShell 115, Sliver 104, Potassium 82  
**IP addresses, top command-and-control families:** Unknown malware 4,707, Cobalt Strike 184, VShell 115, Sliver 104, Potassium 82  
**Most reported ports:** 443 (1,417), 8787 (1,242), 80 (706), 9119 (612), 8080 (256), 8443 (143), 2096 (78), 3333 (68)  

**Also serving malware in URLhaus:** 114 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6483 KB in 21.6 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 269 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 269 rows (last time 176) |
| ✅ | `threatfox: freshness` | newest hash is 17.6 h old |
| ✅ | `threatfox: freshness` | export file is 0.5 h old |
| ✅ | `threatfox: new items` | 93 new (recent average 28) |
| ✅ | `urlhaus: download` | 34518 KB in 291.4 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 138055 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 138055 rows (last time 132770) |
| ✅ | `urlhaus: freshness` | export file is 0.3 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.3 h old |
| ✅ | `urlhaus: indicators` | 6005 new URLs and 953 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 1089 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 1089 rows (last time 1598) |
| ✅ | `threatfox domains: freshness` | newest entry is 0.7 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.5 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 7564 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 6323 rows (last time 7447) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.7 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.5 h old |
| ✅ | `output safety` | 15 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
