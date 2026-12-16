# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-16 21:12 UTC · **Health:** ⚠️ 27 checks passed, **2 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 305 | 148,174 |
| New since the previous run | 0 | 11,145 |
| Added in the last 24 hours | 0 | 7,542 |
| Added in the last 7 days | 305 | 37,593 |
| Online right now | – | 124,600 (84%) |
| Period the export covers | 132.1 h | 30.9 days |
| Newest entry | 29.6 h ago | 0 min ago |

_URL data refreshed 2026-12-16 21:12 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 133 | ▲ +116 | `▁▆▁▁█▁▁` | 12-11 00:31 | 95% | ZStealer |
| 2 | **NjRAT** | 16 | ▲ +14 | `█▄▁▁▁▁▁` | 12-10 03:30 | 95% | Bladabindi, Lime-Worm |
| 3 | **SalatStealer** | 14 | ▲ +10 | `█▁▁▁▂▁▁` | 12-10 03:31 | 95% | – |
| 4 | **Vidar** | 12 | ▲ +5 | `█▂▁▁▃▅▁` | 12-10 03:31 | 95% | – |
| 5 | **AsyncRAT** | 11 | ▲ +9 | `▃▃▁▁▁█▁` | 12-10 03:30 | 95% | – |
| 6 | **DanaBot** | 10 | 🆕 new | `▁▁▁▁▁█▁` | 12-15 15:34 | 95% | DanaTools |
| 7 | **NetWire RC** | 8 | ▲ +4 | `█▁▁▁▁▅▁` | 12-10 03:30 | 95% | NetWeird, NetWire, Recam |
| 8 | **Quasar RAT** | 8 | ▲ +7 | `█▅▁▁▁▅▁` | 12-10 03:31 | 95% | CinaRAT, QuasarRAT, Yggdrasil |
| 9 | **Stealc** | 8 | 🆕 new | `▅▁▁▁▁█▁` | 12-10 03:31 | 95% | – |
| 10 | **Agent Tesla** | 7 | ▲ +4 | `█▃▁▁▁█▁` | 12-10 03:31 | 95% | AgenTesla, AgentTesla, Negasteal |
**New hashes per day, last 14 days:** `█▁▆█▁▃▂▅▇▁▁█▆▁` (today 0, busiest day 95).

**Threat types:** payload 305  
**Reporter confidence in the latest export:** 75–100% (average 95%)  
**Tags (7 d):** rat 1, APT 1, DGA 1, HeraldWerewolf 1, lnk 1, Telegram 1, Telemancon 1, TMCShell 1  

_Archive: 3,997 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▁▂▂██▆▄▂▁▁▄▂▃▃` (last 24 h: 7,542, last 7 d: 37,593).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 120,357 | 119,643 |
| `js` | 108,830 | 108,259 |
| `DEVPOPPER` | 108,760 | 108,265 |
| `TxDataHiding` | 85,581 | 85,223 |
| `VSCode` | 31,914 | 31,755 |
| `Mozi` | 10,565 | – |
| `mirai` | 6,335 | – |
| `py` | 5,691 | 5,683 |

_4,674 URLs (3%) carry no tag and are not counted above._

**Fastest growing this week:** `py` 5,691 (🆕 new), `DEVBOX` 1,967 (▲ +1903), `SalatStealer` 1,446 (▲ +1247), `exe` 707 (▲ +426), `ua-wget` 548 (▲ +127), `SmartLoader` 340 (▲ +100)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 76,803, `DEVPOPPER + github + js + VSCode` 22,376, `DEVPOPPER + github + py + TxDataHiding` 5,691, `Mozi` 5,185, `github + js + VSCode` 3,583

**Where it is hosted:** 15% of URLs sit on a bare IP address; 7,420 different hosts, 1,018 serving malware right now.  
**Abused platforms:** 83% of URLs sit on shared platforms: GitHub 121,802, Dropbox 141, GitLab 109, Discord 101, Google Drive 96, Cloudflare R2 57  
**File types:** (none) 68,196, ttf 18,671, js 14,500, woff2 11,311, mjs 7,636, py 5,710, sh 5,107, exe 3,602  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 1,384 | 6,264 |
| New since the previous run | 201 | 601 |
| First reported, last 24 h | 246 | 814 |
| First reported, last 7 days | 1,386 | 5,479 |
| …of them command-and-control | 771 | 5,421 |
| …delivery and other | 615 | 58 |


**Domains, top families (7 days):** Unknown malware 355, Vidar 303, ClearFake 281, StrelaStealer 127, IClickFix 35  
**Domains, top command-and-control families:** Vidar 303, Unknown malware 266, WARDENStealer 29, AsyncRAT 17, Coinminer 16  

**IP addresses, top families (7 days):** Unknown malware 4,397, Cobalt Strike 185, VShell 136, Sliver 106, Mirai 104  
**IP addresses, top command-and-control families:** Unknown malware 4,386, Cobalt Strike 185, VShell 136, Sliver 106, Potassium 84  
**Most reported ports:** 443 (1,324), 8787 (1,255), 80 (676), 9119 (398), 8443 (266), 8080 (250), 2096 (103), 8888 (63)  

**Also serving malware in URLhaus:** 155 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6581 KB in 12.9 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 305 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 305 rows (last time 313) |
| ⚠️ | `threatfox: freshness` | newest hash is 29.6 h old |
| ✅ | `threatfox: freshness` | export file is 0.7 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 36 |
| ✅ | `urlhaus: download` | 37128 KB in 82.0 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 148174 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 148174 rows (last time 138055) |
| ✅ | `urlhaus: freshness` | export file is 0.2 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.2 h old |
| ✅ | `urlhaus: indicators` | 11145 new URLs and 1021 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 1384 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 1384 rows (last time 1372) |
| ✅ | `threatfox domains: freshness` | newest entry is 0.8 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.7 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 7286 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 6264 rows (last time 6085) |
| ✅ | `threatfox ips: freshness` | newest entry is 0.7 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.7 h old |
| ✅ | `output safety` | 14 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
