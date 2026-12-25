# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-25 06:22 UTC · **Health:** ⚠️ 21 checks passed, **1 warning(s)**: see Data health.

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 250 | 228,821 |
| New since the previous run | 0 | 26,741 |
| Added in the last 24 hours | 37 | 26,741 |
| Added in the last 7 days | 250 | 83,312 |
| Online right now | – | 197,215 (86%) |
| Period the export covers | 154.0 h | 30.8 days |
| Newest entry | 13.8 h ago | 0 min ago |

_URL data refreshed 2026-12-24 18:54 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 70 | ▼ -6 | `▁▁▁█▁▁▁` | 12-22 19:30 | 95% | ZStealer |
| 2 | **Raven Stealer** | 22 | ▲ +19 | `▁█▁▄▃▅▁` | 12-20 18:32 | 95% | – |
| 3 | **ValleyRAT** | 18 | ▲ +17 | `▁▅▁▁█▅▁` | 12-20 18:32 | 95% | Winos |
| 4 | **NetWire RC** | 15 | ▲ +12 | `▁▃▁▁▇█▁` | 12-20 18:32 | 95% | NetWeird, NetWire, Recam |
| 5 | **Coinminer** | 13 | ▲ +8 | `▁█▁▄▇▄▁` | 12-20 18:32 | 95% | – |
| 6 | **NjRAT** | 12 | 🆕 new | `▁█▁▁▆▃▁` | 12-20 18:32 | 95% | Bladabindi, Lime-Worm |
| 7 | **Exile RAT** | 8 | ▲ +6 | `▁█▁▁▁▁▁` | 12-20 18:33 | 95% | – |
| 8 | **SalatStealer** | 8 | ▲ +5 | `▁█▁▁▁▃▁` | 12-20 18:32 | 95% | – |
| 9 | **Venus Stealer** | 7 | 🆕 new | `▁█▁▃▅▁▁` | 12-20 18:33 | 95% | – |
| 10 | **stealler** | 6 | ▲ +4 | `▁█▁█▅▅▁` | 12-20 18:32 | 95% | – |
**New hashes per day, last 14 days:** `▁▁█▆▁█▁▁▆▁▇▅▄▁` (today 0, busiest day 93).

**Threat types:** payload 250  
**Reporter confidence in the latest export:** 50–100% (average 95%)  
**Tags (7 d):** metastelar 1, anyrun 1, redline 1, stealer 1, asyncrat 1, rat 1, gambling 1, malware 1  

_Archive: 4,334 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▁▁▄▂▃▃▃▄▃▄▃▄▅█` (last 24 h: 26,741, last 7 d: 83,312).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 182,480 | 181,720 |
| `DEVPOPPER` | 174,871 | 174,276 |
| `js` | 163,557 | 162,951 |
| `TxDataHiding` | 125,144 | 124,777 |
| `PolinRider` | 45,714 | 45,692 |
| `VSCode` | 44,989 | 44,831 |
| `Mozi` | 10,733 | – |
| `py` | 8,529 | 8,517 |

_10,011 URLs (4%) carry no tag and are not counted above._

**Fastest growing this week:** `PolinRider` 45,714 (🆕 new), `DEVPOPPER` 63,123 (▲ +36013), `github` 62,152 (▲ +32850), `js` 53,022 (▲ +29230), `TxDataHiding` 38,646 (▲ +17047), `VSCode` 14,344 (▲ +7150)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 83,475, `DEVPOPPER + github + js + PolinRider + TxDataHiding` 31,734, `DEVPOPPER + github + js + VSCode` 25,203, `DEVPOPPER + github + js + PolinRider + VSCode` 12,155, `DEVPOPPER + github + py + TxDataHiding` 6,700

**Where it is hosted:** 12% of URLs sit on a bare IP address; 8,294 different hosts, 1,330 serving malware right now.  
**Abused platforms:** 86% of URLs sit on shared platforms: GitHub 192,371, Surge 3,777, AWS 138, Dropbox 136, GitLab 135, Cloudflare Pages 52  
**File types:** (none) 102,389, js 34,625, ttf 22,193, zip 12,746, mjs 12,237, woff2 11,090, py 9,261, sh 5,350  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 1,668 | 5,373 |
| New since the previous run | 105 | 357 |
| First reported, last 24 h | 169 | 619 |
| First reported, last 7 days | 1,686 | 4,640 |
| …of them command-and-control | 662 | 4,527 |
| …delivery and other | 1,024 | 113 |


**Domains, top families (7 days):** ClearFake 347, Vidar 289, Unknown malware 252, IClickFix 232, Unknown Stealer 82  
**Domains, top command-and-control families:** Vidar 286, Unknown malware 84, XMRIG 55, Phorpiex 36, RevStealer 28  

**IP addresses, top families (7 days):** Unknown malware 4,005, Mirai 99, VShell 75, ValleyRAT 44, AdaptixC2 43  
**IP addresses, top command-and-control families:** Unknown malware 3,987, VShell 75, ValleyRAT 44, AdaptixC2 43, PureRAT 38  
**Most reported ports:** 443 (2,314), 8787 (767), 80 (415), 8080 (268), 8443 (77), 3000 (64), 9999 (50), 8000 (34)  

**Also serving malware in URLhaus:** 262 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6915 KB in 24.8 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 250 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 250 rows (last time 250) |
| ✅ | `threatfox: freshness` | newest hash is 13.8 h old |
| ✅ | `threatfox: freshness` | export file is 0.7 h old |
| ⚠️ | `threatfox: new items` | 0 new far below the recent average of 21 |
| ✅ | `urlhaus: refresh` | not due: refreshed 2026-12-24 18:54 UTC (once a day) |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 1668 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 1668 rows (last time 2167) |
| ✅ | `threatfox domains: freshness` | newest entry is 0.7 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.7 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 6425 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 5373 rows (last time 5571) |
| ✅ | `threatfox ips: freshness` | newest entry is 0.8 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.7 h old |
| ✅ | `output safety` | 11 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
