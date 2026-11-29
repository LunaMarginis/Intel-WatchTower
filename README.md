# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-11-29 07:39 UTC · **Health:** ✅ all 22 checks passed

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 561 | 36,764 |
| New since the previous run | 69 | 1,038 |
| Added in the last 24 hours | 69 | 1,047 |
| Added in the last 7 days | 561 | 5,595 |
| Online right now | – | 16,553 (45%) |
| Period the export covers | 143.1 h | 30.8 days |
| Newest entry | 7.8 h ago | 0 min ago |

_URL data refreshed 2026-11-28 20:16 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 247 | ▲ +134 | `▁█▆▁▅▅▁` | 11-24 17:36 | 95% | ZStealer |
| 2 | **Raven Stealer** | 77 | ▲ +1 | `█▂▂▃▁▁▁` | 11-23 00:45 | 95% | – |
| 3 | **Vidar** | 36 | ▲ +27 | `█▁▄▂▂▁▁` | 11-23 00:45 | 95% | – |
| 4 | **NjRAT** | 26 | ▲ +12 | `█▁▁▄▂▁▁` | 11-23 00:45 | 95% | Bladabindi, Lime-Worm |
| 5 | **Agent Tesla** | 22 | ▲ +7 | `▆▁▁█▁▁▁` | 11-23 00:45 | 95% | AgenTesla, AgentTesla, Negasteal |
| 6 | **Formbook** | 22 | ▲ +4 | `▄▂▂█▂▁▁` | 11-23 15:29 | 95% | win.xloader |
| 7 | **ValleyRAT** | 14 | ▼ -4 | `█▁▁▆▁▃▁` | 11-23 00:45 | 95% | Winos |
| 8 | **WannaCryptor** | 14 | ▲ +3 | `▂▁▂▆▁█▁` | 11-23 00:45 | 95% | Wana Decrypt0r, WannaCry, WannaCrypt |
| 9 | **MASS Logger** | 8 | ▬ 0 | `█▁▁█▁▁▁` | 11-23 15:29 | 95% | – |
| 10 | **VShell** | 8 | ▼ -1 | `█▁▁▁▁▁▁` | 11-23 00:46 | 95% | – |
**New hashes per day, last 14 days:** `▇▄▄▃▁█▁█▆▅▅▃▄▁` (today 0, busiest day 155).

**Threat types:** payload 561  
**Reporter confidence in the latest export:** 95–95% (average 95%)  

_Archive: 3,099 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▆▄▄█▇▆█▅▄▄▄▄▇▅` (last 24 h: 1,047, last 7 d: 5,595).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 19,170 | 13,773 |
| `SalatStealer` | 12,086 | 8,041 |
| `zapret` | 8,768 | 6,104 |
| `Mozi` | 5,724 | – |
| `mirai` | 4,633 | – |
| `elf` | 4,052 | – |
| `zip` | 3,529 | 2,341 |
| `exe` | 3,062 | 1,894 |

_2,966 URLs (8%) carry no tag and are not counted above._

**Fastest growing this week:** `SmartLoader` 678 (▲ +567), `zip` 771 (▲ +551), `luajit` 379 (🆕 new), `zapret` 375 (▲ +175), `hajime` 167 (▲ +166), `github-pages` 134 (🆕 new)

**Most common tag combinations:** `github + SalatStealer + zapret` 6,656, `Mozi` 3,413, `exe + github + SalatStealer` 2,873, `mirai` 2,711, `github + SalatStealer` 2,218

**Where it is hosted:** 41% of URLs sit on a bare IP address; 6,576 different hosts, 722 serving malware right now.  
**Abused platforms:** 54% of URLs sit on shared platforms: GitHub 19,115, Discord 249, Google Drive 113, GitLab 109, Dropbox 91, Cloudflare Workers 67  
**File types:** (none) 9,825, zip 6,406, bat 5,675, sh 4,373, exe 4,234, woff2 1,806, rar 1,085, bin 242  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 3,206 | 8,309 |
| New since the previous run | 213 | 188 |
| First reported, last 24 h | 255 | 324 |
| First reported, last 7 days | 3,205 | 7,860 |
| …of them command-and-control | 610 | 7,800 |
| …delivery and other | 2,595 | 60 |


**Domains, top families (7 days):** Unknown Webinject 878, ClearFake 747, IClickFix 485, Unknown Loader 315, Vidar 246  
**Domains, top command-and-control families:** Vidar 246, Unknown malware 93, WARDENStealer 90, XWorm 49, Unknown Stealer 30  

**IP addresses, top families (7 days):** Unknown malware 7,255, Cobalt Strike 74, VShell 62, Sliver 58, PureRAT 44  
**IP addresses, top command-and-control families:** Unknown malware 7,236, Cobalt Strike 74, VShell 62, Sliver 58, PureRAT 43  
**Most reported ports:** 8787 (3,242), 443 (1,683), 8080 (521), 80 (457), 8443 (362), 3000 (324), 8444 (257), 8666 (237)  

**Also serving malware in URLhaus:** 96 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 5481 KB in 2.3 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 561 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 561 rows (last time 492) |
| ✅ | `threatfox: freshness` | newest hash is 7.8 h old |
| ✅ | `threatfox: freshness` | export file is 1.0 h old |
| ✅ | `threatfox: new items` | 69 new (recent average 54) |
| ✅ | `urlhaus: refresh` | not due: refreshed 2026-11-28 20:16 UTC (once a day) |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 3208 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 3206 rows (last time 3119) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.6 h old |
| ✅ | `threatfox domains: freshness` | export file is 1.0 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 9860 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 8309 rows (last time 8262) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.2 h old |
| ✅ | `threatfox ips: freshness` | export file is 1.0 h old |
| ✅ | `output safety` | 12 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
