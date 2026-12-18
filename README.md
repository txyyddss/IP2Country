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

Last run: `2026-12-18T04:00:38Z`

Input rows: **50701197** · Published blocks: **2252281**

### Source availability

| Source | Status | IPv4 rows | IPv6 rows | Rejected | No country | Bytes | Details |
|---|---:|---:|---:|---:|---:|---:|---|
| DB-IP via sapics IPv4 | fresh | 602571 | 0 | 0 | 0 | 11167819 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv4.csv |
| DB-IP via sapics IPv6 | fresh | 0 | 791028 | 0 | 0 | 19913416 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv6.csv |
| DB-IP via tdulcet IPv4 | fresh | 602571 | 0 | 0 | 0 | 7676198 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false |
| DB-IP via tdulcet IPv6 | fresh | 0 | 791028 | 0 | 0 | 23768430 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false |
| GeoLite2 via sapics IPv4 | fresh | 573743 | 0 | 0 | 0 | 11351615 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv4.csv |
| GeoLite2 via sapics IPv6 | fresh | 0 | 494639 | 0 | 0 | 15581586 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv6.csv |
| GeoLite2 via tdulcet IPv4 | fresh | 575226 | 0 | 0 | 0 | 12046134 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false |
| GeoLite2 via tdulcet IPv6 | fresh | 0 | 494743 | 0 | 0 | 34137267 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false |
| Server-Country via sapics IPv4 | fresh | 414522 | 0 | 0 | 0 | 9046432 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv4.csv |
| Server-Country via sapics IPv6 | fresh | 0 | 495626 | 0 | 1 | 16332693 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv6.csv |
| Geo-Whois-ASN-Country IPv4 | fresh | 414379 | 0 | 0 | 0 | 6173903 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false |
| Geo-Whois-ASN-Country IPv6 | fresh | 0 | 495418 | 0 | 1 | 19256037 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false |
| User-Country IPv4 | fresh | 433729 | 0 | 0 | 0 | 9461081 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv4.csv |
| User-Country IPv6 | fresh | 0 | 589112 | 0 | 1 | 17588418 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv6.csv |
| IP to ASN Country IPv4 | fresh | 723572 | 0 | 0 | 1487 | 9631726 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false |
| IP to ASN Country IPv6 | fresh | 0 | 288172 | 0 | 116 | 8266337 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false |
| IPtoASN via sapics IPv4 CSV | fresh | 321327 | 0 | 0 | 0 | 7039331 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv4.csv |
| IPtoASN via sapics IPv6 CSV | fresh | 0 | 84215 | 0 | 0 | 3672965 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv6.csv |
| IPINFO via tdulcet IPv4 | fresh | 1157580 | 0 | 0 | 0 | 14534188 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false |
| IPINFO via tdulcet IPv6 | fresh | 0 | 1800125 | 0 | 0 | 43138938 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false |
| IPinfo via xream MMDB | fresh | 955329 | 2063526 | 0 | 17 | 18149674 | https://github.com/xream/geoip/releases/latest/download/ipinfo.country.mmdb |
| IPINFO Lite CSV | fresh | 1517011 | 2042466 | 0 | 0 | 169629859 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 389281 | 0 | 0 | 0 | 6108431 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1693254 | 0 | 0 | 27299712 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 598807 | 1388288 | 0 | 0 | 15904232 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 180489 | 70109 | 0 | 0 | 3424248 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 305111 | 324775 | 0 | 8 | 29373483 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 305111 | 324775 | 0 | 8 | 13450511 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4290 | 1982 | 0 | 0 | 101916 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3849 | 0 | 0 | 0 | 81867 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 327987 | 0 | 0 | 0 | 537802 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 13492553 | 442043 | 0 | 504345 | 109257649 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 263846 | 71395 | 0 | 9 | 34781457 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4957269 | 0 | 0 | 0 | 66550081 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1380534 | 0 | 0 | 11707152 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803023 | 0 | 0 | 0 | 11123930 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 4131 | 1292 | 0 | 0 | 87134 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1753 | 578 | 0 | 0 | 36141 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 576038 | 495509 | 0 | 0 | 3405558 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 602866 | 3702257408 | 1649165 | 293421847207842436812546030166054273024 |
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
| AD | 231 | 305 | 184 | 43594963012 | 93.10% |
| AE | 2986 | 25764 | 2172 | 12830399894557 | 90.63% |
| AF | 246 | 879 | 481 | 120925209456 | 97.50% |
| AG | 168 | 315 | 1348 | 40362003512 | 65.29% |
| AI | 49 | 46 | 100 | 5530797110 | 81.81% |
| AL | 577 | 1400 | 1323 | 2504572987031 | 95.09% |
| AM | 436 | 2454 | 530 | 1344800649416 | 94.18% |
| AO | 533 | 5125 | 400 | 147385897560 | 98.76% |
| AQ | 67 | 7 | 366 | 168577579 | 42.75% |
| AR | 3789 | 77040 | 2078 | 23592269973529 | 98.95% |
| AS | 46 | 29 | 332 | 8656536773 | 99.76% |
| AT | 4680 | 45401 | 4035 | 10570215273880 | 97.29% |
| AU | 13431 | 220393 | 73006 | 2314324919294166681 | 100.00% |
| AW | 49 | 450 | 96 | 11221943347 | 94.38% |
| AX | 67 | 120 | 133 | 69187814477 | 75.83% |
| AZ | 405 | 3065 | 361 | 1998360298104 | 97.36% |
| BA | 340 | 3268 | 233 | 829438094731 | 95.31% |
| BB | 197 | 509 | 112 | 69083614766 | 99.96% |
| BD | 2793 | 8385 | 2253 | 3600339825132 | 96.39% |
| BE | 8930 | 59482 | 2683 | 35220769333901 | 60.30% |
| BF | 139 | 1631 | 158 | 90614245685 | 99.82% |
| BG | 2372 | 16721 | 1387 | 5116230919937 | 96.20% |
| BH | 332 | 4984 | 328 | 401970920274 | 98.03% |
| BI | 71 | 168 | 115 | 26271234601 | 93.69% |
| BJ | 102 | 624 | 138 | 56219660592 | 97.18% |
| BL | 25 | 10 | 86 | 730940461 | 64.22% |
| BM | 300 | 501 | 115 | 43160601911 | 99.74% |
| BN | 121 | 878 | 187 | 25987807284 | 99.58% |
| BO | 329 | 4742 | 228 | 167838433888 | 98.21% |
| BQ | 41 | 103 | 76 | 21533770801 | 91.93% |
| BR | 11320 | 334046 | 34583 | 37206802776810 | 99.43% |
| BS | 152 | 640 | 180 | 17667300944 | 84.86% |
| BT | 131 | 225 | 159 | 60532603471 | 99.65% |
| BV | 0 | 0 | 5 | 17891329 | 34.33% |
| BW | 265 | 720 | 148 | 82795309355 | 97.76% |
| BY | 388 | 7411 | 432 | 700052404522 | 99.49% |
| BZ | 235 | 470 | 174 | 188424884042 | 89.68% |
| CA | 20805 | 284113 | 22043 | 6413592681739 | 96.09% |
| CC | 13 | 0 | 50 | 443434005 | 41.69% |
| CD | 264 | 946 | 201 | 150970384725 | 99.83% |
| CF | 62 | 41 | 103 | 418940969 | 47.62% |
| CG | 85 | 582 | 125 | 36743063599 | 97.36% |
| CH | 7135 | 98921 | 55648 | 15878800075599183672 | 99.98% |
| CI | 350 | 6838 | 173 | 194641802551 | 99.05% |
| CK | 42 | 41 | 85 | 8650114095 | 99.77% |
| CL | 2083 | 41405 | 1408 | 1411126820641 | 96.91% |
| CM | 206 | 2427 | 167 | 67772201037 | 98.26% |
| CN | 6985 | 1347520 | 13417 | 294839987631726 | 99.94% |
| CO | 3197 | 70385 | 1814 | 2011655241390 | 98.10% |
| CR | 626 | 9167 | 342 | 461373398634 | 97.40% |
| CU | 69 | 1017 | 128 | 26412302648 | 99.21% |
| CV | 91 | 242 | 112 | 13570755631 | 97.64% |
| CW | 141 | 725 | 104 | 62810326060 | 92.68% |
| CX | 13 | 0 | 75 | 444285985 | 41.75% |
| CY | 700 | 4134 | 702 | 6212307560053 | 94.43% |
| CZ | 3810 | 33814 | 6862 | 13266773747430 | 97.68% |
| DE | 39163 | 552870 | 81773 | 115265707993005 | 96.16% |
| DJ | 79 | 287 | 136 | 9429471280 | 96.02% |
| DK | 4266 | 50380 | 1920 | 9568067965270 | 93.36% |
| DM | 78 | 71 | 124 | 44085038637 | 73.30% |
| DO | 740 | 8167 | 639 | 945351663072 | 99.05% |
| DZ | 241 | 18717 | 241 | 48041153710 | 93.26% |
| EC | 1108 | 11308 | 627 | 1171281401675 | 98.85% |
| EE | 1302 | 6477 | 1581 | 2908896898788 | 93.92% |
| EG | 822 | 94828 | 305 | 17726535008918 | 100.00% |
| EH | 11 | 0 | 52 | 28001303 | 51.30% |
| ER | 54 | 29 | 104 | 469064746 | 54.98% |
| ES | 11750 | 139488 | 6880 | 26176903839813 | 97.23% |
| ET | 112 | 1483 | 134 | 1117101057079 | 99.99% |
| FI | 3916 | 59112 | 46043 | 6806823422164 | 97.47% |
| FJ | 119 | 590 | 131 | 43051536172 | 99.92% |
| FK | 46 | 26 | 81 | 194266151 | 48.20% |
| FM | 61 | 48 | 119 | 8653982779 | 79.90% |
| FO | 54 | 183 | 83 | 107836491051 | 99.76% |
| FR | 24636 | 325552 | 17321 | 67831462388857 | 98.39% |
| GA | 96 | 1557 | 109 | 35365297446 | 94.85% |
| GB | 40295 | 497430 | 43388 | 106331031906449 | 92.65% |
| GD | 109 | 128 | 114 | 82388995627 | 97.15% |
| GE | 495 | 5125 | 372 | 1827366277240 | 96.22% |
| GF | 314 | 298 | 79 | 22881972264 | 97.63% |
| GG | 102 | 268 | 94 | 111745878318 | 81.79% |
| GH | 367 | 8923 | 272 | 1232150036067 | 99.80% |
| GI | 158 | 330 | 107 | 197625103402 | 90.93% |
| GL | 101 | 144 | 171 | 43304985026 | 99.57% |
| GM | 90 | 1098 | 117 | 39408623913 | 99.04% |
| GN | 89 | 171 | 125 | 52158816297 | 96.14% |
| GP | 256 | 869 | 104 | 54037615670 | 73.82% |
| GQ | 70 | 95 | 99 | 9058491433 | 97.67% |
| GR | 1526 | 23157 | 800 | 2587923039975 | 96.81% |
| GS | 7 | 2 | 39 | 39923732 | 72.17% |
| GT | 728 | 2907 | 398 | 327626004083 | 99.42% |
| GU | 108 | 1008 | 131 | 34613716168 | 99.64% |
| GW | 68 | 42 | 107 | 8957698093 | 98.43% |
| GY | 68 | 288 | 115 | 30315727916 | 99.58% |
| HK | 12842 | 96119 | 8086 | 5324498494209 | 86.48% |
| HM | 1 | 2 | 2 | 33554432 | 46.67% |
| HN | 852 | 2012 | 291 | 404881954457 | 93.94% |
| HR | 837 | 9689 | 468 | 1556696199163 | 97.11% |
| HT | 80 | 624 | 147 | 26156289599 | 93.74% |
| HU | 2021 | 23362 | 1166 | 3247463407185 | 98.40% |
| ID | 7060 | 79436 | 5399 | 3841627472914 | 97.95% |
| IE | 7737 | 70251 | 8545 | 5050842010888 | 88.37% |
| IL | 2520 | 36333 | 1965 | 4334253077654 | 97.59% |
| IM | 399 | 491 | 226 | 365434120254 | 95.64% |
| IN | 13406 | 197592 | 16174 | 29263246033446 | 97.59% |
| IO | 36 | 14 | 76 | 4352836647 | 99.56% |
| IQ | 636 | 3344 | 903 | 3552886100552 | 96.25% |
| IR | 1971 | 42747 | 1021 | 17026540487227 | 98.39% |
| IS | 347 | 3645 | 474 | 1562920374725 | 97.27% |
| IT | 10014 | 227427 | 9199 | 47054038026165 | 99.00% |
| JE | 149 | 641 | 127 | 219286980912 | 95.83% |
| JM | 273 | 1132 | 153 | 1121797705300 | 99.97% |
| JO | 445 | 2699 | 267 | 1121523225952 | 97.91% |
| JP | 12295 | 782695 | 13044 | 53201938538049 | 88.26% |
| KE | 1228 | 25170 | 583 | 717938936643 | 98.66% |
| KG | 253 | 1188 | 218 | 528811314791 | 99.41% |
| KH | 552 | 2001 | 315 | 426016883317 | 81.41% |
| KI | 83 | 36 | 144 | 13488770122 | 97.65% |
| KM | 73 | 51 | 89 | 8940828709 | 98.48% |
| KN | 92 | 101 | 115 | 35512995127 | 55.51% |
| KP | 10 | 12 | 400 | 355402036 | 42.01% |
| KR | 3992 | 454508 | 3451 | 22759614834845 | 99.80% |
| KW | 435 | 7578 | 222 | 873402901437 | 99.94% |
| KY | 125 | 452 | 111 | 17547150641 | 99.78% |
| KZ | 1359 | 14024 | 1168 | 3201874883874 | 86.33% |
| LA | 156 | 398 | 156 | 120897616175 | 88.26% |
| LB | 403 | 2392 | 306 | 2981321358145 | 98.48% |
| LC | 114 | 168 | 104 | 78094486821 | 97.67% |
| LI | 298 | 455 | 223 | 399516882986 | 94.28% |
| LK | 280 | 2329 | 1845 | 76964364666 | 96.80% |
| LR | 94 | 442 | 117 | 26325868845 | 99.07% |
| LS | 80 | 508 | 99 | 26506922025 | 98.60% |
| LT | 1475 | 11790 | 1015 | 4320004317316 | 83.24% |
| LU | 1578 | 6639 | 756 | 2226897524874 | 96.69% |
| LV | 1249 | 8167 | 732 | 3059851197496 | 67.06% |
| LY | 157 | 1924 | 116 | 99184726077 | 89.74% |
| MA | 364 | 48141 | 288 | 1166408262300 | 99.94% |
| MC | 272 | 284 | 125 | 146147055148 | 98.99% |
| MD | 754 | 4871 | 974 | 5978722977105 | 71.14% |
| ME | 156 | 814 | 149 | 343714588474 | 99.99% |
| MF | 64 | 107 | 85 | 5125391403 | 94.38% |
| MG | 95 | 2308 | 126 | 22532903476 | 98.07% |
| MH | 57 | 105 | 89 | 4492589097 | 97.72% |
| MK | 269 | 2797 | 205 | 1134192801621 | 97.84% |
| ML | 87 | 388 | 97 | 22245244973 | 98.28% |
| MM | 458 | 1170 | 355 | 352809140607 | 97.90% |
| MN | 233 | 734 | 282 | 133557155944 | 99.35% |
| MO | 109 | 1494 | 752 | 38737461849 | 99.55% |
| MP | 23 | 7 | 80 | 4489162796 | 97.76% |
| MQ | 276 | 804 | 74 | 104503084066 | 89.79% |
| MR | 88 | 233 | 107 | 26272222251 | 99.16% |
| MS | 33 | 15 | 77 | 329925932 | 44.85% |
| MT | 325 | 2670 | 238 | 491271558968 | 94.27% |
| MU | 2025 | 23727 | 8245 | 4455140278307131 | 100.00% |
| MV | 121 | 404 | 140 | 17544966197 | 98.88% |
| MW | 123 | 2200 | 150 | 1241650153521 | 99.87% |
| MX | 4643 | 122754 | 2649 | 3672027516311 | 96.82% |
| MY | 2780 | 34974 | 1697 | 911276795382 | 96.17% |
| MZ | 191 | 1907 | 212 | 69272571966 | 97.50% |
| NA | 232 | 1861 | 193 | 28789295412 | 99.92% |
| NC | 86 | 575 | 117 | 47598011700 | 99.75% |
| NE | 69 | 218 | 100 | 21726378021 | 99.46% |
| NF | 36 | 2 | 80 | 42943533 | 60.11% |
| NG | 1109 | 12933 | 755 | 600014407570 | 98.31% |
| NI | 175 | 1735 | 128 | 94841818427 | 98.35% |
| NL | 23020 | 215030 | 424448 | 8406580560498548 | 99.95% |
| NO | 3358 | 64085 | 2564 | 10998624254840 | 97.02% |
| NP | 467 | 2400 | 354 | 426039287907 | 94.38% |
| NR | 58 | 53 | 102 | 8651295790 | 89.83% |
| NU | 35 | 11 | 78 | 4354688040 | 99.55% |
| NZ | 2254 | 28857 | 1778 | 1352433149756 | 95.94% |
| OM | 311 | 4427 | 221 | 590863777871 | 96.00% |
| PA | 567 | 7062 | 477 | 426884468328 | 93.54% |
| PE | 1312 | 14780 | 920 | 1081275153258 | 96.55% |
| PF | 94 | 313 | 152 | 21847688285 | 99.13% |
| PG | 242 | 349 | 166 | 73153329485 | 91.91% |
| PH | 2251 | 26782 | 1519 | 1063594806046 | 97.50% |
| PK | 1431 | 23135 | 755 | 906972221694 | 98.13% |
| PL | 8688 | 83215 | 4858 | 28707429310238 | 97.01% |
| PM | 39 | 25 | 84 | 4371531052 | 99.31% |
| PN | 12 | 3 | 47 | 190923797 | 47.62% |
| PR | 672 | 4571 | 407 | 230391915933 | 98.76% |
| PS | 330 | 3303 | 176 | 979311154508 | 93.84% |
| PT | 1933 | 27043 | 1446 | 3370119557452 | 93.12% |
| PW | 49 | 40 | 92 | 8800974892 | 98.76% |
| PY | 458 | 5090 | 284 | 451320146742 | 97.56% |
| QA | 524 | 5173 | 342 | 560643752682 | 95.18% |
| RE | 472 | 2235 | 107 | 129602674327 | 88.82% |
| RO | 4008 | 28358 | 2089 | 5642544642016 | 95.64% |
| RS | 1058 | 9079 | 1299 | 1917319662503 | 96.29% |
| RU | 13413 | 181222 | 16806 | 54404376065451 | 90.80% |
| RW | 145 | 1269 | 137 | 1147280378154 | 99.91% |
| SA | 1699 | 48955 | 873 | 2810908716693 | 97.05% |
| SB | 68 | 71 | 108 | 17664527655 | 98.64% |
| SC | 786 | 2617 | 2762 | 2211663329604 | 66.64% |
| SD | 128 | 7412 | 119 | 69323669812 | 97.59% |
| SE | 12015 | 123683 | 55239 | 30463468173101 | 79.91% |
| SG | 10314 | 112298 | 52390 | 134121419035065 | 98.77% |
| SH | 14 | 2 | 130 | 224478212 | 48.24% |
| SI | 1106 | 10314 | 686 | 2069681939793 | 96.22% |
| SJ | 13 | 2 | 44 | 39863314 | 80.13% |
| SK | 1296 | 11126 | 990 | 3006077783086 | 96.97% |
| SL | 140 | 359 | 122 | 26305843248 | 97.74% |
| SM | 84 | 180 | 118 | 201959167526 | 92.19% |
| SN | 126 | 1643 | 149 | 26764421190 | 98.52% |
| SO | 79 | 218 | 154 | 47836531007 | 99.47% |
| SR | 63 | 340 | 114 | 17417255219 | 99.34% |
| SS | 93 | 134 | 114 | 30433380397 | 99.52% |
| ST | 58 | 60 | 98 | 4373172267 | 99.44% |
| SV | 345 | 2793 | 202 | 211119128157 | 97.18% |
| SX | 56 | 128 | 81 | 30258709541 | 94.93% |
| SY | 290 | 5168 | 128 | 945271656497 | 99.68% |
| SZ | 88 | 239 | 112 | 34291288117 | 99.70% |
| TC | 44 | 57 | 85 | 1269908780 | 81.43% |
| TD | 89 | 132 | 111 | 13151325229 | 99.05% |
| TF | 6 | 0 | 41 | 39268354 | 51.24% |
| TG | 81 | 1403 | 119 | 26254941479 | 99.18% |
| TH | 2348 | 43356 | 1364 | 595864584359 | 95.86% |
| TJ | 176 | 410 | 167 | 640774786621 | 98.39% |
| TK | 28 | 15 | 87 | 4487070767 | 97.78% |
| TL | 98 | 123 | 113 | 43284379693 | 96.58% |
| TM | 76 | 125 | 116 | 68903193911 | 99.85% |
| TN | 158 | 30817 | 157 | 112324021820 | 99.78% |
| TO | 63 | 57 | 96 | 17241290793 | 99.88% |
| TR | 3671 | 68071 | 2779 | 23925440378984 | 92.59% |
| TT | 164 | 2232 | 159 | 1176961961539 | 70.56% |
| TV | 57 | 46 | 121 | 12241292327 | 84.09% |
| TW | 9229 | 160069 | 3474 | 11564310437593 | 98.77% |
| TZ | 459 | 4500 | 240 | 262690554742 | 98.81% |
| UA | 4831 | 34850 | 3278 | 11577764780191 | 94.22% |
| UG | 273 | 5770 | 277 | 131592687931 | 95.24% |
| UM | 11 | 2 | 70 | 54084648 | 67.02% |
| US | 134050 | 5874419 | 515268 | 4835861130119417 | 99.81% |
| UY | 257 | 10107 | 192 | 177210423291 | 99.90% |
| UZ | 550 | 1666 | 275 | 1083005970027 | 99.45% |
| VA | 64 | 56 | 115 | 103294059820 | 99.89% |
| VC | 84 | 103 | 95 | 69185784870 | 99.85% |
| VE | 943 | 30402 | 660 | 2274864091583 | 99.52% |
| VG | 333 | 329 | 300 | 306660959281 | 83.18% |
| VI | 106 | 549 | 156 | 30300611911 | 97.28% |
| VN | 2245 | 65544 | 1839 | 1886726333453 | 98.87% |
| VU | 85 | 88 | 305 | 51635081007 | 82.73% |
| WF | 26 | 16 | 90 | 8783414314 | 89.08% |
| WS | 76 | 97 | 102 | 21553101099 | 93.24% |
| XK | 155 | 623 | 77 | 107511939066 | 66.37% |
| YE | 120 | 955 | 136 | 206750826557 | 99.88% |
| YT | 102 | 91 | 75 | 223293481 | 52.19% |
| ZA | 5159 | 116882 | 2097 | 41005859463675 | 85.48% |
| ZM | 418 | 6485 | 157 | 52365398354 | 93.97% |
| ZW | 288 | 953 | 271 | 65169115497 | 98.58% |

<!-- GEOIP-STATISTICS:END -->
