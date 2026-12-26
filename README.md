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

Last run: `2026-12-26T04:41:27Z`

Input rows: **51597003** · Published blocks: **2223578**

### Source availability

| Source | Status | IPv4 rows | IPv6 rows | Rejected | No country | Bytes | Details |
|---|---:|---:|---:|---:|---:|---:|---|
| DB-IP via sapics IPv4 | fresh | 602571 | 0 | 0 | 0 | 11167819 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv4.csv |
| DB-IP via sapics IPv6 | fresh | 0 | 791028 | 0 | 0 | 19913416 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv6.csv |
| DB-IP via tdulcet IPv4 | fresh | 602571 | 0 | 0 | 0 | 7676198 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false |
| DB-IP via tdulcet IPv6 | fresh | 0 | 791028 | 0 | 0 | 23768430 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false |
| GeoLite2 via sapics IPv4 | fresh | 577956 | 0 | 0 | 0 | 11433832 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv4.csv |
| GeoLite2 via sapics IPv6 | fresh | 0 | 500460 | 0 | 0 | 15919900 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv6.csv |
| GeoLite2 via tdulcet IPv4 | fresh | 579934 | 0 | 0 | 0 | 12144664 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false |
| GeoLite2 via tdulcet IPv6 | fresh | 0 | 500832 | 0 | 0 | 34557408 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false |
| Server-Country via sapics IPv4 | fresh | 416193 | 0 | 0 | 0 | 9090732 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv4.csv |
| Server-Country via sapics IPv6 | fresh | 0 | 497690 | 0 | 1 | 16410317 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv6.csv |
| Geo-Whois-ASN-Country IPv4 | fresh | 416193 | 0 | 0 | 0 | 6206194 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false |
| Geo-Whois-ASN-Country IPv6 | fresh | 0 | 497690 | 0 | 1 | 19348980 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false |
| User-Country IPv4 | fresh | 435450 | 0 | 0 | 0 | 9506252 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv4.csv |
| User-Country IPv6 | fresh | 0 | 591176 | 0 | 1 | 17666042 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv6.csv |
| IP to ASN Country IPv4 | fresh | 727764 | 0 | 0 | 1207 | 9695912 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false |
| IP to ASN Country IPv6 | fresh | 0 | 294886 | 0 | 109 | 8427511 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false |
| IPtoASN via sapics IPv4 CSV | fresh | 324531 | 0 | 0 | 0 | 7131731 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv4.csv |
| IPtoASN via sapics IPv6 CSV | fresh | 0 | 86617 | 0 | 0 | 3767191 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv6.csv |
| IPINFO via tdulcet IPv4 | fresh | 1148034 | 0 | 0 | 0 | 14439044 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false |
| IPINFO via tdulcet IPv6 | fresh | 0 | 2090866 | 0 | 0 | 58763574 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false |
| IPinfo via xream MMDB | fresh | 955329 | 2063526 | 0 | 17 | 18149674 | https://github.com/xream/geoip/releases/latest/download/ipinfo.country.mmdb |
| IPINFO Lite CSV | fresh | 1506957 | 2332789 | 0 | 0 | 181970532 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 389281 | 0 | 0 | 0 | 6108431 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1693254 | 0 | 0 | 27299712 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 698359 | 1507644 | 0 | 0 | 17655496 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 180576 | 70152 | 0 | 0 | 3426594 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 305763 | 325779 | 0 | 8 | 29451636 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 305763 | 325779 | 0 | 8 | 13486762 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4295 | 1801 | 0 | 0 | 99328 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3859 | 0 | 0 | 0 | 82287 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 328284 | 0 | 0 | 0 | 538155 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 13534255 | 442923 | 0 | 504354 | 109613646 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 265600 | 71444 | 0 | 9 | 34968742 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4815170 | 0 | 0 | 0 | 65928638 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1530688 | 0 | 0 | 16474474 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803156 | 0 | 0 | 0 | 11124956 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 4106 | 1658 | 0 | 0 | 92203 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1752 | 578 | 0 | 0 | 36125 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 580209 | 501337 | 0 | 0 | 3417708 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 620225 | 3702257408 | 1603103 | 293421847207842436812546030166054273024 |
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
| AD | 223 | 304 | 187 | 43593865295 | 93.10% |
| AE | 3633 | 25773 | 2245 | 12946363733935 | 90.60% |
| AF | 232 | 880 | 484 | 120925209204 | 97.50% |
| AG | 145 | 359 | 140 | 6003182392 | 95.49% |
| AI | 49 | 45 | 101 | 5530797111 | 81.81% |
| AL | 622 | 1385 | 1272 | 2534369664398 | 94.71% |
| AM | 1249 | 2423 | 905 | 1293261041604 | 96.10% |
| AO | 1867 | 5115 | 289 | 147387994459 | 98.76% |
| AQ | 69 | 6 | 386 | 235817533 | 44.88% |
| AR | 3859 | 77049 | 2105 | 23618039908583 | 98.93% |
| AS | 42 | 28 | 323 | 8656536764 | 99.76% |
| AT | 4693 | 45014 | 3487 | 10277961039393 | 98.27% |
| AU | 13381 | 220450 | 73034 | 2314201060774406304 | 100.00% |
| AW | 50 | 450 | 98 | 11221943349 | 94.39% |
| AX | 66 | 120 | 131 | 69187814475 | 75.83% |
| AZ | 415 | 3064 | 944 | 1998360412555 | 97.36% |
| BA | 354 | 3269 | 232 | 829433965707 | 95.31% |
| BB | 196 | 508 | 114 | 69083614513 | 99.96% |
| BD | 2983 | 8351 | 2242 | 3600340075803 | 96.39% |
| BE | 8843 | 59511 | 2760 | 35216548290982 | 60.33% |
| BF | 133 | 1631 | 158 | 90614245430 | 99.82% |
| BG | 2537 | 16702 | 1460 | 5150586496030 | 96.13% |
| BH | 316 | 4984 | 264 | 401970969171 | 98.04% |
| BI | 63 | 168 | 104 | 26271430954 | 93.70% |
| BJ | 96 | 624 | 139 | 56219660849 | 97.18% |
| BL | 27 | 10 | 87 | 730940462 | 64.27% |
| BM | 322 | 500 | 115 | 43160519993 | 99.74% |
| BN | 115 | 878 | 126 | 25987856178 | 99.58% |
| BO | 398 | 4742 | 247 | 167837815992 | 98.21% |
| BQ | 40 | 103 | 78 | 21533836338 | 91.93% |
| BR | 11659 | 333101 | 34881 | 37245721679444 | 99.42% |
| BS | 142 | 665 | 179 | 17667399241 | 84.86% |
| BT | 123 | 225 | 161 | 60532586833 | 99.66% |
| BV | 0 | 0 | 6 | 17891330 | 34.33% |
| BW | 171 | 720 | 149 | 82795309100 | 97.76% |
| BY | 389 | 7412 | 445 | 700052470069 | 99.49% |
| BZ | 204 | 471 | 175 | 188424949323 | 89.68% |
| CA | 21348 | 284112 | 16702 | 6496339405895 | 95.72% |
| CC | 13 | 0 | 51 | 443434006 | 41.77% |
| CD | 260 | 944 | 195 | 150970499156 | 99.83% |
| CF | 56 | 40 | 104 | 418940715 | 47.91% |
| CG | 99 | 582 | 125 | 36743063344 | 97.36% |
| CH | 6843 | 98652 | 54983 | 15878799848764387847 | 99.98% |
| CI | 342 | 6835 | 183 | 194642326586 | 99.11% |
| CK | 42 | 41 | 87 | 8650114097 | 99.77% |
| CL | 2070 | 41535 | 1379 | 1419718065705 | 96.74% |
| CM | 196 | 2427 | 168 | 67772200783 | 98.26% |
| CN | 6970 | 1369583 | 13919 | 417985254552937 | 92.59% |
| CO | 3251 | 70384 | 1882 | 2028840550326 | 97.93% |
| CR | 691 | 9168 | 349 | 465668415583 | 97.28% |
| CU | 70 | 1017 | 128 | 26412302648 | 99.21% |
| CV | 80 | 240 | 112 | 13570755376 | 97.64% |
| CW | 142 | 725 | 104 | 62810260525 | 92.68% |
| CX | 13 | 0 | 78 | 444285988 | 41.83% |
| CY | 744 | 4137 | 691 | 6100634693817 | 94.96% |
| CZ | 3908 | 33808 | 6835 | 13322620233417 | 97.60% |
| DE | 38945 | 553724 | 76106 | 115742987527688 | 96.29% |
| DJ | 70 | 288 | 136 | 9429471025 | 96.03% |
| DK | 4299 | 50384 | 1903 | 8842079685264 | 95.50% |
| DM | 90 | 71 | 123 | 44084972846 | 73.30% |
| DO | 760 | 8167 | 728 | 962531630518 | 98.64% |
| DZ | 248 | 18716 | 250 | 49110700984 | 92.74% |
| EC | 1114 | 11311 | 703 | 1171281336144 | 98.87% |
| EE | 1232 | 6502 | 1537 | 2908926046086 | 93.88% |
| EG | 831 | 94849 | 391 | 17726535074495 | 100.00% |
| EH | 12 | 0 | 53 | 28001304 | 55.09% |
| ER | 45 | 29 | 175 | 469064491 | 55.21% |
| ES | 12369 | 139554 | 6746 | 26341211384340 | 97.37% |
| ET | 108 | 1482 | 143 | 1117101056834 | 99.99% |
| FI | 3977 | 59152 | 46665 | 6841183319078 | 97.24% |
| FJ | 109 | 590 | 132 | 43051535918 | 99.92% |
| FK | 47 | 26 | 81 | 194200616 | 48.38% |
| FM | 53 | 48 | 121 | 8653982541 | 81.56% |
| FO | 53 | 182 | 84 | 107836491052 | 99.76% |
| FR | 24030 | 325565 | 11627 | 68028881574444 | 98.28% |
| GA | 87 | 1557 | 110 | 35365280807 | 95.05% |
| GB | 40413 | 497014 | 36953 | 105873387761070 | 94.00% |
| GD | 118 | 128 | 114 | 82388995372 | 97.96% |
| GE | 524 | 5132 | 527 | 1793006539128 | 96.79% |
| GF | 191 | 398 | 115 | 22886129710 | 98.26% |
| GG | 168 | 258 | 96 | 111745878320 | 81.79% |
| GH | 401 | 8928 | 279 | 1232150134114 | 99.80% |
| GI | 161 | 326 | 107 | 163265365035 | 96.04% |
| GL | 98 | 143 | 176 | 43304956033 | 99.57% |
| GM | 81 | 1098 | 115 | 39408361514 | 99.04% |
| GN | 80 | 171 | 126 | 52158816554 | 96.14% |
| GP | 233 | 833 | 130 | 49747530813 | 75.88% |
| GQ | 60 | 94 | 171 | 9058491178 | 97.68% |
| GR | 1509 | 23153 | 874 | 2587649490158 | 96.78% |
| GS | 7 | 2 | 40 | 39923733 | 73.05% |
| GT | 738 | 2924 | 308 | 327625876649 | 99.42% |
| GU | 108 | 1008 | 131 | 34613716168 | 99.65% |
| GW | 61 | 44 | 108 | 8957828910 | 98.44% |
| GY | 77 | 288 | 117 | 34610694958 | 94.67% |
| HK | 13734 | 96243 | 8327 | 5277236482399 | 87.54% |
| HM | 1 | 2 | 2 | 33554432 | 46.67% |
| HN | 856 | 2012 | 367 | 404882003326 | 93.94% |
| HR | 974 | 9685 | 468 | 1556692004605 | 97.11% |
| HT | 71 | 623 | 149 | 26156289857 | 93.74% |
| HU | 2206 | 23360 | 1106 | 3243164112310 | 98.47% |
| ID | 7097 | 81228 | 5424 | 3858842246275 | 97.83% |
| IE | 7954 | 70187 | 8620 | 4865317011981 | 89.09% |
| IL | 2500 | 36279 | 1877 | 4295604735543 | 97.86% |
| IM | 270 | 489 | 226 | 365434243650 | 95.64% |
| IN | 13893 | 197952 | 15744 | 28945425704432 | 98.00% |
| IO | 35 | 14 | 79 | 4352836650 | 99.56% |
| IQ | 642 | 3343 | 922 | 3587245887826 | 96.20% |
| IR | 2010 | 42734 | 1027 | 17026540421699 | 98.40% |
| IS | 454 | 3643 | 483 | 1562916311245 | 97.27% |
| IT | 10374 | 227837 | 8899 | 47200605317189 | 98.88% |
| JE | 224 | 648 | 127 | 214992079152 | 96.42% |
| JM | 253 | 1132 | 150 | 1121797753934 | 99.97% |
| JO | 512 | 2766 | 230 | 1087163487324 | 98.90% |
| JP | 12558 | 782943 | 21744 | 53197391492824 | 88.23% |
| KE | 1244 | 25196 | 621 | 731893811785 | 98.23% |
| KG | 243 | 1189 | 221 | 528811315050 | 99.41% |
| KH | 589 | 1998 | 312 | 426016981339 | 81.38% |
| KI | 74 | 36 | 148 | 13220334416 | 98.62% |
| KM | 60 | 51 | 89 | 8940828454 | 98.49% |
| KN | 88 | 101 | 116 | 35512995128 | 55.51% |
| KP | 9 | 11 | 408 | 355729727 | 42.31% |
| KR | 4043 | 454556 | 2273 | 22759900238895 | 99.68% |
| KW | 428 | 7578 | 225 | 877697868991 | 99.69% |
| KY | 129 | 460 | 114 | 17547281714 | 99.79% |
| KZ | 1546 | 14032 | 1174 | 3206169916455 | 90.41% |
| LA | 146 | 398 | 157 | 120897616432 | 88.85% |
| LB | 394 | 2388 | 317 | 2981321456736 | 98.47% |
| LC | 108 | 168 | 105 | 78094552102 | 97.67% |
| LI | 265 | 448 | 222 | 395221915435 | 94.94% |
| LK | 290 | 2328 | 2213 | 76964463096 | 96.80% |
| LR | 88 | 443 | 118 | 26325868591 | 99.08% |
| LS | 72 | 507 | 99 | 26506921770 | 98.60% |
| LT | 1501 | 11593 | 1008 | 4182561166306 | 83.70% |
| LU | 1780 | 6613 | 3138 | 2226914367306 | 96.62% |
| LV | 1249 | 8135 | 729 | 2995424901944 | 67.09% |
| LY | 150 | 1927 | 117 | 99188920126 | 89.74% |
| MA | 361 | 48138 | 300 | 1166408261803 | 99.94% |
| MC | 262 | 280 | 124 | 141852038447 | 99.97% |
| MD | 889 | 4868 | 1034 | 5970133108179 | 71.17% |
| ME | 161 | 814 | 147 | 343714637109 | 99.99% |
| MF | 66 | 108 | 97 | 5125702957 | 94.39% |
| MG | 88 | 2308 | 126 | 22532903221 | 98.28% |
| MH | 49 | 104 | 90 | 4492588843 | 97.74% |
| MK | 261 | 2795 | 203 | 1134461154880 | 97.64% |
| ML | 77 | 388 | 97 | 22245244718 | 98.28% |
| MM | 464 | 1171 | 354 | 352809140096 | 97.90% |
| MN | 224 | 735 | 298 | 133557192563 | 99.88% |
| MO | 108 | 1493 | 691 | 38720619036 | 99.57% |
| MP | 23 | 7 | 80 | 4489162796 | 97.77% |
| MQ | 378 | 994 | 210 | 104513516582 | 90.06% |
| MR | 78 | 233 | 106 | 26272270890 | 99.17% |
| MS | 34 | 15 | 78 | 329925933 | 45.06% |
| MT | 300 | 2669 | 238 | 482692159030 | 94.91% |
| MU | 3081 | 23621 | 8368 | 4455119876130888 | 100.00% |
| MV | 113 | 404 | 141 | 17544965943 | 98.89% |
| MW | 113 | 2199 | 223 | 1241650153779 | 99.87% |
| MX | 4436 | 122755 | 2871 | 3702091988695 | 96.82% |
| MY | 3019 | 34918 | 1574 | 911276962897 | 96.33% |
| MZ | 178 | 1909 | 146 | 69272571456 | 97.51% |
| NA | 197 | 1847 | 193 | 28789294902 | 99.92% |
| NC | 87 | 571 | 119 | 47598011702 | 99.83% |
| NE | 61 | 217 | 101 | 21726378278 | 99.46% |
| NF | 32 | 3 | 82 | 42943535 | 60.93% |
| NG | 1198 | 12936 | 679 | 604310062668 | 98.19% |
| NI | 168 | 1736 | 213 | 94841867324 | 98.39% |
| NL | 23075 | 215095 | 422600 | 8406235151840771 | 99.95% |
| NO | 3431 | 64067 | 2453 | 11020368541824 | 97.08% |
| NP | 468 | 2399 | 400 | 426039336549 | 94.34% |
| NR | 49 | 52 | 102 | 8651295535 | 89.84% |
| NU | 34 | 11 | 79 | 4354688041 | 99.55% |
| NZ | 2260 | 28854 | 1721 | 1348139581865 | 96.25% |
| OM | 308 | 4419 | 237 | 586575632692 | 96.34% |
| PA | 555 | 7061 | 500 | 392541532018 | 95.90% |
| PE | 1308 | 14671 | 936 | 1098454825622 | 95.95% |
| PF | 93 | 312 | 156 | 21847688289 | 99.13% |
| PG | 232 | 349 | 216 | 73153330766 | 91.91% |
| PH | 2336 | 26783 | 1518 | 1072183842510 | 97.39% |
| PK | 1485 | 23339 | 833 | 906972360706 | 98.06% |
| PL | 9253 | 83295 | 4763 | 28711704401246 | 97.03% |
| PM | 37 | 25 | 85 | 4371531053 | 99.32% |
| PN | 12 | 3 | 47 | 190923797 | 47.81% |
| PR | 719 | 4572 | 882 | 230390828959 | 98.78% |
| PS | 309 | 3305 | 283 | 983602190160 | 93.55% |
| PT | 2040 | 27056 | 1280 | 3338175832617 | 93.82% |
| PW | 49 | 39 | 93 | 8801040173 | 98.76% |
| PY | 441 | 5090 | 332 | 451320081470 | 97.56% |
| QA | 591 | 5172 | 346 | 560643752944 | 95.34% |
| RE | 233 | 2354 | 107 | 129602739863 | 88.05% |
| RO | 4125 | 28320 | 2057 | 5603888692936 | 95.82% |
| RS | 1392 | 9051 | 2049 | 1917315467943 | 96.65% |
| RU | 13629 | 181297 | 16606 | 54546266682780 | 91.88% |
| RW | 149 | 1268 | 138 | 1147280377900 | 99.91% |
| SA | 1683 | 48942 | 870 | 2772337848925 | 97.69% |
| SB | 59 | 71 | 108 | 17664527400 | 98.90% |
| SC | 890 | 2616 | 2755 | 2330347993123 | 64.99% |
| SD | 118 | 7412 | 120 | 69323669558 | 97.60% |
| SE | 12261 | 122538 | 56331 | 30515000545027 | 79.92% |
| SG | 10846 | 88295 | 52549 | 134188289623720 | 98.75% |
| SH | 12 | 2 | 129 | 224543748 | 49.41% |
| SI | 1160 | 10314 | 733 | 2035321234512 | 96.75% |
| SJ | 12 | 2 | 44 | 39863314 | 80.95% |
| SK | 1363 | 11124 | 983 | 2937370692397 | 97.85% |
| SL | 135 | 358 | 122 | 26305842993 | 97.74% |
| SM | 75 | 180 | 116 | 163304461607 | 99.10% |
| SN | 117 | 1642 | 157 | 26764945223 | 98.52% |
| SO | 68 | 216 | 155 | 47836531264 | 99.47% |
| SR | 79 | 341 | 115 | 17417254965 | 99.35% |
| SS | 83 | 134 | 114 | 30433380142 | 99.53% |
| ST | 49 | 60 | 98 | 4373172012 | 99.44% |
| SV | 338 | 2793 | 207 | 215414095968 | 96.75% |
| SX | 56 | 128 | 82 | 30258709542 | 94.93% |
| SY | 290 | 5167 | 132 | 945271656501 | 99.68% |
| SZ | 72 | 239 | 112 | 34291287862 | 99.70% |
| TC | 57 | 57 | 86 | 1269908781 | 81.49% |
| TD | 85 | 132 | 113 | 13151325487 | 99.05% |
| TF | 6 | 0 | 41 | 39268354 | 52.13% |
| TG | 71 | 1403 | 119 | 26254941224 | 99.18% |
| TH | 2918 | 43357 | 1394 | 595864524398 | 95.99% |
| TJ | 167 | 411 | 169 | 640774786879 | 98.39% |
| TK | 27 | 15 | 88 | 4487070768 | 97.78% |
| TL | 91 | 123 | 114 | 43284379439 | 96.33% |
| TM | 68 | 125 | 116 | 68903193656 | 99.86% |
| TN | 191 | 30817 | 178 | 112324021827 | 99.82% |
| TO | 62 | 57 | 96 | 17241290538 | 99.88% |
| TR | 3826 | 68074 | 2994 | 23946884347758 | 92.64% |
| TT | 158 | 2232 | 160 | 1176961961285 | 70.56% |
| TV | 47 | 46 | 192 | 12241292072 | 84.10% |
| TW | 9283 | 160051 | 3071 | 11560012942505 | 98.39% |
| TZ | 588 | 4525 | 271 | 262690791508 | 98.81% |
| UA | 5091 | 34828 | 3161 | 11491692171866 | 94.40% |
| UG | 791 | 5772 | 278 | 131592785981 | 95.57% |
| UM | 11 | 2 | 70 | 54084648 | 67.02% |
| US | 138377 | 5874304 | 481090 | 4838121383472334 | 99.80% |
| UY | 327 | 10103 | 184 | 177210292541 | 99.92% |
| UZ | 539 | 1650 | 349 | 1083005969863 | 99.45% |
| VA | 64 | 56 | 117 | 103294059822 | 99.89% |
| VC | 77 | 103 | 96 | 69185784616 | 99.85% |
| VE | 946 | 30433 | 655 | 2283453833688 | 99.45% |
| VG | 427 | 1093 | 295 | 306660942897 | 83.21% |
| VI | 119 | 549 | 159 | 30301660744 | 97.28% |
| VN | 2727 | 65543 | 1859 | 1891023864001 | 98.86% |
| VU | 77 | 88 | 305 | 51635080752 | 84.39% |
| WF | 25 | 16 | 91 | 8783414315 | 89.08% |
| WS | 67 | 97 | 102 | 21553100844 | 93.24% |
| XK | 218 | 669 | 77 | 107511939066 | 66.37% |
| YE | 112 | 956 | 139 | 206750826305 | 99.88% |
| YT | 89 | 131 | 75 | 223293481 | 52.66% |
| ZA | 5474 | 116922 | 2179 | 41012541113681 | 91.20% |
| ZM | 404 | 6499 | 228 | 52365398099 | 93.97% |
| ZW | 272 | 954 | 280 | 65169123883 | 98.65% |

<!-- GEOIP-STATISTICS:END -->
