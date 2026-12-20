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

Last run: `2026-12-20T03:44:00Z`

Input rows: **50741988** · Published blocks: **2253901**

### Source availability

| Source | Status | IPv4 rows | IPv6 rows | Rejected | No country | Bytes | Details |
|---|---:|---:|---:|---:|---:|---:|---|
| DB-IP via sapics IPv4 | fresh | 602571 | 0 | 0 | 0 | 11167819 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv4.csv |
| DB-IP via sapics IPv6 | fresh | 0 | 791028 | 0 | 0 | 19913416 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv6.csv |
| DB-IP via tdulcet IPv4 | fresh | 602571 | 0 | 0 | 0 | 7676198 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false |
| DB-IP via tdulcet IPv6 | fresh | 0 | 791028 | 0 | 0 | 23768430 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false |
| GeoLite2 via sapics IPv4 | fresh | 577976 | 0 | 0 | 0 | 11426042 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv4.csv |
| GeoLite2 via sapics IPv6 | fresh | 0 | 501233 | 0 | 0 | 15911637 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv6.csv |
| GeoLite2 via tdulcet IPv4 | fresh | 579471 | 0 | 0 | 0 | 12135105 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false |
| GeoLite2 via tdulcet IPv6 | fresh | 0 | 501342 | 0 | 0 | 34592598 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false |
| Server-Country via sapics IPv4 | fresh | 415374 | 0 | 0 | 0 | 9068634 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv4.csv |
| Server-Country via sapics IPv6 | fresh | 0 | 496521 | 0 | 1 | 16383602 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv6.csv |
| Geo-Whois-ASN-Country IPv4 | fresh | 414824 | 0 | 0 | 0 | 6180830 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false |
| Geo-Whois-ASN-Country IPv6 | fresh | 0 | 495762 | 0 | 1 | 19264731 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false |
| User-Country IPv4 | fresh | 434594 | 0 | 0 | 0 | 9483481 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv4.csv |
| User-Country IPv6 | fresh | 0 | 590007 | 0 | 1 | 17639327 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv6.csv |
| IP to ASN Country IPv4 | fresh | 723572 | 0 | 0 | 1487 | 9631726 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false |
| IP to ASN Country IPv6 | fresh | 0 | 288172 | 0 | 116 | 8266337 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false |
| IPtoASN via sapics IPv4 CSV | fresh | 321327 | 0 | 0 | 0 | 7039331 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv4.csv |
| IPtoASN via sapics IPv6 CSV | fresh | 0 | 84215 | 0 | 0 | 3672965 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv6.csv |
| IPINFO via tdulcet IPv4 | fresh | 1156945 | 0 | 0 | 0 | 14530830 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false |
| IPINFO via tdulcet IPv6 | fresh | 0 | 1802007 | 0 | 0 | 43171299 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false |
| IPinfo via xream MMDB | fresh | 955329 | 2063526 | 0 | 17 | 18149674 | https://github.com/xream/geoip/releases/latest/download/ipinfo.country.mmdb |
| IPINFO Lite CSV | fresh | 1516633 | 2044568 | 0 | 0 | 169739175 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 389281 | 0 | 0 | 0 | 6108431 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1693254 | 0 | 0 | 27299712 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 598807 | 1388288 | 0 | 0 | 15904232 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 180503 | 70122 | 0 | 0 | 3424914 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 305277 | 324718 | 0 | 8 | 29378015 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 305277 | 324718 | 0 | 8 | 13452581 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4288 | 1827 | 0 | 0 | 99570 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3850 | 0 | 0 | 0 | 81897 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 327987 | 0 | 0 | 0 | 537802 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 13487392 | 442315 | 0 | 502175 | 109212009 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 263888 | 71408 | 0 | 9 | 34787177 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4814870 | 0 | 0 | 0 | 65924118 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1528675 | 0 | 0 | 16436800 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803023 | 0 | 0 | 0 | 11123930 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 4109 | 1329 | 0 | 0 | 87323 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1753 | 578 | 0 | 0 | 36141 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 580269 | 502119 | 0 | 0 | 3422980 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 604685 | 3702257408 | 1648966 | 293421847207842436812546030166054273024 |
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
| AD | 234 | 305 | 184 | 43593914437 | 93.10% |
| AE | 3001 | 25781 | 2180 | 12830399829030 | 90.54% |
| AF | 245 | 879 | 485 | 120925143925 | 97.50% |
| AG | 229 | 235 | 1349 | 40362003513 | 65.29% |
| AI | 49 | 46 | 101 | 5530797111 | 81.81% |
| AL | 574 | 1399 | 1298 | 2470213068441 | 95.72% |
| AM | 432 | 2457 | 530 | 1310440911049 | 95.77% |
| AO | 524 | 5123 | 288 | 147387994713 | 98.76% |
| AQ | 69 | 7 | 366 | 168446509 | 42.75% |
| AR | 3801 | 77047 | 2102 | 23613744941353 | 98.93% |
| AS | 46 | 29 | 333 | 8656536774 | 99.76% |
| AT | 4747 | 45383 | 3722 | 10570197777357 | 97.29% |
| AU | 13371 | 220429 | 73226 | 2314324923569487622 | 100.00% |
| AW | 49 | 450 | 97 | 11221943348 | 94.39% |
| AX | 66 | 120 | 134 | 69187814478 | 75.83% |
| AZ | 408 | 3066 | 364 | 1998360298107 | 97.36% |
| BA | 340 | 3268 | 234 | 829433965964 | 95.31% |
| BB | 203 | 509 | 113 | 69083614767 | 99.96% |
| BD | 2827 | 8373 | 2261 | 3600339956210 | 96.39% |
| BE | 8961 | 59469 | 2696 | 35220862738833 | 60.30% |
| BF | 139 | 1631 | 159 | 90614245686 | 99.82% |
| BG | 2370 | 16722 | 1394 | 5116226725638 | 96.19% |
| BH | 332 | 4984 | 331 | 401970920277 | 98.04% |
| BI | 71 | 168 | 116 | 26271234602 | 93.69% |
| BJ | 102 | 624 | 139 | 56219660593 | 97.18% |
| BL | 26 | 10 | 88 | 730940463 | 64.27% |
| BM | 300 | 501 | 116 | 43160601912 | 99.74% |
| BN | 122 | 878 | 188 | 25987807285 | 99.58% |
| BO | 333 | 4742 | 231 | 167837385316 | 98.21% |
| BQ | 41 | 103 | 77 | 21533770802 | 91.93% |
| BR | 11359 | 333966 | 34805 | 37215656838217 | 99.43% |
| BS | 149 | 665 | 181 | 17667300945 | 84.86% |
| BT | 131 | 225 | 160 | 60532603472 | 99.66% |
| BV | 0 | 0 | 5 | 17891329 | 34.33% |
| BW | 265 | 720 | 150 | 82795309356 | 97.76% |
| BY | 386 | 7411 | 434 | 700052338989 | 99.49% |
| BZ | 240 | 470 | 174 | 188424818507 | 89.68% |
| CA | 21002 | 284226 | 16389 | 6413840490460 | 96.08% |
| CC | 13 | 0 | 50 | 443434005 | 41.77% |
| CD | 263 | 945 | 204 | 150970384728 | 99.83% |
| CF | 62 | 41 | 104 | 418940970 | 47.91% |
| CG | 84 | 582 | 126 | 36743063600 | 97.36% |
| CH | 7146 | 98917 | 55680 | 15878799976868311366 | 99.98% |
| CI | 346 | 6834 | 175 | 194641802553 | 99.11% |
| CK | 42 | 41 | 86 | 8650114096 | 99.77% |
| CL | 2086 | 41407 | 1419 | 1415421853481 | 96.80% |
| CM | 206 | 2427 | 169 | 67772201039 | 98.26% |
| CN | 6992 | 1347486 | 13617 | 294839952799607 | 99.94% |
| CO | 3202 | 70384 | 1814 | 2024540209346 | 97.85% |
| CR | 626 | 9167 | 346 | 465668366188 | 97.10% |
| CU | 69 | 1017 | 131 | 26412302651 | 99.21% |
| CV | 89 | 240 | 113 | 13570755632 | 97.64% |
| CW | 141 | 725 | 105 | 62810326061 | 92.68% |
| CX | 13 | 0 | 76 | 444285986 | 41.83% |
| CY | 699 | 4135 | 705 | 6212303300217 | 94.44% |
| CZ | 3806 | 33811 | 6863 | 13241000929003 | 97.75% |
| DE | 38217 | 553130 | 82551 | 115299828348122 | 96.16% |
| DJ | 79 | 287 | 137 | 9429471281 | 96.03% |
| DK | 4299 | 50378 | 1903 | 9550882787676 | 93.41% |
| DM | 78 | 71 | 125 | 44085038638 | 73.30% |
| DO | 731 | 8174 | 646 | 958236564964 | 98.54% |
| DZ | 240 | 18717 | 247 | 49110701236 | 92.74% |
| EC | 1108 | 11308 | 633 | 1171281467216 | 98.87% |
| EE | 1236 | 6470 | 1580 | 2908892704486 | 93.92% |
| EG | 824 | 94831 | 312 | 17726535008925 | 100.00% |
| EH | 11 | 0 | 52 | 28001303 | 55.05% |
| ER | 54 | 29 | 105 | 469064747 | 55.21% |
| ES | 11914 | 139540 | 6889 | 26176899446137 | 97.22% |
| ET | 112 | 1483 | 136 | 1117101057081 | 99.99% |
| FI | 3902 | 59110 | 46461 | 6806823257619 | 97.42% |
| FJ | 119 | 590 | 132 | 43051536173 | 99.92% |
| FK | 46 | 26 | 82 | 194266152 | 48.38% |
| FM | 61 | 48 | 121 | 8653982781 | 81.56% |
| FO | 54 | 183 | 84 | 107836491052 | 99.76% |
| FR | 25101 | 324994 | 18357 | 67900187704048 | 98.33% |
| GA | 96 | 1557 | 110 | 35365297447 | 95.05% |
| GB | 40865 | 497335 | 43391 | 106335330941095 | 92.65% |
| GD | 109 | 128 | 115 | 82388995628 | 97.15% |
| GE | 495 | 5125 | 373 | 1827366277241 | 96.23% |
| GF | 150 | 429 | 103 | 22885396534 | 98.26% |
| GG | 97 | 268 | 96 | 111745878320 | 81.79% |
| GH | 370 | 8923 | 278 | 1232150036071 | 99.80% |
| GI | 158 | 349 | 108 | 197625103403 | 90.93% |
| GL | 101 | 144 | 175 | 43304985030 | 99.57% |
| GM | 90 | 1098 | 116 | 39408361770 | 99.04% |
| GN | 89 | 171 | 126 | 52158816298 | 96.14% |
| GP | 270 | 911 | 116 | 54043923517 | 73.82% |
| GQ | 70 | 95 | 101 | 9058491434 | 97.68% |
| GR | 1528 | 23153 | 806 | 2587918845678 | 96.81% |
| GS | 7 | 2 | 40 | 39923733 | 73.05% |
| GT | 731 | 2906 | 322 | 327625938300 | 99.42% |
| GU | 109 | 1008 | 133 | 34613716170 | 99.65% |
| GW | 68 | 42 | 108 | 8957698094 | 98.45% |
| GY | 68 | 288 | 117 | 34610695213 | 94.67% |
| HK | 12740 | 96256 | 8201 | 5268612506369 | 87.57% |
| HM | 1 | 2 | 2 | 33554432 | 46.67% |
| HN | 853 | 2012 | 295 | 404881954461 | 93.94% |
| HR | 834 | 9685 | 469 | 1556692004861 | 97.11% |
| HT | 80 | 624 | 149 | 26156289601 | 93.74% |
| HU | 2022 | 23360 | 1171 | 3247459212891 | 98.41% |
| ID | 7396 | 79308 | 5423 | 3854529152035 | 97.85% |
| IE | 7744 | 70254 | 8546 | 5050572272919 | 88.25% |
| IL | 2531 | 36326 | 1962 | 4334253192351 | 97.58% |
| IM | 402 | 493 | 228 | 365434185792 | 95.64% |
| IN | 13497 | 197727 | 16383 | 29258947920636 | 97.60% |
| IO | 36 | 14 | 77 | 4352836648 | 99.56% |
| IQ | 635 | 3343 | 923 | 3552886100572 | 96.25% |
| IR | 1981 | 42748 | 1024 | 17026808857150 | 98.40% |
| IS | 347 | 3645 | 478 | 1562916180425 | 97.27% |
| IT | 10320 | 227428 | 9230 | 47054023477459 | 99.00% |
| JE | 141 | 640 | 129 | 219286980914 | 95.84% |
| JM | 273 | 1132 | 154 | 1121797705301 | 99.97% |
| JO | 457 | 2729 | 269 | 1121523160419 | 97.91% |
| JP | 12127 | 782686 | 13130 | 53201681160894 | 88.22% |
| KE | 1203 | 25167 | 588 | 717938936649 | 98.67% |
| KG | 253 | 1188 | 219 | 528811314792 | 99.41% |
| KH | 552 | 1998 | 316 | 426016883318 | 81.38% |
| KI | 83 | 36 | 146 | 13220334669 | 98.62% |
| KM | 66 | 50 | 90 | 8940828710 | 98.49% |
| KN | 92 | 101 | 116 | 35512995128 | 55.51% |
| KP | 10 | 12 | 400 | 355860789 | 42.34% |
| KR | 3997 | 454519 | 3483 | 22759631415474 | 99.68% |
| KW | 435 | 7578 | 226 | 873402901441 | 99.94% |
| KY | 125 | 452 | 114 | 17547281714 | 99.79% |
| KZ | 1359 | 14027 | 1177 | 3201874883883 | 86.33% |
| LA | 156 | 398 | 157 | 120897616176 | 88.85% |
| LB | 405 | 2391 | 310 | 2981321358149 | 98.47% |
| LC | 114 | 168 | 105 | 78094486822 | 97.67% |
| LI | 298 | 454 | 223 | 395221915691 | 94.94% |
| LK | 296 | 2328 | 1847 | 76964364668 | 96.80% |
| LR | 95 | 443 | 119 | 26325868847 | 99.08% |
| LS | 80 | 508 | 100 | 26506922026 | 98.60% |
| LT | 1452 | 11766 | 1016 | 4320000139398 | 83.21% |
| LU | 1562 | 6647 | 745 | 2226897705101 | 96.65% |
| LV | 1245 | 8164 | 730 | 3059848969274 | 67.09% |
| LY | 157 | 1924 | 117 | 99184726078 | 89.74% |
| MA | 366 | 48138 | 294 | 1166408262306 | 99.94% |
| MC | 272 | 285 | 126 | 146147055149 | 98.99% |
| MD | 777 | 4872 | 972 | 5935772321109 | 71.36% |
| ME | 160 | 814 | 150 | 343714588475 | 99.99% |
| MF | 62 | 110 | 112 | 5126098478 | 94.38% |
| MG | 95 | 2308 | 127 | 22532903477 | 98.28% |
| MH | 57 | 105 | 90 | 4492589098 | 97.74% |
| MK | 270 | 2795 | 207 | 1134192801623 | 97.65% |
| ML | 87 | 388 | 98 | 22245244974 | 98.28% |
| MM | 459 | 1170 | 359 | 352809140611 | 97.90% |
| MN | 232 | 734 | 286 | 133557155948 | 99.88% |
| MO | 109 | 1494 | 752 | 38737396314 | 99.55% |
| MP | 23 | 7 | 81 | 4489162797 | 97.77% |
| MQ | 309 | 885 | 89 | 104514683946 | 89.78% |
| MR | 87 | 233 | 108 | 26272222252 | 99.17% |
| MS | 33 | 15 | 78 | 329925933 | 45.06% |
| MT | 317 | 2670 | 222 | 486987142969 | 94.67% |
| MU | 2025 | 23729 | 8260 | 4455142421383479 | 100.00% |
| MV | 121 | 404 | 141 | 17544966198 | 98.89% |
| MW | 122 | 2199 | 152 | 1241650153523 | 99.87% |
| MX | 4349 | 122763 | 2755 | 3680617451518 | 96.78% |
| MY | 2780 | 34936 | 1715 | 911276729863 | 96.33% |
| MZ | 191 | 1907 | 147 | 69272571967 | 97.51% |
| NA | 232 | 1862 | 194 | 28789295413 | 99.92% |
| NC | 86 | 575 | 119 | 47598011702 | 99.83% |
| NE | 68 | 218 | 101 | 21726378022 | 99.46% |
| NF | 34 | 3 | 81 | 42943534 | 60.93% |
| NG | 1106 | 12931 | 778 | 600014407591 | 98.33% |
| NI | 176 | 1736 | 130 | 94841818429 | 98.39% |
| NL | 23168 | 215097 | 424371 | 8406600949084045 | 99.95% |
| NO | 3356 | 64088 | 2574 | 10998624942462 | 97.02% |
| NP | 464 | 2399 | 356 | 426039287909 | 94.34% |
| NR | 58 | 53 | 103 | 8651295791 | 89.84% |
| NU | 35 | 11 | 79 | 4354688041 | 99.55% |
| NZ | 2259 | 28854 | 1743 | 1348139411274 | 96.25% |
| OM | 309 | 4426 | 217 | 590866399312 | 96.00% |
| PA | 566 | 7061 | 464 | 426884402797 | 93.55% |
| PE | 1320 | 14781 | 933 | 1085570055029 | 96.42% |
| PF | 94 | 313 | 155 | 21847688288 | 99.13% |
| PG | 242 | 349 | 168 | 73153329487 | 91.91% |
| PH | 2252 | 26782 | 1499 | 1063325338416 | 97.59% |
| PK | 1448 | 23207 | 766 | 906972221705 | 98.16% |
| PL | 8698 | 83219 | 4871 | 28707422608932 | 97.01% |
| PM | 38 | 25 | 85 | 4371531053 | 99.32% |
| PN | 12 | 3 | 47 | 190923797 | 47.81% |
| PR | 681 | 4570 | 506 | 230391935901 | 98.78% |
| PS | 326 | 3304 | 281 | 983602189647 | 93.55% |
| PT | 1978 | 27042 | 1455 | 3370119606612 | 93.14% |
| PW | 47 | 38 | 94 | 8801040429 | 98.76% |
| PY | 451 | 5090 | 286 | 451320146744 | 97.56% |
| QA | 523 | 5173 | 344 | 560643752685 | 95.34% |
| RE | 251 | 2345 | 107 | 129602674328 | 88.71% |
| RO | 4003 | 28326 | 2108 | 5642543331312 | 95.54% |
| RS | 1061 | 9079 | 1301 | 1917315468203 | 96.29% |
| RU | 13633 | 181207 | 16791 | 54481685771735 | 90.71% |
| RW | 144 | 1269 | 139 | 1147280378156 | 99.91% |
| SA | 1699 | 48956 | 882 | 2810908651167 | 97.05% |
| SB | 68 | 71 | 109 | 17664527656 | 98.65% |
| SC | 841 | 2679 | 2741 | 2349105527109 | 64.58% |
| SD | 127 | 7412 | 121 | 69323669814 | 97.60% |
| SE | 12015 | 123686 | 55397 | 30472057353876 | 79.90% |
| SG | 10376 | 112372 | 52445 | 134190137889469 | 98.75% |
| SH | 12 | 2 | 130 | 224478212 | 48.40% |
| SI | 1095 | 10323 | 682 | 2069680907602 | 96.25% |
| SJ | 12 | 2 | 44 | 39863314 | 81.01% |
| SK | 1293 | 11123 | 989 | 3006073588783 | 96.83% |
| SL | 139 | 359 | 123 | 26305843249 | 97.74% |
| SM | 83 | 180 | 118 | 197664200231 | 93.46% |
| SN | 124 | 1642 | 150 | 26764421191 | 98.52% |
| SO | 76 | 216 | 155 | 47836531008 | 99.47% |
| SR | 64 | 341 | 116 | 17417255221 | 99.35% |
| SS | 93 | 134 | 115 | 30433380398 | 99.53% |
| ST | 57 | 60 | 99 | 4373172268 | 99.44% |
| SV | 345 | 2793 | 206 | 215414095456 | 96.25% |
| SX | 56 | 128 | 82 | 30258709542 | 94.93% |
| SY | 289 | 5167 | 132 | 945271656501 | 99.68% |
| SZ | 88 | 239 | 113 | 34291288118 | 99.70% |
| TC | 44 | 57 | 86 | 1269908781 | 81.49% |
| TD | 89 | 132 | 112 | 13151325230 | 99.05% |
| TF | 6 | 0 | 41 | 39268354 | 52.13% |
| TG | 80 | 1403 | 120 | 26254941480 | 99.18% |
| TH | 2355 | 43355 | 1457 | 595864518880 | 95.99% |
| TJ | 175 | 410 | 168 | 640774786622 | 98.39% |
| TK | 28 | 15 | 88 | 4487070768 | 97.78% |
| TL | 98 | 123 | 114 | 43284379694 | 96.33% |
| TM | 75 | 125 | 117 | 68903193912 | 99.86% |
| TN | 157 | 30817 | 159 | 112324021822 | 99.82% |
| TO | 63 | 57 | 97 | 17241290794 | 99.88% |
| TR | 3666 | 68065 | 2786 | 23925441165424 | 92.53% |
| TT | 164 | 2232 | 161 | 1176961961541 | 70.56% |
| TV | 57 | 46 | 122 | 12241292328 | 84.10% |
| TW | 9238 | 160068 | 3336 | 11560013012704 | 98.39% |
| TZ | 445 | 4498 | 242 | 262690554744 | 98.81% |
| UA | 4954 | 34878 | 3291 | 11551994714285 | 94.32% |
| UG | 272 | 5770 | 278 | 131592687932 | 95.57% |
| UM | 11 | 2 | 70 | 54084648 | 67.02% |
| US | 134801 | 5873942 | 516957 | 4835651237268511 | 99.81% |
| UY | 256 | 10103 | 194 | 177210423293 | 99.92% |
| UZ | 549 | 1666 | 279 | 1083005970031 | 99.45% |
| VA | 63 | 56 | 116 | 103294059821 | 99.89% |
| VC | 84 | 103 | 96 | 69185784871 | 99.85% |
| VE | 945 | 30469 | 679 | 2283454026192 | 99.37% |
| VG | 335 | 329 | 298 | 306661024818 | 83.18% |
| VI | 107 | 549 | 159 | 30300612169 | 97.28% |
| VN | 2231 | 65538 | 1842 | 1886728692764 | 98.90% |
| VU | 85 | 88 | 306 | 51635081008 | 82.73% |
| WF | 26 | 16 | 91 | 8783414315 | 89.08% |
| WS | 76 | 97 | 103 | 21553101100 | 93.24% |
| XK | 157 | 623 | 78 | 141871677434 | 64.82% |
| YE | 119 | 955 | 140 | 206750826561 | 99.88% |
| YT | 102 | 136 | 84 | 223359025 | 52.66% |
| ZA | 5160 | 116896 | 2141 | 41003682833937 | 91.20% |
| ZM | 417 | 6485 | 158 | 52365398355 | 93.97% |
| ZW | 287 | 953 | 273 | 65169115499 | 98.65% |

<!-- GEOIP-STATISTICS:END -->
