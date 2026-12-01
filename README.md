# 🛰️ Intel WatchTower

Daily malware intelligence from abuse.ch: what is new, who is behind it, and whether this collection itself can be trusted today.

![collect](https://github.com/LunaMarginis/Intel-WatchTower/actions/workflows/collect.yml/badge.svg)

**Last run:** 2026-12-01 02:30 UTC · **Health:** ✅ all 29 checks passed

## At a glance

|  | 🧬 ThreatFox · MD5 hashes | 🔗 URLhaus · malware URLs |
|---|---|---|
| In the latest export | 547 | 35,250 |
| New since the previous run | 52 | 3,506 |
| Added in the last 24 hours | 52 | 3,363 |
| Added in the last 7 days | 547 | 9,362 |
| Online right now | – | 15,135 (43%) |
| Period the export covers | 141.1 h | 30.1 days |
| Newest entry | 11.8 h ago | 0 min ago |

_URL data refreshed 2026-12-01 02:30 UTC._

## 🧬 Malware hashes

### Top malware families · last 7 days

Unique MD5 hashes first reported in the last 7 days, against the 7 days before.

| # | Family | Hashes (7 d) | vs previous 7 d | Per day | First seen (UTC) | Confidence | Also known as |
|---|---|---|---|---|---|---|---|
| 1 | **ZStealer** | 248 | ▲ +164 | `█▁▆▆▁▁▁` | 11-24 17:36 | 95% | ZStealer |
| 2 | **Raven Stealer** | 38 | ▼ -59 | `▅█▁▃▁▅▁` | 11-24 17:36 | 95% | – |
| 3 | **Vidar** | 24 | ▲ +1 | `█▃▂▁▆▂▁` | 11-25 17:36 | 95% | – |
| 4 | **Coinminer** | 21 | ▲ +13 | `▁▁▁▂█▁▁` | 11-28 23:51 | 95% | – |
| 5 | **WannaCryptor** | 19 | ▲ +12 | `▂▆▁█▅▃▁` | 11-25 17:36 | 95% | Wana Decrypt0r, WannaCry, WannaCrypt |
| 6 | **Formbook** | 17 | ▼ -2 | `▂█▂▁▁▁▁` | 11-24 17:38 | 95% | win.xloader |
| 7 | **NjRAT** | 17 | ▼ -11 | `▁█▃▂▅▄▁` | 11-26 18:39 | 95% | Bladabindi, Lime-Worm |
| 8 | **Agent Tesla** | 16 | ▼ -7 | `▁█▁▁▁▃▁` | 11-26 18:38 | 95% | AgenTesla, AgentTesla, Negasteal |
| 9 | **SalatStealer** | 16 | ▲ +1 | `▁▁▁▂█▂▁` | 11-28 23:51 | 95% | – |
| 10 | **Quasar RAT** | 13 | ▲ +12 | `▁▂▁▁█▂▁` | 11-26 18:39 | 95% | CinaRAT, QuasarRAT, Yggdrasil |
**New hashes per day, last 14 days:** `▄▃▁█▁█▆▅▅▃▄▅▃▁` (today 0, busiest day 155).

**Threat types:** payload 547  
**Reporter confidence in the latest export:** 95–95% (average 95%)  

_Archive: 3,240 hashes collected so far (kept up to 400 days)._

## 🔗 Malware URLs

**Added per day, last 14 days:** `▄▄▃▄▃▃▂▃▂▄▆▃█▂` (last 24 h: 3,363, last 7 d: 9,362).

#### Top tags (each tag counted on its own)

| Tag | URLs | Online |
|---|---|---|
| `github` | 16,298 | 13,580 |
| `SalatStealer` | 7,889 | 6,391 |
| `zapret` | 7,234 | 5,285 |
| `Mozi` | 5,552 | – |
| `mirai` | 5,040 | – |
| `js` | 4,527 | 4,493 |
| `VSCode` | 4,284 | 4,276 |
| `elf` | 3,845 | – |

_3,305 URLs (9%) carry no tag and are not counted above._

**Fastest growing this week:** `heyiwei` 1,250 (🆕 new), `botnetdomain` 1,152 (▲ +1143), `zip` 1,001 (▲ +797), `SmartLoader` 865 (▲ +786), `github` 4,095 (▲ +564), `mirai` 1,613 (▲ +556)

**Most common tag combinations:** `github + SalatStealer + zapret` 5,379, `Mozi` 3,385, `mirai` 2,707, `github + js + VSCode` 2,024, `exe + github + SalatStealer` 1,688

**Where it is hosted:** 43% of URLs sit on a bare IP address; 6,544 different hosts, 722 serving malware right now.  
**Abused platforms:** 48% of URLs sit on shared platforms: GitHub 16,245, Discord 228, Google Drive 118, Dropbox 107, GitLab 97, Cloudflare Workers 54  
**File types:** (none) 10,987, bat 4,831, zip 4,782, sh 4,334, exe 2,333, woff2 1,840, ttf 1,629, rar 594  

_Platforms such as GitHub, Discord or Dropbox are counted apart: attackers abuse them, so a URL there says nothing about where the attacker is, and they must not be blocked because of this list._

## 🛰️ Command-and-control infrastructure

Domains and IP addresses reported to ThreatFox, with the malware family behind them (counts only).

|  | 🌐 Domains | 🖥️ IP addresses |
|---|---|---|
| In the latest export | 2,508 | 4,699 |
| New since the previous run | 450 | 460 |
| First reported, last 24 h | 487 | 577 |
| First reported, last 7 days | 2,508 | 4,333 |
| …of them command-and-control | 612 | 4,258 |
| …delivery and other | 1,896 | 75 |


**Domains, top families (7 days):** ClearFake 782, IClickFix 721, Unknown Loader 272, Vidar 264, Unknown malware 131  
**Domains, top command-and-control families:** Vidar 264, WARDENStealer 93, Unknown malware 72, Unknown Stealer 35, Cobalt Strike 21  

**IP addresses, top families (7 days):** Unknown malware 3,714, Cobalt Strike 63, Sliver 63, Mirai 62, VShell 59  
**IP addresses, top command-and-control families:** Unknown malware 3,694, Cobalt Strike 63, Sliver 63, VShell 59, PureRAT 40  
**Most reported ports:** 443 (1,185), 8787 (948), 8080 (378), 80 (339), 3000 (310), 8443 (123), 9119 (108), 3333 (84)  

**Also serving malware in URLhaus:** 103 entries (the list itself is not published).

## Data health

|  | Check | Result |
|---|---|---|
| ✅ | `threatfox: download` | 5556 KB in 6.5 s after 2 attempts |
| ✅ | `threatfox: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox: lines read` | all 547 data lines parsed |
| ✅ | `threatfox: values valid` | every row passed validation |
| ✅ | `threatfox: volume` | 547 rows (last time 565) |
| ✅ | `threatfox: freshness` | newest hash is 11.8 h old |
| ✅ | `threatfox: freshness` | export file is 1.0 h old |
| ✅ | `threatfox: new items` | 52 new (recent average 47) |
| ✅ | `urlhaus: download` | 7835 KB in 6.1 s |
| ✅ | `urlhaus: columns` | all 7 needed columns present (2 others ignored) |
| ✅ | `urlhaus: lines read` | all 35250 data lines parsed |
| ✅ | `urlhaus: values valid` | every row passed validation |
| ✅ | `urlhaus: volume` | 35250 rows (last time 35514) |
| ✅ | `urlhaus: freshness` | export file is 0.2 h old |
| ✅ | `urlhaus: freshness` | newest URL is 0.2 h old |
| ✅ | `urlhaus: indicators` | 3506 new URLs and 2904 status changes recorded |
| ✅ | `threatfox domains: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox domains: lines read` | all 2509 data lines parsed |
| ✅ | `threatfox domains: values valid` | every row passed validation |
| ✅ | `threatfox domains: volume` | 2508 rows (last time 2262) |
| ✅ | `threatfox domains: freshness` | newest entry is 1.3 h old |
| ✅ | `threatfox domains: freshness` | export file is 1.0 h old |
| ✅ | `threatfox ips: columns` | all 10 needed columns present (5 others ignored) |
| ✅ | `threatfox ips: lines read` | all 5561 data lines parsed |
| ✅ | `threatfox ips: values valid` | every row passed validation |
| ✅ | `threatfox ips: volume` | 4699 rows (last time 8502) |
| ✅ | `threatfox ips: freshness` | newest entry is 1.4 h old |
| ✅ | `threatfox ips: freshness` | export file is 1.0 h old |
| ✅ | `output safety` | 15 published files contain no live URL |

## How this works

- **Runs** every 12 hours on GitHub Actions.
- **Checks** run on every download (format, row counts, freshness, valid values, nothing dropped). If a check fails, the affected data is **not** replaced and the workflow turns red.
- **Not verified:** these are community reports to abuse.ch. Treat every figure as a lead, not a verdict. False positives happen, especially for shared hosting.

Data: [abuse.ch ThreatFox](https://threatfox.abuse.ch/) and [URLhaus](https://urlhaus.abuse.ch/), used under the abuse.ch [terms of use](https://abuse.ch/terms-of-use/). This project only collects and summarises it.

_Generated by Intel WatchTower._
