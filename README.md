# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-07 08:30 UTC · **Health:** ⚠️ 21 checks passed, **1 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 471 | 58,700 |
| New since the previous run | 0 | 22,487 |
| Added in the last 24 hours | 95 | 22,450 |
| Added in the last 7 days | 471 | 35,683 |
| Online right now | – | 37,117 (63%) |
| Period the export covers | 146.1 h | 30.9 days |
| Newest entry | 15.7 h ago | 0 min ago |

_URL data refreshed 2026-12-06 20:41 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **stealler** | 78 | ▲ +76 | `▇█▂▁▃▂▁` | 11-30 14:39 | 95% | – |
| 2 | **Coinminer** | 77 | ▲ +53 | `▁▁▁▁▂█▁` | 11-30 14:39 | 95% | – |
| 3 | **Unknown malware** | 42 | 🆕 new | `▁▁█▁▁▁▁` | 12-03 15:12 | 100% | – |
| 4 | **VShell** | 33 | ▲ +23 | `▁▄▁▁▃█▁` | 11-30 14:39 | 95% | – |
| 5 | **Raven Stealer** | 24 | ▼ -20 | `▁█▃▁▆▂▁` | 11-30 14:39 | 95% | – |
| 6 | **Agent Tesla** | 13 | ▼ -8 | `▇█▂▁▁▁▁` | 11-30 14:39 | 95% | AgenTesla, AgentTesla, Negasteal |
| 7 | **ValleyRAT** | 13 | ▲ +6 | `▁▁▅▁█▁▁` | 11-30 14:39 | 95% | Winos |
| 8 | **Venus Stealer** | 13 | ▲ +10 | `▁▄▁▁█▃▁` | 12-02 15:40 | 95% | – |
| 9 | **MASS Logger** | 11 | ▲ +3 | `██▁▁▁▁▁` | 11-30 14:39 | 95% | – |
| 10 | **NetWire RC** | 11 | ▲ +8 | `▂█▄▁▄▁▁` | 11-30 14:39 | 95% | NetWeird, NetWire, Recam |
**New hashes per day, last 14 days:** `█▇▇▄▆▇▄▄█▇▁▆▇▁` (today 0, busiest day 107).

**Threat types:** payload 471  
**Reporter confidence in the latest export:** 95–100% (average 96%)  
**Tags (7 d):** STRU 37, ransomware 13, inc 8, incransom 8, eclipse 5  

_Archive: 3,659 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▁▁▁▁▁▂▁▂▁▁▂▂▂█` (last 24 h: 22,450, last 7 d: 35,683).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 33,068 | 32,190 |
| `js` | 27,002 | 26,754 |
| `DEVPOPPER` | 22,874 | 22,663 |
| `TxDataHiding` | 17,701 | 17,566 |
| `VSCode` | 10,872 | 10,796 |
| `Mozi` | 7,220 | – |
| `mirai` | 6,894 | – |
| `elf` | 5,098 | – |

_3,628 URLs (6%) carry no tag and are not counted above._

**Fastest growing this week:** `js` 24,501 (▲ +24396), `github` 25,735 (▲ +23859), `DEVPOPPER` 21,266 (▲ +21200), `TxDataHiding` 15,861 (▲ +15795), `VSCode` 8,613 (▲ +8521), `vshell` 1,829 (▲ +1827)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 15,859, `DEVPOPPER + github + js + VSCode` 5,015, `Mozi` 4,079, `mirai` 3,886, `github + js + VSCode` 3,583

**Where it is hosted:** 36% of URLs sit on a bare IP address; 7,133 different hosts, 982 serving malware right now.  
**Abused platforms:** 58% of URLs sit on shared platforms: GitHub 33,477, Discord 198, Dropbox 129, Google Drive 119, GitLab 86, MediaFire 39  
**File types:** (none) 22,166, ttf 6,581, sh 4,955, js 4,360, zip 4,110, mjs 3,592, woff2 3,336, exe 2,053  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 3,118 | 5,357 |
| New since the previous run | 478 | 637 |
| First reported, last 24 h | 1,122 | 723 |
| First reported, last 7 days | 3,116 | 4,935 |
| …of them command-and-control | 1,090 | 4,858 |
| …delivery and other | 2,026 | 77 |


**Domains, top families (7 days):** IClickFix 596, Unknown Loader 463, Vidar 350, StrelaStealer 333, ClearFake 280  
**Domains, top command-and-control families:** Vidar 350, GammaLoad 218, SalatStealer 154, Unknown malware 68, WARDENStealer 28  

**IP addresses, top families (7 days):** Unknown malware 4,174, Remcos 85, Mirai 66, PureRAT 60, Sliver 57  
**IP addresses, top command-and-control families:** Unknown malware 4,155, Remcos 85, PureRAT 60, Sliver 57, Drifter 50  
**Most reported ports:** 443 (1,151), 8787 (1,053), 9119 (688), 8080 (355), 80 (347), 8443 (119), 31337 (42), 8001 (41)  

**Also serving malware in URLhaus:** 181 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6088 KB in 6.2 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 471 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 471 rows (last time 471) |
| ✅ | `threatfox: freshness` | newest hash is 15.7 h old |
| ✅ | `threatfox: freshness` | export file is 0.9 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 52 |
| ✅ | `urlhaus: refresh` | not due: refreshed 2026-12-06 20:41 UTC (once a day) |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 3121 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 3118 rows (last time 2706) |
| ✅ | `threatfox domains: freshness` | newest entry is 0.9 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.9 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 6386 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 5357 rows (last time 4891) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.2 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.9 h old |
| ✅ | `output safety` | 11 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
