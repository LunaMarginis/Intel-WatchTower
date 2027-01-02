# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2027-01-02 06:42 UTC · **Health:** ❌ **1 check(s) failed**, 2 warning(s): the affected data was kept from the previous good run.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 389 | 153,031 |
| New since the previous run | 0 | 30,264 |
| Added in the last 24 hours | 83 | 3,039 |
| Added in the last 7 days | 389 | 98,059 |
| Online right now | – | 132,906 (87%) |
| Period the export covers | 143.1 h | 10.0 days |
| Newest entry | 13.0 h ago | 0 min ago |

_URL data refreshed 2027-01-01 07:11 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **NjRAT** | 51 | ▲ +39 | `▁▂▃▂█▅▁` | 12-26 18:31 | 95% | Bladabindi, Lime-Worm |
| 2 | **Vidar** | 44 | ▲ +43 | `▁▁▁▁▁█▁` | 12-26 18:31 | 95% | – |
| 3 | **SoWaT** | 41 | 🆕 new | `▁▁▄█▂▁▁` | 12-28 17:33 | 95% | – |
| 4 | **stealler** | 30 | ▲ +24 | `▁▇█▃▁▅▁` | 12-26 18:31 | 95% | – |
| 5 | **Raven Stealer** | 28 | ▲ +6 | `▁▃▅▃█▂▁` | 12-26 18:32 | 95% | – |
| 6 | **Venus Stealer** | 23 | ▲ +16 | `▁▁▃▂█▄▁` | 12-26 18:31 | 95% | – |
| 7 | **Coinminer** | 16 | ▲ +3 | `▁▃██▆▆▁` | 12-26 18:32 | 95% | – |
| 8 | **SalatStealer** | 14 | ▲ +6 | `▁▄█▂▂▁▁` | 12-26 18:31 | 95% | – |
| 9 | **VShell** | 13 | ▲ +7 | `▁█▃▆▁▁▁` | 12-26 18:31 | 95% | – |
| 10 | **RN Stealer** | 12 | ▲ +11 | `▁▃▃▆██▁` | 12-26 18:31 | 95% | – |
**New hashes per day, last 14 days:** `▆▁█▆▄▁▆▁▅▇▆▆█▁` (today 0, busiest day 86).

**Threat types:** payload 389  
**Reporter confidence in the latest export:** 95–95% (average 95%)  

_Archive: 4,727 hashes collected so far (kept up to 400 days)._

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
| In the latest export | 3,413 | 4,237 |
| New since the previous run | 35 | 206 |
| First reported, last 24 h | 304 | 434 |
| First reported, last 7 days | 3,409 | 3,625 |
| …of them command-and-control | 1,261 | 3,536 |
| …delivery and other | 2,148 | 89 |


**Domains, top families (7 days):** Unknown malware 2,096, ClearFake 324, Vidar 297, Unknown Loader 105, IClickFix 86  
**Domains, top command-and-control families:** Unknown malware 669, Vidar 296, Unknown Stealer 49, SNOWLIGHT 47, AdaptixC2 34  

**IP addresses, top families (7 days):** Unknown malware 2,974, Sliver 95, Mirai 82, VShell 64, AdaptixC2 42  
**IP addresses, top command-and-control families:** Unknown malware 2,957, Sliver 95, VShell 64, AdaptixC2 42, Cobalt Strike 41  
**Most reported ports:** 8787 (1,257), 443 (855), 80 (424), 8080 (232), 8443 (104), 31337 (87), 3333 (42), 8081 (39)  

**Also serving malware in URLhaus:** 173 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 7264 KB in 44.2 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 389 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 389 rows (last time 389) |
| ✅ | `threatfox: freshness` | newest hash is 13.0 h old |
| ✅ | `threatfox: freshness` | export file is 1.2 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 32 |
| ❌ | `urlhaus: download` | https://urlhaus-api.abuse.ch/v2/files/exports/AUTH-KEY/recent.csv is larger than the 60 MB limit |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 3438 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 3413 rows (last time 3405) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.4 h old |
| ✅ | `threatfox domains: freshness` | export file is 1.2 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 4956 data lines parsed |
| ⚠️ | `threatfox ips: values valid` | 1 rows rejected |
| ✅ | `threatfox ips: volume` | 4237 rows (last time 4429) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.4 h old |
| ✅ | `threatfox ips: freshness` | export file is 1.2 h old |
| ✅ | `output safety` | 11 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
