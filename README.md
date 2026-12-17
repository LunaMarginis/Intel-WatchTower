# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-17 17:57 UTC · **Health:** ✅ all 29 checks passed

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 331 | 152,649 |
| New since the previous run | 87 | 5,009 |
| Added in the last 24 hours | 87 | 5,681 |
| Added in the last 7 days | 331 | 36,346 |
| Online right now | – | 128,953 (84%) |
| Period the export covers | 160.0 h | 30.7 days |
| Newest entry | 1.5 h ago | 0 min ago |

_URL data refreshed 2026-12-17 17:57 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 133 | ▲ +116 | `▆▁▁█▁▁▁` | 12-11 00:31 | 95% | ZStealer |
| 2 | **DarkComet** | 51 | 🆕 new | `▁▁▁▁▁▁█` | 12-17 16:28 | 95% | Breut, Fynloski, klovbot |
| 3 | **AsyncRAT** | 18 | ▲ +15 | `▃▁▁▁▆▁█` | 12-11 00:31 | 95% | – |
| 4 | **GCleaner** | 14 | 🆕 new | `▁▁▁▂▁▁█` | 12-14 16:30 | 95% | – |
| 5 | **DanaBot** | 10 | 🆕 new | `▁▁▁▁█▁▁` | 12-15 15:34 | 95% | DanaTools |
| 6 | **Coinminer** | 8 | ▼ -65 | `█▁▁▆▆▁▃` | 12-11 00:31 | 95% | – |
| 7 | **Vidar** | 6 | ▼ -4 | `▃▁▁▆█▁▁` | 12-11 00:32 | 95% | – |
| 8 | **Formbook** | 5 | ▲ +3 | `▁▁▁▁▆▁█` | 12-15 15:34 | 95% | win.xloader |
| 9 | **NjRAT** | 5 | ▼ -7 | `█▁▁▁▁▁▁` | 12-11 00:31 | 95% | Bladabindi, Lime-Worm |
| 10 | **Stealc** | 5 | ▲ +2 | `▁▁▁▁█▁▁` | 12-15 15:34 | 95% | – |
**New hashes per day, last 14 days:** `▁▆█▁▃▂▅▇▁▁█▆▁▇` (today 87, busiest day 95).

**Threat types:** payload 331  
**Reporter confidence in the latest export:** 75–100% (average 95%)  
**Tags (7 d):** rat 1, APT 1, DGA 1, HeraldWerewolf 1, lnk 1, Telegram 1, Telemancon 1, TMCShell 1  

_Archive: 4,084 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▂▂██▆▄▂▁▁▄▂▃▃▂` (last 24 h: 5,681, last 7 d: 36,346).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 123,627 | 122,930 |
| `DEVPOPPER` | 113,071 | 112,574 |
| `js` | 112,729 | 112,156 |
| `TxDataHiding` | 88,087 | 87,729 |
| `VSCode` | 32,793 | 32,632 |
| `Mozi` | 10,550 | – |
| `mirai` | 6,268 | – |
| `py` | 6,176 | 6,168 |

_4,736 URLs (3%) carry no tag and are not counted above._

**Fastest growing this week:** `py` 4,929 (▲ +3682), `DEVBOX` 2,126 (▲ +2062), `SalatStealer` 1,448 (▲ +1249), `exe` 703 (▲ +418), `ua-wget` 550 (▲ +136), `TAJAPPS` 95 (🆕 new)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 78,795, `DEVPOPPER + github + js + VSCode` 23,067, `DEVPOPPER + github + py + TxDataHiding` 6,176, `Mozi` 5,272, `github + js + VSCode` 3,583

**Where it is hosted:** 15% of URLs sit on a bare IP address; 7,428 different hosts, 1,017 serving malware right now.  
**Abused platforms:** 83% of URLs sit on shared platforms: GitHub 126,186, Dropbox 140, GitLab 119, Google Drive 96, Discord 91, Cloudflare R2 57  
**File types:** (none) 69,889, ttf 19,140, js 15,200, woff2 11,712, mjs 7,865, py 6,197, sh 5,117, exe 3,550  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 1,894 | 5,988 |
| New since the previous run | 549 | 487 |
| First reported, last 24 h | 618 | 1,012 |
| First reported, last 7 days | 1,897 | 5,559 |
| …of them command-and-control | 1,221 | 5,497 |
| …delivery and other | 676 | 62 |


**Domains, top families (7 days):** AsyncRAT 413, Unknown malware 365, ClearFake 315, Vidar 308, StrelaStealer 135  
**Domains, top command-and-control families:** AsyncRAT 413, Vidar 306, Unknown malware 265, Agent Tesla 31, WARDENStealer 23  

**IP addresses, top families (7 days):** Unknown malware 4,445, Cobalt Strike 192, VShell 137, Sliver 120, Mirai 104  
**IP addresses, top command-and-control families:** Unknown malware 4,432, Cobalt Strike 192, VShell 137, Sliver 120, Potassium 80  
**Most reported ports:** 443 (1,451), 8787 (1,237), 80 (588), 9119 (333), 8080 (263), 8443 (258), 2096 (121), 9999 (80)  

**Also serving malware in URLhaus:** 160 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6646 KB in 7.0 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 331 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 331 rows (last time 244) |
| ✅ | `threatfox: freshness` | newest hash is 1.5 h old |
| ✅ | `threatfox: freshness` | export file is 0.3 h old |
| ✅ | `threatfox: new items` | 87 new (recent average 28) |
| ✅ | `urlhaus: download` | 38282 KB in 57.6 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 152649 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 152649 rows (last time 148174) |
| ✅ | `urlhaus: freshness` | export file is 0.5 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.5 h old |
| ✅ | `urlhaus: indicators` | 5009 new URLs and 715 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 1894 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 1894 rows (last time 1406) |
| ✅ | `threatfox domains: freshness` | newest entry is 0.4 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.3 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 6973 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 5988 rows (last time 6215) |
| ✅ | `threatfox ips: freshness` | newest entry is 0.6 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.3 h old |
| ✅ | `output safety` | 15 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
