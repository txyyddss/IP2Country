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

Last run: `2027-01-02T04:55:47Z`

Input rows: **51513537** · Published blocks: **2208907**

### Source availability

| Source | Status | IPv4 rows | IPv6 rows | Rejected | No country | Bytes | Details |
|---|---:|---:|---:|---:|---:|---:|---|
| DB-IP via sapics IPv4 | fresh | 612577 | 0 | 0 | 0 | 11382968 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv4.csv |
| DB-IP via sapics IPv6 | fresh | 0 | 705988 | 0 | 0 | 16698255 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv6.csv |
| DB-IP via tdulcet IPv4 | fresh | 612577 | 0 | 0 | 0 | 7822144 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false |
| DB-IP via tdulcet IPv6 | fresh | 0 | 705988 | 0 | 0 | 20059818 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false |
| GeoLite2 via sapics IPv4 | fresh | 578919 | 0 | 0 | 0 | 11456233 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv4.csv |
| GeoLite2 via sapics IPv6 | fresh | 0 | 500821 | 0 | 0 | 15933483 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv6.csv |
| GeoLite2 via tdulcet IPv4 | fresh | 580722 | 0 | 0 | 0 | 12161148 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false |
| GeoLite2 via tdulcet IPv6 | fresh | 0 | 501157 | 0 | 0 | 34579833 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false |
| Server-Country via sapics IPv4 | fresh | 425775 | 0 | 0 | 0 | 9294026 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv4.csv |
| Server-Country via sapics IPv6 | fresh | 0 | 507749 | 0 | 1 | 16533605 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv6.csv |
| Geo-Whois-ASN-Country IPv4 | fresh | 425702 | 0 | 0 | 0 | 6346408 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false |
| Geo-Whois-ASN-Country IPv6 | fresh | 0 | 506716 | 0 | 1 | 19447788 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false |
| User-Country IPv4 | fresh | 445054 | 0 | 0 | 0 | 9709817 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv4.csv |
| User-Country IPv6 | fresh | 0 | 601235 | 0 | 1 | 17789330 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv6.csv |
| IP to ASN Country IPv4 | fresh | 727764 | 0 | 0 | 1207 | 9695912 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false |
| IP to ASN Country IPv6 | fresh | 0 | 294886 | 0 | 109 | 8427511 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false |
| IPtoASN via sapics IPv4 CSV | fresh | 324531 | 0 | 0 | 0 | 7131731 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv4.csv |
| IPtoASN via sapics IPv6 CSV | fresh | 0 | 86617 | 0 | 0 | 3767191 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv6.csv |
| IPINFO via tdulcet IPv4 | fresh | 1143477 | 0 | 0 | 0 | 14399171 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false |
| IPINFO via tdulcet IPv6 | fresh | 0 | 2082375 | 0 | 0 | 56826606 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false |
| IPinfo via xream MMDB | fresh | 955329 | 2063526 | 0 | 17 | 18149674 | https://github.com/xream/geoip/releases/latest/download/ipinfo.country.mmdb |
| IPINFO Lite CSV | fresh | 1502182 | 2323784 | 0 | 0 | 182373480 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 389281 | 0 | 0 | 0 | 6108431 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1693254 | 0 | 0 | 27299712 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 701888 | 1529035 | 0 | 0 | 17854840 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 180616 | 70143 | 0 | 0 | 3427260 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 306614 | 326589 | 0 | 8 | 29531205 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 306614 | 326589 | 0 | 8 | 13524377 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4294 | 1812 | 0 | 0 | 99576 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3853 | 0 | 0 | 0 | 82209 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 328325 | 0 | 0 | 0 | 538170 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 13538641 | 441963 | 0 | 506559 | 109537184 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 265630 | 71444 | 0 | 9 | 34971846 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4818077 | 0 | 0 | 0 | 65956541 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1528156 | 0 | 0 | 16382297 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803156 | 0 | 0 | 0 | 11124956 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 4106 | 1304 | 0 | 0 | 86983 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1752 | 578 | 0 | 0 | 36125 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 581207 | 501698 | 0 | 0 | 3422340 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 631198 | 3702257408 | 1577459 | 293421847207842436812546030166054273024 |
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
| AD | 224 | 298 | 176 | 43324889159 | 93.31% |
| AE | 3618 | 25714 | 2184 | 12851743757588 | 90.99% |
| AF | 237 | 878 | 480 | 120656511859 | 97.58% |
| AG | 142 | 353 | 133 | 6002723640 | 95.49% |
| AI | 52 | 45 | 102 | 5530862647 | 68.87% |
| AL | 593 | 1380 | 1232 | 2499519913869 | 95.29% |
| AM | 1224 | 2394 | 5305 | 1289177952452 | 95.38% |
| AO | 1647 | 5108 | 289 | 151277752922 | 98.95% |
| AQ | 69 | 5 | 385 | 101583421 | 51.81% |
| AR | 3962 | 77059 | 2287 | 23618389756914 | 98.93% |
| AS | 41 | 28 | 325 | 8656602301 | 99.75% |
| AT | 4605 | 45120 | 3439 | 10247639573320 | 98.29% |
| AU | 13593 | 220487 | 73355 | 2314209853554046942 | 100.00% |
| AW | 58 | 450 | 98 | 11087791157 | 95.04% |
| AX | 66 | 120 | 131 | 69053580363 | 84.19% |
| AZ | 418 | 3051 | 873 | 1997957300875 | 97.96% |
| BA | 360 | 3263 | 214 | 863524641163 | 94.63% |
| BB | 187 | 502 | 107 | 69083156016 | 99.96% |
| BD | 2854 | 8279 | 2238 | 3608661181979 | 96.48% |
| BE | 8907 | 59609 | 3062 | 26415772917636 | 63.78% |
| BF | 138 | 1625 | 151 | 90345351478 | 99.94% |
| BG | 2412 | 16653 | 1443 | 5145788267738 | 96.34% |
| BH | 325 | 4977 | 365 | 401567923043 | 98.26% |
| BI | 61 | 162 | 96 | 25868319274 | 94.32% |
| BJ | 95 | 618 | 121 | 55951030065 | 97.37% |
| BL | 29 | 10 | 87 | 596788270 | 69.66% |
| BM | 324 | 501 | 116 | 43026433337 | 99.92% |
| BN | 112 | 872 | 128 | 25853704242 | 99.89% |
| BO | 413 | 4737 | 233 | 167720059483 | 98.26% |
| BQ | 41 | 103 | 78 | 21533836338 | 91.93% |
| BR | 12276 | 330317 | 34913 | 37284494722443 | 99.39% |
| BS | 142 | 658 | 171 | 17532722761 | 85.20% |
| BT | 128 | 219 | 157 | 60498573905 | 99.66% |
| BV | 0 | 0 | 6 | 17829890 | 34.31% |
| BW | 172 | 714 | 129 | 82526374193 | 97.89% |
| BY | 390 | 7396 | 434 | 699649358131 | 99.52% |
| BZ | 220 | 471 | 169 | 222650011467 | 79.73% |
| CA | 21340 | 283723 | 13317 | 6508150769627 | 95.59% |
| CC | 12 | 0 | 51 | 309281814 | 42.42% |
| CD | 265 | 938 | 187 | 150567387476 | 99.95% |
| CF | 56 | 36 | 97 | 150046763 | 61.27% |
| CG | 102 | 576 | 117 | 36339951664 | 97.99% |
| CH | 6970 | 98717 | 55431 | 15878800231319538427 | 99.98% |
| CI | 361 | 6834 | 176 | 194239215930 | 99.21% |
| CK | 42 | 41 | 88 | 8650179633 | 99.77% |
| CL | 2104 | 41517 | 1380 | 1419670350578 | 96.70% |
| CM | 193 | 2421 | 161 | 67503306831 | 98.17% |
| CN | 7111 | 1369269 | 13503 | 417980529309630 | 99.96% |
| CO | 3389 | 70331 | 1931 | 2024622063285 | 98.43% |
| CR | 701 | 9170 | 353 | 465668482399 | 97.47% |
| CU | 82 | 1009 | 123 | 26411909433 | 99.21% |
| CV | 86 | 236 | 113 | 13302385712 | 98.40% |
| CW | 149 | 727 | 103 | 62676042797 | 92.79% |
| CX | 12 | 0 | 77 | 310068260 | 42.51% |
| CY | 758 | 4136 | 667 | 6094192022172 | 94.97% |
| CZ | 3856 | 33841 | 6820 | 13361251014207 | 97.45% |
| DE | 39757 | 553651 | 76405 | 113863040668834 | 96.90% |
| DJ | 68 | 281 | 142 | 9294778417 | 96.25% |
| DK | 4297 | 50309 | 1876 | 8828791951413 | 95.67% |
| DM | 93 | 64 | 117 | 44084514350 | 73.30% |
| DO | 789 | 8185 | 652 | 962531171768 | 98.98% |
| DZ | 268 | 18710 | 246 | 50855269560 | 91.60% |
| EC | 1177 | 11307 | 644 | 1171530504097 | 98.92% |
| EE | 1277 | 6532 | 1792 | 2872402931952 | 94.71% |
| EG | 856 | 94845 | 462 | 17726266376892 | 100.00% |
| EH | 12 | 0 | 53 | 28001304 | 51.18% |
| ER | 47 | 22 | 96 | 65952811 | 64.96% |
| ES | 12745 | 139567 | 6763 | 26345307603623 | 97.29% |
| ET | 101 | 1474 | 136 | 1116832162882 | 100.00% |
| FI | 4167 | 59263 | 46533 | 6839862821474 | 97.31% |
| FJ | 112 | 583 | 126 | 43051077422 | 99.92% |
| FK | 49 | 26 | 83 | 60114984 | 66.49% |
| FM | 68 | 43 | 115 | 8653524045 | 81.56% |
| FO | 58 | 183 | 84 | 107702274348 | 99.83% |
| FR | 24074 | 325587 | 11582 | 68001730768226 | 98.33% |
| GA | 87 | 1534 | 103 | 34962170151 | 95.53% |
| GB | 40358 | 497004 | 42258 | 106264082037967 | 93.74% |
| GD | 124 | 121 | 107 | 82254319148 | 97.24% |
| GE | 538 | 5138 | 519 | 1788442547832 | 96.87% |
| GF | 199 | 400 | 137 | 23123238702 | 97.86% |
| GG | 176 | 259 | 98 | 111745944880 | 81.79% |
| GH | 410 | 8919 | 269 | 1231747022434 | 99.82% |
| GI | 161 | 326 | 108 | 163265430571 | 96.04% |
| GL | 111 | 147 | 176 | 43305021568 | 99.57% |
| GM | 77 | 1091 | 107 | 39005249834 | 99.51% |
| GN | 88 | 164 | 122 | 51889989162 | 97.99% |
| GP | 231 | 829 | 132 | 49748530238 | 74.70% |
| GQ | 56 | 87 | 92 | 8655379498 | 99.74% |
| GR | 1558 | 23144 | 831 | 2591961710061 | 96.70% |
| GS | 7 | 2 | 41 | 39989269 | 72.08% |
| GT | 745 | 2918 | 302 | 327758587575 | 99.43% |
| GU | 111 | 1007 | 121 | 34479550781 | 99.87% |
| GW | 64 | 36 | 102 | 8688935982 | 99.62% |
| GY | 84 | 282 | 110 | 34476018734 | 94.88% |
| HK | 14304 | 96673 | 8311 | 5467794343798 | 85.83% |
| HM | 1 | 2 | 3 | 33558528 | 46.67% |
| HN | 886 | 2006 | 297 | 404747851390 | 94.17% |
| HR | 986 | 9678 | 450 | 1556691412179 | 97.07% |
| HT | 90 | 617 | 145 | 26155832385 | 93.74% |
| HU | 2190 | 23339 | 1174 | 3247190627763 | 98.66% |
| ID | 7392 | 85250 | 5449 | 3852701899388 | 97.93% |
| IE | 8044 | 70347 | 8539 | 4878168987989 | 89.22% |
| IL | 2566 | 35931 | 1927 | 4329912806099 | 97.48% |
| IM | 270 | 490 | 228 | 365434310210 | 95.64% |
| IN | 14329 | 197948 | 15250 | 28975493627945 | 97.91% |
| IO | 36 | 14 | 80 | 4352902186 | 99.56% |
| IQ | 714 | 3338 | 911 | 3591136514648 | 96.66% |
| IR | 1986 | 42726 | 1027 | 17026138030657 | 98.45% |
| IS | 471 | 3649 | 468 | 1562648770029 | 97.23% |
| IT | 10649 | 227827 | 8812 | 47236765015203 | 98.82% |
| JE | 223 | 648 | 126 | 214857862447 | 96.45% |
| JM | 272 | 1124 | 144 | 1121663077966 | 99.98% |
| JO | 534 | 2764 | 222 | 1086760375644 | 98.92% |
| JP | 13197 | 782701 | 12849 | 53231270510955 | 88.20% |
| KE | 1250 | 25189 | 629 | 731490815048 | 99.07% |
| KG | 247 | 1183 | 214 | 528408269928 | 99.45% |
| KH | 587 | 1984 | 304 | 425613869659 | 81.21% |
| KI | 86 | 28 | 142 | 13219875920 | 98.62% |
| KM | 61 | 44 | 82 | 8671934502 | 99.67% |
| KN | 98 | 95 | 110 | 35512536632 | 54.30% |
| KP | 6 | 8 | 401 | 86769984 | 48.07% |
| KR | 4198 | 454486 | 2299 | 22763843053171 | 99.69% |
| KW | 444 | 7555 | 216 | 873133993922 | 99.95% |
| KY | 156 | 467 | 115 | 17547347250 | 99.78% |
| KZ | 1438 | 14046 | 1189 | 3231537902884 | 89.66% |
| LA | 152 | 390 | 152 | 120628723504 | 88.92% |
| LB | 406 | 2380 | 311 | 2980918346080 | 98.48% |
| LC | 110 | 163 | 98 | 77959875878 | 97.77% |
| LI | 291 | 444 | 223 | 395221276699 | 94.76% |
| LK | 279 | 2321 | 2204 | 76561351415 | 97.03% |
| LR | 97 | 435 | 110 | 25922756911 | 99.78% |
| LS | 74 | 500 | 91 | 26103810090 | 99.30% |
| LT | 1505 | 11505 | 930 | 4159877107982 | 85.53% |
| LU | 1804 | 6599 | 2971 | 2231208614740 | 96.48% |
| LV | 1268 | 8130 | 727 | 2994888216024 | 67.08% |
| LY | 160 | 1923 | 111 | 103214993470 | 90.25% |
| MA | 361 | 48130 | 355 | 1166139499246 | 99.95% |
| MC | 267 | 276 | 117 | 141851514415 | 99.97% |
| MD | 781 | 4797 | 988 | 5592158872246 | 72.40% |
| ME | 169 | 809 | 140 | 343714047797 | 99.99% |
| MF | 68 | 109 | 93 | 4991435821 | 95.84% |
| MG | 100 | 2301 | 119 | 22129857077 | 99.09% |
| MH | 65 | 100 | 84 | 4357978155 | 99.50% |
| MK | 266 | 2783 | 200 | 1134327584577 | 97.59% |
| ML | 89 | 382 | 89 | 21842133038 | 99.11% |
| MM | 467 | 1158 | 347 | 352406028672 | 97.95% |
| MN | 237 | 728 | 291 | 133288299633 | 99.96% |
| MO | 108 | 1492 | 734 | 38720291356 | 99.57% |
| MP | 23 | 7 | 80 | 4355010604 | 99.54% |
| MQ | 373 | 979 | 198 | 104515253285 | 90.06% |
| MR | 81 | 226 | 99 | 25869159466 | 99.88% |
| MS | 38 | 15 | 79 | 329991469 | 44.84% |
| MT | 309 | 2660 | 229 | 481483626297 | 95.03% |
| MU | 3620 | 23758 | 8379 | 4455102427253067 | 100.00% |
| MV | 130 | 399 | 132 | 17276024889 | 99.80% |
| MW | 123 | 2192 | 155 | 1241381785139 | 99.88% |
| MX | 4570 | 122762 | 2996 | 3663639577051 | 97.55% |
| MY | 3129 | 35098 | 1563 | 911142528936 | 96.25% |
| MZ | 190 | 1900 | 139 | 68869460032 | 97.84% |
| NA | 204 | 1841 | 188 | 28788836662 | 99.92% |
| NC | 90 | 572 | 120 | 47598028088 | 99.83% |
| NE | 69 | 211 | 97 | 21591768614 | 99.83% |
| NF | 39 | 4 | 83 | 43009071 | 60.05% |
| NG | 1265 | 12932 | 677 | 603908458314 | 98.41% |
| NI | 187 | 1729 | 208 | 94841408829 | 98.39% |
| NL | 23689 | 215155 | 421754 | 8406291884840197 | 99.94% |
| NO | 3475 | 64069 | 2279 | 11037291641226 | 97.15% |
| NP | 497 | 2415 | 395 | 429931257957 | 94.44% |
| NR | 50 | 46 | 96 | 8650837039 | 89.83% |
| NU | 34 | 11 | 80 | 4354753577 | 99.54% |
| NZ | 2328 | 28821 | 1797 | 1347658423707 | 96.27% |
| OM | 327 | 4412 | 234 | 590601821748 | 96.02% |
| PA | 566 | 7053 | 423 | 392406742130 | 95.74% |
| PE | 1341 | 14668 | 908 | 1098649747251 | 96.52% |
| PF | 98 | 312 | 157 | 21847753825 | 99.13% |
| PG | 241 | 343 | 210 | 73152872270 | 93.08% |
| PH | 2529 | 26757 | 1511 | 1076336253134 | 97.69% |
| PK | 1485 | 23308 | 760 | 906703790339 | 98.03% |
| PL | 8888 | 83406 | 4811 | 28675872059152 | 97.08% |
| PM | 47 | 25 | 86 | 4371596589 | 99.31% |
| PN | 12 | 3 | 47 | 56771605 | 65.61% |
| PR | 737 | 4572 | 881 | 230256742320 | 98.51% |
| PS | 314 | 3307 | 286 | 983602256720 | 93.55% |
| PT | 2074 | 27053 | 1229 | 3342085444914 | 93.45% |
| PW | 62 | 36 | 86 | 8666363949 | 99.67% |
| PY | 465 | 5089 | 318 | 451252420754 | 97.57% |
| QA | 569 | 5169 | 341 | 564669791478 | 95.09% |
| RE | 232 | 2358 | 106 | 129468472988 | 88.76% |
| RO | 4139 | 28353 | 2093 | 5559111824238 | 96.32% |
| RS | 1099 | 9045 | 1232 | 1882972369653 | 98.01% |
| RU | 13728 | 181603 | 16671 | 54326699947940 | 91.82% |
| RW | 157 | 1263 | 130 | 1146877266220 | 99.93% |
| SA | 1705 | 48951 | 868 | 2771937279835 | 97.69% |
| SB | 64 | 66 | 109 | 17530375464 | 99.34% |
| SC | 1433 | 4875 | 2093 | 2343331248419 | 63.18% |
| SD | 122 | 7410 | 112 | 68920557878 | 97.85% |
| SE | 12449 | 122474 | 56705 | 30528342306657 | 79.86% |
| SG | 11085 | 84180 | 52601 | 134314261598532 | 98.69% |
| SH | 13 | 2 | 150 | 89996547 | 63.01% |
| SI | 1125 | 10310 | 659 | 2035321562448 | 96.20% |
| SJ | 12 | 2 | 45 | 39928850 | 80.00% |
| SK | 1307 | 11121 | 946 | 2936698750215 | 97.57% |
| SL | 137 | 351 | 115 | 25902732337 | 98.43% |
| SM | 83 | 174 | 111 | 163304134183 | 99.10% |
| SN | 131 | 1637 | 151 | 26496052295 | 99.11% |
| SO | 77 | 217 | 150 | 47366442816 | 98.21% |
| SR | 85 | 336 | 108 | 17282578741 | 99.80% |
| SS | 92 | 129 | 106 | 30164420654 | 99.88% |
| ST | 56 | 55 | 95 | 4372910124 | 99.44% |
| SV | 362 | 2786 | 202 | 215413638240 | 97.25% |
| SX | 56 | 119 | 81 | 30124491814 | 95.17% |
| SY | 290 | 5162 | 125 | 945002762294 | 99.69% |
| SZ | 74 | 232 | 105 | 34156611638 | 99.93% |
| TC | 63 | 58 | 87 | 1135887661 | 86.32% |
| TD | 89 | 122 | 108 | 13016650287 | 99.66% |
| TF | 6 | 0 | 43 | 39399426 | 51.21% |
| TG | 83 | 1398 | 112 | 25851830568 | 99.89% |
| TH | 2919 | 43327 | 1396 | 591720339501 | 96.13% |
| TJ | 176 | 404 | 163 | 640371676223 | 98.42% |
| TK | 31 | 15 | 88 | 4352918576 | 99.57% |
| TL | 94 | 116 | 107 | 43015485487 | 96.68% |
| TM | 71 | 119 | 109 | 68768517432 | 99.97% |
| TN | 212 | 30817 | 177 | 112055652161 | 99.91% |
| TO | 64 | 52 | 90 | 17240832042 | 99.88% |
| TR | 3874 | 68038 | 2718 | 23569230526570 | 93.19% |
| TT | 160 | 2214 | 152 | 1176961453637 | 70.56% |
| TV | 48 | 40 | 114 | 12106615848 | 84.58% |
| TW | 9335 | 160024 | 3125 | 11559860221593 | 98.40% |
| TZ | 464 | 4513 | 264 | 262421897556 | 98.85% |
| UA | 5200 | 34724 | 3219 | 11544770630483 | 94.13% |
| UG | 1117 | 5769 | 271 | 135484641597 | 95.30% |
| UM | 11 | 2 | 73 | 54281256 | 66.93% |
| US | 140761 | 5876682 | 460883 | 4839778815418435 | 99.78% |
| UY | 336 | 10103 | 189 | 177076141631 | 99.97% |
| UZ | 555 | 1664 | 271 | 1082737075911 | 99.47% |
| VA | 64 | 56 | 116 | 103159842094 | 99.97% |
| VC | 92 | 97 | 90 | 69051173928 | 99.97% |
| VE | 1002 | 30426 | 678 | 2283319677393 | 99.38% |
| VG | 318 | 1052 | 296 | 306661008433 | 82.62% |
| VI | 122 | 549 | 160 | 30168557128 | 97.52% |
| VN | 2833 | 65542 | 1871 | 1891006923206 | 98.84% |
| VU | 77 | 82 | 299 | 51634622256 | 84.39% |
| WF | 29 | 16 | 91 | 8649262123 | 89.84% |
| WS | 67 | 91 | 96 | 21552642348 | 93.24% |
| XK | 207 | 668 | 75 | 141737328634 | 62.42% |
| YE | 127 | 950 | 132 | 240707452993 | 94.27% |
| YT | 96 | 133 | 75 | 89141289 | 70.50% |
| ZA | 5551 | 116390 | 2409 | 41016499818705 | 91.21% |
| ZM | 421 | 6492 | 149 | 51962286419 | 94.28% |
| ZW | 387 | 924 | 282 | 64900227691 | 98.81% |

<!-- GEOIP-STATISTICS:END -->
