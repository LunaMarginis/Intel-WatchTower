# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-30 19:41 UTC · **Health:** ❌ **1 check(s) failed**, 1 warning(s): the affected data was kept from the previous good run.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 283 | 201,170 |
| New since the previous run | 56 | 99,574 |
| Added in the last 24 hours | 56 | 10,801 |
| Added in the last 7 days | 283 | 122,821 |
| Online right now | – | 177,797 (88%) |
| Period the export covers | 164.6 h | 19.0 days |
| Newest entry | 3.1 h ago | 0 min ago |

_URL data refreshed 2026-12-29 07:21 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **SoWaT** | 38 | 🆕 new | `▁▁▁▁▁▄█` | 12-28 17:33 | 95% | – |
| 2 | **stealler** | 26 | ▲ +19 | `▂▁█▁▇█▃` | 12-24 16:33 | 95% | – |
| 3 | **NjRAT** | 23 | ▲ +13 | `▃▁█▁▄▅▃` | 12-24 16:34 | 95% | Bladabindi, Lime-Worm |
| 4 | **Raven Stealer** | 19 | ▲ +2 | `▇▁▃▁▅█▅` | 12-24 16:33 | 95% | – |
| 5 | **SalatStealer** | 15 | ▲ +8 | `▄▁█▁▄█▂` | 12-24 16:34 | 95% | – |
| 6 | **ValleyRAT** | 13 | ▬ 0 | `█▁▂▁▅▇▁` | 12-24 16:34 | 95% | Winos |
| 7 | **VShell** | 13 | ▲ +7 | `▁▁█▁▄▂▃` | 12-26 18:31 | 95% | – |
| 8 | **Coinminer** | 12 | ▬ 0 | `▅▁▃▁▃██` | 12-24 16:33 | 95% | – |
| 9 | **NetWire RC** | 12 | ▲ +4 | `█▁▃▁▃▂▁` | 12-24 16:33 | 95% | NetWeird, NetWire, Recam |
| 10 | **Slocker** | 8 | 🆕 new | `▁▁█▁▁▁▁` | 12-26 18:32 | 95% | Jisut, Simple Locker |
**New hashes per day, last 14 days:** `█▁▁▆▁█▆▄▁▆▁▅▇▆` (today 56, busiest day 87).

**Threat types:** payload 283  
**Reporter confidence in the latest export:** 50–100% (average 95%)  
**Tags (7 d):** elf 1, pumakit 1, STRU 1, asyncrat 1, c2 1, rat 1  

_Archive: 4,579 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▃▂▄▃▃▃▄▄██▅▅▄▂` (last 24 h: 10,801, last 7 d: 122,821).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `DEVPOPPER` | 158,841 | 158,567 |
| `github` | 130,750 | 130,452 |
| `js` | 113,541 | 113,210 |
| `TxDataHiding` | 88,221 | 88,021 |
| `PolinRider` | 82,232 | 82,018 |
| `VSCode` | 29,844 | 29,778 |
| `py` | 8,590 | 8,572 |
| `elf` | 6,599 | – |

_9,282 URLs (5%) carry no tag and are not counted above._

**Fastest growing this week:** `DEVPOPPER` 103,831 (▲ +64404), `PolinRider` 64,810 (▲ +47388), `github` 72,191 (▲ +31267), `js` 62,916 (▲ +25085), `TxDataHiding` 48,554 (▲ +22267), `opendir` 4,791 (🆕 new)

**Most common tag combinations:** `DEVPOPPER + github + js + PolinRider + TxDataHiding` 57,419, `DEVPOPPER` 32,464, `DEVPOPPER + github + js + TxDataHiding` 21,098, `DEVPOPPER + github + js + PolinRider + VSCode` 20,120, `DEVPOPPER + github + js + VSCode` 6,075

**Where it is hosted:** 12% of URLs sit on a bare IP address; 6,061 different hosts, 1,232 serving malware right now.  
**Abused platforms:** 87% of URLs sit on shared platforms: GitHub 170,223, Surge 3,777, AWS 140, GitLab 91, Dropbox 61, Cloudflare Pages 38  
**File types:** (none) 86,224, js 42,840, zip 11,373, py 10,827, mjs 10,204, ttf 9,314, woff2 7,702, exe 3,873  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 3,217 | 4,887 |
| New since the previous run | 229 | 560 |
| First reported, last 24 h | 294 | 800 |
| First reported, last 7 days | 3,213 | 4,530 |
| …of them command-and-control | 1,266 | 4,440 |
| …delivery and other | 1,947 | 90 |


**Domains, top families (7 days):** Unknown malware 1,965, ClearFake 331, Vidar 302, Unknown Loader 95, magecart 76  
**Domains, top command-and-control families:** Unknown malware 652, Vidar 301, SNOWLIGHT 47, Unknown Stealer 45, Phorpiex 36  

**IP addresses, top families (7 days):** Unknown malware 3,973, Mirai 83, VShell 63, Sliver 60, Cobalt Strike 47  
**IP addresses, top command-and-control families:** Unknown malware 3,954, VShell 63, Sliver 60, Cobalt Strike 47, PureRAT 37  
**Most reported ports:** 443 (1,601), 8787 (1,270), 80 (491), 8080 (401), 8443 (91), 31337 (56), 3000 (45), 8888 (32)  

**Also serving malware in URLhaus:** 150 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 7137 KB in 51.2 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 283 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 283 rows (last time 284) |
| ✅ | `threatfox: freshness` | newest hash is 3.1 h old |
| ✅ | `threatfox: freshness` | export file is 1.0 h old |
| ✅ | `threatfox: new items` | 56 new (recent average 19) |
| ❌ | `urlhaus: download` | https://urlhaus-api.abuse.ch/v2/files/exports/AUTH-KEY/recent.csv is larger than the 60 MB limit |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 3240 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 3217 rows (last time 3135) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.5 h old |
| ✅ | `threatfox domains: freshness` | export file is 1.0 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 5859 data lines parsed |
| ⚠️ | `threatfox ips: values valid` | 1 rows rejected |
| ✅ | `threatfox ips: volume` | 4887 rows (last time 4593) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.2 h old |
| ✅ | `threatfox ips: freshness` | export file is 1.0 h old |
| ✅ | `output safety` | 12 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
