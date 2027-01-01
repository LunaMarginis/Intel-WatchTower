# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2027-01-01 07:11 UTC · **Health:** ⚠️ 26 checks passed, **3 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 310 | 153,031 |
| New since the previous run | 0 | 30,264 |
| Added in the last 24 hours | 65 | 3,039 |
| Added in the last 7 days | 310 | 98,059 |
| Online right now | – | 132,906 (87%) |
| Period the export covers | 145.6 h | 10.0 days |
| Newest entry | 14.4 h ago | 0 min ago |

_URL data refreshed 2027-01-01 07:11 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **SoWaT** | 41 | 🆕 new | `▁▁▁▄█▂▁` | 12-28 17:33 | 95% | – |
| 2 | **NjRAT** | 40 | ▲ +28 | `▄▁▂▃▂█▁` | 12-26 18:31 | 95% | Bladabindi, Lime-Worm |
| 3 | **Raven Stealer** | 26 | ▲ +4 | `▂▁▃▅▃█▁` | 12-26 18:32 | 95% | – |
| 4 | **stealler** | 25 | ▲ +19 | `█▁▇█▃▁▁` | 12-26 18:31 | 95% | – |
| 5 | **Venus Stealer** | 19 | ▲ +12 | `▄▁▁▃▂█▁` | 12-26 18:31 | 95% | – |
| 6 | **SalatStealer** | 14 | ▲ +6 | `█▁▄█▂▂▁` | 12-26 18:31 | 95% | – |
| 7 | **Coinminer** | 13 | ▬ 0 | `▃▁▃██▆▁` | 12-26 18:32 | 95% | – |
| 8 | **VShell** | 13 | ▲ +7 | `█▁▄▂▃▁▁` | 12-26 18:31 | 95% | – |
| 9 | **RN Stealer** | 9 | ▲ +8 | `▆▁▃▃▆█▁` | 12-26 18:31 | 95% | – |
| 10 | **Slocker** | 8 | 🆕 new | `█▁▁▁▁▁▁` | 12-26 18:32 | 95% | Jisut, Simple Locker |
**New hashes per day, last 14 days:** `▁▆▁█▆▄▁▆▁▅▇▆▆▁` (today 0, busiest day 86).

**Threat types:** payload 310  
**Reporter confidence in the latest export:** 50–100% (average 95%)  
**Tags (7 d):** STRU 1, asyncrat 1, c2 1, rat 1  

_Archive: 4,644 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▁▁▁▃▄██▅▅▄▅▄▂▁` (last 24 h: 3,039, last 7 d: 98,059).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `DEVPOPPER` | 123,940 | 123,714 |
| `github` | 87,345 | 87,074 |
| `PolinRider` | 78,424 | 78,203 |
| `js` | 76,164 | 75,911 |
| `TxDataHiding` | 60,471 | 60,316 |
| `VSCode` | 16,024 | 15,963 |
| `opendir` | 9,099 | 3,517 |
| `elf` | 5,991 | – |

_4,191 URLs (3%) carry no tag and are not counted above._

**Fastest growing this week:** `DEVPOPPER` 77,702 (▲ +31464), `opendir` 8,641 (▲ +8183), `js` 40,776 (▲ +5388), `PolinRider` 41,896 (▲ +5368), `censys` 4,595 (🆕 new), `ua-wget` 4,596 (▲ +4446)

**Most common tag combinations:** `DEVPOPPER + github + js + PolinRider + TxDataHiding` 58,215, `DEVPOPPER` 38,872, `DEVPOPPER + github + js + PolinRider + VSCode` 16,003, `DEVPOPPER + github` 5,793, `Arechclient2 + opendir + ua-wget + vbs` 3,996

**Where it is hosted:** 11% of URLs sit on a bare IP address; 3,725 different hosts, 893 serving malware right now.  
**Abused platforms:** 86% of URLs sit on shared platforms: GitHub 127,001, Surge 3,777, AWS 59, jsDelivr 57, Cloudflare Pages 32, Dropbox 26  
**File types:** (none) 70,064, js 35,496, mjs 7,569, ttf 6,683, zip 6,161, py 4,748, vbs 4,003, woff2 3,425  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 3,256 | 4,593 |
| New since the previous run | 54 | 129 |
| First reported, last 24 h | 205 | 525 |
| First reported, last 7 days | 3,253 | 4,162 |
| …of them command-and-control | 1,260 | 4,079 |
| …delivery and other | 1,993 | 83 |


**Domains, top families (7 days):** Unknown malware 2,033, ClearFake 315, Vidar 292, Unknown Loader 96, magecart 82  
**Domains, top command-and-control families:** Unknown malware 674, Vidar 291, Unknown Stealer 47, SNOWLIGHT 47, AdaptixC2 34  

**IP addresses, top families (7 days):** Unknown malware 3,558, Mirai 72, Sliver 64, VShell 60, Cobalt Strike 40  
**IP addresses, top command-and-control families:** Unknown malware 3,539, Sliver 64, VShell 60, Cobalt Strike 40, AdaptixC2 38  
**Most reported ports:** 443 (1,290), 8787 (1,287), 80 (472), 8080 (342), 8443 (97), 31337 (56), 8888 (39), 9443 (32)  

**Also serving malware in URLhaus:** 169 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 7213 KB in 47.9 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 310 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 310 rows (last time 310) |
| ✅ | `threatfox: freshness` | newest hash is 14.4 h old |
| ✅ | `threatfox: freshness` | export file is 0.5 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 26 |
| ✅ | `urlhaus: download` | 39072 KB in 617.0 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ⚠️ | `urlhaus: lines read` | 1 of 153032 lines skipped (0.0) |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 153031 rows (last time 201170) |
| ✅ | `urlhaus: freshness` | export file is 0.3 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.3 h old |
| ✅ | `urlhaus: indicators` | 15723 new URLs and 1103 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 3280 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 3256 rows (last time 3311) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.1 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.5 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 5560 data lines parsed |
| ⚠️ | `threatfox ips: values valid` | 1 rows rejected |
| ✅ | `threatfox ips: volume` | 4593 rows (last time 4814) |
| ✅ | `threatfox ips: freshness` | newest entry is 0.7 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.5 h old |
| ✅ | `output safety` | 14 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
