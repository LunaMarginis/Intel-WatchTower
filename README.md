# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-12 05:56 UTC · **Health:** ⚠️ 27 checks passed, **2 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 341 | 120,888 |
| New since the previous run | 0 | 810 |
| Added in the last 24 hours | 0 | 810 |
| Added in the last 7 days | 341 | 92,475 |
| Online right now | – | 98,713 (82%) |
| Period the export covers | 136.8 h | 30.2 days |
| Newest entry | 29.4 h ago | 0 min ago |

_URL data refreshed 2026-12-12 05:56 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **Coinminer** | 76 | ▲ +52 | `█▁▁▁▁▁▁` | 12-05 16:32 | 95% | – |
| 2 | **ZStealer** | 74 | ▲ +25 | `▁▁▃▁▁█▁` | 12-05 16:32 | 95% | ZStealer |
| 3 | **VShell** | 22 | ▲ +8 | `█▁▁▁▁▁▁` | 12-05 16:33 | 95% | – |
| 4 | **NjRAT** | 17 | ▲ +8 | `▂▁▁▁█▄▁` | 12-06 16:44 | 95% | Bladabindi, Lime-Worm |
| 5 | **stealler** | 17 | ▼ -49 | `█▁▃▁▁▆▁` | 12-05 16:32 | 95% | – |
| 6 | **SalatStealer** | 16 | ▬ 0 | `▂▁▁▁█▁▁` | 12-05 16:32 | 95% | – |
| 7 | **Venus Stealer** | 13 | ▲ +7 | `█▁▁▁▅█▁` | 12-05 16:32 | 95% | – |
| 8 | **ValleyRAT** | 11 | ▲ +1 | `▁▁▁▁█▁▁` | 12-05 16:32 | 95% | Winos |
| 9 | **Vidar** | 11 | ▼ -1 | `▁▁▁▁█▂▁` | 12-05 16:32 | 95% | – |
| 10 | **INC** | 8 | 🆕 new | `▁▁▁▁▁▁▁` | 12-05 07:43 | 100% | – |
**New hashes per day, last 14 days:** `▇▄▄█▇▁▆▇▁▃▂▅▆▁` (today 0, busiest day 107).

**Threat types:** payload 341  
**Reporter confidence in the latest export:** 50–100% (average 95%)  
**Tags (7 d):** inc 8, incransom 8, ransomware 8, Android 8, PrivaraUnmask 8, APT-C-50 6, FurBall 6, Aberebot 1  

_Archive: 3,835 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▁▂▁▁▁▂▂██▆▄▂▁▁` (last 24 h: 810, last 7 d: 92,475).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 95,251 | 94,510 |
| `js` | 89,251 | 88,747 |
| `DEVPOPPER` | 86,246 | 85,808 |
| `TxDataHiding` | 66,739 | 66,432 |
| `VSCode` | 25,733 | 25,578 |
| `Mozi` | 10,383 | – |
| `mirai` | 6,393 | – |
| `elf` | 4,952 | – |

_3,708 URLs (3%) carry no tag and are not counted above._

**Fastest growing this week:** `DEVPOPPER` 84,292 (▲ +83936), `github` 84,998 (▲ +80333), `js` 83,226 (▲ +79687), `TxDataHiding` 64,898 (▲ +64887), `VSCode` 19,964 (▲ +16443), `py` 1,247 (🆕 new)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 63,232, `DEVPOPPER + github + js + VSCode` 19,346, `Mozi` 4,664, `github + js + VSCode` 3,583, `mirai + Mozi` 2,553

**Where it is hosted:** 18% of URLs sit on a bare IP address; 7,185 different hosts, 1,090 serving malware right now.  
**Abused platforms:** 80% of URLs sit on shared platforms: GitHub 95,697, Dropbox 143, Discord 131, Google Drive 96, GitLab 80, Cloudflare Pages 41  
**File types:** (none) 57,474, ttf 16,947, js 11,986, woff2 7,384, mjs 6,626, sh 5,002, zip 3,217, exe 2,067  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,611 | 7,529 |
| New since the previous run | 105 | 732 |
| First reported, last 24 h | 105 | 730 |
| First reported, last 7 days | 2,607 | 6,908 |
| …of them command-and-control | 958 | 6,843 |
| …delivery and other | 1,649 | 65 |


**Domains, top families (7 days):** StrelaStealer 499, Unknown Loader 384, Vidar 314, ClearFake 295, GammaLoad 218  
**Domains, top command-and-control families:** Vidar 314, GammaLoad 218, SalatStealer 154, Unknown malware 49, Astaroth 30  

**IP addresses, top families (7 days):** Unknown malware 6,162, VShell 82, Sliver 76, Mirai 63, Remcos 63  
**IP addresses, top command-and-control families:** Unknown malware 6,151, VShell 82, Sliver 76, Remcos 63, Potassium 55  
**Most reported ports:** 443 (1,801), 8787 (1,541), 9119 (1,151), 80 (605), 8080 (218), 8443 (94), 19119 (77), 3333 (55)  

**Also serving malware in URLhaus:** 124 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6334 KB in 16.7 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 341 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 341 rows (last time 341) |
| ⚠️ | `threatfox: freshness` | newest hash is 29.4 h old |
| ✅ | `threatfox: freshness` | export file is 0.3 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 50 |
| ✅ | `urlhaus: download` | 30031 KB in 151.2 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 120888 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 120888 rows (last time 121163) |
| ✅ | `urlhaus: freshness` | export file is 0.3 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.3 h old |
| ✅ | `urlhaus: indicators` | 810 new URLs and 1429 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2614 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2611 rows (last time 2691) |
| ✅ | `threatfox domains: freshness` | newest entry is 0.4 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.3 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 9050 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 7529 rows (last time 7395) |
| ✅ | `threatfox ips: freshness` | newest entry is 0.5 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.3 h old |
| ✅ | `output safety` | 14 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
