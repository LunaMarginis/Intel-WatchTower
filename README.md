# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-23 19:06 UTC · **Health:** ✅ all 29 checks passed

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 299 | 202,776 |
| New since the previous run | 57 | 11,039 |
| Added in the last 24 hours | 143 | 11,105 |
| Added in the last 7 days | 299 | 62,159 |
| Online right now | – | 171,789 (85%) |
| Period the export covers | 145.1 h | 30.8 days |
| Newest entry | 1.5 h ago | 0 min ago |

_URL data refreshed 2026-12-23 19:06 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 70 | ▼ -63 | `▁▁▁▁▁█▁` | 12-22 19:30 | 95% | ZStealer |
| 2 | **DarkComet** | 51 | 🆕 new | `█▁▁▁▁▁▁` | 12-17 16:28 | 95% | Breut, Fynloski, klovbot |
| 3 | **Raven Stealer** | 17 | ▲ +13 | `▁▁▁█▁▄▃` | 12-20 18:32 | 95% | – |
| 4 | **GCleaner** | 13 | ▲ +12 | `█▁▁▁▁▁▁` | 12-17 16:27 | 95% | – |
| 5 | **ValleyRAT** | 13 | ▲ +6 | `▁▁▁▅▁▁█` | 12-20 18:32 | 95% | Winos |
| 6 | **AsyncRAT** | 12 | ▲ +1 | `█▂▁▂▁▂▁` | 12-17 16:27 | 93% | – |
| 7 | **Coinminer** | 12 | ▲ +5 | `▂▁▁█▁▄▇` | 12-17 16:27 | 95% | – |
| 8 | **NjRAT** | 10 | ▼ -6 | `▁▁▁█▁▁▆` | 12-20 18:32 | 95% | Bladabindi, Lime-Worm |
| 9 | **Exile RAT** | 9 | ▲ +8 | `▂▁▁█▁▁▁` | 12-17 16:27 | 95% | – |
| 10 | **NetWire RC** | 8 | ▬ 0 | `▁▁▁▃▁▁█` | 12-20 18:32 | 95% | NetWeird, NetWire, Recam |
**New hashes per day, last 14 days:** `▆▇▁▁█▆▁█▁▁▆▁▇▅` (today 57, busiest day 93).

**Threat types:** payload 299  
**Reporter confidence in the latest export:** 50–95% (average 95%)  
**Tags (7 d):** metastelar 1, anyrun 1, redline 1, stealer 1, asyncrat 1, rat 1, gambling 1, malware 1  

_Archive: 4,296 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▄▁▂█▄▅▅▅▇▆▇▅█▇` (last 24 h: 11,105, last 7 d: 62,159).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 159,501 | 158,762 |
| `DEVPOPPER` | 149,061 | 148,525 |
| `js` | 141,867 | 141,278 |
| `TxDataHiding` | 107,277 | 106,923 |
| `VSCode` | 40,484 | 40,326 |
| `PolinRider` | 23,312 | 23,303 |
| `Mozi` | 10,687 | – |
| `py` | 7,826 | 7,818 |

_10,004 URLs (5%) carry no tag and are not counted above._

**Fastest growing this week:** `PolinRider` 23,312 (🆕 new), `DEVPOPPER` 42,133 (▲ +14617), `js` 35,688 (▲ +12272), `github` 42,857 (▲ +12104), `SmartLoader` 5,850 (▲ +5510), `VSCode` 10,791 (▲ +3775)

**Most common tag combinations:** `DEVPOPPER + github + js + TxDataHiding` 83,475, `DEVPOPPER + github + js + VSCode` 25,203, `DEVPOPPER + github + js + PolinRider + TxDataHiding` 14,551, `DEVPOPPER + github + js + PolinRider + VSCode` 7,635, `DEVPOPPER + github + py + TxDataHiding` 6,700

**Where it is hosted:** 14% of URLs sit on a bare IP address; 8,208 different hosts, 1,355 serving malware right now.  
**Abused platforms:** 84% of URLs sit on shared platforms: GitHub 166,717, Surge 3,777, GitLab 136, AWS 135, Dropbox 135, Cloudflare R2 50  
**File types:** (none) 87,509, js 28,001, ttf 20,613, zip 12,777, woff2 10,907, mjs 10,906, py 8,277, sh 5,331  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,263 | 5,738 |
| New since the previous run | 144 | 359 |
| First reported, last 24 h | 196 | 683 |
| First reported, last 7 days | 2,758 | 5,192 |
| …of them command-and-control | 1,175 | 5,089 |
| …delivery and other | 1,583 | 103 |


**Domains, top families (7 days):** IClickFix 744, AsyncRAT 474, ClearFake 358, Vidar 286, Unknown malware 254  
**Domains, top command-and-control families:** AsyncRAT 474, Vidar 281, Unknown malware 80, XMRIG 80, Agent Tesla 31  

**IP addresses, top families (7 days):** Unknown malware 4,453, Mirai 88, VShell 76, Sliver 57, Quasar RAT 49  
**IP addresses, top command-and-control families:** Unknown malware 4,435, VShell 76, Sliver 57, Quasar RAT 49, AdaptixC2 47  
**Most reported ports:** 443 (2,465), 8787 (939), 80 (522), 8080 (220), 9999 (115), 8443 (82), 8084 (49), 31337 (48)  

**Also serving malware in URLhaus:** 251 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 6911 KB in 17.8 s |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 299 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 299 rows (last time 242) |
| ✅ | `threatfox: freshness` | newest hash is 1.5 h old |
| ✅ | `threatfox: freshness` | export file is 0.4 h old |
| ✅ | `threatfox: new items` | 57 new (recent average 20) |
| ✅ | `urlhaus: download` | 51001 KB in 128.0 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 202776 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 202776 rows (last time 192618) |
| ✅ | `urlhaus: freshness` | export file is 0.2 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.2 h old |
| ✅ | `urlhaus: indicators` | 11039 new URLs and 4712 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2263 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2263 rows (last time 2307) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.0 h old |
| ✅ | `threatfox domains: freshness` | export file is 0.4 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 7155 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 5738 rows (last time 5793) |
| ✅ | `threatfox ips: freshness` | newest entry is 0.7 h old |
| ✅ | `threatfox ips: freshness` | export file is 0.4 h old |
| ✅ | `output safety` | 15 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
