# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-14 03:50 UTC · **Health:** ❌ **1 check(s) failed**, 1 warning(s): the affected data was kept from the previous good run.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 176 | 132,770 |
| New since the previous run | 0 | 11,828 |
| Added in the last 24 hours | 0 | 11,830 |
| Added in the last 7 days | 176 | 72,673 |
| Online right now | – | 110,262 (83%) |
| Period the export covers | 58.1 h | 30.1 days |
| Newest entry | 3.1 days ago | 0 min ago |

_URL data refreshed 2026-12-14 03:50 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 73 | ▲ +71 | `▃▁▁█▁▁▁` | 12-08 15:33 | 95% | ZStealer |
| 2 | **NjRAT** | 16 | ▲ +11 | `▁▁█▄▁▁▁` | 12-10 03:30 | 95% | Bladabindi, Lime-Worm |
| 3 | **SalatStealer** | 12 | ▲ +7 | `▁▁█▁▁▁▁` | 12-10 03:31 | 95% | – |
| 4 | **Vidar** | 7 | ▼ -2 | `▁▁█▂▁▁▁` | 12-10 03:31 | 95% | – |
| 5 | **Agent Tesla** | 6 | ▼ -7 | `▆▁█▃▁▁▁` | 12-08 15:33 | 95% | AgenTesla, AgentTesla, Negasteal |
| 6 | **FurBall** | 6 | 🆕 new | `▁█▁▁▁▁▁` | 12-09 08:15 | 100% | – |
| 7 | **Quasar RAT** | 6 | ▲ +2 | `▁▁█▅▁▁▁` | 12-10 03:31 | 95% | CinaRAT, QuasarRAT, Yggdrasil |
| 8 | **ValleyRAT** | 6 | ▼ -7 | `▁▁█▁▁▁▁` | 12-10 03:30 | 95% | Winos |
| 9 | **NetWire RC** | 5 | ▼ -6 | `▁▁█▁▁▁▁` | 12-10 03:30 | 95% | NetWeird, NetWire, Recam |
| 10 | **AsyncRAT** | 4 | ▼ -1 | `▁▁██▁▁▁` | 12-10 03:30 | 95% | – |
**New hashes per day, last 14 days:** `▄█▇▁▆▇▁▃▂▅▆▁▁▁` (today 0, busiest day 107).

**Threat types:** payload 176  
**Reporter confidence in the latest export:** 50–100% (average 95%)  
**Tags (7 d):** Android 8, PrivaraUnmask 8, APT-C-50 6, FurBall 6, Aberebot 1, 888RAT 1  

_Archive: 3,835 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▁▁▁▂▂██▆▄▂▁▁▄▁` (last 24 h: 11,830, last 7 d: 72,673).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 106,853 | 106,076 |
| `js` | 97,863 | 97,310 |
| `DEVPOPPER` | 96,036 | 95,554 |
| `TxDataHiding` | 75,495 | 75,145 |
| `VSCode` | 27,864 | 27,708 |
| `Mozi` | 10,352 | – |
| `mirai` | 6,333 | – |
| `elf` | 5,032 | – |

_3,842 URLs (3%) carry no tag and are not counted above._

**Fastest growing this week:** `DEVPOPPER` 64,492 (▲ +34556), `github` 66,956 (▲ +32617), `TxDataHiding` 52,606 (▲ +31557), `js` 62,193 (▲ +29019), `py` 3,015 (🆕 new), `VSCode` 13,507 (▲ +1409)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 69,702, `DEVPOPPER + github + js + VSCode` 20,379, `Mozi` 4,857, `github + js + VSCode` 3,583, `DEVPOPPER + github + py + TxDataHiding` 3,015

**Where it is hosted:** 16% of URLs sit on a bare IP address; 7,158 different hosts, 1,011 serving malware right now.  
**Abused platforms:** 81% of URLs sit on shared platforms: GitHub 107,301, Dropbox 146, Discord 116, Google Drive 96, GitLab 80, Cloudflare R2 59  
**File types:** (none) 62,238, ttf 17,708, js 12,944, woff2 8,657, mjs 6,897, sh 5,012, exe 3,385, zip 3,176  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 1,598 | 7,447 |
| New since the previous run | 133 | 483 |
| First reported, last 24 h | 132 | 481 |
| First reported, last 7 days | 1,592 | 6,858 |
| …of them command-and-control | 697 | 6,797 |
| …delivery and other | 895 | 61 |


**Domains, top families (7 days):** StrelaStealer 290, Vidar 246, ClearFake 242, GammaLoad 218, Amadey 122  
**Domains, top command-and-control families:** Vidar 246, GammaLoad 218, Unknown malware 36, Astaroth 30, WARDENStealer 23  

**IP addresses, top families (7 days):** Unknown malware 5,900, Cobalt Strike 176, VShell 109, Sliver 97, Potassium 67  
**IP addresses, top command-and-control families:** Unknown malware 5,891, Cobalt Strike 176, VShell 109, Sliver 97, Potassium 67  
**Most reported ports:** 8787 (1,629), 443 (1,492), 9119 (1,082), 80 (759), 8080 (256), 8443 (119), 19119 (81), 3333 (61)  

**Also serving malware in URLhaus:** 128 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6400 KB in 59.1 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 176 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 176 rows (last time 271) |
| ❌ | `threatfox: freshness` | newest hash is 75.3 h old |
| ✅ | `threatfox: freshness` | export file is 1.2 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 36 |
| ✅ | `urlhaus: download` | 33141 KB in 301.5 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 132770 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 132770 rows (last time 121518) |
| ✅ | `urlhaus: freshness` | export file is 0.3 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.3 h old |
| ✅ | `urlhaus: indicators` | 11828 new URLs and 736 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 1598 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 1598 rows (last time 2244) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.7 h old |
| ✅ | `threatfox domains: freshness` | export file is 1.2 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 8937 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 7447 rows (last time 7500) |
| ✅ | `threatfox ips: freshness` | newest entry is 3.5 h old |
| ✅ | `threatfox ips: freshness` | export file is 1.2 h old |
| ✅ | `output safety` | 14 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
