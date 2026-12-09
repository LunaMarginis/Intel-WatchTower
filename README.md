# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-09 11:38 UTC · **Health:** ⚠️ 21 checks passed, **1 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 400 | 106,542 |
| New since the previous run | 8 | 16,315 |
| Added in the last 24 hours | 33 | 20,848 |
| Added in the last 7 days | 400 | 80,660 |
| Online right now | – | 84,538 (79%) |
| Period the export covers | 162.2 h | 31.0 days |
| Newest entry | 1.8 h ago | 0 min ago |

_URL data refreshed 2026-12-08 23:37 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **Coinminer** | 76 | ▲ +55 | `▁▁▂█▁▁▁` | 12-02 15:41 | 95% | – |
| 2 | **stealler** | 51 | ▲ +22 | `▄▁█▄▁▂▁` | 12-02 15:41 | 95% | – |
| 3 | **Unknown malware** | 42 | 🆕 new | `█▁▁▁▁▁▁` | 12-03 15:12 | 100% | – |
| 4 | **VShell** | 31 | ▲ +26 | `▁▁▃█▁▁▁` | 12-02 15:40 | 95% | – |
| 5 | **ZStealer** | 18 | ▼ -143 | `▁▁▁▁▁█▁` | 12-02 15:41 | 95% | ZStealer |
| 6 | **Raven Stealer** | 17 | ▼ -16 | `▃▁█▂▁▁▁` | 12-02 15:40 | 95% | – |
| 7 | **Venus Stealer** | 13 | ▲ +10 | `▁▁█▃▁▁▁` | 12-02 15:40 | 95% | – |
| 8 | **NetWire RC** | 9 | ▲ +4 | `█▁█▁▁▁▁` | 12-02 15:40 | 95% | NetWeird, NetWire, Recam |
| 9 | **Agent Tesla** | 8 | ▼ -12 | `▅▁▁▁▁█▁` | 12-02 15:40 | 95% | AgenTesla, AgentTesla, Negasteal |
| 10 | **CrossRAT** | 8 | ▲ +5 | `█▁▁▁▁▅▁` | 12-02 15:40 | 95% | Trupto |
**New hashes per day, last 14 days:** `▇▄▆▇▄▄█▇▁▆▇▁▃▂` (today 8, busiest day 107).

**Threat types:** payload 400  
**Reporter confidence in the latest export:** 50–100% (average 96%)  
**Tags (7 d):** STRU 37, ransomware 13, inc 8, incransom 8, Android 8, PrivaraUnmask 8, APT-C-50 6, FurBall 6  

_Archive: 3,692 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▁▁▁▂▁▂▁▁▁▂▂██▆` (last 24 h: 20,848, last 7 d: 80,660).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 80,826 | 80,069 |
| `js` | 75,140 | 74,857 |
| `DEVPOPPER` | 70,993 | 70,769 |
| `TxDataHiding` | 54,497 | 54,359 |
| `VSCode` | 22,296 | 22,210 |
| `Mozi` | 10,657 | – |
| `mirai` | 6,714 | – |
| `elf` | 5,215 | 1,289 |

_3,327 URLs (3%) carry no tag and are not counted above._

**Fastest growing this week:** `DEVPOPPER` 69,380 (▲ +69328), `js` 70,427 (▲ +68137), `github` 71,222 (▲ +66972), `TxDataHiding` 52,656 (▲ +52608), `VSCode` 17,831 (▲ +15557), `vshell` 1,965 (▲ +1963)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 52,558, `DEVPOPPER + github + js + VSCode` 16,335, `Mozi` 4,397, `github + js + VSCode` 3,583, `mirai + Mozi` 2,874

**Where it is hosted:** 20% of URLs sit on a bare IP address; 7,204 different hosts, 959 serving malware right now.  
**Abused platforms:** 77% of URLs sit on shared platforms: GitHub 81,234, Discord 165, Dropbox 136, Google Drive 117, GitLab 87, Cloudflare Pages 38  
**File types:** (none) 50,373, ttf 14,534, js 10,308, woff2 6,400, mjs 6,134, sh 4,971, zip 3,910, exe 1,904  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,712 | 6,828 |
| New since the previous run | 109 | 846 |
| First reported, last 24 h | 184 | 1,100 |
| First reported, last 7 days | 2,709 | 6,355 |
| …of them command-and-control | 983 | 6,282 |
| …delivery and other | 1,726 | 73 |


**Domains, top families (7 days):** StrelaStealer 492, Unknown Loader 458, Vidar 325, ClearFake 248, GammaLoad 218  
**Domains, top command-and-control families:** Vidar 325, GammaLoad 218, SalatStealer 154, Unknown malware 64, Unknown RAT 21  

**IP addresses, top families (7 days):** Unknown malware 5,651, Sliver 71, Mirai 66, Remcos 60, Drifter 52  
**IP addresses, top command-and-control families:** Unknown malware 5,637, Sliver 71, Remcos 60, Drifter 52, PureRAT 47  
**Most reported ports:** 443 (1,364), 8787 (1,316), 9119 (1,237), 80 (397), 8080 (269), 8443 (110), 19119 (72), 9120 (57)  

**Also serving malware in URLhaus:** 192 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6232 KB in 9.7 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 400 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 400 rows (last time 392) |
| ✅ | `threatfox: freshness` | newest hash is 1.8 h old |
| ✅ | `threatfox: freshness` | export file is 1.0 h old |
| ⚠️ | `threatfox: new items` | 8 new far below the recent average of 49 |
| ✅ | `urlhaus: refresh` | not due: refreshed 2026-12-08 23:37 UTC (once a day) |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2716 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2712 rows (last time 2719) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.6 h old |
| ✅ | `threatfox domains: freshness` | export file is 1.0 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 7942 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 6828 rows (last time 6295) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.8 h old |
| ✅ | `threatfox ips: freshness` | export file is 1.0 h old |
| ✅ | `output safety` | 12 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
