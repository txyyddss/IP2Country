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

Last run: `2026-12-28T04:51:36Z`

Input rows: **51602094** · Published blocks: **2220857**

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
| IPINFO Lite CSV | fresh | 1507115 | 2332723 | 0 | 0 | 181968380 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 389281 | 0 | 0 | 0 | 6108431 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1693254 | 0 | 0 | 27299712 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 699455 | 1533741 | 0 | 0 | 17873040 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 180577 | 70152 | 0 | 0 | 3426594 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 306060 | 325883 | 0 | 8 | 29469644 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 306060 | 325883 | 0 | 8 | 13494796 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4303 | 2051 | 0 | 0 | 103202 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3861 | 0 | 0 | 0 | 82359 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 328284 | 0 | 0 | 0 | 538155 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 13508358 | 442978 | 0 | 502691 | 109411928 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 265601 | 71444 | 0 | 9 | 34968847 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4818048 | 0 | 0 | 0 | 65956491 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1530728 | 0 | 0 | 16475305 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803156 | 0 | 0 | 0 | 11124956 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 4109 | 1321 | 0 | 0 | 87198 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1752 | 578 | 0 | 0 | 36125 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 580209 | 501337 | 0 | 0 | 3417708 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 620845 | 3702257408 | 1599762 | 293421847207842436812546030166054273024 |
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
| AD | 224 | 304 | 187 | 43593865295 | 93.10% |
| AE | 3625 | 25775 | 2246 | 12950658701231 | 90.59% |
| AF | 233 | 880 | 485 | 120925209460 | 97.50% |
| AG | 146 | 359 | 140 | 6003182392 | 95.49% |
| AI | 49 | 45 | 101 | 5530797111 | 81.81% |
| AL | 622 | 1385 | 1273 | 2534369664654 | 94.70% |
| AM | 1243 | 2423 | 906 | 1293261041860 | 96.10% |
| AO | 1780 | 5115 | 291 | 151682962011 | 98.09% |
| AQ | 69 | 6 | 386 | 235817533 | 44.88% |
| AR | 3860 | 77049 | 2106 | 23618039974119 | 98.93% |
| AS | 42 | 28 | 323 | 8656536764 | 99.76% |
| AT | 4694 | 45014 | 3476 | 10282256121378 | 98.25% |
| AU | 13388 | 220450 | 73040 | 2314201056479439264 | 100.00% |
| AW | 50 | 450 | 98 | 11221943349 | 94.39% |
| AX | 66 | 120 | 131 | 69187814475 | 75.83% |
| AZ | 416 | 3064 | 945 | 1998360412811 | 97.36% |
| BA | 355 | 3269 | 233 | 863793704075 | 93.91% |
| BB | 197 | 508 | 114 | 69083614513 | 99.96% |
| BD | 2945 | 8349 | 2245 | 3604702217499 | 96.36% |
| BE | 8842 | 59511 | 2767 | 35220843175844 | 60.33% |
| BF | 134 | 1631 | 158 | 90614245430 | 99.82% |
| BG | 2564 | 16704 | 1460 | 5150586496030 | 96.14% |
| BH | 317 | 4984 | 306 | 401970969187 | 98.04% |
| BI | 64 | 168 | 104 | 26271430954 | 93.70% |
| BJ | 97 | 624 | 141 | 56219661873 | 97.18% |
| BL | 27 | 10 | 87 | 730940462 | 64.27% |
| BM | 322 | 500 | 115 | 43160519993 | 99.74% |
| BN | 116 | 878 | 125 | 25987856178 | 99.58% |
| BO | 399 | 4742 | 238 | 167837909348 | 98.21% |
| BQ | 40 | 103 | 78 | 21533836338 | 91.93% |
| BR | 11667 | 333125 | 34883 | 37245721941586 | 99.42% |
| BS | 143 | 665 | 179 | 17667399241 | 84.86% |
| BT | 124 | 225 | 161 | 60532586833 | 99.66% |
| BV | 0 | 0 | 6 | 17891330 | 34.33% |
| BW | 172 | 720 | 149 | 82795309100 | 97.76% |
| BY | 389 | 7412 | 445 | 700052470069 | 99.49% |
| BZ | 205 | 471 | 175 | 188424949323 | 89.68% |
| CA | 21410 | 284112 | 16283 | 6496641308690 | 95.72% |
| CC | 13 | 0 | 51 | 443434006 | 41.77% |
| CD | 261 | 944 | 195 | 150970499156 | 99.83% |
| CF | 57 | 40 | 105 | 418940971 | 47.91% |
| CG | 100 | 582 | 125 | 36743063344 | 97.36% |
| CH | 6851 | 98650 | 54981 | 15878799853059355140 | 99.98% |
| CI | 343 | 6835 | 183 | 194642326586 | 99.11% |
| CK | 42 | 41 | 87 | 8650114097 | 99.77% |
| CL | 2071 | 41535 | 1493 | 1419716820777 | 96.74% |
| CM | 197 | 2427 | 169 | 67772201039 | 98.26% |
| CN | 6973 | 1369582 | 14134 | 417985255421541 | 92.59% |
| CO | 3259 | 70384 | 1849 | 2028839698376 | 97.93% |
| CR | 692 | 9168 | 351 | 465668416607 | 97.28% |
| CU | 70 | 1017 | 128 | 26412302648 | 99.21% |
| CV | 81 | 240 | 113 | 13570755632 | 97.64% |
| CW | 142 | 725 | 104 | 62810260525 | 92.68% |
| CX | 13 | 0 | 78 | 444285988 | 41.83% |
| CY | 752 | 4138 | 691 | 6100634693817 | 94.96% |
| CZ | 3910 | 33809 | 6844 | 13326915167947 | 97.58% |
| DE | 39081 | 553722 | 76190 | 115747282560385 | 96.29% |
| DJ | 71 | 288 | 136 | 9429471025 | 96.03% |
| DK | 4313 | 50384 | 1861 | 8846374554225 | 95.47% |
| DM | 91 | 71 | 123 | 44084972846 | 73.30% |
| DO | 771 | 8167 | 728 | 962531630518 | 98.64% |
| DZ | 249 | 18716 | 251 | 49110701240 | 92.74% |
| EC | 1115 | 11311 | 704 | 1171281467216 | 98.87% |
| EE | 1232 | 6502 | 1539 | 2908926078880 | 93.88% |
| EG | 832 | 94849 | 391 | 17726535074495 | 100.00% |
| EH | 12 | 0 | 53 | 28001304 | 55.09% |
| ER | 46 | 29 | 104 | 469064491 | 55.21% |
| ES | 12417 | 139557 | 6718 | 26345506417123 | 97.36% |
| ET | 109 | 1482 | 143 | 1117101056834 | 99.99% |
| FI | 3986 | 59159 | 46668 | 6841183319078 | 97.24% |
| FJ | 110 | 590 | 132 | 43051535918 | 99.92% |
| FK | 47 | 26 | 81 | 194200616 | 48.38% |
| FM | 53 | 48 | 121 | 8653982541 | 81.56% |
| FO | 53 | 182 | 84 | 107836491052 | 99.76% |
| FR | 24019 | 325582 | 11468 | 68033175848312 | 98.27% |
| GA | 88 | 1557 | 109 | 35365297191 | 95.05% |
| GB | 40468 | 496995 | 35019 | 105748844425570 | 94.03% |
| GD | 118 | 128 | 114 | 82388995372 | 97.15% |
| GE | 525 | 5132 | 529 | 1793006540152 | 96.79% |
| GF | 201 | 388 | 123 | 22886326062 | 98.26% |
| GG | 165 | 259 | 96 | 111745878320 | 81.79% |
| GH | 401 | 8928 | 279 | 1232150134114 | 99.80% |
| GI | 161 | 326 | 107 | 163265365035 | 96.04% |
| GL | 98 | 143 | 178 | 43304984965 | 99.57% |
| GM | 82 | 1098 | 115 | 39408361514 | 99.04% |
| GN | 80 | 171 | 128 | 52158817578 | 96.14% |
| GP | 232 | 835 | 131 | 49748005950 | 75.88% |
| GQ | 61 | 94 | 171 | 9058491178 | 97.68% |
| GR | 1507 | 23153 | 874 | 2587649490158 | 96.78% |
| GS | 7 | 2 | 40 | 39923733 | 73.05% |
| GT | 739 | 2924 | 309 | 327625876905 | 99.44% |
| GU | 108 | 1008 | 202 | 34613716168 | 99.65% |
| GW | 61 | 44 | 108 | 8957828910 | 98.44% |
| GY | 77 | 288 | 117 | 34610694958 | 94.67% |
| HK | 13715 | 96205 | 8429 | 5277253390687 | 87.55% |
| HM | 1 | 2 | 2 | 33554432 | 46.67% |
| HN | 856 | 2012 | 296 | 404882003326 | 93.94% |
| HR | 975 | 9686 | 468 | 1556692004605 | 97.11% |
| HT | 71 | 623 | 151 | 26156290881 | 93.74% |
| HU | 2209 | 23359 | 1104 | 3247459014067 | 98.41% |
| ID | 7383 | 85269 | 5423 | 3858842246274 | 97.83% |
| IE | 7949 | 70187 | 8478 | 4869578359299 | 89.06% |
| IL | 2500 | 36279 | 1871 | 4295604742599 | 97.86% |
| IM | 270 | 489 | 226 | 365434243650 | 95.64% |
| IN | 13899 | 197957 | 15674 | 28945425704432 | 98.00% |
| IO | 35 | 14 | 79 | 4352836650 | 99.56% |
| IQ | 642 | 3343 | 923 | 3587245838684 | 96.20% |
| IR | 2012 | 42735 | 1027 | 17026540421699 | 98.40% |
| IS | 454 | 3643 | 483 | 1562916311245 | 97.27% |
| IT | 10371 | 227837 | 8805 | 47239260022557 | 98.85% |
| JE | 220 | 647 | 127 | 214992079152 | 96.42% |
| JM | 256 | 1132 | 150 | 1121797753934 | 99.97% |
| JO | 512 | 2766 | 230 | 1087163487324 | 98.90% |
| JP | 12597 | 782963 | 21728 | 53201684412115 | 88.23% |
| KE | 1244 | 25196 | 621 | 731893811785 | 98.23% |
| KG | 243 | 1189 | 223 | 528811316074 | 99.41% |
| KH | 590 | 1998 | 313 | 426016981595 | 81.38% |
| KI | 74 | 36 | 148 | 13220334416 | 98.62% |
| KM | 61 | 51 | 89 | 8940828454 | 98.49% |
| KN | 88 | 101 | 116 | 35512995128 | 55.51% |
| KP | 9 | 11 | 408 | 355729727 | 42.31% |
| KR | 4038 | 454556 | 2273 | 22759900238895 | 99.68% |
| KW | 428 | 7578 | 227 | 877697870015 | 99.69% |
| KY | 129 | 460 | 114 | 17547281714 | 99.79% |
| KZ | 1546 | 14032 | 1174 | 3206169916455 | 90.41% |
| LA | 146 | 398 | 159 | 120897617456 | 88.85% |
| LB | 395 | 2388 | 319 | 2981321457760 | 98.47% |
| LC | 113 | 168 | 105 | 78094552102 | 97.67% |
| LI | 268 | 450 | 222 | 395221915435 | 94.94% |
| LK | 290 | 2328 | 2213 | 76964463096 | 96.80% |
| LR | 88 | 443 | 118 | 26325868591 | 99.08% |
| LS | 72 | 507 | 99 | 26506921770 | 98.60% |
| LT | 1498 | 11591 | 1009 | 4182561170307 | 83.70% |
| LU | 1774 | 6613 | 3091 | 2226914367306 | 96.65% |
| LV | 1248 | 8131 | 729 | 2995424901944 | 67.09% |
| LY | 150 | 1927 | 117 | 99188920126 | 89.74% |
| MA | 361 | 48138 | 300 | 1166408261803 | 99.94% |
| MC | 262 | 280 | 124 | 141852038447 | 99.97% |
| MD | 888 | 4868 | 1034 | 5970133108179 | 71.17% |
| ME | 161 | 814 | 147 | 343714637109 | 99.99% |
| MF | 66 | 108 | 94 | 5125653549 | 94.39% |
| MG | 88 | 2308 | 126 | 22532903221 | 98.28% |
| MH | 49 | 104 | 90 | 4492588843 | 97.74% |
| MK | 261 | 2795 | 203 | 1134461154880 | 97.64% |
| ML | 77 | 388 | 97 | 22245244718 | 98.28% |
| MM | 464 | 1171 | 354 | 352809140096 | 97.90% |
| MN | 224 | 735 | 300 | 133557193587 | 99.88% |
| MO | 108 | 1493 | 691 | 38720619036 | 99.57% |
| MP | 23 | 7 | 80 | 4489162796 | 97.77% |
| MQ | 380 | 987 | 207 | 104513582118 | 90.06% |
| MR | 78 | 233 | 106 | 26272270890 | 99.17% |
| MS | 34 | 15 | 78 | 329925933 | 45.06% |
| MT | 300 | 2669 | 238 | 482692159030 | 94.91% |
| MU | 3121 | 23615 | 8377 | 4455111286196296 | 100.00% |
| MV | 113 | 404 | 141 | 17544965943 | 98.89% |
| MW | 113 | 2199 | 225 | 1241650154803 | 99.87% |
| MX | 4433 | 122757 | 2873 | 3702092119768 | 96.82% |
| MY | 3013 | 34918 | 1574 | 911276962897 | 96.33% |
| MZ | 178 | 1909 | 146 | 69272571456 | 97.51% |
| NA | 197 | 1847 | 193 | 28789294902 | 99.92% |
| NC | 87 | 571 | 119 | 47598011702 | 99.83% |
| NE | 61 | 217 | 103 | 21726379302 | 99.46% |
| NF | 32 | 3 | 82 | 42943535 | 60.93% |
| NG | 1198 | 12936 | 679 | 604310062668 | 98.19% |
| NI | 168 | 1736 | 213 | 94841867324 | 98.39% |
| NL | 23035 | 215073 | 422463 | 8406205053277926 | 99.94% |
| NO | 3428 | 64067 | 2550 | 11024663509376 | 97.06% |
| NP | 471 | 2405 | 401 | 426039402085 | 94.34% |
| NR | 49 | 52 | 102 | 8651295535 | 89.84% |
| NU | 34 | 11 | 79 | 4354688041 | 99.55% |
| NZ | 2260 | 28854 | 1723 | 1348139582889 | 96.25% |
| OM | 308 | 4419 | 241 | 590870601268 | 96.00% |
| PA | 555 | 7061 | 431 | 392541533042 | 95.90% |
| PE | 1307 | 14671 | 937 | 1098454956694 | 95.95% |
| PF | 93 | 312 | 156 | 21847688289 | 99.13% |
| PG | 232 | 349 | 216 | 73153330766 | 91.91% |
| PH | 2331 | 26785 | 1517 | 1071915407054 | 97.41% |
| PK | 1467 | 23344 | 834 | 906972426242 | 98.06% |
| PL | 9254 | 83301 | 4749 | 28711704389053 | 97.03% |
| PM | 37 | 25 | 85 | 4371531053 | 99.32% |
| PN | 12 | 3 | 47 | 190923797 | 47.81% |
| PR | 719 | 4572 | 884 | 230391811997 | 98.78% |
| PS | 309 | 3305 | 285 | 983602191184 | 93.55% |
| PT | 2039 | 27056 | 1198 | 3342470734373 | 93.76% |
| PW | 49 | 39 | 93 | 8801040173 | 98.76% |
| PY | 441 | 5090 | 334 | 451320082494 | 97.56% |
| QA | 564 | 5172 | 349 | 560643753970 | 95.34% |
| RE | 227 | 2360 | 107 | 129602690716 | 88.05% |
| RO | 4125 | 28314 | 1937 | 5603888692937 | 95.82% |
| RS | 1404 | 9051 | 2048 | 1882955729575 | 97.68% |
| RU | 13619 | 181298 | 16604 | 54584770459034 | 91.86% |
| RW | 149 | 1268 | 138 | 1147280377900 | 99.91% |
| SA | 1682 | 48942 | 868 | 2772337853018 | 97.69% |
| SB | 59 | 71 | 108 | 17664527400 | 98.90% |
| SC | 898 | 2624 | 2755 | 2330347993123 | 64.99% |
| SD | 118 | 7412 | 120 | 69323669558 | 97.60% |
| SE | 12251 | 122533 | 56284 | 30519295528693 | 79.91% |
| SG | 10903 | 84245 | 52485 | 134188289427110 | 98.75% |
| SH | 12 | 2 | 129 | 224543748 | 49.41% |
| SI | 1155 | 10314 | 733 | 2035321234512 | 96.75% |
| SJ | 12 | 2 | 44 | 39863314 | 80.95% |
| SK | 1363 | 11124 | 983 | 2937370692397 | 97.85% |
| SL | 135 | 358 | 122 | 26305842993 | 97.74% |
| SM | 75 | 180 | 116 | 163304461607 | 99.10% |
| SN | 117 | 1642 | 157 | 26764945223 | 98.52% |
| SO | 68 | 216 | 157 | 47836532288 | 99.47% |
| SR | 79 | 341 | 115 | 17417254965 | 99.35% |
| SS | 83 | 134 | 114 | 30433380142 | 99.53% |
| ST | 49 | 60 | 98 | 4373172012 | 99.44% |
| SV | 339 | 2793 | 209 | 215414096992 | 96.75% |
| SX | 56 | 128 | 82 | 30258709542 | 94.93% |
| SY | 290 | 5167 | 132 | 945271656501 | 99.68% |
| SZ | 73 | 239 | 112 | 34291287862 | 99.70% |
| TC | 57 | 57 | 86 | 1269908781 | 81.49% |
| TD | 86 | 132 | 116 | 13151326767 | 99.05% |
| TF | 6 | 0 | 41 | 39268354 | 52.13% |
| TG | 71 | 1403 | 119 | 26254941224 | 99.18% |
| TH | 2916 | 43358 | 1456 | 595864524398 | 95.99% |
| TJ | 167 | 411 | 171 | 640774787903 | 98.39% |
| TK | 27 | 15 | 88 | 4487070768 | 97.78% |
| TL | 91 | 123 | 114 | 43284379439 | 96.33% |
| TM | 68 | 125 | 116 | 68903193656 | 99.86% |
| TN | 191 | 30817 | 178 | 112324021827 | 99.82% |
| TO | 62 | 57 | 96 | 17241290538 | 99.88% |
| TR | 3832 | 68073 | 2985 | 23951179315052 | 92.64% |
| TT | 158 | 2232 | 160 | 1176961961285 | 70.56% |
| TV | 47 | 46 | 192 | 12241292072 | 84.10% |
| TW | 9290 | 160052 | 3075 | 11560012943272 | 98.39% |
| TZ | 588 | 4525 | 271 | 262690791508 | 98.81% |
| UA | 5097 | 34827 | 3204 | 11504761574995 | 94.35% |
| UG | 836 | 5772 | 278 | 131592785981 | 95.57% |
| UM | 11 | 2 | 70 | 54084648 | 67.02% |
| US | 138341 | 5874317 | 480427 | 4838112700470734 | 99.80% |
| UY | 327 | 10103 | 187 | 177210424637 | 99.92% |
| UZ | 539 | 1650 | 278 | 1083005969863 | 99.45% |
| VA | 64 | 56 | 117 | 103294059822 | 99.89% |
| VC | 77 | 103 | 96 | 69185784616 | 99.85% |
| VE | 946 | 30433 | 656 | 2283453964760 | 99.45% |
| VG | 435 | 1093 | 295 | 306660942897 | 83.21% |
| VI | 119 | 549 | 159 | 30301660744 | 97.28% |
| VN | 2727 | 65543 | 1860 | 1891023864002 | 98.86% |
| VU | 77 | 88 | 305 | 51635080752 | 84.39% |
| WF | 25 | 16 | 91 | 8783414315 | 89.08% |
| WS | 67 | 97 | 102 | 21553100844 | 93.24% |
| XK | 217 | 669 | 77 | 107511939066 | 66.37% |
| YE | 112 | 956 | 139 | 206750826305 | 99.88% |
| YT | 87 | 125 | 75 | 223293481 | 52.66% |
| ZA | 5471 | 116928 | 2321 | 41016836080977 | 91.20% |
| ZM | 404 | 6499 | 228 | 52365398099 | 93.97% |
| ZW | 272 | 954 | 282 | 65169124907 | 98.65% |

<!-- GEOIP-STATISTICS:END -->
