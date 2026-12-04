# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-04 13:27 UTC · **Health:** ✅ all 29 checks passed

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 517 | 35,114 |
| New since the previous run | 95 | 3,307 |
| Added in the last 24 hours | 95 | 3,404 |
| Added in the last 7 days | 517 | 13,841 |
| Online right now | – | 14,849 (42%) |
| Period the export covers | 146.0 h | 30.6 days |
| Newest entry | 21.0 h ago | 0 min ago |

_URL data refreshed 2026-12-04 13:27 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 94 | ▼ -113 | `█▁▁▁▁▁▁` | 11-27 14:29 | 95% | ZStealer |
| 2 | **stealler** | 66 | ▲ +61 | `▁▁▁▇█▂▁` | 11-28 23:52 | 95% | – |
| 3 | **Unknown malware** | 42 | 🆕 new | `▁▁▁▁▁█▁` | 12-03 15:12 | 100% | – |
| 4 | **Coinminer** | 24 | ▲ +20 | `▂█▁▁▂▁▁` | 11-28 23:51 | 95% | – |
| 5 | **Raven Stealer** | 22 | ▼ -79 | `▄▂▇▁█▃▁` | 11-27 14:29 | 95% | – |
| 6 | **WannaCryptor** | 19 | ▲ +10 | `█▅▃▂▂▅▁` | 11-28 23:51 | 95% | Wana Decrypt0r, WannaCry, WannaCrypt |
| 7 | **SalatStealer** | 16 | ▲ +4 | `▂█▂▁▁▁▁` | 11-28 23:51 | 95% | – |
| 8 | **Quasar RAT** | 14 | ▲ +12 | `▁█▂▁▂▂▁` | 11-29 14:27 | 95% | CinaRAT, QuasarRAT, Yggdrasil |
| 9 | **Vidar** | 14 | ▼ -20 | `▁█▃▁▁▄▁` | 11-27 14:29 | 95% | – |
| 10 | **VShell** | 14 | ▲ +6 | `▁▄▃▁█▂▁` | 11-29 14:27 | 95% | – |
**New hashes per day, last 14 days:** `█▁█▆▅▅▃▄▅▃▃▆▅▁` (today 0, busiest day 155).

**Threat types:** payload 517  
**Reporter confidence in the latest export:** 95–100% (average 95%)  
**Tags (7 d):** STRU 37, eclipse 5, ransomware 5  

_Archive: 3,494 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▄▃▃▂▃▂▄▆▃█▄▄▅▇` (last 24 h: 3,404, last 7 d: 13,841).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 12,007 | 10,974 |
| `Mozi` | 6,721 | – |
| `mirai` | 6,023 | – |
| `js` | 5,718 | 5,663 |
| `VSCode` | 5,464 | 5,444 |
| `elf` | 4,610 | – |
| `zip` | 2,996 | 2,171 |
| `SalatStealer` | 2,497 | 2,335 |

_3,556 URLs (10%) carry no tag and are not counted above._

**Fastest growing this week:** `VSCode` 3,216 (▲ +2210), `js` 3,229 (▲ +2165), `github` 4,805 (▲ +2156), `vshell` 1,562 (🆕 new), `mirai` 2,491 (▲ +1404), `heyiwei` 1,250 (🆕 new)

**Most common tag combinations:** `Mozi` 3,885, `mirai` 3,462, `github + js + VSCode` 2,890, `DEVPOPPER + github + js + TxDataHiding + VSCode` 1,607, `github + SmartLoader + zip` 1,323

**Where it is hosted:** 55% of URLs sit on a bare IP address; 7,082 different hosts, 938 serving malware right now.  
**Abused platforms:** 36% of URLs sit on shared platforms: GitHub 12,030, Discord 210, Google Drive 127, Dropbox 115, GitLab 97, Cloudflare Workers 44  
**File types:** (none) 13,487, sh 4,771, zip 4,424, ttf 2,729, woff2 1,846, exe 1,810, m 751, i 675  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 1,850 | 4,691 |
| New since the previous run | 167 | 631 |
| First reported, last 24 h | 176 | 632 |
| First reported, last 7 days | 1,850 | 4,308 |
| …of them command-and-control | 643 | 4,243 |
| …delivery and other | 1,207 | 65 |


**Domains, top families (7 days):** IClickFix 611, ClearFake 379, Vidar 275, Unknown malware 98, Unknown Loader 96  
**Domains, top command-and-control families:** Vidar 275, WARDENStealer 89, Unknown malware 63, Unknown RAT 21, TgToxic 21  

**IP addresses, top families (7 days):** Unknown malware 3,640, Mirai 72, Remcos 69, PureRAT 68, Sliver 49  
**IP addresses, top command-and-control families:** Unknown malware 3,630, Remcos 69, PureRAT 68, Sliver 49, VShell 43  
**Most reported ports:** 443 (965), 8787 (913), 8080 (469), 9119 (363), 80 (312), 8443 (133), 3000 (78), 31337 (38)  

**Also serving malware in URLhaus:** 178 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 5818 KB in 3.4 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 517 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 517 rows (last time 507) |
| ✅ | `threatfox: freshness` | newest hash is 21.0 h old |
| ✅ | `threatfox: freshness` | export file is 0.9 h old |
| ✅ | `threatfox: new items` | 95 new (recent average 59) |
| ✅ | `urlhaus: download` | 7666 KB in 4.1 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 35114 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 35114 rows (last time 36284) |
| ✅ | `urlhaus: freshness` | export file is 0.2 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.2 h old |
| ✅ | `urlhaus: indicators` | 3307 new URLs and 731 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 1850 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 1850 rows (last time 1905) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.0 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.9 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 5619 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 4691 rows (last time 4946) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.0 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.9 h old |
| ✅ | `output safety` | 15 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
