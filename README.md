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

Last run: `2027-01-01T05:27:31Z`

Input rows: **51628273** · Published blocks: **2208745**

### Source availability

| Source | Status | IPv4 rows | IPv6 rows | Rejected | No country | Bytes | Details |
|---|---:|---:|---:|---:|---:|---:|---|
| DB-IP via sapics IPv4 | fresh | 602571 | 0 | 0 | 0 | 11167819 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv4.csv |
| DB-IP via sapics IPv6 | fresh | 0 | 791028 | 0 | 0 | 19913416 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv6.csv |
| DB-IP via tdulcet IPv4 | fresh | 602571 | 0 | 0 | 0 | 7676198 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false |
| DB-IP via tdulcet IPv6 | fresh | 0 | 791028 | 0 | 0 | 23768430 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false |
| GeoLite2 via sapics IPv4 | fresh | 577956 | 0 | 0 | 0 | 11433832 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv4.csv |
| GeoLite2 via sapics IPv6 | fresh | 0 | 500460 | 0 | 0 | 15919900 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv6.csv |
| GeoLite2 via tdulcet IPv4 | fresh | 580400 | 0 | 0 | 0 | 12154420 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false |
| GeoLite2 via tdulcet IPv6 | fresh | 0 | 500944 | 0 | 0 | 34565136 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false |
| Server-Country via sapics IPv4 | fresh | 425702 | 0 | 0 | 0 | 9292190 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv4.csv |
| Server-Country via sapics IPv6 | fresh | 0 | 506716 | 0 | 1 | 16496635 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv6.csv |
| Geo-Whois-ASN-Country IPv4 | fresh | 416193 | 0 | 0 | 0 | 6206194 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false |
| Geo-Whois-ASN-Country IPv6 | fresh | 0 | 497690 | 0 | 1 | 19348980 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false |
| User-Country IPv4 | fresh | 444984 | 0 | 0 | 0 | 9708051 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv4.csv |
| User-Country IPv6 | fresh | 0 | 600202 | 0 | 1 | 17752360 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv6.csv |
| IP to ASN Country IPv4 | fresh | 727764 | 0 | 0 | 1207 | 9695912 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false |
| IP to ASN Country IPv6 | fresh | 0 | 294886 | 0 | 109 | 8427511 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false |
| IPtoASN via sapics IPv4 CSV | fresh | 324531 | 0 | 0 | 0 | 7131731 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv4.csv |
| IPtoASN via sapics IPv6 CSV | fresh | 0 | 86617 | 0 | 0 | 3767191 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv6.csv |
| IPINFO via tdulcet IPv4 | fresh | 1143045 | 0 | 0 | 0 | 14393063 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false |
| IPINFO via tdulcet IPv6 | fresh | 0 | 2075125 | 0 | 0 | 56703648 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false |
| IPinfo via xream MMDB | fresh | 955329 | 2063526 | 0 | 17 | 18149674 | https://github.com/xream/geoip/releases/latest/download/ipinfo.country.mmdb |
| IPINFO Lite CSV | fresh | 1501938 | 2316761 | 0 | 0 | 181980198 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 389281 | 0 | 0 | 0 | 6108431 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1693254 | 0 | 0 | 27299712 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 701888 | 1529035 | 0 | 0 | 17854840 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 180613 | 70140 | 0 | 0 | 3427164 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 306297 | 326516 | 0 | 8 | 29513672 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 306297 | 326516 | 0 | 8 | 13516500 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4294 | 1812 | 0 | 0 | 99576 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3853 | 0 | 0 | 0 | 82209 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 328325 | 0 | 0 | 0 | 538170 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 13538922 | 442072 | 0 | 505992 | 109539942 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 265630 | 71444 | 0 | 9 | 34971846 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4818080 | 0 | 0 | 0 | 65956683 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1530765 | 0 | 0 | 16476537 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803156 | 0 | 0 | 0 | 11124956 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 4102 | 1312 | 0 | 0 | 87038 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1752 | 578 | 0 | 0 | 36125 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 581207 | 501698 | 0 | 0 | 3422340 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 621343 | 3702257408 | 1587152 | 293421847207842436812546030166054273024 |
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
| AD | 219 | 298 | 177 | 43593324615 | 93.10% |
| AE | 3629 | 25780 | 2168 | 12950658241556 | 90.61% |
| AF | 227 | 877 | 477 | 120924685171 | 97.50% |
| AG | 144 | 353 | 132 | 6002658104 | 95.50% |
| AI | 49 | 45 | 101 | 5530797111 | 68.87% |
| AL | 583 | 1379 | 1274 | 2534117547918 | 94.70% |
| AM | 1215 | 2392 | 898 | 1288965615812 | 95.72% |
| AO | 1640 | 5108 | 291 | 151548219994 | 98.14% |
| AQ | 69 | 6 | 385 | 101599805 | 51.31% |
| AR | 3866 | 77043 | 2210 | 23622334401523 | 98.92% |
| AS | 42 | 28 | 324 | 8656536765 | 99.76% |
| AT | 4625 | 44994 | 3482 | 10282792412859 | 98.19% |
| AU | 13392 | 220421 | 73212 | 2314201044114586140 | 100.00% |
| AW | 50 | 450 | 98 | 11221943349 | 94.39% |
| AX | 66 | 120 | 131 | 69187814475 | 75.83% |
| AZ | 411 | 3058 | 874 | 1998359888523 | 97.61% |
| BA | 350 | 3263 | 217 | 863793142156 | 93.91% |
| BB | 185 | 502 | 107 | 69083090481 | 99.96% |
| BD | 2888 | 8336 | 2239 | 3608996660763 | 96.34% |
| BE | 8832 | 59492 | 2812 | 35220844682904 | 60.31% |
| BF | 129 | 1625 | 151 | 90613721398 | 99.82% |
| BG | 2414 | 16683 | 1435 | 5150619401433 | 96.16% |
| BH | 318 | 4977 | 299 | 401970445155 | 98.04% |
| BI | 59 | 162 | 97 | 26270906922 | 93.70% |
| BJ | 92 | 617 | 134 | 56219137841 | 97.18% |
| BL | 27 | 10 | 87 | 730940462 | 64.27% |
| BM | 322 | 500 | 115 | 43160519993 | 99.74% |
| BN | 111 | 872 | 126 | 25853638706 | 99.89% |
| BO | 394 | 4736 | 231 | 167837434459 | 98.21% |
| BQ | 40 | 103 | 78 | 21533836338 | 91.93% |
| BR | 11625 | 333076 | 34884 | 37267196461952 | 99.39% |
| BS | 137 | 658 | 171 | 17666874953 | 84.87% |
| BT | 119 | 219 | 154 | 60532062801 | 99.66% |
| BV | 0 | 0 | 5 | 17825794 | 34.31% |
| BW | 168 | 715 | 130 | 82794744113 | 97.76% |
| BY | 377 | 7397 | 436 | 700051945780 | 99.49% |
| BZ | 204 | 465 | 167 | 188290207563 | 89.72% |
| CA | 21600 | 284102 | 13364 | 6515434744928 | 95.62% |
| CC | 13 | 0 | 51 | 443434006 | 41.77% |
| CD | 253 | 937 | 188 | 150969975124 | 99.83% |
| CF | 54 | 36 | 97 | 418416683 | 47.89% |
| CG | 95 | 577 | 117 | 36608321584 | 97.57% |
| CH | 6892 | 98644 | 55094 | 15878799827289094647 | 99.98% |
| CI | 342 | 6835 | 175 | 194507584826 | 99.15% |
| CK | 42 | 41 | 87 | 8650114097 | 99.77% |
| CL | 2066 | 41532 | 1531 | 1419716373235 | 96.69% |
| CM | 192 | 2421 | 161 | 67771676751 | 98.02% |
| CN | 6967 | 1369575 | 14267 | 417985240610746 | 92.59% |
| CO | 3251 | 70376 | 2002 | 2028841287350 | 97.97% |
| CR | 685 | 9161 | 352 | 465668416863 | 97.28% |
| CU | 63 | 1010 | 122 | 26411843897 | 99.21% |
| CV | 78 | 236 | 113 | 13570755632 | 97.64% |
| CW | 142 | 725 | 103 | 62676042797 | 92.79% |
| CX | 13 | 0 | 78 | 444285988 | 41.83% |
| CY | 734 | 4131 | 666 | 6100634210972 | 94.91% |
| CZ | 3852 | 33827 | 6866 | 13326915016255 | 97.58% |
| DE | 38974 | 553680 | 76291 | 115778954171787 | 96.24% |
| DJ | 64 | 281 | 129 | 9428946993 | 95.47% |
| DK | 4312 | 50380 | 1898 | 8846642778167 | 95.47% |
| DM | 84 | 64 | 116 | 44084448814 | 73.30% |
| DO | 765 | 8161 | 722 | 962531106232 | 98.64% |
| DZ | 244 | 18710 | 243 | 49110176952 | 92.74% |
| EC | 1106 | 11301 | 714 | 1171280943009 | 98.87% |
| EE | 1242 | 6512 | 1536 | 2908388880636 | 93.89% |
| EG | 833 | 94845 | 463 | 17726534615743 | 100.00% |
| EH | 12 | 0 | 53 | 28001304 | 55.09% |
| ER | 39 | 22 | 97 | 468540459 | 55.20% |
| ES | 12517 | 139560 | 6755 | 26346627436457 | 97.34% |
| ET | 102 | 1475 | 136 | 1117100532802 | 99.99% |
| FI | 4022 | 59220 | 46651 | 6841451299546 | 97.21% |
| FJ | 103 | 583 | 125 | 43051011886 | 99.92% |
| FK | 47 | 26 | 82 | 194266152 | 48.38% |
| FM | 49 | 42 | 114 | 8653458509 | 81.56% |
| FO | 55 | 182 | 84 | 107836491052 | 99.76% |
| FR | 23896 | 325522 | 11655 | 68076625029213 | 98.24% |
| GA | 81 | 1550 | 103 | 35364756775 | 95.06% |
| GB | 40002 | 496931 | 34972 | 105792378764835 | 94.00% |
| GD | 113 | 121 | 107 | 82388471340 | 97.15% |
| GE | 522 | 5133 | 522 | 1793006016120 | 96.79% |
| GF | 190 | 400 | 136 | 23123173166 | 97.86% |
| GG | 170 | 259 | 96 | 111745878320 | 81.79% |
| GH | 398 | 8921 | 271 | 1232015392354 | 99.81% |
| GI | 161 | 326 | 107 | 163265365035 | 96.04% |
| GL | 98 | 143 | 176 | 43304956033 | 99.57% |
| GM | 75 | 1091 | 108 | 39407837482 | 99.05% |
| GN | 74 | 164 | 121 | 52158293546 | 96.14% |
| GP | 229 | 836 | 131 | 49748464702 | 74.70% |
| GQ | 54 | 87 | 164 | 9057967146 | 97.69% |
| GR | 1508 | 23146 | 869 | 2588202614256 | 96.77% |
| GS | 7 | 2 | 40 | 39923733 | 73.05% |
| GT | 720 | 2917 | 301 | 327625352887 | 99.44% |
| GU | 107 | 1007 | 121 | 34613702973 | 99.65% |
| GW | 55 | 37 | 101 | 8957304878 | 98.45% |
| GY | 71 | 281 | 110 | 34610170926 | 94.67% |
| HK | 13953 | 96250 | 8397 | 5277488531574 | 87.52% |
| HM | 1 | 2 | 2 | 33554432 | 46.67% |
| HN | 848 | 2003 | 296 | 404747785854 | 93.96% |
| HR | 967 | 9679 | 451 | 1556959847635 | 97.11% |
| HT | 65 | 616 | 144 | 26155766849 | 93.74% |
| HU | 2187 | 23333 | 1097 | 3247458752179 | 98.44% |
| ID | 7310 | 85265 | 5425 | 3858840918397 | 97.83% |
| IE | 7942 | 70192 | 8550 | 4878167667171 | 89.00% |
| IL | 2485 | 36283 | 1862 | 4295603825354 | 97.79% |
| IM | 273 | 489 | 226 | 365434243650 | 95.64% |
| IN | 13887 | 197966 | 15456 | 28979784819600 | 97.88% |
| IO | 35 | 14 | 79 | 4352836650 | 99.56% |
| IQ | 638 | 3338 | 915 | 3587244135004 | 96.18% |
| IR | 2006 | 42728 | 1025 | 17026540421697 | 98.40% |
| IS | 449 | 3637 | 468 | 1562916285933 | 97.27% |
| IT | 10512 | 227822 | 8781 | 47235273035425 | 98.85% |
| JE | 214 | 649 | 126 | 214992079151 | 96.42% |
| JM | 257 | 1125 | 143 | 1121797229902 | 99.97% |
| JO | 508 | 2761 | 223 | 1087162963292 | 98.90% |
| JP | 12659 | 783019 | 21165 | 53201685105046 | 88.22% |
| KE | 1220 | 25199 | 629 | 731893353288 | 98.13% |
| KG | 235 | 1182 | 216 | 528810792042 | 99.41% |
| KH | 586 | 1993 | 305 | 426016457307 | 81.38% |
| KI | 67 | 28 | 141 | 13219810384 | 98.62% |
| KM | 54 | 44 | 82 | 8940304422 | 98.49% |
| KN | 83 | 95 | 108 | 35512470840 | 55.51% |
| KP | 5 | 7 | 399 | 355139903 | 42.29% |
| KR | 4035 | 454540 | 2275 | 22759899659932 | 99.70% |
| KW | 422 | 7570 | 217 | 877697331138 | 99.69% |
| KY | 135 | 461 | 114 | 17547281714 | 99.79% |
| KZ | 1375 | 14030 | 1166 | 3206036223270 | 90.15% |
| LA | 140 | 391 | 152 | 120897093424 | 88.85% |
| LB | 387 | 2379 | 312 | 2981320933728 | 98.47% |
| LC | 103 | 162 | 97 | 78094027814 | 97.67% |
| LI | 284 | 442 | 224 | 395221342235 | 94.94% |
| LK | 283 | 2322 | 2205 | 76963938808 | 96.80% |
| LR | 82 | 435 | 111 | 26325344559 | 99.08% |
| LS | 65 | 499 | 91 | 26372180010 | 98.90% |
| LT | 1481 | 11583 | 932 | 4155717275917 | 85.06% |
| LU | 1785 | 6600 | 2971 | 2226913777748 | 96.60% |
| LV | 1254 | 8129 | 719 | 2994887626200 | 67.10% |
| LY | 146 | 1924 | 111 | 103483363390 | 89.13% |
| MA | 351 | 48129 | 352 | 1166407737838 | 99.94% |
| MC | 256 | 273 | 117 | 141851514415 | 99.97% |
| MD | 866 | 4860 | 1021 | 5970132509366 | 71.17% |
| ME | 155 | 806 | 141 | 343714113333 | 99.99% |
| MF | 66 | 108 | 93 | 5125588013 | 94.39% |
| MG | 83 | 2301 | 119 | 22532379189 | 98.28% |
| MH | 47 | 100 | 83 | 4492064811 | 97.74% |
| MK | 255 | 2785 | 196 | 1134460622657 | 97.64% |
| ML | 73 | 382 | 90 | 22244720686 | 98.28% |
| MM | 459 | 1163 | 347 | 352808616064 | 97.90% |
| MN | 218 | 728 | 291 | 133556669553 | 99.88% |
| MO | 108 | 1493 | 691 | 38720487966 | 99.57% |
| MP | 23 | 7 | 80 | 4489162796 | 97.77% |
| MQ | 369 | 984 | 197 | 104515187749 | 90.06% |
| MR | 73 | 226 | 99 | 26137529386 | 99.47% |
| MS | 34 | 15 | 78 | 329925933 | 45.06% |
| MT | 293 | 2664 | 231 | 482691585849 | 94.91% |
| MU | 3648 | 23603 | 8379 | 4455102695688523 | 100.00% |
| MV | 110 | 399 | 132 | 17544394809 | 98.89% |
| MW | 108 | 2192 | 226 | 1241650155059 | 99.87% |
| MX | 4438 | 122753 | 3002 | 3702896902362 | 96.79% |
| MY | 3002 | 34911 | 1564 | 911278073282 | 96.32% |
| MZ | 173 | 1903 | 139 | 69272047424 | 97.51% |
| NA | 192 | 1841 | 186 | 28788770870 | 99.92% |
| NC | 87 | 571 | 119 | 47597962552 | 99.83% |
| NE | 55 | 210 | 96 | 21725855270 | 99.46% |
| NF | 32 | 3 | 82 | 42943535 | 60.93% |
| NG | 1190 | 12930 | 673 | 604309604172 | 98.19% |
| NI | 162 | 1729 | 207 | 94841343293 | 98.39% |
| NL | 23019 | 215075 | 422581 | 8405990844244710 | 99.94% |
| NO | 3489 | 64061 | 2543 | 11059022723456 | 96.91% |
| NP | 465 | 2398 | 394 | 430199627621 | 94.17% |
| NR | 43 | 45 | 95 | 8650771503 | 89.84% |
| NU | 34 | 11 | 79 | 4354688041 | 99.55% |
| NZ | 2246 | 28830 | 1746 | 1348407444937 | 96.24% |
| OM | 306 | 4413 | 234 | 590870142516 | 96.00% |
| PA | 552 | 7054 | 424 | 392541009010 | 95.90% |
| PE | 1298 | 14659 | 910 | 1098453679923 | 96.21% |
| PF | 93 | 312 | 156 | 21847688289 | 99.13% |
| PG | 227 | 343 | 209 | 73152806734 | 91.91% |
| PH | 2368 | 26780 | 1511 | 1076478220238 | 97.30% |
| PK | 1487 | 23339 | 828 | 906971963651 | 98.02% |
| PL | 9204 | 83284 | 4814 | 28711973529361 | 96.99% |
| PM | 37 | 25 | 85 | 4371531053 | 99.32% |
| PN | 12 | 3 | 46 | 56706069 | 66.29% |
| PR | 722 | 4573 | 874 | 230390828704 | 98.47% |
| PS | 306 | 3304 | 285 | 983602191184 | 93.55% |
| PT | 2038 | 27052 | 1228 | 3342503742770 | 93.69% |
| PW | 47 | 36 | 86 | 8800516141 | 98.77% |
| PY | 436 | 5084 | 318 | 451319529618 | 97.56% |
| QA | 558 | 5166 | 342 | 564938112247 | 95.07% |
| RE | 222 | 2358 | 107 | 129602690716 | 88.71% |
| RO | 4115 | 28293 | 1992 | 5595565847151 | 95.91% |
| RS | 1429 | 9043 | 2037 | 1882955198965 | 97.68% |
| RU | 13619 | 181287 | 16608 | 54631880357563 | 91.71% |
| RW | 140 | 1262 | 129 | 1147145635884 | 99.92% |
| SA | 1673 | 48938 | 863 | 2772337525338 | 97.69% |
| SB | 54 | 65 | 108 | 17664527400 | 98.90% |
| SC | 1338 | 4898 | 2092 | 2326151313443 | 64.75% |
| SD | 113 | 7406 | 112 | 69323145270 | 97.60% |
| SE | 12289 | 122514 | 56596 | 30519295717737 | 79.92% |
| SG | 10916 | 84218 | 52555 | 134188776543588 | 98.75% |
| SH | 12 | 2 | 149 | 224147715 | 49.40% |
| SI | 1137 | 10309 | 726 | 2035320775760 | 96.48% |
| SJ | 12 | 2 | 44 | 39863314 | 80.98% |
| SK | 1353 | 11123 | 933 | 2937369379842 | 97.90% |
| SL | 130 | 352 | 114 | 26305318705 | 97.74% |
| SM | 70 | 174 | 108 | 163303937319 | 99.10% |
| SN | 113 | 1637 | 149 | 26764420935 | 98.52% |
| SO | 69 | 216 | 149 | 47836008000 | 97.79% |
| SR | 74 | 335 | 107 | 17416730677 | 99.35% |
| SS | 79 | 129 | 106 | 30432855854 | 99.53% |
| ST | 44 | 54 | 90 | 4372647724 | 99.45% |
| SV | 330 | 2786 | 201 | 215413572704 | 96.75% |
| SX | 56 | 119 | 82 | 30258709542 | 94.93% |
| SY | 286 | 5163 | 125 | 945271132214 | 99.68% |
| SZ | 66 | 232 | 105 | 34290763830 | 99.70% |
| TC | 57 | 57 | 87 | 1270039853 | 81.48% |
| TD | 80 | 126 | 108 | 13150802479 | 99.06% |
| TF | 6 | 0 | 41 | 39268354 | 52.13% |
| TG | 67 | 1398 | 110 | 26120199208 | 99.48% |
| TH | 2903 | 43350 | 1448 | 595729389359 | 95.94% |
| TJ | 162 | 405 | 163 | 640774263615 | 98.39% |
| TK | 27 | 15 | 88 | 4487070768 | 97.78% |
| TL | 85 | 116 | 106 | 43283855151 | 96.33% |
| TM | 63 | 119 | 108 | 68902669368 | 99.86% |
| TN | 192 | 30817 | 176 | 112324021825 | 99.82% |
| TO | 58 | 52 | 88 | 17240766250 | 99.88% |
| TR | 3816 | 68050 | 3058 | 23960082708332 | 92.55% |
| TT | 144 | 2214 | 152 | 1176961436997 | 70.56% |
| TV | 42 | 40 | 184 | 12240767784 | 84.10% |
| TW | 9290 | 160046 | 3099 | 11560012379801 | 98.39% |
| TZ | 458 | 4511 | 263 | 262690267220 | 98.81% |
| UA | 5154 | 34812 | 3180 | 11498991851091 | 94.39% |
| UG | 1101 | 5769 | 270 | 135753011261 | 94.44% |
| UM | 11 | 2 | 70 | 54084648 | 67.02% |
| US | 139113 | 5873755 | 471471 | 4838034201345951 | 99.80% |
| UY | 318 | 10103 | 188 | 177210359103 | 99.92% |
| UZ | 534 | 1644 | 271 | 1117365183943 | 97.62% |
| VA | 65 | 56 | 117 | 103294059822 | 99.89% |
| VC | 75 | 97 | 88 | 69185260328 | 99.85% |
| VE | 949 | 30433 | 657 | 2283453964761 | 99.45% |
| VG | 465 | 1095 | 295 | 306660942897 | 81.22% |
| VI | 117 | 549 | 160 | 30301726280 | 97.27% |
| VN | 2721 | 65540 | 1848 | 1891023339718 | 98.85% |
| VU | 72 | 82 | 297 | 51634556464 | 84.39% |
| WF | 25 | 16 | 91 | 8783414315 | 89.08% |
| WS | 62 | 91 | 94 | 21552576556 | 93.24% |
| XK | 204 | 668 | 75 | 107511807994 | 66.37% |
| YE | 108 | 951 | 132 | 241110040385 | 94.20% |
| YT | 86 | 133 | 75 | 223293481 | 52.66% |
| ZA | 5441 | 116541 | 2461 | 41016835198161 | 91.20% |
| ZM | 407 | 6492 | 220 | 52364873811 | 93.97% |
| ZW | 341 | 939 | 282 | 65168597867 | 98.65% |

<!-- GEOIP-STATISTICS:END -->
