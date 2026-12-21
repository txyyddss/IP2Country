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

Last run: `2026-12-21T04:01:33Z`

Input rows: **51663061** · Published blocks: **2243518**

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
| Server-Country via sapics IPv4 | fresh | 415463 | 0 | 0 | 0 | 9070772 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv4.csv |
| Server-Country via sapics IPv6 | fresh | 0 | 497165 | 0 | 1 | 16388085 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv6.csv |
| Geo-Whois-ASN-Country IPv4 | fresh | 415374 | 0 | 0 | 0 | 6191404 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false |
| Geo-Whois-ASN-Country IPv6 | fresh | 0 | 496521 | 0 | 1 | 19317999 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false |
| User-Country IPv4 | fresh | 434683 | 0 | 0 | 0 | 9485619 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv4.csv |
| User-Country IPv6 | fresh | 0 | 590651 | 0 | 1 | 17643810 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv6.csv |
| IP to ASN Country IPv4 | fresh | 723572 | 0 | 0 | 1487 | 9631726 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false |
| IP to ASN Country IPv6 | fresh | 0 | 288172 | 0 | 116 | 8266337 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false |
| IPtoASN via sapics IPv4 CSV | fresh | 321327 | 0 | 0 | 0 | 7039331 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv4.csv |
| IPtoASN via sapics IPv6 CSV | fresh | 0 | 84215 | 0 | 0 | 3672965 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv6.csv |
| IPINFO via tdulcet IPv4 | fresh | 1155384 | 0 | 0 | 0 | 14512272 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false |
| IPINFO via tdulcet IPv6 | fresh | 0 | 2154567 | 0 | 0 | 60683292 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false |
| IPinfo via xream MMDB | fresh | 955329 | 2063526 | 0 | 17 | 18149674 | https://github.com/xream/geoip/releases/latest/download/ipinfo.country.mmdb |
| IPINFO Lite CSV | fresh | 1514948 | 2397141 | 0 | 0 | 186490200 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 389281 | 0 | 0 | 0 | 6108431 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1693254 | 0 | 0 | 27299712 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 719184 | 1503249 | 0 | 0 | 17786928 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 180503 | 70122 | 0 | 0 | 3424914 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 305293 | 325247 | 0 | 8 | 29404536 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 305293 | 325247 | 0 | 8 | 13465022 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4292 | 1895 | 0 | 0 | 100659 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3849 | 0 | 0 | 0 | 81867 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 328284 | 0 | 0 | 0 | 538155 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 13466976 | 442372 | 0 | 502078 | 109103802 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 263888 | 71408 | 0 | 9 | 34787177 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4814870 | 0 | 0 | 0 | 65924118 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1528675 | 0 | 0 | 16436800 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803023 | 0 | 0 | 0 | 11123930 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 4110 | 1302 | 0 | 0 | 86939 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1753 | 578 | 0 | 0 | 36141 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 580269 | 502119 | 0 | 0 | 3422980 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 624224 | 3702257408 | 1619044 | 293421847207842436812546030166054273024 |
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
| AD | 223 | 304 | 186 | 43593865039 | 93.10% |
| AE | 3580 | 25766 | 2251 | 12980723586993 | 90.47% |
| AF | 237 | 880 | 484 | 120925143669 | 97.50% |
| AG | 134 | 303 | 116 | 6003182392 | 95.55% |
| AI | 48 | 45 | 101 | 5530797111 | 81.81% |
| AL | 622 | 1378 | 1354 | 2500278166928 | 95.32% |
| AM | 1288 | 2424 | 975 | 1293261041609 | 96.10% |
| AO | 1737 | 5116 | 287 | 147387994457 | 98.76% |
| AQ | 69 | 7 | 368 | 235620909 | 44.90% |
| AR | 3862 | 77044 | 2101 | 23613744941097 | 98.93% |
| AS | 41 | 28 | 333 | 8656536774 | 99.76% |
| AT | 4657 | 45015 | 3495 | 10278229196244 | 98.27% |
| AU | 13394 | 220449 | 73080 | 2314324923838689668 | 100.00% |
| AW | 49 | 450 | 97 | 11221943348 | 94.39% |
| AX | 66 | 120 | 134 | 69187814478 | 75.83% |
| AZ | 413 | 3064 | 939 | 1998360347015 | 97.36% |
| BA | 354 | 3269 | 233 | 829433965708 | 95.31% |
| BB | 195 | 508 | 112 | 69083614511 | 99.96% |
| BD | 3032 | 8370 | 2254 | 3600340010280 | 96.39% |
| BE | 8806 | 59506 | 2741 | 35216565084199 | 60.33% |
| BF | 132 | 1631 | 158 | 90614245430 | 99.82% |
| BG | 2536 | 16702 | 1525 | 5116226758174 | 96.29% |
| BH | 315 | 4984 | 264 | 401970969171 | 98.04% |
| BI | 62 | 168 | 104 | 26271430954 | 93.70% |
| BJ | 94 | 623 | 138 | 56219660337 | 97.18% |
| BL | 26 | 10 | 88 | 730940463 | 64.27% |
| BM | 321 | 501 | 114 | 43160519992 | 99.74% |
| BN | 115 | 878 | 259 | 25987856178 | 99.58% |
| BO | 397 | 4742 | 240 | 167837422776 | 98.21% |
| BQ | 39 | 103 | 77 | 21533770802 | 91.93% |
| BR | 11658 | 333264 | 34896 | 37232836920008 | 99.41% |
| BS | 141 | 665 | 178 | 17667398985 | 84.86% |
| BT | 122 | 225 | 160 | 60532586832 | 99.66% |
| BV | 0 | 0 | 6 | 17891330 | 34.33% |
| BW | 182 | 720 | 149 | 82795309100 | 97.76% |
| BY | 388 | 7413 | 436 | 700052322605 | 99.49% |
| BZ | 201 | 471 | 175 | 188424949323 | 89.68% |
| CA | 21796 | 284192 | 17248 | 6496591576275 | 95.74% |
| CC | 12 | 0 | 50 | 443434005 | 41.77% |
| CD | 261 | 945 | 195 | 150970499156 | 99.83% |
| CF | 55 | 40 | 174 | 418940714 | 47.91% |
| CG | 99 | 582 | 125 | 36743063344 | 97.36% |
| CH | 6919 | 98648 | 55024 | 15878799853058504951 | 99.98% |
| CI | 341 | 6835 | 174 | 194641802297 | 99.11% |
| CK | 41 | 41 | 86 | 8650114096 | 99.77% |
| CL | 2073 | 41404 | 1561 | 1419721014825 | 96.66% |
| CM | 195 | 2427 | 168 | 67772200783 | 98.26% |
| CN | 7045 | 1369550 | 14172 | 294839952389824 | 99.94% |
| CO | 3251 | 70382 | 1872 | 2024541257648 | 97.88% |
| CR | 690 | 9168 | 347 | 465668415070 | 97.10% |
| CU | 69 | 1017 | 131 | 26412302651 | 99.21% |
| CV | 79 | 240 | 112 | 13570755376 | 97.64% |
| CW | 141 | 725 | 104 | 62810260525 | 92.68% |
| CX | 12 | 0 | 76 | 444285986 | 41.83% |
| CY | 745 | 4138 | 675 | 6100634674553 | 95.02% |
| CZ | 3862 | 33807 | 6848 | 13322622986174 | 97.62% |
| DE | 38663 | 553657 | 77425 | 115675875910157 | 96.30% |
| DJ | 70 | 288 | 136 | 9429471025 | 96.03% |
| DK | 4297 | 50380 | 1905 | 9529274452863 | 92.37% |
| DM | 89 | 71 | 123 | 44084972846 | 73.30% |
| DO | 767 | 8177 | 736 | 958236662229 | 98.54% |
| DZ | 248 | 18716 | 247 | 49110701108 | 92.74% |
| EC | 1108 | 11309 | 793 | 1171281467297 | 98.87% |
| EE | 1237 | 6500 | 1673 | 2904631209863 | 93.96% |
| EG | 824 | 94831 | 455 | 17726535008953 | 100.00% |
| EH | 11 | 0 | 52 | 28001303 | 55.09% |
| ER | 44 | 29 | 175 | 469064491 | 55.21% |
| ES | 12645 | 139592 | 6220 | 26345774530408 | 97.36% |
| ET | 108 | 1482 | 143 | 1117101056834 | 99.99% |
| FI | 4050 | 59236 | 46578 | 6806823515081 | 97.43% |
| FJ | 108 | 590 | 131 | 43051535917 | 99.92% |
| FK | 46 | 26 | 82 | 194266152 | 48.38% |
| FM | 53 | 48 | 122 | 8653982542 | 81.56% |
| FO | 54 | 183 | 84 | 107836491052 | 99.76% |
| FR | 24444 | 325514 | 12100 | 68054552359058 | 98.25% |
| GA | 87 | 1557 | 110 | 35365280807 | 95.05% |
| GB | 40146 | 498405 | 51809 | 106543026211146 | 93.73% |
| GD | 119 | 128 | 114 | 82388995372 | 97.96% |
| GE | 535 | 5132 | 527 | 1793006538617 | 96.79% |
| GF | 188 | 397 | 119 | 22885639215 | 98.26% |
| GG | 181 | 257 | 96 | 111745878320 | 81.79% |
| GH | 400 | 8924 | 279 | 1232150134114 | 99.80% |
| GI | 159 | 325 | 107 | 163265365035 | 96.04% |
| GL | 99 | 144 | 174 | 43304956031 | 99.57% |
| GM | 81 | 1098 | 115 | 39408361514 | 99.04% |
| GN | 80 | 171 | 196 | 52158816042 | 96.14% |
| GP | 224 | 829 | 134 | 49747326013 | 75.88% |
| GQ | 60 | 94 | 239 | 9058491178 | 97.68% |
| GR | 1509 | 23154 | 877 | 2587917847021 | 96.81% |
| GS | 7 | 2 | 40 | 39923733 | 73.05% |
| GT | 741 | 2907 | 379 | 327625876664 | 99.42% |
| GU | 109 | 1007 | 133 | 34613716170 | 99.65% |
| GW | 59 | 42 | 107 | 8957697838 | 98.45% |
| GY | 78 | 288 | 187 | 34610694957 | 94.67% |
| HK | 13767 | 96215 | 8223 | 5268865008608 | 87.56% |
| HM | 1 | 2 | 2 | 33554432 | 46.67% |
| HN | 857 | 2013 | 365 | 404882003324 | 93.94% |
| HR | 972 | 9685 | 539 | 1556692004605 | 97.11% |
| HT | 71 | 623 | 148 | 26156289345 | 93.74% |
| HU | 2222 | 23361 | 1106 | 3243164308917 | 98.47% |
| ID | 7419 | 79259 | 5423 | 3854529267486 | 97.85% |
| IE | 7866 | 70202 | 8668 | 4865351614495 | 89.09% |
| IL | 2564 | 36321 | 1877 | 4295603883826 | 97.86% |
| IM | 279 | 488 | 227 | 365434185792 | 95.64% |
| IN | 13896 | 197820 | 15844 | 28941128389068 | 98.01% |
| IO | 35 | 14 | 77 | 4352836648 | 99.56% |
| IQ | 642 | 3343 | 990 | 3552886149702 | 96.41% |
| IR | 1991 | 42734 | 1027 | 17026540421700 | 98.40% |
| IS | 452 | 3642 | 477 | 1562916180169 | 97.27% |
| IT | 10395 | 227840 | 8284 | 47200605152970 | 98.87% |
| JE | 241 | 650 | 128 | 214992062768 | 96.42% |
| JM | 258 | 1132 | 151 | 1121797753935 | 99.97% |
| JO | 511 | 2766 | 301 | 1087163487324 | 98.90% |
| JP | 12498 | 782794 | 19782 | 53197405492744 | 88.23% |
| KE | 1302 | 25200 | 637 | 719010089539 | 98.65% |
| KG | 243 | 1188 | 218 | 528811314536 | 99.41% |
| KH | 589 | 1998 | 313 | 426016981340 | 81.38% |
| KI | 74 | 36 | 145 | 13220334413 | 98.62% |
| KM | 59 | 51 | 89 | 8940828454 | 98.49% |
| KN | 86 | 101 | 115 | 35512994872 | 55.51% |
| KP | 10 | 12 | 400 | 355860789 | 42.34% |
| KR | 4026 | 454563 | 2301 | 22759631925836 | 99.68% |
| KW | 428 | 7578 | 225 | 873402901185 | 99.94% |
| KY | 125 | 452 | 114 | 17547281714 | 99.79% |
| KZ | 1377 | 14033 | 1178 | 3206169916459 | 90.46% |
| LA | 148 | 398 | 156 | 120897615920 | 88.85% |
| LB | 394 | 2388 | 316 | 2981321456224 | 98.47% |
| LC | 106 | 168 | 104 | 78094486566 | 97.67% |
| LI | 281 | 451 | 222 | 395221915435 | 94.94% |
| LK | 289 | 2328 | 2212 | 76964463064 | 96.80% |
| LR | 86 | 440 | 118 | 26325868591 | 99.08% |
| LS | 72 | 507 | 170 | 26506921770 | 98.60% |
| LT | 1541 | 11688 | 988 | 4113841628036 | 84.09% |
| LU | 1716 | 6617 | 2996 | 2226897524310 | 96.62% |
| LV | 1244 | 8144 | 724 | 2995424443194 | 67.09% |
| LY | 150 | 1927 | 117 | 99188920126 | 89.74% |
| MA | 361 | 48138 | 293 | 1166408262050 | 99.94% |
| MC | 262 | 280 | 124 | 141852136747 | 99.97% |
| MD | 857 | 4865 | 1030 | 5935773369811 | 71.36% |
| ME | 152 | 814 | 289 | 343714637365 | 99.99% |
| MF | 69 | 110 | 96 | 5125915692 | 94.39% |
| MG | 87 | 2308 | 126 | 22532903221 | 98.28% |
| MH | 49 | 104 | 89 | 4492588842 | 97.74% |
| MK | 261 | 2795 | 204 | 1134192850496 | 97.65% |
| ML | 77 | 388 | 238 | 22245244718 | 98.28% |
| MM | 465 | 1171 | 429 | 352809140355 | 97.90% |
| MN | 224 | 735 | 293 | 133557192302 | 99.88% |
| MO | 108 | 1493 | 752 | 38737396314 | 99.55% |
| MP | 24 | 8 | 81 | 4489162797 | 97.77% |
| MQ | 375 | 1003 | 215 | 104512476200 | 90.06% |
| MR | 77 | 233 | 178 | 26272271146 | 99.17% |
| MS | 33 | 15 | 78 | 329925933 | 45.06% |
| MT | 288 | 2669 | 238 | 482692159030 | 94.91% |
| MU | 3686 | 23671 | 8338 | 4455141349918797 | 100.00% |
| MV | 113 | 404 | 140 | 17544965942 | 98.89% |
| MW | 113 | 2199 | 222 | 1241650153267 | 99.87% |
| MX | 4471 | 122761 | 2717 | 3697797390036 | 96.75% |
| MY | 3016 | 34928 | 1661 | 911276897390 | 96.25% |
| MZ | 177 | 1909 | 146 | 69272571711 | 97.51% |
| NA | 195 | 1847 | 193 | 28789295157 | 99.92% |
| NC | 87 | 571 | 119 | 47598011702 | 99.83% |
| NE | 60 | 217 | 100 | 21726377766 | 99.46% |
| NF | 32 | 3 | 81 | 42943534 | 60.93% |
| NG | 1194 | 12929 | 739 | 600014505547 | 98.36% |
| NI | 168 | 1736 | 213 | 94841867324 | 98.39% |
| NL | 23209 | 215129 | 422256 | 8406570159598471 | 99.95% |
| NO | 3425 | 64071 | 2552 | 10986008737917 | 97.15% |
| NP | 467 | 2398 | 398 | 426039336547 | 94.34% |
| NR | 48 | 52 | 102 | 8651295535 | 89.84% |
| NU | 34 | 11 | 79 | 4354688041 | 99.55% |
| NZ | 2259 | 28849 | 1797 | 1348139411018 | 96.25% |
| OM | 308 | 4419 | 307 | 586575632180 | 96.34% |
| PA | 553 | 7063 | 641 | 392541531507 | 95.90% |
| PE | 1310 | 14781 | 933 | 1085570054805 | 96.42% |
| PF | 94 | 312 | 155 | 21847688288 | 99.13% |
| PG | 227 | 349 | 217 | 73153330767 | 91.91% |
| PH | 2331 | 26783 | 1465 | 1063593776732 | 97.57% |
| PK | 1469 | 23341 | 835 | 906972340210 | 98.16% |
| PL | 9171 | 83287 | 4736 | 28711704347585 | 97.04% |
| PM | 36 | 25 | 85 | 4371531053 | 99.32% |
| PN | 12 | 3 | 47 | 190923797 | 47.81% |
| PR | 717 | 4572 | 967 | 230390828959 | 98.78% |
| PS | 325 | 3303 | 281 | 983602189647 | 93.55% |
| PT | 2051 | 27055 | 1282 | 3338175711084 | 93.79% |
| PW | 47 | 40 | 93 | 8801040173 | 98.76% |
| PY | 441 | 5090 | 326 | 451320130239 | 97.56% |
| QA | 587 | 5172 | 343 | 560643752429 | 95.34% |
| RE | 248 | 2358 | 106 | 129602674327 | 88.71% |
| RO | 4134 | 28319 | 2120 | 5603888627401 | 95.74% |
| RS | 1132 | 9045 | 1379 | 1917315467943 | 96.65% |
| RU | 13693 | 181264 | 16667 | 54541984495066 | 92.00% |
| RW | 145 | 1267 | 138 | 1147280377900 | 99.91% |
| SA | 1682 | 48935 | 869 | 2772337896895 | 97.69% |
| SB | 57 | 71 | 108 | 17664527400 | 98.90% |
| SC | 887 | 2631 | 2776 | 2330348255269 | 64.70% |
| SD | 117 | 7412 | 120 | 69323669558 | 97.60% |
| SE | 12267 | 122421 | 56373 | 30480640806069 | 79.92% |
| SG | 10931 | 90327 | 52643 | 134189640819868 | 98.75% |
| SH | 12 | 2 | 130 | 224478212 | 49.41% |
| SI | 1225 | 10317 | 804 | 2035321234514 | 96.75% |
| SJ | 12 | 2 | 44 | 39863314 | 81.01% |
| SK | 1379 | 11127 | 987 | 3006090234671 | 96.85% |
| SL | 134 | 358 | 122 | 26305842993 | 97.74% |
| SM | 74 | 180 | 116 | 163304461607 | 99.10% |
| SN | 115 | 1642 | 149 | 26764420935 | 98.52% |
| SO | 66 | 216 | 154 | 47836530752 | 99.47% |
| SR | 78 | 341 | 186 | 17417254965 | 99.35% |
| SS | 82 | 134 | 114 | 30433380142 | 99.53% |
| ST | 48 | 60 | 98 | 4373172012 | 99.44% |
| SV | 337 | 2793 | 206 | 215414095456 | 96.25% |
| SX | 56 | 128 | 82 | 30258709542 | 94.93% |
| SY | 290 | 5168 | 132 | 945271656501 | 99.68% |
| SZ | 71 | 239 | 112 | 34291287862 | 99.70% |
| TC | 51 | 57 | 86 | 1269908781 | 81.49% |
| TD | 83 | 132 | 111 | 13151324974 | 99.05% |
| TF | 6 | 0 | 41 | 39268354 | 52.13% |
| TG | 70 | 1403 | 119 | 26254941224 | 99.18% |
| TH | 2918 | 43352 | 1417 | 595864524602 | 95.99% |
| TJ | 165 | 411 | 167 | 640774786366 | 98.39% |
| TK | 26 | 15 | 88 | 4487070768 | 97.78% |
| TL | 90 | 123 | 113 | 43284379438 | 96.33% |
| TM | 67 | 125 | 187 | 68903193656 | 99.86% |
| TN | 190 | 30817 | 175 | 112324021824 | 99.82% |
| TO | 61 | 57 | 96 | 17241290538 | 99.88% |
| TR | 3826 | 68069 | 2828 | 23912554690418 | 92.69% |
| TT | 156 | 2232 | 160 | 1176961961285 | 70.56% |
| TV | 46 | 46 | 192 | 12241292072 | 84.10% |
| TW | 9280 | 160070 | 3133 | 11560013084955 | 98.39% |
| TZ | 479 | 4503 | 332 | 262690707814 | 98.81% |
| UA | 5264 | 34822 | 3175 | 11491679588966 | 94.50% |
| UG | 1117 | 5769 | 277 | 131592785980 | 95.57% |
| UM | 11 | 2 | 70 | 54084648 | 67.02% |
| US | 140704 | 5872928 | 480972 | 4836068621014925 | 99.81% |
| UY | 325 | 10103 | 194 | 177210423038 | 99.92% |
| UZ | 538 | 1650 | 349 | 1083005969863 | 99.45% |
| VA | 63 | 56 | 116 | 103294059821 | 99.89% |
| VC | 76 | 103 | 166 | 69185784615 | 99.85% |
| VE | 938 | 30472 | 656 | 2283453964760 | 99.37% |
| VG | 345 | 1100 | 388 | 306660942898 | 83.21% |
| VI | 112 | 548 | 159 | 30300612169 | 97.28% |
| VN | 2736 | 65543 | 1840 | 1886728692510 | 98.90% |
| VU | 75 | 88 | 305 | 51635080752 | 82.73% |
| WF | 24 | 16 | 91 | 8783414315 | 89.08% |
| WS | 66 | 97 | 102 | 21553100844 | 93.24% |
| XK | 234 | 671 | 75 | 107511807994 | 66.37% |
| YE | 111 | 956 | 139 | 206750826305 | 99.88% |
| YT | 116 | 132 | 76 | 223293482 | 52.66% |
| ZA | 5422 | 116910 | 2165 | 41008246085965 | 91.20% |
| ZM | 438 | 6495 | 228 | 52365398099 | 93.97% |
| ZW | 292 | 958 | 279 | 65169123371 | 98.65% |

<!-- GEOIP-STATISTICS:END -->
