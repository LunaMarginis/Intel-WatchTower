# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-13 04:38 UTC · **Health:** ⚠️ 27 checks passed, **2 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 271 | 121,518 |
| New since the previous run | 0 | 1,388 |
| Added in the last 24 hours | 0 | 1,406 |
| Added in the last 7 days | 271 | 90,308 |
| Online right now | – | 99,350 (82%) |
| Period the export covers | 103.8 h | 30.2 days |
| Newest entry | 2.2 days ago | 0 min ago |

_URL data refreshed 2026-12-13 04:38 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 73 | ▲ +70 | `▁▃▁▁█▁▁` | 12-08 15:33 | 95% | ZStealer |
| 2 | **Coinminer** | 65 | ▲ +32 | `▁▁▁▁█▁▁` | 12-06 16:44 | 95% | – |
| 3 | **VShell** | 18 | ▬ 0 | `▁▁▁▁▁▁▁` | 12-06 16:45 | 95% | – |
| 4 | **NjRAT** | 17 | ▲ +9 | `▁▁▁█▄▁▁` | 12-06 16:44 | 95% | Bladabindi, Lime-Worm |
| 5 | **SalatStealer** | 13 | ▼ -4 | `▁▁▁█▁▁▁` | 12-06 16:45 | 95% | – |
| 6 | **stealler** | 8 | ▼ -66 | `▁▃▁▁█▁▁` | 12-06 16:44 | 95% | – |
| 7 | **Vidar** | 7 | ▼ -9 | `▁▁▁█▂▁▁` | 12-10 03:31 | 95% | – |
| 8 | **Agent Tesla** | 6 | ▼ -7 | `▁▆▁█▃▁▁` | 12-08 15:33 | 95% | AgenTesla, AgentTesla, Negasteal |
| 9 | **FurBall** | 6 | 🆕 new | `▁▁█▁▁▁▁` | 12-09 08:15 | 100% | – |
| 10 | **Quasar RAT** | 6 | ▼ -8 | `▁▁▁█▅▁▁` | 12-10 03:31 | 95% | CinaRAT, QuasarRAT, Yggdrasil |
**New hashes per day, last 14 days:** `▄▄█▇▁▆▇▁▃▂▅▆▁▁` (today 0, busiest day 107).

**Threat types:** payload 271  
**Reporter confidence in the latest export:** 50–100% (average 95%)  
**Tags (7 d):** Android 8, PrivaraUnmask 8, APT-C-50 6, FurBall 6, Aberebot 1, 888RAT 1  

_Archive: 3,835 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▂▁▁▁▂▂██▆▄▂▁▁▁` (last 24 h: 1,406, last 7 d: 90,308).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 95,739 | 95,011 |
| `js` | 89,902 | 89,393 |
| `DEVPOPPER` | 86,527 | 86,089 |
| `TxDataHiding` | 67,020 | 66,713 |
| `VSCode` | 26,379 | 26,224 |
| `Mozi` | 10,325 | – |
| `mirai` | 6,341 | – |
| `elf` | 4,998 | – |

_3,783 URLs (3%) carry no tag and are not counted above._

**Fastest growing this week:** `DEVPOPPER` 83,041 (▲ +81161), `github` 83,652 (▲ +77087), `js` 81,948 (▲ +76490), `TxDataHiding` 63,737 (▲ +62292), `VSCode` 20,136 (▲ +16150), `py` 1,247 (🆕 new)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 63,232, `DEVPOPPER + github + js + VSCode` 19,346, `Mozi` 4,762, `github + js + VSCode` 3,583, `mirai + Mozi` 2,472

**Where it is hosted:** 18% of URLs sit on a bare IP address; 7,149 different hosts, 1,041 serving malware right now.  
**Abused platforms:** 80% of URLs sit on shared platforms: GitHub 96,189, Dropbox 140, Discord 124, Google Drive 96, GitLab 79, Cloudflare R2 50  
**File types:** (none) 57,530, ttf 17,081, js 11,991, woff2 7,894, mjs 6,626, sh 4,985, zip 3,090, exe 2,093  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,244 | 7,500 |
| New since the previous run | 139 | 475 |
| First reported, last 24 h | 126 | 468 |
| First reported, last 7 days | 2,241 | 6,892 |
| …of them command-and-control | 784 | 6,824 |
| …delivery and other | 1,457 | 68 |


**Domains, top families (7 days):** StrelaStealer 390, Unknown Loader 361, Vidar 315, ClearFake 249, GammaLoad 218  
**Domains, top command-and-control families:** Vidar 315, GammaLoad 218, Unknown malware 51, Astaroth 30, Unknown RAT 17  

**IP addresses, top families (7 days):** Unknown malware 5,951, Cobalt Strike 173, VShell 100, Sliver 91, Mirai 67  
**IP addresses, top command-and-control families:** Unknown malware 5,940, Cobalt Strike 173, VShell 100, Sliver 91, Potassium 65  
**Most reported ports:** 8787 (1,565), 443 (1,531), 9119 (1,153), 80 (752), 8080 (232), 8443 (117), 19119 (77), 3333 (63)  

**Also serving malware in URLhaus:** 128 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6384 KB in 35.3 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 271 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 271 rows (last time 341) |
| ⚠️ | `threatfox: freshness` | newest hash is 52.1 h old |
| ✅ | `threatfox: freshness` | export file is 1.0 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 45 |
| ✅ | `urlhaus: download` | 30199 KB in 170.1 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 121518 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 121518 rows (last time 120888) |
| ✅ | `urlhaus: freshness` | export file is 0.3 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.3 h old |
| ✅ | `urlhaus: indicators` | 1388 new URLs and 738 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2245 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2244 rows (last time 2611) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.3 h old |
| ✅ | `threatfox domains: freshness` | export file is 1.0 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 9007 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 7500 rows (last time 7529) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.4 h old |
| ✅ | `threatfox ips: freshness` | export file is 1.0 h old |
| ✅ | `output safety` | 14 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
