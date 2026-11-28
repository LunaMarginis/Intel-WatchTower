# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-11-28 20:16 UTC · **Health:** ⚠️ 27 checks passed, **2 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 492 | 36,764 |
| New since the previous run | 0 | 1,038 |
| Added in the last 24 hours | 0 | 1,047 |
| Added in the last 7 days | 492 | 5,595 |
| Online right now | – | 16,553 (45%) |
| Period the export covers | 109.7 h | 30.8 days |
| Newest entry | 29.8 h ago | 0 min ago |

_URL data refreshed 2026-11-28 20:16 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 200 | ▲ +87 | `▁▁█▆▁▅▁` | 11-24 17:36 | 95% | ZStealer |
| 2 | **Raven Stealer** | 74 | ▼ -2 | `▁█▂▂▃▁▁` | 11-23 00:45 | 95% | – |
| 3 | **Vidar** | 36 | ▲ +27 | `▁█▁▄▂▂▁` | 11-23 00:45 | 95% | – |
| 4 | **NjRAT** | 25 | ▲ +11 | `▁█▁▁▄▂▁` | 11-23 00:45 | 95% | Bladabindi, Lime-Worm |
| 5 | **Agent Tesla** | 22 | ▲ +7 | `▁▆▁▁█▁▁` | 11-23 00:45 | 95% | AgenTesla, AgentTesla, Negasteal |
| 6 | **Formbook** | 22 | ▲ +4 | `▁▄▂▂█▂▁` | 11-23 15:29 | 95% | win.xloader |
| 7 | **ValleyRAT** | 12 | ▼ -6 | `▁█▁▁▆▁▁` | 11-23 00:45 | 95% | Winos |
| 8 | **MASS Logger** | 8 | ▬ 0 | `▁█▁▁█▁▁` | 11-23 15:29 | 95% | – |
| 9 | **VShell** | 8 | ▼ -1 | `▁█▁▁▁▁▁` | 11-23 00:46 | 95% | – |
| 10 | **AsyncRAT** | 7 | ▬ 0 | `▁█▃▆▃▁▁` | 11-23 00:45 | 95% | – |
**New hashes per day, last 14 days:** `▁▇▄▄▃▁█▁█▆▅▅▃▁` (today 0, busiest day 155).

**Threat types:** payload 492  
**Reporter confidence in the latest export:** 95–95% (average 95%)  

_Archive: 3,030 hashes collected so far (kept up to 400 days)._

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
| In the latest export | 3,119 | 8,262 |
| New since the previous run | 42 | 137 |
| First reported, last 24 h | 142 | 636 |
| First reported, last 7 days | 3,118 | 7,842 |
| …of them command-and-control | 578 | 7,783 |
| …delivery and other | 2,540 | 59 |


**Domains, top families (7 days):** Unknown Webinject 878, ClearFake 699, IClickFix 509, Unknown Loader 276, Vidar 244  
**Domains, top command-and-control families:** Vidar 244, Unknown malware 120, XWorm 48, Unknown Stealer 30, WARDENStealer 24  

**IP addresses, top families (7 days):** Unknown malware 7,242, Cobalt Strike 75, Sliver 62, VShell 60, Mirai 43  
**IP addresses, top command-and-control families:** Unknown malware 7,223, Cobalt Strike 75, Sliver 62, VShell 60, PureRAT 41  
**Most reported ports:** 8787 (3,247), 443 (1,751), 8080 (504), 80 (448), 8443 (342), 3000 (314), 8444 (257), 8666 (237)  

**Also serving malware in URLhaus:** 96 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 5418 KB in 1.9 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 492 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 492 rows (last time 508) |
| ⚠️ | `threatfox: freshness` | newest hash is 29.8 h old |
| ✅ | `threatfox: freshness` | export file is 0.6 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 54 |
| ✅ | `urlhaus: download` | 8221 KB in 2.2 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 36764 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 36764 rows (last time 41045) |
| ✅ | `urlhaus: freshness` | export file is 0.1 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.1 h old |
| ✅ | `urlhaus: indicators` | 1038 new URLs and 475 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 3121 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 3119 rows (last time 3296) |
| ✅ | `threatfox domains: freshness` | newest entry is 0.6 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.6 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 9812 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 8262 rows (last time 8336) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.2 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.6 h old |
| ✅ | `output safety` | 14 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
