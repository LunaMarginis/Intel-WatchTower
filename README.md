# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-08 02:15 UTC · **Health:** ⚠️ 27 checks passed, **2 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 419 | 90,232 |
| New since the previous run | 0 | 33,343 |
| Added in the last 24 hours | 0 | 26,428 |
| Added in the last 7 days | 419 | 65,517 |
| Online right now | – | 68,781 (76%) |
| Period the export covers | 122.2 h | 30.1 days |
| Newest entry | 33.5 h ago | 0 min ago |

_URL data refreshed 2026-12-08 02:15 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **stealler** | 77 | ▲ +74 | `█▂▁▃▂▁▁` | 12-01 14:36 | 95% | – |
| 2 | **Coinminer** | 76 | ▲ +55 | `▁▁▁▂█▁▁` | 12-02 15:41 | 95% | – |
| 3 | **Unknown malware** | 42 | 🆕 new | `▁█▁▁▁▁▁` | 12-03 15:12 | 100% | – |
| 4 | **VShell** | 31 | ▲ +26 | `▄▁▁▃█▁▁` | 12-02 15:40 | 95% | – |
| 5 | **Raven Stealer** | 17 | ▼ -21 | `█▃▁▆▂▁▁` | 12-02 15:40 | 95% | – |
| 6 | **Venus Stealer** | 13 | ▲ +10 | `▄▁▁█▃▁▁` | 12-02 15:40 | 95% | – |
| 7 | **Agent Tesla** | 10 | ▼ -6 | `█▂▁▁▁▁▁` | 12-01 14:36 | 95% | AgenTesla, AgentTesla, Negasteal |
| 8 | **MASS Logger** | 10 | ▲ +5 | `█▁▁▁▁▁▁` | 12-01 14:36 | 95% | – |
| 9 | **NetWire RC** | 10 | ▲ +6 | `█▄▁▄▁▁▁` | 12-01 14:37 | 95% | NetWeird, NetWire, Recam |
| 10 | **Formbook** | 9 | ▼ -8 | `█▅▁▁▁▁▁` | 12-01 14:36 | 95% | win.xloader |
**New hashes per day, last 14 days:** `▇▇▄▆▇▄▄█▇▁▆▇▁▁` (today 0, busiest day 107).

**Threat types:** payload 419  
**Reporter confidence in the latest export:** 95–100% (average 96%)  
**Tags (7 d):** STRU 37, ransomware 13, inc 8, incransom 8, eclipse 5  

_Archive: 3,659 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▁▁▁▂▁▂▁▁▁▂▂██▂` (last 24 h: 26,428, last 7 d: 65,517).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 65,015 | 64,262 |
| `js` | 59,365 | 59,100 |
| `DEVPOPPER` | 55,236 | 55,014 |
| `TxDataHiding` | 41,810 | 41,674 |
| `VSCode` | 19,151 | 19,065 |
| `Mozi` | 10,421 | – |
| `mirai` | 6,674 | – |
| `elf` | 5,109 | – |

_3,285 URLs (4%) carry no tag and are not counted above._

**Fastest growing this week:** `DEVPOPPER` 53,627 (▲ +53575), `js` 54,840 (▲ +52725), `github` 55,742 (▲ +51649), `TxDataHiding` 39,969 (▲ +39917), `VSCode` 14,867 (▲ +12765), `Mozi` 4,090 (▲ +2232)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 39,944, `DEVPOPPER + github + js + VSCode` 13,267, `Mozi` 4,186, `github + js + VSCode` 3,583, `mirai + Mozi` 2,874

**Where it is hosted:** 23% of URLs sit on a bare IP address; 7,040 different hosts, 957 serving malware right now.  
**Abused platforms:** 73% of URLs sit on shared platforms: GitHub 65,421, Discord 164, Dropbox 133, Google Drive 117, GitLab 84, Cloudflare Pages 38  
**File types:** (none) 40,135, ttf 12,191, js 8,278, woff2 5,654, mjs 5,552, sh 4,813, zip 3,878, exe 1,890  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,905 | 5,356 |
| New since the previous run | 257 | 380 |
| First reported, last 24 h | 672 | 957 |
| First reported, last 7 days | 2,903 | 4,898 |
| …of them command-and-control | 1,015 | 4,827 |
| …delivery and other | 1,888 | 71 |


**Domains, top families (7 days):** Unknown Loader 464, StrelaStealer 409, IClickFix 368, Vidar 318, ClearFake 257  
**Domains, top command-and-control families:** Vidar 318, GammaLoad 218, SalatStealer 154, Unknown malware 72, Unknown Stealer 26  

**IP addresses, top families (7 days):** Unknown malware 4,148, Remcos 87, Mirai 61, Drifter 61, PureRAT 53  
**IP addresses, top command-and-control families:** Unknown malware 4,133, Remcos 87, Drifter 61, PureRAT 53, Sliver 53  
**Most reported ports:** 443 (1,190), 8787 (1,062), 9119 (665), 80 (379), 8080 (314), 8443 (116), 8001 (41), 31337 (39)  

**Also serving malware in URLhaus:** 196 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6123 KB in 3.1 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 419 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 419 rows (last time 471) |
| ⚠️ | `threatfox: freshness` | newest hash is 33.5 h old |
| ✅ | `threatfox: freshness` | export file is 0.6 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 52 |
| ✅ | `urlhaus: download` | 22014 KB in 19.4 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 90232 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 90232 rows (last time 58700) |
| ✅ | `urlhaus: freshness` | export file is 0.3 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.3 h old |
| ✅ | `urlhaus: indicators` | 33343 new URLs and 1191 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2908 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2905 rows (last time 3118) |
| ✅ | `threatfox domains: freshness` | newest entry is 0.6 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.6 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 6400 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 5356 rows (last time 5357) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.7 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.6 h old |
| ✅ | `output safety` | 14 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
