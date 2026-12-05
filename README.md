# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-05 07:59 UTC · **Health:** ⚠️ 20 checks passed, **2 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 464 | 35,114 |
| New since the previous run | 0 | 3,307 |
| Added in the last 24 hours | 0 | 3,404 |
| Added in the last 7 days | 464 | 13,841 |
| Online right now | – | 14,849 (42%) |
| Period the export covers | 112.6 h | 30.6 days |
| Newest entry | 39.5 h ago | 0 min ago |

_URL data refreshed 2026-12-04 13:27 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **stealler** | 66 | ▲ +65 | `▁▁▇█▂▁▁` | 11-28 23:52 | 95% | – |
| 2 | **ZStealer** | 49 | ▼ -151 | `█▁▁█▁▁▁` | 11-28 23:51 | 95% | ZStealer |
| 3 | **Unknown malware** | 42 | 🆕 new | `▁▁▁▁█▁▁` | 12-03 15:12 | 100% | – |
| 4 | **Coinminer** | 24 | ▲ +20 | `█▁▁▂▁▁▁` | 11-28 23:51 | 95% | – |
| 5 | **Raven Stealer** | 21 | ▼ -58 | `▂▇▁█▃▁▁` | 11-28 23:51 | 95% | – |
| 6 | **WannaCryptor** | 19 | ▲ +11 | `█▅▃▃█▁▁` | 11-28 23:51 | 95% | Wana Decrypt0r, WannaCry, WannaCrypt |
| 7 | **SalatStealer** | 16 | ▲ +10 | `█▂▁▁▁▁▁` | 11-28 23:51 | 95% | – |
| 8 | **Quasar RAT** | 14 | ▲ +12 | `█▂▁▂▂▁▁` | 11-29 14:27 | 95% | CinaRAT, QuasarRAT, Yggdrasil |
| 9 | **VShell** | 14 | ▲ +6 | `▄▃▁█▂▁▁` | 11-29 14:27 | 95% | – |
| 10 | **Agent Tesla** | 13 | ▼ -9 | `▁▅▇█▂▁▁` | 11-30 14:39 | 95% | AgenTesla, AgentTesla, Negasteal |
**New hashes per day, last 14 days:** `▁█▆▅▅▃▄▅▃▃▆▅▁▁` (today 0, busiest day 155).

**Threat types:** payload 464  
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
| In the latest export | 1,837 | 4,540 |
| New since the previous run | 123 | 489 |
| First reported, last 24 h | 191 | 621 |
| First reported, last 7 days | 1,838 | 4,177 |
| …of them command-and-control | 623 | 4,116 |
| …delivery and other | 1,215 | 61 |


**Domains, top families (7 days):** IClickFix 602, ClearFake 362, Vidar 282, Unknown Loader 131, WARDENStealer 91  
**Domains, top command-and-control families:** Vidar 282, WARDENStealer 91, Unknown malware 52, TgToxic 21, Unknown Stealer 18  

**IP addresses, top families (7 days):** Unknown malware 3,504, Remcos 72, Mirai 70, PureRAT 61, Sliver 49  
**IP addresses, top command-and-control families:** Unknown malware 3,494, Remcos 72, PureRAT 61, Sliver 49, Drifter 47  
**Most reported ports:** 443 (859), 8787 (849), 8080 (470), 9119 (438), 80 (288), 8443 (129), 3000 (53), 8001 (41)  

**Also serving malware in URLhaus:** 159 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 5877 KB in 5.0 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 464 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 464 rows (last time 517) |
| ⚠️ | `threatfox: freshness` | newest hash is 39.5 h old |
| ✅ | `threatfox: freshness` | export file is 0.3 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 58 |
| ✅ | `urlhaus: refresh` | not due: refreshed 2026-12-04 13:27 UTC (once a day) |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 1837 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 1837 rows (last time 1850) |
| ✅ | `threatfox domains: freshness` | newest entry is 0.9 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.3 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 5406 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 4540 rows (last time 4691) |
| ✅ | `threatfox ips: freshness` | newest entry is 0.3 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.3 h old |
| ✅ | `output safety` | 11 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
