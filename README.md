# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-05 20:39 UTC · **Health:** ✅ all 29 checks passed

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 534 | 36,890 |
| New since the previous run | 70 | 2,598 |
| Added in the last 24 hours | 70 | 2,008 |
| Added in the last 7 days | 534 | 13,906 |
| Online right now | – | 16,120 (44%) |
| Period the export covers | 160.7 h | 30.9 days |
| Newest entry | 4.1 h ago | 0 min ago |

_URL data refreshed 2026-12-05 20:39 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **stealler** | 75 | ▲ +74 | `▁▁▇█▂▁▃` | 11-28 23:52 | 95% | – |
| 2 | **ZStealer** | 50 | ▼ -150 | `█▁▁█▁▁█` | 11-28 23:51 | 95% | ZStealer |
| 3 | **Unknown malware** | 42 | 🆕 new | `▁▁▁▁█▁▁` | 12-03 15:12 | 100% | – |
| 4 | **Coinminer** | 35 | ▲ +31 | `█▁▁▂▁▁▅` | 11-28 23:51 | 95% | – |
| 5 | **Raven Stealer** | 27 | ▼ -47 | `▂▇▁█▃▁▆` | 11-28 23:51 | 95% | – |
| 6 | **SalatStealer** | 19 | ▲ +15 | `█▂▁▁▁▁▃` | 11-28 23:51 | 95% | – |
| 7 | **WannaCryptor** | 19 | ▲ +12 | `█▅▃▃█▁▁` | 11-28 23:51 | 95% | Wana Decrypt0r, WannaCry, WannaCrypt |
| 8 | **VShell** | 18 | ▲ +10 | `▄▃▁█▂▁▅` | 11-29 14:27 | 95% | – |
| 9 | **Vidar** | 16 | ▼ -20 | `█▃▁▁▄▁▅` | 11-29 14:27 | 95% | – |
| 10 | **ValleyRAT** | 15 | ▲ +3 | `▁█▁▁▅▁█` | 11-28 23:51 | 95% | Winos |
**New hashes per day, last 14 days:** `▁█▆▅▅▃▄▅▃▃▆▅▁▄` (today 70, busiest day 155).

**Threat types:** payload 534  
**Reporter confidence in the latest export:** 95–100% (average 95%)  
**Tags (7 d):** STRU 37, ransomware 13, inc 8, incransom 8, eclipse 5  

_Archive: 3,564 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▃▂▂▂▂▃▅▂▇▄▄▄█▅` (last 24 h: 2,008, last 7 d: 13,906).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 12,419 | 11,614 |
| `Mozi` | 7,007 | – |
| `mirai` | 6,672 | – |
| `js` | 6,329 | 6,260 |
| `VSCode` | 6,057 | 6,033 |
| `elf` | 5,075 | – |
| `zip` | 2,813 | 2,221 |
| `SalatStealer` | 2,475 | 2,318 |

_3,588 URLs (10%) carry no tag and are not counted above._

**Fastest growing this week:** `js` 3,830 (▲ +3456), `VSCode` 3,800 (▲ +3440), `github` 4,940 (▲ +2760), `vshell` 1,774 (🆕 new), `elf` 1,958 (▲ +1204), `Mozi` 2,346 (▲ +1152)

**Most common tag combinations:** `Mozi` 4,017, `mirai` 3,676, `github + js + VSCode` 3,396, `DEVPOPPER + github + js + TxDataHiding + VSCode` 1,607, `github + SmartLoader + zip` 1,327

**Where it is hosted:** 56% of URLs sit on a bare IP address; 7,145 different hosts, 974 serving malware right now.  
**Abused platforms:** 36% of URLs sit on shared platforms: GitHub 12,483, Discord 203, Dropbox 125, Google Drive 119, GitLab 96, MediaFire 42  
**File types:** (none) 13,934, sh 4,850, zip 4,246, ttf 3,327, exe 1,878, woff2 1,856, m 1,091, i 903  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,063 | 4,466 |
| New since the previous run | 342 | 95 |
| First reported, last 24 h | 425 | 471 |
| First reported, last 7 days | 2,063 | 4,086 |
| …of them command-and-control | 767 | 4,021 |
| …delivery and other | 1,296 | 65 |


**Domains, top families (7 days):** IClickFix 604, ClearFake 364, Vidar 280, SalatStealer 154, Unknown Loader 133  
**Domains, top command-and-control families:** Vidar 280, SalatStealer 154, Unknown malware 50, WARDENStealer 33, Unknown Stealer 21  

**IP addresses, top families (7 days):** Unknown malware 3,410, Remcos 73, Mirai 70, PureRAT 59, Sliver 49  
**IP addresses, top command-and-control families:** Unknown malware 3,396, Remcos 73, PureRAT 59, Sliver 49, Drifter 48  
**Most reported ports:** 8787 (843), 443 (805), 8080 (460), 9119 (437), 80 (289), 8443 (119), 3000 (43), 8001 (41)  

**Also serving malware in URLhaus:** 166 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 5925 KB in 35.6 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 534 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 534 rows (last time 464) |
| ✅ | `threatfox: freshness` | newest hash is 4.1 h old |
| ✅ | `threatfox: freshness` | export file is 1.0 h old |
| ✅ | `threatfox: new items` | 70 new (recent average 43) |
| ✅ | `urlhaus: download` | 8056 KB in 2.3 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 36890 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 36890 rows (last time 35114) |
| ✅ | `urlhaus: freshness` | export file is 0.2 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.2 h old |
| ✅ | `urlhaus: indicators` | 2598 new URLs and 1032 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2066 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2063 rows (last time 1837) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.1 h old |
| ✅ | `threatfox domains: freshness` | export file is 1.0 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 5355 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 4466 rows (last time 4540) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.6 h old |
| ✅ | `threatfox ips: freshness` | export file is 1.0 h old |
| ✅ | `output safety` | 15 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
