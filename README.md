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

Last run: `2026-12-04T13:01:30Z`

Input rows: **40253410** · Published blocks: **2127960**

### Source availability

| Source | Status | IPv4 rows | IPv6 rows | Rejected | No country | Bytes | Details |
|---|---:|---:|---:|---:|---:|---:|---|
| DB-IP via sapics IPv4 | fresh | 602571 | 0 | 0 | 0 | 11167819 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv4.csv |
| DB-IP via sapics IPv6 | fresh | 0 | 791028 | 0 | 0 | 19913416 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv6.csv |
| DB-IP via tdulcet IPv4 | fresh | 602571 | 0 | 0 | 0 | 7676198 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false |
| DB-IP via tdulcet IPv6 | fresh | 0 | 791028 | 0 | 0 | 23768430 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false |
| GeoLite2 via sapics IPv4 | fresh | 573189 | 0 | 0 | 0 | 11313513 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv4.csv |
| GeoLite2 via sapics IPv6 | fresh | 0 | 507336 | 0 | 0 | 15582773 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv6.csv |
| GeoLite2 via tdulcet IPv4 | fresh | 574632 | 0 | 0 | 0 | 12033848 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false |
| GeoLite2 via tdulcet IPv6 | fresh | 0 | 507458 | 0 | 0 | 35014602 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false |
| Server-Country via sapics IPv4 | fresh | 411452 | 0 | 0 | 0 | 8971690 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv4.csv |
| Server-Country via sapics IPv6 | fresh | 0 | 490903 | 0 | 1 | 16191319 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv6.csv |
| Geo-Whois-ASN-Country IPv4 | fresh | 411329 | 0 | 0 | 0 | 6124538 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false |
| Geo-Whois-ASN-Country IPv6 | fresh | 0 | 490812 | 0 | 1 | 19094646 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false |
| User-Country IPv4 | fresh | 430434 | 0 | 0 | 0 | 9383108 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv4.csv |
| User-Country IPv6 | fresh | 0 | 584196 | 0 | 1 | 17440575 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv6.csv |
| IP to ASN Country IPv4 | fresh | 723572 | 0 | 0 | 1487 | 9631726 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false |
| IP to ASN Country IPv6 | fresh | 0 | 288172 | 0 | 116 | 8266337 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false |
| IPtoASN via sapics IPv4 CSV | fresh | 321327 | 0 | 0 | 0 | 7039331 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv4.csv |
| IPtoASN via sapics IPv6 CSV | fresh | 0 | 84215 | 0 | 0 | 3672965 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv6.csv |
| IPINFO via tdulcet IPv4 | fresh | 1175423 | 0 | 0 | 0 | 14509814 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false |
| IPINFO via tdulcet IPv6 | fresh | 0 | 2815874 | 0 | 0 | 50354751 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false |
| IPinfo via xream MMDB | fresh | 955329 | 2063526 | 0 | 17 | 18149674 | https://github.com/xream/geoip/releases/latest/download/ipinfo.country.mmdb |
| IPINFO Lite CSV | fresh | 1534264 | 3058730 | 0 | 0 | 213300316 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 379075 | 0 | 0 | 0 | 5961290 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1687156 | 0 | 0 | 27157503 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 773742 | 1379905 | 0 | 0 | 17236784 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 179569 | 69999 | 0 | 0 | 3414810 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 303716 | 326367 | 0 | 8 | 29412119 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 303716 | 326367 | 0 | 8 | 13480251 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4336 | 1858 | 0 | 0 | 100668 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3875 | 0 | 0 | 0 | 82557 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 327987 | 0 | 0 | 0 | 537802 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 820346 | 438138 | 0 | 413155 | 18697557 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 262951 | 71271 | 0 | 9 | 34675595 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4957269 | 0 | 0 | 0 | 66550081 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1380534 | 0 | 0 | 11707152 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803015 | 0 | 0 | 0 | 11123858 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 4143 | 1284 | 0 | 0 | 87180 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1751 | 577 | 0 | 0 | 36096 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 575432 | 508193 | 0 | 0 | 3434397 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 625008 | 3702257408 | 1502702 | 293421847207842436812546030166054273024 |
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
| AD | 223 | 305 | 201 | 43717775431 | 92.99% |
| AE | 2963 | 25618 | 2241 | 12826494618250 | 90.70% |
| AF | 228 | 880 | 498 | 121026165100 | 97.46% |
| AG | 185 | 312 | 196 | 40395588664 | 65.28% |
| AI | 49 | 46 | 106 | 5581325366 | 81.54% |
| AL | 623 | 1397 | 1248 | 2508951084200 | 94.94% |
| AM | 359 | 2391 | 535 | 1345153231055 | 95.01% |
| AO | 589 | 5121 | 216 | 147721701464 | 98.63% |
| AQ | 67 | 8 | 350 | 471140923 | 40.76% |
| AR | 3788 | 77041 | 2159 | 23588075320710 | 98.95% |
| AS | 48 | 29 | 337 | 8992736450 | 97.61% |
| AT | 4783 | 45179 | 4400 | 10545579073857 | 97.43% |
| AU | 13432 | 220455 | 71542 | 2314324973122575028 | 100.00% |
| AW | 49 | 449 | 103 | 11540907059 | 92.93% |
| AX | 87 | 105 | 615 | 73820165964 | 73.78% |
| AZ | 403 | 3069 | 347 | 1964118669429 | 97.66% |
| BA | 329 | 3261 | 235 | 829538944427 | 95.31% |
| BB | 192 | 508 | 103 | 69402052142 | 99.70% |
| BD | 2684 | 8280 | 2230 | 3591833828399 | 96.42% |
| BE | 9715 | 59485 | 2898 | 35229361819036 | 60.30% |
| BF | 134 | 1383 | 159 | 91017026357 | 99.58% |
| BG | 2370 | 16681 | 1460 | 5120623879930 | 96.28% |
| BH | 318 | 4985 | 333 | 406349972432 | 97.62% |
| BI | 66 | 169 | 117 | 26908963369 | 92.87% |
| BJ | 103 | 625 | 155 | 56589018415 | 96.83% |
| BL | 27 | 16 | 95 | 1051083821 | 57.44% |
| BM | 311 | 497 | 118 | 43429102904 | 99.37% |
| BN | 115 | 877 | 182 | 26340306996 | 98.82% |
| BO | 322 | 4744 | 246 | 168208250985 | 98.09% |
| BQ | 44 | 103 | 80 | 21835826225 | 91.24% |
| BR | 11516 | 333896 | 14635 | 37168312516728 | 99.42% |
| BS | 141 | 633 | 186 | 18003039830 | 84.08% |
| BT | 125 | 226 | 159 | 60868342351 | 99.43% |
| BV | 0 | 0 | 12 | 18087941 | 34.37% |
| BW | 203 | 721 | 137 | 83198640433 | 97.51% |
| BY | 395 | 7409 | 429 | 700149086504 | 99.49% |
| BZ | 230 | 467 | 172 | 188743780170 | 89.60% |
| CA | 20339 | 284067 | 17678 | 6488292649550 | 95.67% |
| CC | 13 | 0 | 57 | 762397717 | 41.79% |
| CD | 263 | 941 | 207 | 151641196373 | 99.65% |
| CF | 55 | 40 | 103 | 1039826985 | 59.80% |
| CG | 87 | 583 | 125 | 37078802479 | 97.01% |
| CH | 7199 | 98951 | 55862 | 15878800170653522644 | 99.98% |
| CI | 349 | 6839 | 184 | 195011685176 | 98.94% |
| CK | 42 | 41 | 92 | 8969077807 | 97.71% |
| CL | 2067 | 41371 | 4623 | 1415473241369 | 96.80% |
| CM | 198 | 2426 | 176 | 68141414989 | 97.96% |
| CN | 7045 | 1347977 | 13644 | 294836280345904 | 99.94% |
| CO | 3185 | 70373 | 1867 | 2003329872867 | 98.09% |
| CR | 601 | 9165 | 448 | 461422843488 | 97.39% |
| CU | 71 | 1018 | 134 | 26462830904 | 99.13% |
| CV | 84 | 241 | 144 | 13905708079 | 96.33% |
| CW | 140 | 720 | 111 | 63129289772 | 92.44% |
| CX | 13 | 0 | 84 | 494797859 | 42.83% |
| CY | 688 | 4137 | 706 | 6036298410374 | 95.35% |
| CZ | 3921 | 33852 | 6903 | 13263189637419 | 97.77% |
| DE | 43047 | 551670 | 83051 | 115314636935191 | 96.29% |
| DJ | 71 | 286 | 134 | 9781855280 | 94.19% |
| DK | 3755 | 50143 | 2027 | 9675359422072 | 93.15% |
| DM | 71 | 71 | 122 | 44403934765 | 73.08% |
| DO | 735 | 8175 | 646 | 941410407335 | 99.12% |
| DZ | 227 | 18716 | 258 | 48413002414 | 92.88% |
| EC | 1099 | 11306 | 658 | 1171347770761 | 98.85% |
| EE | 1319 | 6542 | 1565 | 2839570179791 | 94.64% |
| EG | 824 | 94830 | 302 | 17726704990360 | 100.00% |
| EH | 11 | 0 | 61 | 413942807 | 45.22% |
| ER | 48 | 29 | 105 | 1106809898 | 57.22% |
| ES | 11798 | 139657 | 5179 | 26164412650195 | 97.33% |
| ET | 107 | 1485 | 146 | 1117487176247 | 99.97% |
| FI | 4240 | 58970 | 36562 | 6806475226877 | 97.48% |
| FJ | 115 | 590 | 131 | 43387275052 | 99.47% |
| FK | 46 | 26 | 91 | 547308583 | 44.95% |
| FM | 54 | 48 | 117 | 8972878907 | 78.55% |
| FO | 53 | 182 | 98 | 108206572843 | 99.57% |
| FR | 30825 | 325474 | 10251 | 67762985370773 | 98.42% |
| GA | 93 | 1557 | 114 | 35735770406 | 94.33% |
| GB | 44474 | 498863 | 50701 | 106175182473901 | 92.71% |
| GD | 100 | 128 | 112 | 82707891755 | 96.94% |
| GE | 500 | 5134 | 363 | 1831730841720 | 96.17% |
| GF | 332 | 287 | 87 | 23234490407 | 96.80% |
| GG | 142 | 267 | 105 | 112098657584 | 81.66% |
| GH | 365 | 8928 | 279 | 1232503253090 | 99.79% |
| GI | 156 | 329 | 113 | 197927289898 | 90.89% |
| GL | 102 | 145 | 202 | 43624176173 | 99.27% |
| GM | 85 | 1099 | 117 | 39761138985 | 98.70% |
| GN | 83 | 172 | 126 | 52544820265 | 95.45% |
| GP | 250 | 839 | 113 | 54415234102 | 73.72% |
| GQ | 64 | 95 | 100 | 9411007529 | 96.20% |
| GR | 1572 | 23164 | 846 | 2587990357537 | 96.82% |
| GS | 8 | 2 | 47 | 375664660 | 59.05% |
| GT | 723 | 2907 | 394 | 327910231162 | 99.39% |
| GU | 106 | 1007 | 207 | 34932548808 | 99.27% |
| GW | 61 | 42 | 105 | 9276658733 | 97.14% |
| GY | 60 | 288 | 116 | 30668244012 | 99.11% |
| HK | 13380 | 96543 | 7924 | 5158982996529 | 85.97% |
| HM | 1 | 2 | 4 | 33619969 | 46.65% |
| HN | 839 | 1995 | 262 | 400671132858 | 94.22% |
| HR | 857 | 9685 | 469 | 1595450603766 | 96.31% |
| HT | 74 | 626 | 144 | 26475120191 | 93.33% |
| HU | 2049 | 23367 | 1423 | 3208621364740 | 98.67% |
| ID | 6890 | 79399 | 5421 | 3839709002761 | 98.02% |
| IE | 8087 | 70277 | 8713 | 5059468226406 | 88.30% |
| IL | 2515 | 36381 | 1917 | 4299787885706 | 97.81% |
| IM | 399 | 478 | 215 | 361474827326 | 96.15% |
| IN | 13468 | 197561 | 9897 | 29213522266358 | 97.75% |
| IO | 52 | 16 | 85 | 4436984871 | 98.59% |
| IQ | 643 | 3347 | 898 | 3552989055297 | 96.20% |
| IR | 1972 | 42744 | 2259 | 16992298601379 | 98.43% |
| IS | 340 | 3639 | 499 | 1563006093270 | 97.32% |
| IT | 10384 | 227335 | 7001 | 47049924308801 | 99.00% |
| JE | 181 | 638 | 142 | 219622917425 | 95.78% |
| JM | 265 | 1131 | 163 | 1122150090330 | 99.96% |
| JO | 437 | 2699 | 279 | 1122144176991 | 97.89% |
| JP | 12550 | 782324 | 8792 | 53230492137262 | 88.27% |
| KE | 1133 | 25153 | 715 | 705155121475 | 99.00% |
| KG | 248 | 1193 | 231 | 529198417511 | 99.38% |
| KH | 548 | 2007 | 324 | 430684383331 | 81.18% |
| KI | 76 | 36 | 144 | 13539230797 | 97.81% |
| KM | 68 | 52 | 91 | 9326833701 | 96.83% |
| KN | 88 | 101 | 113 | 35831891255 | 56.74% |
| KP | 9 | 11 | 422 | 408420669 | 56.20% |
| KR | 4017 | 454519 | 2564 | 22755443495148 | 99.81% |
| KW | 434 | 7577 | 231 | 873470188103 | 99.93% |
| KY | 121 | 447 | 116 | 17865983281 | 99.07% |
| KZ | 1382 | 14023 | 1203 | 3227797874975 | 86.42% |
| LA | 148 | 401 | 159 | 121266975023 | 88.17% |
| LB | 397 | 2390 | 294 | 2981623591747 | 98.25% |
| LC | 109 | 169 | 101 | 78413317413 | 97.52% |
| LI | 299 | 454 | 220 | 395557785641 | 94.91% |
| LK | 262 | 2328 | 1852 | 77050443642 | 96.75% |
| LR | 88 | 443 | 117 | 27215189293 | 97.78% |
| LS | 75 | 507 | 102 | 26876280873 | 98.04% |
| LT | 1557 | 11886 | 2602 | 4281447334165 | 84.56% |
| LU | 1576 | 6689 | 776 | 2231575235738 | 96.59% |
| LV | 1284 | 8190 | 843 | 3240347017278 | 65.62% |
| LY | 152 | 1924 | 117 | 99554018877 | 89.62% |
| MA | 361 | 48139 | 281 | 1170821764261 | 99.79% |
| MC | 291 | 285 | 125 | 146465967663 | 98.91% |
| MD | 744 | 4970 | 1006 | 6060430636410 | 62.95% |
| ME | 157 | 821 | 147 | 348060098362 | 99.49% |
| MF | 97 | 107 | 91 | 5444289579 | 92.54% |
| MG | 88 | 2308 | 128 | 22902261812 | 97.43% |
| MH | 53 | 104 | 87 | 4811485225 | 95.14% |
| MK | 267 | 2798 | 191 | 1138608942933 | 97.69% |
| ML | 81 | 388 | 99 | 22631249454 | 97.59% |
| MM | 451 | 1156 | 353 | 353161590654 | 97.86% |
| MN | 237 | 738 | 286 | 133927563368 | 99.23% |
| MO | 117 | 1496 | 774 | 39090221391 | 99.19% |
| MP | 24 | 7 | 86 | 4808060972 | 95.17% |
| MQ | 270 | 740 | 80 | 104822047777 | 89.69% |
| MR | 83 | 233 | 108 | 26624738347 | 98.63% |
| MS | 34 | 15 | 83 | 648824108 | 51.26% |
| MT | 342 | 2671 | 241 | 491624206136 | 94.39% |
| MU | 1921 | 23770 | 8257 | 4455153582682428 | 100.00% |
| MV | 115 | 404 | 144 | 17947813941 | 98.27% |
| MW | 123 | 2199 | 144 | 1241985892401 | 99.86% |
| MX | 4715 | 122721 | 2219 | 3654947486783 | 96.85% |
| MY | 2772 | 34799 | 1569 | 911377573790 | 96.16% |
| MZ | 189 | 1913 | 207 | 69625087550 | 97.39% |
| NA | 339 | 1861 | 196 | 29158654260 | 99.38% |
| NC | 84 | 571 | 122 | 47916795190 | 99.48% |
| NE | 62 | 217 | 100 | 22078828581 | 98.80% |
| NF | 36 | 2 | 87 | 378618925 | 58.53% |
| NG | 1128 | 12919 | 759 | 604680863379 | 98.02% |
| NI | 170 | 1736 | 133 | 95177491777 | 98.21% |
| NL | 24157 | 214891 | 422479 | 8406903440290427 | 99.95% |
| NO | 3708 | 64063 | 2472 | 11041796371301 | 96.88% |
| NP | 458 | 2394 | 358 | 430354372201 | 94.03% |
| NR | 51 | 53 | 100 | 8970191918 | 88.73% |
| NU | 35 | 11 | 84 | 4673586216 | 96.76% |
| NZ | 2270 | 28858 | 1871 | 1356291148299 | 95.79% |
| OM | 301 | 4424 | 245 | 595249631286 | 95.73% |
| PA | 574 | 7068 | 489 | 427236836972 | 93.51% |
| PE | 1285 | 14775 | 981 | 1085882938480 | 96.40% |
| PF | 95 | 314 | 158 | 22166586461 | 98.55% |
| PG | 237 | 348 | 165 | 73489002829 | 91.75% |
| PH | 2259 | 26795 | 1465 | 1059433818667 | 97.57% |
| PK | 1411 | 23330 | 775 | 903047693692 | 98.19% |
| PL | 9002 | 83270 | 5085 | 28651497602583 | 97.11% |
| PM | 37 | 25 | 89 | 4673652012 | 96.83% |
| PN | 12 | 3 | 53 | 509821973 | 54.59% |
| PR | 722 | 4580 | 395 | 230694490523 | 98.71% |
| PS | 306 | 3297 | 184 | 979378525516 | 93.84% |
| PT | 2013 | 27045 | 1382 | 3355176824874 | 93.16% |
| PW | 43 | 42 | 90 | 9119871020 | 97.36% |
| PY | 449 | 5091 | 294 | 451690467861 | 97.53% |
| QA | 521 | 5170 | 370 | 560744626912 | 95.19% |
| RE | 441 | 2188 | 117 | 95629008535 | 96.43% |
| RO | 4048 | 28339 | 2042 | 5624698351709 | 95.70% |
| RS | 1093 | 9080 | 1235 | 1887369160094 | 97.23% |
| RU | 13956 | 181035 | 16370 | 54786169042912 | 91.40% |
| RW | 137 | 1271 | 129 | 1147632910634 | 99.90% |
| SA | 1693 | 48895 | 880 | 2815371861126 | 96.99% |
| SB | 60 | 71 | 106 | 17966712103 | 97.99% |
| SC | 777 | 2544 | 3580 | 3210538108994 | 62.52% |
| SD | 121 | 7412 | 121 | 69709739828 | 97.38% |
| SE | 15020 | 123738 | 55325 | 30435943708438 | 79.92% |
| SG | 10760 | 112324 | 53393 | 133731800125015 | 98.95% |
| SH | 14 | 2 | 139 | 561267716 | 54.55% |
| SI | 1082 | 10302 | 635 | 2079467789646 | 96.23% |
| SJ | 13 | 2 | 53 | 409093138 | 59.90% |
| SK | 1251 | 11133 | 995 | 3009982694446 | 96.89% |
| SL | 132 | 359 | 122 | 26675070000 | 97.20% |
| SM | 76 | 180 | 117 | 202294840870 | 92.49% |
| SN | 120 | 1642 | 165 | 27150867014 | 98.14% |
| SO | 77 | 219 | 165 | 48222519615 | 99.14% |
| SR | 55 | 341 | 112 | 17719439667 | 98.66% |
| SS | 93 | 134 | 118 | 31071178797 | 98.69% |
| ST | 51 | 60 | 98 | 4725687339 | 96.41% |
| SV | 333 | 2792 | 209 | 211454719581 | 97.12% |
| SX | 88 | 128 | 88 | 30577673253 | 94.55% |
| SY | 295 | 5169 | 149 | 945657712690 | 99.67% |
| SZ | 75 | 238 | 116 | 34660630581 | 99.25% |
| TC | 45 | 57 | 92 | 1589855532 | 76.86% |
| TD | 92 | 133 | 110 | 13738722349 | 97.35% |
| TF | 6 | 0 | 43 | 307703826 | 59.79% |
| TG | 74 | 1404 | 122 | 26624300327 | 98.62% |
| TH | 2353 | 43376 | 1456 | 595952297969 | 95.85% |
| TJ | 167 | 409 | 178 | 641160840764 | 98.37% |
| TK | 29 | 15 | 117 | 4806886447 | 95.18% |
| TL | 90 | 123 | 114 | 43620184109 | 96.41% |
| TM | 70 | 126 | 114 | 68920296759 | 99.84% |
| TN | 151 | 30817 | 159 | 112443753532 | 99.74% |
| TO | 56 | 57 | 94 | 17560186921 | 99.13% |
| TR | 3713 | 68106 | 3215 | 23448612040812 | 92.61% |
| TT | 164 | 2226 | 169 | 1177297602116 | 70.56% |
| TV | 49 | 46 | 119 | 12560188455 | 83.45% |
| TW | 9269 | 160449 | 3159 | 11551237730321 | 98.81% |
| TZ | 365 | 4519 | 252 | 263061043574 | 98.75% |
| UA | 4882 | 34609 | 3664 | 11656321143478 | 94.03% |
| UG | 265 | 5771 | 288 | 132498822971 | 94.99% |
| UM | 11 | 2 | 72 | 322585640 | 61.17% |
| US | 134354 | 5875118 | 410196 | 4835277446012811 | 99.81% |
| UY | 236 | 10109 | 192 | 177579651139 | 99.81% |
| UZ | 557 | 1666 | 290 | 1083157142638 | 99.45% |
| VA | 55 | 55 | 122 | 103329006892 | 99.88% |
| VC | 77 | 103 | 95 | 69504730150 | 99.66% |
| VE | 954 | 30437 | 669 | 2274948174272 | 99.52% |
| VG | 323 | 284 | 320 | 255457092657 | 90.51% |
| VI | 107 | 549 | 169 | 30619455563 | 96.86% |
| VN | 2214 | 65536 | 1815 | 1886294727159 | 98.88% |
| VU | 77 | 88 | 284 | 51953813295 | 82.58% |
| WF | 26 | 16 | 96 | 9102312490 | 87.99% |
| WS | 69 | 97 | 100 | 21871997227 | 92.73% |
| XK | 210 | 623 | 77 | 107511939066 | 67.02% |
| YE | 113 | 956 | 132 | 207069656637 | 99.82% |
| YT | 84 | 44 | 84 | 592588840 | 55.83% |
| ZA | 5188 | 116804 | 2053 | 41006262970863 | 85.48% |
| ZM | 352 | 6482 | 170 | 52768294738 | 93.69% |
| ZW | 256 | 956 | 303 | 65572395369 | 98.33% |

<!-- GEOIP-STATISTICS:END -->
