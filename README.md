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

Last run: `2026-11-29T05:38:03Z`

Input rows: **38006127** · Published blocks: **2380223**

### Source availability

| Source | Status | IPv4 rows | IPv6 rows | Rejected | No country | Bytes | Details |
|---|---:|---:|---:|---:|---:|---:|---|
| DB-IP via sapics IPv4 | fresh | 596718 | 0 | 0 | 0 | 11047834 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv4.csv |
| DB-IP via sapics IPv6 | fresh | 0 | 814011 | 0 | 0 | 21437479 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv6.csv |
| DB-IP via tdulcet IPv4 | fresh | 596718 | 0 | 0 | 0 | 7595747 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false |
| DB-IP via tdulcet IPv6 | fresh | 0 | 814011 | 0 | 0 | 25515786 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false |
| GeoLite2 via sapics IPv4 | fresh | 572704 | 0 | 0 | 0 | 11305186 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv4.csv |
| GeoLite2 via sapics IPv6 | fresh | 0 | 506843 | 0 | 0 | 15559192 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv6.csv |
| GeoLite2 via tdulcet IPv4 | fresh | 574158 | 0 | 0 | 0 | 12023818 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false |
| GeoLite2 via tdulcet IPv6 | fresh | 0 | 506965 | 0 | 0 | 34980585 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false |
| Server-Country via sapics IPv4 | fresh | 410283 | 0 | 0 | 0 | 8945209 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv4.csv |
| Server-Country via sapics IPv6 | fresh | 0 | 489093 | 0 | 1 | 16146534 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv6.csv |
| Geo-Whois-ASN-Country IPv4 | fresh | 410297 | 0 | 0 | 0 | 6108864 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false |
| Geo-Whois-ASN-Country IPv6 | fresh | 0 | 488996 | 0 | 1 | 19046208 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false |
| User-Country IPv4 | fresh | 429229 | 0 | 0 | 0 | 9355942 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv4.csv |
| User-Country IPv6 | fresh | 0 | 582386 | 0 | 1 | 17395790 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv6.csv |
| IP to ASN Country IPv4 | fresh | 723572 | 0 | 0 | 1487 | 9631726 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false |
| IP to ASN Country IPv6 | fresh | 0 | 288172 | 0 | 116 | 8266337 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false |
| IPtoASN via sapics IPv4 CSV | fresh | 321327 | 0 | 0 | 0 | 7039331 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv4.csv |
| IPtoASN via sapics IPv6 CSV | fresh | 0 | 84215 | 0 | 0 | 3672965 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv6.csv |
| IPINFO via tdulcet IPv4 | fresh | 1047472 | 0 | 0 | 0 | 13525671 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false |
| IPINFO via tdulcet IPv6 | fresh | 0 | 1822156 | 0 | 0 | 43236918 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false |
| IPinfo via xream MMDB | fresh | 955329 | 2063526 | 0 | 17 | 18149674 | https://github.com/xream/geoip/releases/latest/download/ipinfo.country.mmdb |
| IPINFO Lite CSV | fresh | 1408445 | 2065497 | 0 | 0 | 166304667 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 377372 | 0 | 0 | 0 | 5932108 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1597048 | 0 | 0 | 26588391 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 806581 | 1412299 | 0 | 0 | 17758456 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 177578 | 69981 | 0 | 0 | 3408199 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 303513 | 325349 | 0 | 8 | 29354595 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 303513 | 325349 | 0 | 8 | 13454129 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4341 | 1727 | 0 | 0 | 98796 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3882 | 0 | 0 | 0 | 82959 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 327930 | 0 | 0 | 0 | 537841 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 819671 | 436793 | 0 | 412919 | 18662221 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 262873 | 71256 | 0 | 9 | 34665849 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4957269 | 0 | 0 | 0 | 66550081 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1380534 | 0 | 0 | 11707152 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803015 | 0 | 0 | 0 | 11123858 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 6226 | 3451 | 0 | 0 | 154361 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1751 | 577 | 0 | 0 | 36096 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 574958 | 507700 | 0 | 0 | 3433428 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 623934 | 3702257408 | 1756039 | 293421847207842436812546030166054273024 |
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
| AD | 216 | 308 | 189 | 43729089606 | 92.57% |
| AE | 2824 | 25512 | 2542 | 12787799897028 | 90.53% |
| AF | 225 | 875 | 486 | 121136965481 | 97.42% |
| AG | 138 | 178 | 185 | 40393307193 | 65.28% |
| AI | 45 | 45 | 101 | 5847577656 | 79.64% |
| AL | 589 | 1417 | 1222 | 2504668640920 | 95.09% |
| AM | 360 | 2325 | 514 | 1293644175563 | 94.68% |
| AO | 543 | 5122 | 383 | 147599913555 | 98.68% |
| AQ | 59 | 5 | 302 | 405104772 | 44.19% |
| AR | 3876 | 77014 | 2879 | 23635048716368 | 98.87% |
| AS | 42 | 29 | 308 | 9242865837 | 96.05% |
| AT | 4763 | 45089 | 4207 | 10497348577148 | 97.52% |
| AU | 13536 | 219621 | 69469 | 2309962441883692876 | 100.00% |
| AW | 51 | 449 | 94 | 11534529588 | 92.96% |
| AX | 80 | 133 | 605 | 69539858250 | 72.57% |
| AZ | 402 | 3072 | 343 | 1963968553589 | 98.36% |
| BA | 324 | 3263 | 745 | 833827534397 | 95.13% |
| BB | 195 | 507 | 104 | 69400458798 | 99.70% |
| BD | 2653 | 8209 | 2583 | 3599069108377 | 96.33% |
| BE | 9000 | 58151 | 3799 | 4398091927353109 | 66.62% |
| BF | 133 | 1387 | 146 | 91245528374 | 99.43% |
| BG | 2399 | 16702 | 1502 | 5129178552845 | 96.11% |
| BH | 339 | 4976 | 321 | 406108644178 | 97.65% |
| BI | 61 | 169 | 110 | 26952917545 | 92.82% |
| BJ | 94 | 623 | 129 | 56582575408 | 96.84% |
| BL | 24 | 10 | 86 | 1047851054 | 57.46% |
| BM | 317 | 501 | 109 | 43426918712 | 99.37% |
| BN | 113 | 878 | 119 | 26250616880 | 99.06% |
| BO | 335 | 4746 | 309 | 168302404203 | 98.07% |
| BQ | 39 | 103 | 71 | 21833643056 | 91.24% |
| BR | 11766 | 334963 | 34545 | 37440874366657 | 99.22% |
| BS | 141 | 634 | 176 | 17996662358 | 84.09% |
| BT | 127 | 226 | 158 | 60963021391 | 99.36% |
| BV | 1 | 1 | 3 | 17825792 | 34.31% |
| BW | 186 | 723 | 124 | 82923761968 | 96.40% |
| BY | 396 | 7406 | 428 | 700163615023 | 99.49% |
| BZ | 223 | 468 | 184 | 188586276682 | 90.09% |
| CA | 20068 | 283677 | 24350 | 6442060031770 | 95.33% |
| CC | 7 | 0 | 51 | 827256853 | 42.84% |
| CD | 347 | 940 | 204 | 155963797845 | 98.28% |
| CF | 50 | 40 | 98 | 1117335593 | 59.87% |
| CG | 94 | 586 | 117 | 36988538927 | 97.17% |
| CH | 7002 | 98585 | 57203 | 15878800900019682883 | 99.98% |
| CI | 350 | 6713 | 169 | 194887734584 | 98.94% |
| CK | 36 | 41 | 93 | 9234282543 | 96.05% |
| CL | 2096 | 41391 | 2067 | 1419556809172 | 96.68% |
| CM | 193 | 2439 | 164 | 67900154957 | 98.18% |
| CN | 6957 | 1348467 | 12996 | 294845227267404 | 99.94% |
| CO | 3220 | 70321 | 1885 | 1994516864712 | 97.97% |
| CR | 594 | 9167 | 362 | 461702202978 | 97.36% |
| CU | 94 | 1022 | 130 | 26439631163 | 99.17% |
| CV | 84 | 241 | 146 | 13715370031 | 97.22% |
| CW | 170 | 718 | 103 | 63124943917 | 92.45% |
| CX | 7 | 0 | 80 | 727429154 | 41.43% |
| CY | 706 | 4151 | 721 | 6042768229987 | 94.51% |
| CZ | 3885 | 33840 | 6484 | 13303782332821 | 97.50% |
| DE | 40634 | 550713 | 83588 | 115514206920812 | 96.09% |
| DJ | 68 | 286 | 123 | 9641325615 | 94.96% |
| DK | 3724 | 50127 | 2110 | 9637217075583 | 93.31% |
| DM | 81 | 71 | 116 | 44401817134 | 73.08% |
| DO | 743 | 8093 | 631 | 945682022756 | 98.59% |
| DZ | 241 | 18725 | 247 | 47397892269 | 92.29% |
| EC | 1122 | 11283 | 663 | 1171423901578 | 98.53% |
| EE | 1235 | 6516 | 1438 | 2725767830235 | 96.28% |
| EG | 823 | 94824 | 282 | 17726577369495 | 100.00% |
| EH | 4 | 0 | 54 | 457961495 | 46.78% |
| ER | 47 | 29 | 94 | 1100366890 | 57.01% |
| ES | 11846 | 139975 | 6776 | 26207368091844 | 97.09% |
| ET | 99 | 1484 | 134 | 1117547774007 | 99.96% |
| FI | 4227 | 58847 | 37189 | 6895827237503 | 96.80% |
| FJ | 115 | 590 | 120 | 43379849004 | 99.48% |
| FK | 40 | 26 | 83 | 578613287 | 46.09% |
| FM | 59 | 49 | 108 | 8921478203 | 78.74% |
| FO | 47 | 181 | 87 | 108187555623 | 99.57% |
| FR | 29777 | 325638 | 18672 | 67745099692463 | 98.33% |
| GA | 92 | 1558 | 108 | 35779708198 | 94.29% |
| GB | 42394 | 497969 | 67861 | 106025145551993 | 93.87% |
| GD | 102 | 128 | 105 | 82705774123 | 96.88% |
| GE | 495 | 5122 | 356 | 1831825848440 | 95.48% |
| GF | 230 | 263 | 79 | 23010009127 | 97.39% |
| GG | 142 | 268 | 98 | 112129996080 | 81.66% |
| GH | 365 | 8926 | 263 | 1232362589794 | 99.85% |
| GI | 153 | 329 | 107 | 197924942890 | 90.89% |
| GL | 103 | 144 | 171 | 43621802108 | 99.27% |
| GM | 77 | 1102 | 111 | 39586922794 | 98.99% |
| GN | 79 | 168 | 118 | 48293807145 | 97.24% |
| GP | 239 | 818 | 105 | 54408922167 | 73.07% |
| GQ | 55 | 94 | 94 | 9454961706 | 96.02% |
| GR | 1572 | 23123 | 922 | 2592595808401 | 96.51% |
| GS | 4 | 2 | 39 | 406904852 | 58.50% |
| GT | 765 | 2904 | 280 | 327769491058 | 99.41% |
| GU | 168 | 999 | 130 | 34756957256 | 99.56% |
| GW | 54 | 42 | 96 | 9320611884 | 96.97% |
| GY | 59 | 288 | 109 | 35023876140 | 96.09% |
| HK | 13808 | 94578 | 8039 | 5086145648466 | 86.09% |
| HM | 1 | 2 | 2 | 33554432 | 41.67% |
| HN | 885 | 1994 | 271 | 396220642931 | 94.39% |
| HR | 890 | 9691 | 466 | 1591433992323 | 96.38% |
| HT | 88 | 624 | 134 | 26468807231 | 93.34% |
| HU | 2116 | 23382 | 1443 | 3217142580591 | 98.33% |
| ID | 7027 | 81227 | 5274 | 3830718914592 | 98.11% |
| IE | 8400 | 71381 | 10546 | 4994739792474 | 88.45% |
| IL | 2534 | 36301 | 1416 | 4297150174424 | 97.61% |
| IM | 365 | 476 | 204 | 361490617308 | 96.14% |
| IN | 13560 | 197436 | 14604 | 28996125433884 | 97.92% |
| IO | 29 | 14 | 83 | 4755682344 | 95.94% |
| IQ | 705 | 3349 | 881 | 3415568560965 | 96.90% |
| IR | 1984 | 42739 | 2211 | 17026663058314 | 98.05% |
| IS | 342 | 3642 | 507 | 1562770866264 | 97.32% |
| IT | 10412 | 227585 | 8629 | 47042526101988 | 99.07% |
| JE | 211 | 636 | 136 | 219621025069 | 95.45% |
| JM | 278 | 1130 | 152 | 1122143762004 | 99.96% |
| JO | 451 | 2702 | 258 | 1121936404831 | 97.90% |
| JP | 12916 | 782221 | 12957 | 53267655077081 | 88.21% |
| KE | 1142 | 25127 | 667 | 705198598330 | 98.73% |
| KG | 241 | 1190 | 217 | 529225266790 | 99.38% |
| KH | 553 | 2013 | 299 | 430675911271 | 81.58% |
| KI | 80 | 36 | 140 | 13520203852 | 97.88% |
| KM | 69 | 52 | 82 | 9320521765 | 96.86% |
| KN | 91 | 103 | 125 | 14354937143 | 66.82% |
| KP | 9 | 11 | 442 | 501743915 | 54.76% |
| KR | 4172 | 454284 | 3584 | 22707880474459 | 99.89% |
| KW | 443 | 7582 | 221 | 877742066621 | 99.72% |
| KY | 132 | 446 | 109 | 17861638450 | 99.08% |
| KZ | 1401 | 13999 | 1185 | 3185001074464 | 86.53% |
| LA | 149 | 402 | 151 | 121260925231 | 88.17% |
| LB | 396 | 2387 | 288 | 3016027284291 | 97.70% |
| LC | 101 | 168 | 94 | 78392390949 | 97.53% |
| LI | 291 | 461 | 204 | 429948404779 | 91.87% |
| LK | 255 | 2327 | 262 | 82523791728 | 94.32% |
| LR | 84 | 440 | 110 | 27275920684 | 97.70% |
| LS | 69 | 507 | 95 | 26802794537 | 98.25% |
| LT | 1478 | 11978 | 1112 | 4298876455902 | 84.14% |
| LU | 1594 | 6714 | 789 | 2222694086777 | 96.44% |
| LV | 1262 | 8171 | 774 | 3239768932554 | 65.60% |
| LY | 155 | 1923 | 108 | 99614748733 | 89.61% |
| MA | 353 | 48137 | 263 | 1171100138148 | 99.77% |
| MC | 285 | 286 | 109 | 142166650415 | 99.88% |
| MD | 752 | 4970 | 976 | 5953032888682 | 64.08% |
| ME | 148 | 822 | 133 | 348120630074 | 99.48% |
| MF | 61 | 105 | 87 | 5442237485 | 92.31% |
| MG | 89 | 2308 | 113 | 22627381812 | 98.13% |
| MH | 67 | 82 | 79 | 4806156330 | 95.23% |
| MK | 257 | 2800 | 186 | 1138602865494 | 97.19% |
| ML | 85 | 388 | 89 | 22658490414 | 97.55% |
| MM | 461 | 1170 | 340 | 353155080575 | 97.86% |
| MN | 239 | 737 | 279 | 133921484389 | 99.23% |
| MO | 111 | 1500 | 722 | 39117611329 | 98.24% |
| MP | 66 | 13 | 78 | 4805484590 | 95.20% |
| MQ | 287 | 792 | 73 | 104815604773 | 89.69% |
| MR | 76 | 233 | 98 | 26517696555 | 98.88% |
| MS | 33 | 15 | 78 | 644674861 | 51.26% |
| MT | 354 | 2675 | 231 | 508545969976 | 92.95% |
| MU | 2061 | 23919 | 8236 | 4455153827934539 | 100.00% |
| MV | 119 | 403 | 137 | 18180642869 | 97.49% |
| MW | 125 | 2200 | 147 | 1242315518002 | 99.85% |
| MX | 4629 | 122529 | 2773 | 3642801242890 | 96.79% |
| MY | 2802 | 34637 | 1622 | 911924447785 | 96.25% |
| MZ | 193 | 1911 | 133 | 69652197437 | 97.38% |
| NA | 295 | 1861 | 184 | 29152260398 | 99.40% |
| NC | 79 | 571 | 112 | 47910416695 | 99.48% |
| NE | 64 | 218 | 91 | 22105940005 | 98.76% |
| NF | 37 | 3 | 86 | 357560365 | 59.06% |
| NG | 1150 | 12934 | 742 | 604382242955 | 98.31% |
| NI | 172 | 1736 | 120 | 95171048767 | 98.22% |
| NL | 23854 | 214544 | 485084 | 8406815309086572 | 99.94% |
| NO | 3537 | 64024 | 2466 | 10986021029637 | 97.32% |
| NP | 472 | 2391 | 343 | 430212137061 | 94.05% |
| NR | 43 | 53 | 91 | 8951231534 | 98.41% |
| NU | 28 | 11 | 74 | 4654560296 | 81.58% |
| NZ | 2304 | 28845 | 1974 | 1360220964362 | 94.94% |
| OM | 325 | 4418 | 200 | 595055534166 | 96.04% |
| PA | 574 | 7098 | 479 | 427213685041 | 93.35% |
| PE | 1328 | 14789 | 1086 | 1081078013266 | 96.24% |
| PF | 94 | 312 | 147 | 21875061853 | 99.30% |
| PG | 234 | 348 | 154 | 73449136461 | 87.10% |
| PH | 2282 | 26768 | 1449 | 1054992279827 | 97.48% |
| PK | 1474 | 23625 | 754 | 907295911802 | 98.17% |
| PL | 8911 | 83172 | 5373 | 28643195782949 | 97.34% |
| PM | 43 | 25 | 80 | 4671532332 | 96.85% |
| PN | 6 | 3 | 45 | 355464214 | 60.41% |
| PR | 718 | 4580 | 368 | 230686933657 | 98.78% |
| PS | 300 | 3290 | 175 | 979407798604 | 93.84% |
| PT | 2037 | 27059 | 1721 | 3362638749847 | 92.81% |
| PW | 49 | 43 | 84 | 9085313069 | 97.53% |
| PY | 459 | 5092 | 279 | 451733299860 | 97.52% |
| QA | 503 | 5170 | 360 | 560788384713 | 94.93% |
| RE | 335 | 1975 | 97 | 95622357036 | 96.43% |
| RO | 4104 | 28306 | 1982 | 5568744039165 | 95.99% |
| RS | 1086 | 9068 | 1303 | 1887339181751 | 97.41% |
| RU | 13845 | 180929 | 16324 | 54962036694549 | 90.07% |
| RW | 169 | 1265 | 122 | 1147559424298 | 99.91% |
| SA | 1709 | 48873 | 933 | 2815359795822 | 96.57% |
| SB | 56 | 71 | 101 | 17944015143 | 94.05% |
| SC | 817 | 2571 | 3037 | 3013023015468 | 63.58% |
| SD | 118 | 7412 | 110 | 69736915252 | 97.36% |
| SE | 15955 | 124615 | 52073 | 30393168590790 | 79.95% |
| SG | 11192 | 110288 | 53480 | 133688913967245 | 98.92% |
| SH | 6 | 2 | 130 | 576123908 | 54.78% |
| SI | 1050 | 10331 | 784 | 2079447070430 | 95.43% |
| SJ | 7 | 2 | 40 | 373158930 | 59.96% |
| SK | 1238 | 11158 | 898 | 3009700705481 | 97.04% |
| SL | 139 | 358 | 114 | 26584806448 | 97.43% |
| SM | 75 | 172 | 99 | 202275614246 | 92.49% |
| SN | 121 | 1645 | 152 | 27161199686 | 98.08% |
| SO | 77 | 224 | 161 | 48216207681 | 99.14% |
| SR | 53 | 340 | 105 | 17780171058 | 98.54% |
| SS | 95 | 134 | 109 | 31098290221 | 98.66% |
| ST | 50 | 60 | 93 | 4773835819 | 96.05% |
| SV | 346 | 2786 | 203 | 211465053789 | 97.09% |
| SX | 49 | 128 | 81 | 30575555621 | 94.55% |
| SY | 302 | 5173 | 142 | 945651290161 | 97.85% |
| SZ | 78 | 243 | 106 | 34670981174 | 96.15% |
| TC | 45 | 56 | 85 | 1451488556 | 71.10% |
| TD | 95 | 133 | 106 | 13816296493 | 97.12% |
| TF | 2 | 0 | 34 | 305455122 | 59.87% |
| TG | 73 | 1403 | 113 | 26517259559 | 98.88% |
| TH | 2337 | 43524 | 1323 | 595836661036 | 95.57% |
| TJ | 162 | 404 | 168 | 641204728379 | 98.14% |
| TK | 27 | 15 | 115 | 4789891119 | 95.34% |
| TL | 84 | 120 | 108 | 43596832813 | 92.49% |
| TM | 64 | 127 | 103 | 69081429304 | 99.79% |
| TN | 153 | 30817 | 144 | 116746889788 | 97.54% |
| TO | 49 | 55 | 84 | 17523466281 | 99.25% |
| TR | 3767 | 68083 | 3044 | 22551365848686 | 93.70% |
| TT | 169 | 2226 | 144 | 1177257588292 | 70.56% |
| TV | 42 | 46 | 102 | 12186021927 | 79.29% |
| TW | 9367 | 160366 | 3084 | 11547011548732 | 98.70% |
| TZ | 481 | 4522 | 247 | 267349566581 | 98.78% |
| UA | 4864 | 34585 | 12059 | 11799331579309 | 93.40% |
| UG | 274 | 5773 | 181 | 132374937916 | 96.35% |
| UM | 5 | 2 | 81 | 354939945 | 58.93% |
| US | 136875 | 5879965 | 533807 | 4835610162597850 | 99.76% |
| UY | 247 | 10118 | 189 | 177623867458 | 99.80% |
| UZ | 556 | 1663 | 279 | 1083134166640 | 99.45% |
| VA | 37 | 52 | 105 | 103326428459 | 99.88% |
| VC | 81 | 103 | 89 | 69500515367 | 99.67% |
| VE | 994 | 30446 | 668 | 2283578196416 | 99.32% |
| VG | 355 | 315 | 258 | 255456120882 | 92.19% |
| VI | 102 | 548 | 166 | 30615098438 | 94.73% |
| VN | 2304 | 65526 | 1786 | 1860478632811 | 99.17% |
| VU | 67 | 86 | 275 | 51951564591 | 80.96% |
| WF | 23 | 16 | 72 | 4788515882 | 95.30% |
| WS | 63 | 97 | 90 | 21837242667 | 92.81% |
| XK | 188 | 622 | 74 | 111806906358 | 60.60% |
| YE | 119 | 960 | 122 | 207096833085 | 99.81% |
| YT | 60 | 38 | 75 | 602988584 | 56.00% |
| ZA | 5231 | 116674 | 2655 | 41040390027965 | 78.32% |
| ZM | 380 | 6485 | 161 | 52779807059 | 92.33% |
| ZW | 275 | 923 | 266 | 65582730601 | 98.32% |

<!-- GEOIP-STATISTICS:END -->
