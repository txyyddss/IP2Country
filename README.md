# IP2Country GeoIP Generator

A Go program that combines public IP-to-country feeds into compact country databases and country-specific CSV files. It produces Xray/Mihomo V2Fly protobuf GeoIP, current sing-box rule sets, and a MaxMind DB country database.

The input inventory, parser settings, enabled state, evidence classes, vote groups, source order, and manual overrides live in [`config/sources.json`](config/sources.json). Feeds are enabled unless explicitly disabled in the config. The IANA feed supplies country-tagged allocation prefixes; built-in special-use ranges are excluded. Public Cloudflare and hosting ranges remain eligible.

## Build locally

Requires Go 1.26 or newer and the pinned sing-box rule-set compiler. Install the compiler with:

```powershell
go install github.com/sagernet/sing-box/cmd/sing-box@v1.14.0
```

Then run:

```powershell
go run ./cmd/geoipgen -config config/sources.json -work-dir .cache/geoip -output-dir dist
```

The first run downloads source data. Later runs keep one last-known-good copy per source under the work directory. A failed source uses its cache when available; a source with no usable download or cache is skipped and reported. The program refuses to generate a release when no country data can be used.

For an offline rebuild from cached feeds, add `-offline` to the command.

## Output files

- `geoip.dat` — V2Fly protobuf country database for Xray and Mihomo DAT mode.
- `country.mmdb` — country-schema MaxMind DB for Mihomo and general MMDB readers.
- `sing-box/geoip-<country>.json` and `.srs` — per-country rule sets for current sing-box.
- `countries/<country>.csv` — final country blocks, confidence, and vote counts.
- `source-csv/<source>/<country>.csv` — normalized per-source country blocks.
- ZIP archives, `run-summary.json`, `manifest.json`, and `SHA256SUMS` accompany release builds.

## Country selection and manual overrides

Add manual rules to the top-level `overrides` array in `config/sources.json`:

```json
"overrides": [
  { "cidr": "119.28.225.0/24", "country": "HK", "reason": "Confirmed Hong Kong range" }
]
```

Rules accept canonical IPv4 or IPv6 CIDRs and ISO country codes (including `XK`; `UK` normalizes to `GB`). Invalid networks, host bits, IPv4-mapped IPv6 networks, unknown countries, and conflicting assignments for an identical CIDR fail before downloads begin. Identical same-country rules are deduplicated; nested rules use the longest matching prefix. Manual rules override automatic assignments and fill uncovered public space, while special-use exclusions still apply. At least one usable upstream country source remains required. Remove a rule to restore automatic selection.

The bundled overrides assign `119.28.225.0/24`, `47.243.107.0/24`, `8.217.174.0/24`, and `47.242.137.0/24` to HK.

Voting follows exact source boundaries, including splits smaller than IPv4 /24 and IPv6 /64. Source `evidence_class` is `geolocation` or `fallback`; omitted values default to `geolocation` for existing configurations. The bundled configuration treats DB-IP, GeoLite2, IPinfo, IP2Location, IPLocate, SypexGeo, and IPAPI as geolocation evidence. Allocation/ASN feeds, mixed-source aggregations, and derived routing databases are fallback evidence. At each address, only geolocation evidence votes when available; fallback evidence votes when no geolocation evidence covers that address. Lower-tier sources cannot break a higher-tier tie.

Each provider group casts at most one vote. Within a group, the stronger evidence class wins, followed by the most-specific prefix, source order, and input-row order. Across groups, the country with most votes wins; ties follow configuration order, then country code. Mirrors and known derivatives share groups: the configured China-operator feed with GeoLite2; Sapics server/user-country, Geo-Whois, and HostByBelle together. V2Fly and Meta/Loyalsoldier feeds are absent from the current inventory; if added, configure them as fallback evidence in the DB-IP and GeoLite2 groups respectively. These conservative family groups prevent repeated upstream data from adding votes. They do not imply that every derived row is identical to its upstream provider.

MMDB location-country fields take precedence over `registered_country`. Registration-only records are fallback evidence even when the source normally supplies geolocation. No-country records, such as metadata-only MMDB entries and regional tags like `EU`, are reported separately from malformed records. Country ISO-code columns take precedence over country names. Integer address feeds can declare `ip_encoding` as `hex` or `decimal`; tdulcet TSV feeds use hexadecimal endpoints.

Final country CSVs append `assignment_method` (`manual`, `geolocation`, or `fallback`) after the existing columns. Confidence is agreement among participating provider groups in the selected evidence class, averaged by address space when compatible winning ranges merge. Vote totals count vote-address pairs. Manual rows have blank confidence and zero provider votes and are excluded from confidence averages. Method boundaries and individual override boundaries remain distinct. `run-summary.json` and `manifest.json` include override definitions, their effective coverage after nested rules and exclusions, and exact IPv4/IPv6 address counts by evidence class. Confidence is not a measured probability of geographic correctness.

Source provenance: [V2Fly configuration](https://github.com/v2fly/geoip/blob/main/config.json), [Sapics datasets](https://github.com/sapics/ip-location-db#databases-referenced-in-this-project), [MaxMind country fields](https://dev.maxmind.com/geoip/docs/databases/city-and-country/country-binary/).

Range processing sorts exact boundaries on disk without expanding addresses, /24s, or /64s. It handles broad IPv6 networks with bounded event-sort memory. Preprocessing is O(n log n); final sorted-prefix lookups are O(log n). README /24 and /64 coverage totals are summed exactly and rounded once to whole units; JSON totals retain fractional units.

## Automated updates

The GeoIP workflow runs at 00:00 UTC each day and supports `workflow_dispatch`. It publishes one dated GitHub release per UTC day, reuses that release on reruns, and updates this README's generated statistics section. New releases stay drafts until all eight assets have uploaded with matching sizes and SHA-256 hashes. Only after verified publication does cleanup delete older published `geoip-YYYYMMDD` releases, their assets, and their Git tags. The current release, newer dates, drafts, prereleases, and unrelated releases/tags are preserved. Failed upload or verification skips cleanup; cleanup errors fail the workflow and can be retried. Older orphaned GeoIP tags left by interrupted cleanup are removed on a later successful run. Same-day uploads retain the existing asset replacement behavior. GitHub Actions caches source files between runs. The quality workflow runs formatting, Go tests, mocked release-publication tests, vet, and build checks on pushes and pull requests.

<!-- GEOIP-STATISTICS:START -->
## Generated data status

Last run: `2026-12-01T14:18:21Z`

Input rows: **38774058** · Published blocks: **2194278**

### Source availability

| Source | Status | IPv4 rows | IPv6 rows | Rejected | No country | Bytes | Details |
|---|---:|---:|---:|---:|---:|---:|---|
| DB-IP via sapics IPv4 | fresh | 602571 | 0 | 0 | 0 | 11167819 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv4.csv |
| DB-IP via sapics IPv6 | fresh | 0 | 791028 | 0 | 0 | 19913416 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv6.csv |
| DB-IP via tdulcet IPv4 | fresh | 596718 | 0 | 0 | 0 | 7595747 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false |
| DB-IP via tdulcet IPv6 | fresh | 0 | 814011 | 0 | 0 | 25515786 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false |
| GeoLite2 via sapics IPv4 | fresh | 572704 | 0 | 0 | 0 | 11305186 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv4.csv |
| GeoLite2 via sapics IPv6 | fresh | 0 | 506843 | 0 | 0 | 15559192 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv6.csv |
| GeoLite2 via tdulcet IPv4 | fresh | 574158 | 0 | 0 | 0 | 12023818 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false |
| GeoLite2 via tdulcet IPv6 | fresh | 0 | 506965 | 0 | 0 | 34980585 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false |
| Server-Country via sapics IPv4 | fresh | 411088 | 0 | 0 | 0 | 8963279 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv4.csv |
| Server-Country via sapics IPv6 | fresh | 0 | 490568 | 0 | 1 | 16185562 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv6.csv |
| Geo-Whois-ASN-Country IPv4 | fresh | 410904 | 0 | 0 | 0 | 6117570 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false |
| Geo-Whois-ASN-Country IPv6 | fresh | 0 | 489556 | 0 | 1 | 19060629 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false |
| User-Country IPv4 | fresh | 430070 | 0 | 0 | 0 | 9374697 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv4.csv |
| User-Country IPv6 | fresh | 0 | 583861 | 0 | 1 | 17434818 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv6.csv |
| IP to ASN Country IPv4 | fresh | 723572 | 0 | 0 | 1487 | 9631726 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false |
| IP to ASN Country IPv6 | fresh | 0 | 288172 | 0 | 116 | 8266337 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false |
| IPtoASN via sapics IPv4 CSV | fresh | 321327 | 0 | 0 | 0 | 7039331 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv4.csv |
| IPtoASN via sapics IPv6 CSV | fresh | 0 | 84215 | 0 | 0 | 3672965 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv6.csv |
| IPINFO via tdulcet IPv4 | fresh | 1047830 | 0 | 0 | 0 | 13529278 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false |
| IPINFO via tdulcet IPv6 | fresh | 0 | 2193266 | 0 | 0 | 61172985 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false |
| IPinfo via xream MMDB | fresh | 955329 | 2063526 | 0 | 17 | 18149674 | https://github.com/xream/geoip/releases/latest/download/ipinfo.country.mmdb |
| IPINFO Lite CSV | fresh | 1406754 | 2467189 | 0 | 0 | 185928031 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 379075 | 0 | 0 | 0 | 5961290 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1687156 | 0 | 0 | 27157503 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 774903 | 1354755 | 0 | 0 | 17044872 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 179505 | 69981 | 0 | 0 | 3413316 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 303716 | 326367 | 0 | 8 | 29412119 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 303716 | 326367 | 0 | 8 | 13480251 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4338 | 1733 | 0 | 0 | 98855 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3872 | 0 | 0 | 0 | 82407 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 327987 | 0 | 0 | 0 | 537802 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 819832 | 437449 | 0 | 412963 | 18683277 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 262878 | 71262 | 0 | 9 | 34667013 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4957269 | 0 | 0 | 0 | 66550081 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1380534 | 0 | 0 | 11707152 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803015 | 0 | 0 | 0 | 11123858 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 6226 | 3444 | 0 | 0 | 154229 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1751 | 577 | 0 | 0 | 36096 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 574958 | 507700 | 0 | 0 | 3433428 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 630408 | 3702257408 | 1563620 | 293421847207842436812546030166054273024 |
| fallback | 0 | 0 | 246 | 42535295865116098988655467213201866752 |
| manual | 4 | 1024 | 0 | 0 |

### Manual overrides

| Network | Country | Applied IPv4 addresses | Applied IPv6 addresses | Reason |
|---|---|---:|---:|---|
| 119.28.225.0/24 | HK | 256 | 0 | Manually confirmed Hong Kong range |
| 47.243.107.0/24 | HK | 256 | 0 | Manually confirmed Hong Kong range |
| 8.217.174.0/24 | HK | 256 | 0 | Manually confirmed Hong Kong range |
| 47.242.137.0/24 | HK | 256 | 0 | Manually confirmed Hong Kong range |

Confidence measures agreement among participating provider groups, not measured geolocation accuracy. Manual assignments are excluded from confidence averages.

### Final country coverage

| Country | IPv4 blocks | IPv4 /24 units | IPv6 blocks | IPv6 /64 units | Average confidence |
|---|---:|---:|---:|---:|---:|
| AD | 225 | 306 | 203 | 43767976008 | 92.13% |
| AE | 2946 | 25596 | 2279 | 12792101816984 | 90.75% |
| AF | 248 | 884 | 500 | 121059653997 | 97.45% |
| AG | 155 | 312 | 224 | 40395621430 | 65.28% |
| AI | 49 | 46 | 107 | 5581325367 | 81.54% |
| AL | 562 | 1400 | 1244 | 2504706055081 | 95.00% |
| AM | 356 | 2391 | 545 | 1345187113173 | 94.50% |
| AO | 581 | 5122 | 335 | 147587549267 | 98.68% |
| AQ | 72 | 6 | 359 | 336906820 | 41.05% |
| AR | 3826 | 77035 | 2681 | 23588053628300 | 98.95% |
| AS | 48 | 29 | 346 | 8977138889 | 97.71% |
| AT | 4795 | 45185 | 4191 | 10567330611309 | 97.27% |
| AU | 13554 | 220260 | 72224 | 2314325226509482021 | 99.94% |
| AW | 49 | 449 | 104 | 11540907060 | 92.93% |
| AX | 87 | 105 | 613 | 73820034892 | 73.78% |
| AZ | 403 | 3071 | 352 | 1963984320629 | 97.66% |
| BA | 336 | 3262 | 234 | 829538895276 | 95.31% |
| BB | 198 | 508 | 112 | 69402641966 | 99.69% |
| BD | 2698 | 8285 | 2234 | 3591833893938 | 96.42% |
| BE | 9675 | 59379 | 2877 | 35233823779979 | 60.30% |
| BF | 139 | 1387 | 160 | 91000249143 | 99.59% |
| BG | 2387 | 16681 | 1553 | 5120589995854 | 96.17% |
| BH | 326 | 4979 | 334 | 406366749648 | 97.62% |
| BI | 66 | 169 | 117 | 26908963369 | 92.87% |
| BJ | 103 | 624 | 139 | 56588952880 | 96.83% |
| BL | 26 | 14 | 95 | 1051083821 | 57.44% |
| BM | 322 | 497 | 119 | 43429102905 | 99.37% |
| BN | 115 | 877 | 190 | 26240102452 | 99.07% |
| BO | 332 | 4744 | 248 | 168224962667 | 98.09% |
| BQ | 44 | 103 | 80 | 21835826225 | 91.24% |
| BR | 11681 | 333755 | 14757 | 37189688713624 | 99.44% |
| BS | 141 | 633 | 186 | 18002974295 | 84.08% |
| BT | 133 | 226 | 165 | 60919067215 | 99.39% |
| BV | 0 | 0 | 12 | 18087941 | 34.37% |
| BW | 167 | 721 | 135 | 83181797681 | 97.51% |
| BY | 401 | 7411 | 437 | 700165601586 | 99.49% |
| BZ | 233 | 467 | 176 | 188592654154 | 89.64% |
| CA | 20345 | 284143 | 19476 | 6518729321483 | 95.46% |
| CC | 13 | 0 | 59 | 795952149 | 42.13% |
| CD | 265 | 941 | 209 | 151658563413 | 99.65% |
| CF | 55 | 40 | 104 | 1056604201 | 59.80% |
| CG | 97 | 585 | 125 | 36961361967 | 97.20% |
| CH | 7178 | 98738 | 56317 | 15878801189668292618 | 99.98% |
| CI | 356 | 6843 | 184 | 194910956344 | 98.98% |
| CK | 43 | 41 | 99 | 8969012271 | 97.71% |
| CL | 2102 | 41368 | 4434 | 1415461510733 | 96.79% |
| CM | 203 | 2436 | 178 | 68174969421 | 97.94% |
| CN | 7125 | 1348159 | 13548 | 294840877073831 | 99.94% |
| CO | 3287 | 70362 | 1799 | 1999051535802 | 98.18% |
| CR | 598 | 9167 | 369 | 461423302242 | 97.39% |
| CU | 80 | 1021 | 136 | 26462765371 | 99.13% |
| CV | 93 | 241 | 155 | 13939852335 | 96.23% |
| CW | 145 | 719 | 112 | 63129289773 | 92.44% |
| CX | 13 | 0 | 91 | 494732323 | 42.83% |
| CY | 702 | 4129 | 694 | 5996855190117 | 95.55% |
| CZ | 4035 | 33819 | 6925 | 13302682578219 | 97.66% |
| DE | 43413 | 551420 | 70139 | 115358450960277 | 96.24% |
| DJ | 71 | 286 | 132 | 9630860336 | 95.02% |
| DK | 3784 | 50143 | 2073 | 9675644749440 | 93.15% |
| DM | 71 | 71 | 122 | 44403934765 | 73.08% |
| DO | 743 | 8175 | 644 | 941393564583 | 99.12% |
| DZ | 244 | 18719 | 258 | 48444394158 | 92.85% |
| EC | 1143 | 11296 | 644 | 1171364416851 | 98.83% |
| EE | 1362 | 6543 | 1568 | 2838972757717 | 94.88% |
| EG | 838 | 94834 | 294 | 17726604064920 | 100.00% |
| EH | 11 | 0 | 57 | 346833943 | 42.36% |
| ER | 56 | 29 | 105 | 1106809898 | 57.22% |
| ES | 11688 | 139671 | 5138 | 26169468542028 | 97.35% |
| ET | 107 | 1485 | 145 | 1117487110711 | 99.97% |
| FI | 4282 | 58950 | 39455 | 6806793954499 | 97.47% |
| FJ | 123 | 590 | 130 | 43387209516 | 99.47% |
| FK | 46 | 26 | 93 | 580863015 | 45.82% |
| FM | 61 | 49 | 118 | 8957215803 | 78.62% |
| FO | 53 | 182 | 95 | 108189738791 | 99.57% |
| FR | 30964 | 325795 | 10601 | 67776749727582 | 98.42% |
| GA | 100 | 1558 | 114 | 35735770406 | 94.33% |
| GB | 44467 | 498835 | 45027 | 106187223031612 | 92.70% |
| GD | 100 | 128 | 112 | 82707891755 | 96.94% |
| GE | 502 | 5134 | 365 | 1831764330616 | 96.21% |
| GF | 293 | 281 | 90 | 23284822055 | 96.72% |
| GG | 150 | 268 | 109 | 112115447348 | 81.66% |
| GH | 376 | 8929 | 278 | 1232369035362 | 99.85% |
| GI | 168 | 329 | 113 | 197944034346 | 90.88% |
| GL | 109 | 146 | 205 | 43624173995 | 99.27% |
| GM | 86 | 1103 | 121 | 39811470634 | 98.64% |
| GN | 88 | 172 | 126 | 52544820265 | 95.45% |
| GP | 244 | 842 | 114 | 54415234103 | 73.72% |
| GQ | 64 | 95 | 103 | 9444561962 | 96.05% |
| GR | 1575 | 23165 | 876 | 2592603570932 | 96.77% |
| GS | 8 | 2 | 47 | 375664660 | 59.05% |
| GT | 763 | 2906 | 398 | 327775898768 | 99.41% |
| GU | 114 | 1007 | 146 | 34797610056 | 99.50% |
| GW | 62 | 42 | 106 | 9293435949 | 97.07% |
| GY | 60 | 288 | 118 | 30701798444 | 99.07% |
| HK | 13613 | 96133 | 7839 | 5137489075803 | 86.05% |
| HM | 1 | 2 | 4 | 33619969 | 46.65% |
| HN | 873 | 1994 | 270 | 400554151099 | 94.18% |
| HR | 859 | 9689 | 476 | 1595752265859 | 96.30% |
| HT | 80 | 626 | 144 | 26475120191 | 93.33% |
| HU | 2028 | 23364 | 1423 | 3212932851111 | 98.62% |
| ID | 7128 | 81327 | 5439 | 3839692946448 | 98.10% |
| IE | 8144 | 70292 | 9756 | 5067822919535 | 88.29% |
| IL | 2564 | 36391 | 1937 | 4295565869813 | 97.74% |
| IM | 384 | 477 | 224 | 361491686364 | 96.14% |
| IN | 13551 | 197537 | 9903 | 28938494257248 | 98.02% |
| IO | 52 | 16 | 87 | 4470555688 | 98.30% |
| IQ | 696 | 3348 | 900 | 3518643931461 | 96.26% |
| IR | 1970 | 42740 | 2290 | 17026692156324 | 98.32% |
| IS | 344 | 3644 | 514 | 1563023268040 | 97.32% |
| IT | 10509 | 227364 | 7070 | 47040174512721 | 99.10% |
| JE | 189 | 637 | 142 | 219622962479 | 95.78% |
| JM | 269 | 1131 | 162 | 1122150024794 | 99.96% |
| JO | 447 | 2706 | 284 | 1122211154783 | 97.89% |
| JP | 12709 | 782227 | 8802 | 53230339733042 | 88.26% |
| KE | 1273 | 25155 | 697 | 705138262596 | 99.21% |
| KG | 245 | 1190 | 230 | 529198351975 | 99.38% |
| KH | 551 | 2005 | 322 | 430682220643 | 81.58% |
| KI | 88 | 36 | 151 | 13539099726 | 97.81% |
| KM | 75 | 53 | 89 | 9293279269 | 96.96% |
| KN | 84 | 101 | 116 | 14373831991 | 81.75% |
| KP | 9 | 11 | 456 | 475529536 | 55.69% |
| KR | 4097 | 454448 | 2516 | 22759704481457 | 99.78% |
| KW | 444 | 7579 | 229 | 873453411261 | 99.94% |
| KY | 132 | 450 | 118 | 17882760498 | 99.03% |
| KZ | 1404 | 14023 | 1206 | 3197565528355 | 86.59% |
| LA | 152 | 401 | 161 | 121267302703 | 88.17% |
| LB | 400 | 2388 | 295 | 3015999976260 | 97.98% |
| LC | 109 | 169 | 101 | 78413317413 | 97.52% |
| LI | 306 | 462 | 222 | 395591213098 | 94.91% |
| LK | 255 | 2328 | 2346 | 77048283486 | 96.76% |
| LR | 95 | 443 | 119 | 27248743725 | 97.73% |
| LS | 74 | 507 | 101 | 26742063145 | 98.33% |
| LT | 1561 | 11944 | 2313 | 4280411617297 | 84.65% |
| LU | 1576 | 6725 | 763 | 2231593111695 | 96.59% |
| LV | 1293 | 8191 | 812 | 3244105441341 | 65.60% |
| LY | 160 | 1924 | 118 | 99587507773 | 89.61% |
| MA | 369 | 48136 | 280 | 1171090068645 | 99.77% |
| MC | 293 | 286 | 126 | 146499456559 | 98.90% |
| MD | 769 | 4965 | 999 | 5987432775035 | 63.72% |
| ME | 153 | 816 | 150 | 348143853370 | 99.48% |
| MF | 64 | 107 | 93 | 5444289581 | 92.54% |
| MG | 92 | 2308 | 128 | 22902261812 | 97.43% |
| MH | 62 | 90 | 87 | 4811419690 | 95.14% |
| MK | 266 | 2797 | 199 | 1138609336182 | 97.69% |
| ML | 90 | 388 | 99 | 22631249454 | 97.59% |
| MM | 465 | 1162 | 353 | 353161459583 | 97.86% |
| MN | 237 | 738 | 305 | 133927870022 | 99.23% |
| MO | 113 | 1495 | 769 | 39108522325 | 98.25% |
| MP | 24 | 7 | 88 | 4808060974 | 95.17% |
| MQ | 265 | 751 | 80 | 104822047777 | 89.69% |
| MR | 84 | 234 | 108 | 26524009515 | 98.87% |
| MS | 38 | 15 | 83 | 648824108 | 51.26% |
| MT | 362 | 2673 | 240 | 490567175992 | 94.49% |
| MU | 2025 | 23767 | 8295 | 4455149270921277 | 100.00% |
| MV | 121 | 404 | 143 | 18182694965 | 97.48% |
| MW | 130 | 2200 | 156 | 1242305118258 | 99.85% |
| MX | 4696 | 122738 | 2451 | 3655718435914 | 96.80% |
| MY | 2809 | 34753 | 1662 | 911646894105 | 96.15% |
| MZ | 191 | 1913 | 209 | 69658641982 | 97.37% |
| NA | 345 | 1864 | 195 | 29141877044 | 99.41% |
| NC | 85 | 571 | 123 | 47916795191 | 99.48% |
| NE | 68 | 218 | 100 | 22112251941 | 98.74% |
| NF | 44 | 3 | 96 | 377504813 | 58.59% |
| NG | 1191 | 12938 | 901 | 604647046805 | 98.30% |
| NI | 175 | 1737 | 130 | 95177426239 | 98.21% |
| NL | 24091 | 214934 | 457657 | 8406658537246455 | 99.95% |
| NO | 3687 | 64071 | 2558 | 11041863598860 | 97.17% |
| NP | 459 | 2395 | 355 | 430218450533 | 94.05% |
| NR | 51 | 53 | 99 | 8970126382 | 88.73% |
| NU | 35 | 11 | 83 | 4673520680 | 96.76% |
| NZ | 2288 | 28859 | 2064 | 1356541692431 | 95.72% |
| OM | 320 | 4428 | 254 | 595297275960 | 96.02% |
| PA | 569 | 7071 | 489 | 427236787820 | 93.51% |
| PE | 1314 | 14767 | 969 | 1081621394544 | 96.49% |
| PF | 97 | 314 | 160 | 22166586463 | 98.55% |
| PG | 241 | 349 | 164 | 73472225613 | 91.77% |
| PH | 2266 | 26785 | 1461 | 1059417505077 | 97.36% |
| PK | 1446 | 23328 | 760 | 903047694648 | 98.18% |
| PL | 9000 | 83272 | 5111 | 28688255085083 | 97.36% |
| PM | 45 | 25 | 89 | 4673652012 | 96.83% |
| PN | 12 | 3 | 56 | 374555670 | 59.87% |
| PR | 717 | 4587 | 396 | 230694490779 | 98.78% |
| PS | 306 | 3293 | 188 | 979412145485 | 93.84% |
| PT | 2040 | 27047 | 1424 | 3359437314541 | 93.11% |
| PW | 44 | 43 | 92 | 9104207917 | 97.46% |
| PY | 458 | 5094 | 295 | 451723964948 | 97.52% |
| QA | 508 | 5171 | 371 | 560761273058 | 95.19% |
| RE | 427 | 2159 | 112 | 95645773868 | 96.42% |
| RO | 4091 | 28358 | 2048 | 5637296344308 | 95.64% |
| RS | 1095 | 9076 | 1227 | 1887368975778 | 97.78% |
| RU | 14009 | 181012 | 19925 | 54948377687527 | 91.33% |
| RW | 142 | 1272 | 129 | 1147515470122 | 99.91% |
| SA | 1697 | 48895 | 948 | 2815371746439 | 96.99% |
| SB | 64 | 71 | 113 | 17967170855 | 97.99% |
| SC | 793 | 2554 | 3241 | 3189122599114 | 62.79% |
| SD | 121 | 7412 | 121 | 69709739828 | 97.38% |
| SE | 15056 | 123740 | 54577 | 30475153302037 | 79.86% |
| SG | 10854 | 110251 | 53468 | 133742449880277 | 98.92% |
| SH | 14 | 2 | 140 | 578044932 | 54.71% |
| SI | 1079 | 10310 | 673 | 2079451012432 | 95.95% |
| SJ | 13 | 2 | 55 | 425870355 | 59.91% |
| SK | 1316 | 11148 | 917 | 3009713982658 | 97.00% |
| SL | 133 | 359 | 121 | 26540852272 | 97.49% |
| SM | 110 | 179 | 114 | 202261220902 | 92.49% |
| SN | 126 | 1646 | 165 | 27167578694 | 98.11% |
| SO | 80 | 222 | 167 | 48222519617 | 99.14% |
| SR | 55 | 341 | 113 | 17736216883 | 98.63% |
| SS | 99 | 134 | 118 | 31071178797 | 98.69% |
| ST | 57 | 60 | 98 | 4725687339 | 96.41% |
| SV | 347 | 2793 | 211 | 211454588509 | 97.12% |
| SX | 54 | 128 | 88 | 30577673253 | 94.55% |
| SY | 299 | 5170 | 149 | 945691136050 | 99.66% |
| SZ | 82 | 242 | 116 | 34660646966 | 99.25% |
| TC | 51 | 57 | 91 | 1455637804 | 80.26% |
| TD | 99 | 133 | 115 | 13805896749 | 97.14% |
| TF | 6 | 0 | 43 | 307703826 | 59.79% |
| TG | 81 | 1403 | 120 | 26473305383 | 98.94% |
| TH | 2343 | 43244 | 1467 | 595917744433 | 95.63% |
| TJ | 173 | 409 | 180 | 641211106876 | 98.37% |
| TK | 33 | 15 | 123 | 4806755375 | 95.18% |
| TL | 87 | 120 | 120 | 43620053037 | 96.41% |
| TM | 69 | 126 | 113 | 68786013496 | 99.96% |
| TN | 153 | 30815 | 157 | 112458302524 | 99.73% |
| TO | 56 | 57 | 94 | 17543475241 | 99.19% |
| TR | 3744 | 68117 | 2899 | 22423413321841 | 94.42% |
| TT | 169 | 2226 | 169 | 1177297536581 | 70.56% |
| TV | 49 | 46 | 114 | 12222809127 | 79.20% |
| TW | 9364 | 160455 | 3193 | 11551238246320 | 98.78% |
| TZ | 489 | 4522 | 255 | 267389565302 | 98.77% |
| UA | 4913 | 34609 | 12181 | 11730678174373 | 93.72% |
| UG | 270 | 5773 | 289 | 132398094140 | 96.34% |
| UM | 11 | 2 | 85 | 338183209 | 60.20% |
| US | 135853 | 5875961 | 434838 | 4835219444863008 | 99.81% |
| UY | 250 | 10116 | 198 | 177596756034 | 99.81% |
| UZ | 564 | 1667 | 293 | 1083157470319 | 99.45% |
| VA | 42 | 51 | 126 | 103396115756 | 99.85% |
| VC | 84 | 103 | 95 | 69504730150 | 99.66% |
| VE | 1013 | 30472 | 681 | 2279310643649 | 99.52% |
| VG | 337 | 439 | 321 | 255457092658 | 90.51% |
| VI | 108 | 549 | 183 | 30619390027 | 96.86% |
| VN | 2266 | 65538 | 1821 | 1886277892469 | 98.92% |
| VU | 77 | 88 | 283 | 51953747759 | 82.19% |
| WF | 30 | 16 | 96 | 9102312490 | 78.55% |
| WS | 69 | 97 | 100 | 21856268587 | 92.77% |
| XK | 179 | 623 | 77 | 107511939066 | 67.02% |
| YE | 124 | 958 | 133 | 207103145533 | 99.81% |
| YT | 83 | 47 | 87 | 642920488 | 56.15% |
| ZA | 5335 | 116801 | 2174 | 41006246287725 | 85.49% |
| ZM | 332 | 6488 | 172 | 52785071955 | 93.68% |
| ZW | 277 | 956 | 276 | 65605884265 | 98.31% |

<!-- GEOIP-STATISTICS:END -->
