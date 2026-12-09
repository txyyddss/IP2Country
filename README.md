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

Last run: `2026-12-09T09:41:46Z`

Input rows: **38038052** · Published blocks: **2240923**

### Source availability

| Source | Status | IPv4 rows | IPv6 rows | Rejected | No country | Bytes | Details |
|---|---:|---:|---:|---:|---:|---:|---|
| DB-IP via sapics IPv4 | fresh | 602571 | 0 | 0 | 0 | 11167819 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv4.csv |
| DB-IP via sapics IPv6 | fresh | 0 | 791028 | 0 | 0 | 19913416 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv6.csv |
| DB-IP via tdulcet IPv4 | fresh | 602571 | 0 | 0 | 0 | 7676198 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false |
| DB-IP via tdulcet IPv6 | fresh | 0 | 791028 | 0 | 0 | 23768430 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false |
| GeoLite2 via sapics IPv4 | fresh | 573199 | 0 | 0 | 0 | 11317509 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv4.csv |
| GeoLite2 via sapics IPv6 | fresh | 0 | 506966 | 0 | 0 | 15594536 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv6.csv |
| GeoLite2 via tdulcet IPv4 | fresh | 574160 | 0 | 0 | 0 | 12023884 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false |
| GeoLite2 via tdulcet IPv6 | fresh | 0 | 492984 | 0 | 0 | 34015896 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false |
| Server-Country via sapics IPv4 | fresh | 411450 | 0 | 0 | 0 | 8958486 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv4.csv |
| Server-Country via sapics IPv6 | fresh | 0 | 485901 | 0 | 1 | 15937968 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv6.csv |
| Geo-Whois-ASN-Country IPv4 | fresh | 412265 | 0 | 0 | 0 | 6136633 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false |
| Geo-Whois-ASN-Country IPv6 | fresh | 0 | 527730 | 0 | 1 | 21645093 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false |
| User-Country IPv4 | fresh | 430547 | 0 | 0 | 0 | 9371495 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv4.csv |
| User-Country IPv6 | fresh | 0 | 579192 | 0 | 1 | 17187224 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv6.csv |
| IP to ASN Country IPv4 | fresh | 723572 | 0 | 0 | 1487 | 9631726 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false |
| IP to ASN Country IPv6 | fresh | 0 | 288172 | 0 | 116 | 8266337 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false |
| IPtoASN via sapics IPv4 CSV | fresh | 321327 | 0 | 0 | 0 | 7039331 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv4.csv |
| IPtoASN via sapics IPv6 CSV | fresh | 0 | 84215 | 0 | 0 | 3672965 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv6.csv |
| IPINFO via tdulcet IPv4 | fresh | 1174698 | 0 | 0 | 0 | 14557730 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false |
| IPINFO via tdulcet IPv6 | fresh | 0 | 1755238 | 0 | 0 | 42674361 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false |
| IPinfo via xream MMDB | fresh | 955329 | 2063526 | 0 | 17 | 18149674 | https://github.com/xream/geoip/releases/latest/download/ipinfo.country.mmdb |
| IPINFO Lite CSV | fresh | 1533279 | 1998423 | 0 | 0 | 168294124 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 379075 | 0 | 0 | 0 | 5961290 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1687156 | 0 | 0 | 27157503 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 593305 | 1388555 | 0 | 0 | 15862488 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 179639 | 70015 | 0 | 0 | 3415890 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 303363 | 359420 | 0 | 8 | 31172724 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 303363 | 359420 | 0 | 8 | 14391728 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4316 | 1778 | 0 | 0 | 99249 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3859 | 0 | 0 | 0 | 81885 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 327987 | 0 | 0 | 0 | 537802 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 821611 | 438217 | 0 | 413243 | 18718844 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 262993 | 71297 | 0 | 9 | 34682752 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4957269 | 0 | 0 | 0 | 66550081 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1380534 | 0 | 0 | 11707152 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803015 | 0 | 0 | 0 | 11123858 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 4144 | 1287 | 0 | 0 | 87251 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1751 | 577 | 0 | 0 | 36096 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 575444 | 507824 | 0 | 0 | 3432868 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 597525 | 3702257408 | 1643148 | 293421847207842436812546030166054273024 |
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
| AD | 223 | 305 | 179 | 43594960967 | 93.10% |
| AE | 2855 | 25667 | 2162 | 12830433511931 | 90.70% |
| AF | 231 | 880 | 471 | 120925272430 | 97.50% |
| AG | 187 | 317 | 192 | 40361968695 | 65.29% |
| AI | 49 | 46 | 100 | 5530797110 | 81.81% |
| AL | 566 | 1400 | 1240 | 2504550178457 | 95.03% |
| AM | 431 | 2403 | 525 | 1344817424590 | 95.03% |
| AO | 585 | 5126 | 389 | 147251742808 | 98.81% |
| AQ | 65 | 6 | 334 | 168102458 | 42.73% |
| AR | 3772 | 77029 | 2073 | 23588009342324 | 98.95% |
| AS | 47 | 29 | 329 | 8656536770 | 99.76% |
| AT | 4663 | 45382 | 4080 | 10574275014292 | 97.28% |
| AU | 13430 | 220414 | 72467 | 2314324932801677155 | 100.00% |
| AW | 49 | 449 | 96 | 11221943347 | 94.38% |
| AX | 68 | 119 | 134 | 69187880013 | 74.79% |
| AZ | 400 | 3066 | 352 | 1964017449076 | 97.66% |
| BA | 318 | 3265 | 223 | 829438195051 | 95.31% |
| BB | 190 | 508 | 105 | 69083678254 | 99.96% |
| BD | 2656 | 8283 | 2231 | 3591766468579 | 96.43% |
| BE | 8833 | 59491 | 2685 | 35225081134194 | 60.30% |
| BF | 131 | 1630 | 149 | 90614307637 | 99.82% |
| BG | 2374 | 16691 | 1376 | 5116243552070 | 96.31% |
| BH | 318 | 4984 | 255 | 401970983762 | 98.03% |
| BI | 65 | 168 | 108 | 26271298089 | 93.69% |
| BJ | 95 | 624 | 130 | 56219723056 | 97.18% |
| BL | 25 | 10 | 87 | 731005997 | 64.21% |
| BM | 300 | 500 | 116 | 43160601912 | 99.74% |
| BN | 113 | 877 | 179 | 25987805236 | 99.58% |
| BO | 320 | 4742 | 228 | 167838955617 | 98.21% |
| BQ | 41 | 103 | 77 | 21533836337 | 91.93% |
| BR | 11397 | 333730 | 34585 | 37189220395620 | 99.43% |
| BS | 141 | 633 | 172 | 17667298896 | 84.86% |
| BT | 125 | 226 | 152 | 60532666959 | 99.74% |
| BV | 0 | 0 | 12 | 18087941 | 34.37% |
| BW | 214 | 719 | 129 | 82795331888 | 97.76% |
| BY | 385 | 7409 | 431 | 700065052968 | 99.49% |
| BZ | 229 | 469 | 166 | 188424881994 | 89.68% |
| CA | 20273 | 284118 | 21802 | 6418020494267 | 96.09% |
| CC | 13 | 0 | 51 | 443499541 | 41.69% |
| CD | 259 | 942 | 193 | 150970447701 | 99.83% |
| CF | 55 | 40 | 96 | 419004457 | 60.43% |
| CG | 78 | 582 | 118 | 36743127087 | 97.50% |
| CH | 7071 | 98944 | 55529 | 15878800123400329299 | 99.98% |
| CI | 343 | 6838 | 174 | 194642455351 | 99.05% |
| CK | 42 | 41 | 85 | 8650114095 | 99.77% |
| CL | 2064 | 41378 | 1401 | 1411144037136 | 96.91% |
| CM | 198 | 2426 | 157 | 67772197453 | 98.26% |
| CN | 7008 | 1348063 | 13305 | 294839960481311 | 99.94% |
| CO | 3172 | 70363 | 1801 | 2011688924103 | 98.05% |
| CR | 612 | 9164 | 332 | 461373511258 | 97.40% |
| CU | 70 | 1018 | 128 | 26412302648 | 99.21% |
| CV | 83 | 241 | 105 | 13570819119 | 97.64% |
| CW | 138 | 720 | 104 | 62810326060 | 92.68% |
| CX | 13 | 0 | 77 | 444285987 | 41.76% |
| CY | 703 | 4143 | 691 | 6040508931702 | 95.37% |
| CZ | 3763 | 33848 | 7214 | 13292559855742 | 97.67% |
| DE | 37851 | 552476 | 81951 | 115286222678860 | 96.17% |
| DJ | 71 | 286 | 127 | 9446179888 | 95.94% |
| DK | 3638 | 50162 | 1935 | 9602377286997 | 93.14% |
| DM | 71 | 71 | 116 | 44085036589 | 73.30% |
| DO | 733 | 8166 | 629 | 941073699751 | 99.14% |
| DZ | 235 | 18717 | 233 | 48043248302 | 93.26% |
| EC | 1107 | 11304 | 620 | 1171298307402 | 98.85% |
| EE | 1297 | 6515 | 1583 | 2839659292386 | 94.63% |
| EG | 818 | 94828 | 304 | 17726569085080 | 100.00% |
| EH | 11 | 0 | 52 | 28001303 | 51.30% |
| ER | 47 | 29 | 96 | 469062698 | 54.98% |
| ES | 11188 | 139585 | 6830 | 26168347467695 | 97.27% |
| ET | 106 | 1484 | 126 | 1117101120055 | 99.99% |
| FI | 3892 | 58985 | 46534 | 6806286810482 | 97.48% |
| FJ | 112 | 590 | 124 | 43051599660 | 99.92% |
| FK | 46 | 26 | 82 | 194331687 | 48.19% |
| FM | 54 | 48 | 111 | 8653980731 | 79.90% |
| FO | 53 | 182 | 84 | 107836556587 | 99.76% |
| FR | 24770 | 325694 | 17370 | 67827013722840 | 98.38% |
| GA | 89 | 1557 | 101 | 35365295398 | 94.85% |
| GB | 39781 | 498564 | 43135 | 106299953704352 | 92.66% |
| GD | 101 | 128 | 106 | 82388993579 | 97.15% |
| GE | 494 | 5130 | 363 | 1827382986871 | 96.26% |
| GF | 320 | 299 | 79 | 22882037799 | 97.63% |
| GG | 118 | 265 | 94 | 111745942830 | 81.79% |
| GH | 362 | 8926 | 264 | 1232166940770 | 99.80% |
| GI | 156 | 330 | 108 | 197625168938 | 90.93% |
| GL | 98 | 143 | 173 | 43305116027 | 99.57% |
| GM | 83 | 1099 | 109 | 39425398057 | 99.04% |
| GN | 83 | 172 | 116 | 52158813225 | 96.14% |
| GP | 229 | 864 | 104 | 54037615670 | 73.82% |
| GQ | 63 | 94 | 91 | 9058489385 | 97.67% |
| GR | 1538 | 23164 | 785 | 2583628331423 | 96.88% |
| GS | 7 | 2 | 39 | 39923732 | 72.17% |
| GT | 729 | 2906 | 388 | 327625935987 | 99.42% |
| GU | 107 | 1008 | 202 | 34613716168 | 99.64% |
| GW | 61 | 42 | 98 | 8957695021 | 98.43% |
| GY | 60 | 288 | 108 | 30315791404 | 99.58% |
| HK | 12974 | 96477 | 7754 | 5318070818297 | 86.52% |
| HM | 1 | 2 | 4 | 33619969 | 46.65% |
| HN | 843 | 1996 | 282 | 404881902778 | 93.94% |
| HR | 818 | 9688 | 464 | 1591022512373 | 96.41% |
| HT | 73 | 624 | 139 | 26156287551 | 93.74% |
| HU | 2002 | 23372 | 1182 | 3208552928853 | 98.67% |
| ID | 7008 | 79307 | 5388 | 3839562627590 | 98.02% |
| IE | 7694 | 70257 | 9018 | 5046496898598 | 88.40% |
| IL | 2477 | 36391 | 1992 | 4299890368401 | 97.84% |
| IM | 410 | 491 | 223 | 365434111552 | 95.64% |
| IN | 13412 | 197544 | 16155 | 29263379642248 | 97.58% |
| IO | 36 | 14 | 78 | 4352967719 | 99.56% |
| IQ | 627 | 3344 | 888 | 3552888195137 | 96.20% |
| IR | 1962 | 42744 | 1019 | 16992180748858 | 98.43% |
| IS | 336 | 3640 | 466 | 1562920503235 | 97.27% |
| IT | 10107 | 227396 | 9044 | 47049810182133 | 99.01% |
| JE | 168 | 642 | 120 | 219287176496 | 95.83% |
| JM | 270 | 1132 | 146 | 1121797654106 | 99.97% |
| JO | 438 | 2700 | 259 | 1121540066143 | 97.91% |
| JP | 12211 | 782319 | 12852 | 53236363547839 | 88.27% |
| KE | 1372 | 25160 | 729 | 705070924099 | 99.00% |
| KG | 257 | 1192 | 209 | 528811312742 | 99.41% |
| KH | 546 | 2004 | 307 | 430313945204 | 81.20% |
| KI | 76 | 36 | 139 | 13488768077 | 97.65% |
| KM | 67 | 52 | 81 | 8940826661 | 98.48% |
| KN | 88 | 101 | 107 | 35512993079 | 56.72% |
| KP | 9 | 11 | 404 | 355139900 | 57.09% |
| KR | 3968 | 454526 | 2536 | 22755353422508 | 99.81% |
| KW | 428 | 7578 | 215 | 873419610695 | 99.94% |
| KY | 122 | 451 | 111 | 17547150641 | 99.78% |
| KZ | 1345 | 14012 | 1151 | 3227678042398 | 86.00% |
| LA | 149 | 401 | 149 | 120897679663 | 88.26% |
| LB | 393 | 2391 | 299 | 2981321356098 | 98.48% |
| LC | 102 | 168 | 96 | 78094484773 | 97.67% |
| LI | 314 | 454 | 213 | 395221848106 | 94.94% |
| LK | 266 | 2329 | 1836 | 76966459257 | 96.80% |
| LR | 88 | 443 | 108 | 26325865773 | 99.07% |
| LS | 73 | 507 | 91 | 26506919977 | 98.60% |
| LT | 1468 | 11894 | 1114 | 4297850182789 | 84.33% |
| LU | 1529 | 6630 | 755 | 2226914279034 | 96.69% |
| LV | 1246 | 8187 | 796 | 3231667331131 | 65.62% |
| LY | 150 | 1924 | 107 | 99184723517 | 89.74% |
| MA | 357 | 48137 | 269 | 1166425494685 | 99.94% |
| MC | 263 | 283 | 118 | 146147069486 | 98.99% |
| MD | 734 | 4970 | 989 | 6056049423723 | 73.77% |
| ME | 153 | 819 | 142 | 343714651962 | 99.99% |
| MF | 66 | 107 | 85 | 5125391403 | 94.38% |
| MG | 88 | 2308 | 118 | 22532966452 | 98.07% |
| MH | 52 | 105 | 81 | 4492587049 | 97.72% |
| MK | 260 | 2796 | 197 | 1134192799573 | 97.84% |
| ML | 80 | 388 | 89 | 22245242414 | 98.28% |
| MM | 449 | 1166 | 345 | 352809138046 | 97.90% |
| MN | 227 | 735 | 275 | 133557219432 | 99.35% |
| MO | 117 | 1496 | 752 | 38737047887 | 99.55% |
| MP | 24 | 7 | 80 | 4489162796 | 97.76% |
| MQ | 270 | 814 | 74 | 104503084066 | 89.79% |
| MR | 82 | 233 | 99 | 26272220203 | 99.16% |
| MS | 34 | 15 | 77 | 329925932 | 44.85% |
| MT | 314 | 2670 | 231 | 491271622456 | 94.42% |
| MU | 1990 | 23745 | 8234 | 4455153163170110 | 100.00% |
| MV | 114 | 404 | 132 | 17544964149 | 99.19% |
| MW | 115 | 2199 | 142 | 1241650151473 | 99.87% |
| MX | 4650 | 122752 | 2651 | 3646290085255 | 96.94% |
| MY | 2778 | 34844 | 1667 | 911293242546 | 96.17% |
| MZ | 180 | 1910 | 201 | 69272569406 | 97.58% |
| NA | 254 | 1859 | 186 | 28789358900 | 99.92% |
| NC | 84 | 571 | 117 | 47597962550 | 99.75% |
| NE | 62 | 217 | 92 | 21726375973 | 99.46% |
| NF | 36 | 2 | 80 | 42943533 | 60.09% |
| NG | 1102 | 12929 | 748 | 600048221587 | 98.32% |
| NI | 168 | 1735 | 121 | 94841881915 | 98.35% |
| NL | 23225 | 214995 | 423043 | 8406907655306154 | 99.95% |
| NO | 3316 | 64079 | 2650 | 11002936250750 | 97.01% |
| NP | 457 | 2397 | 348 | 425907099239 | 94.39% |
| NR | 51 | 53 | 94 | 8651293742 | 89.83% |
| NU | 35 | 11 | 78 | 4354688040 | 99.55% |
| NZ | 2252 | 28857 | 1763 | 1352448014839 | 95.93% |
| OM | 302 | 4425 | 207 | 590866380879 | 96.00% |
| PA | 567 | 7064 | 467 | 426884466278 | 93.54% |
| PE | 1293 | 14773 | 894 | 1081292354635 | 96.55% |
| PF | 94 | 313 | 152 | 21847688285 | 99.13% |
| PG | 234 | 349 | 158 | 73153327437 | 91.91% |
| PH | 2229 | 26783 | 1505 | 1059333456405 | 97.57% |
| PK | 1410 | 23349 | 741 | 902710658792 | 98.22% |
| PL | 8614 | 83232 | 4941 | 28672834038630 | 97.09% |
| PM | 36 | 26 | 84 | 4371531052 | 99.31% |
| PN | 12 | 3 | 47 | 190923797 | 47.62% |
| PR | 672 | 4565 | 392 | 230391714714 | 98.76% |
| PS | 313 | 3305 | 179 | 979311351116 | 93.84% |
| PT | 1940 | 27049 | 1376 | 3365841561929 | 93.15% |
| PW | 42 | 40 | 84 | 8800972844 | 98.76% |
| PY | 456 | 5089 | 273 | 451319992845 | 97.56% |
| QA | 520 | 5171 | 334 | 560660576986 | 95.19% |
| RE | 469 | 2236 | 107 | 129602674327 | 88.82% |
| RO | 3985 | 28363 | 1928 | 5595614441055 | 95.95% |
| RS | 1040 | 9082 | 1297 | 1882972399010 | 97.32% |
| RU | 13491 | 181074 | 16576 | 54356862236029 | 91.88% |
| RW | 155 | 1265 | 129 | 1147280376106 | 99.92% |
| SA | 1687 | 48904 | 850 | 2810942398598 | 97.05% |
| SB | 60 | 71 | 101 | 17664591143 | 98.64% |
| SC | 770 | 2597 | 2752 | 2126835953988 | 66.18% |
| SD | 120 | 7412 | 111 | 69323732788 | 97.59% |
| SE | 12446 | 123778 | 54477 | 30458669549732 | 79.91% |
| SG | 10437 | 112456 | 52298 | 134125464652572 | 98.76% |
| SH | 14 | 2 | 130 | 224478212 | 48.24% |
| SI | 1069 | 10311 | 679 | 2069698780495 | 96.18% |
| SJ | 13 | 2 | 45 | 39928850 | 80.05% |
| SK | 1283 | 11130 | 979 | 3006090232877 | 97.25% |
| SL | 131 | 358 | 114 | 26305905712 | 97.74% |
| SM | 76 | 180 | 110 | 201959165478 | 92.54% |
| SN | 117 | 1642 | 146 | 26764876358 | 98.72% |
| SO | 71 | 218 | 146 | 47836528959 | 99.47% |
| SR | 55 | 341 | 106 | 17417253171 | 99.34% |
| SS | 85 | 134 | 107 | 30433443885 | 99.52% |
| ST | 51 | 60 | 90 | 4373234731 | 99.44% |
| SV | 332 | 2792 | 194 | 211119126109 | 97.18% |
| SX | 87 | 128 | 81 | 30258709541 | 94.93% |
| SY | 291 | 5169 | 129 | 945271656498 | 99.68% |
| SZ | 72 | 239 | 106 | 34291335221 | 99.70% |
| TC | 45 | 57 | 85 | 1269908780 | 81.43% |
| TD | 83 | 133 | 103 | 13151323181 | 99.05% |
| TF | 6 | 0 | 41 | 39268354 | 51.24% |
| TG | 73 | 1403 | 111 | 26254939431 | 99.18% |
| TH | 2329 | 43363 | 1344 | 595848132044 | 95.86% |
| TJ | 167 | 409 | 158 | 640774784572 | 98.39% |
| TK | 29 | 15 | 87 | 4487070767 | 97.78% |
| TL | 90 | 123 | 106 | 43284443181 | 96.70% |
| TM | 68 | 125 | 110 | 68903322935 | 99.85% |
| TN | 149 | 30816 | 150 | 112326181948 | 99.78% |
| TO | 55 | 57 | 88 | 17241288745 | 99.88% |
| TR | 3626 | 68072 | 2762 | 23925469212262 | 92.59% |
| TT | 155 | 2232 | 154 | 1176962008644 | 70.56% |
| TV | 49 | 46 | 113 | 12241290279 | 84.09% |
| TW | 9238 | 160413 | 3456 | 11560282425039 | 98.79% |
| TZ | 562 | 4510 | 232 | 262690617718 | 98.81% |
| UA | 5003 | 34881 | 3237 | 11577831755937 | 94.22% |
| UG | 265 | 5771 | 267 | 131458467643 | 95.30% |
| UM | 11 | 2 | 70 | 54084648 | 67.02% |
| US | 132818 | 5873320 | 515193 | 4835832572666271 | 99.81% |
| UY | 246 | 10109 | 176 | 177210421308 | 99.90% |
| UZ | 542 | 1662 | 269 | 1083022810220 | 99.46% |
| VA | 56 | 55 | 117 | 103294190892 | 99.89% |
| VC | 80 | 103 | 87 | 69185782822 | 99.85% |
| VE | 959 | 30439 | 663 | 2274880934336 | 99.52% |
| VG | 314 | 307 | 300 | 306660959281 | 83.18% |
| VI | 107 | 549 | 156 | 30300562507 | 97.28% |
| VN | 2228 | 65533 | 1826 | 1886759197169 | 98.87% |
| VU | 77 | 88 | 297 | 51635144495 | 82.73% |
| WF | 26 | 16 | 90 | 8783414314 | 89.08% |
| WS | 69 | 97 | 94 | 21553099051 | 93.24% |
| XK | 148 | 625 | 77 | 107511939066 | 66.37% |
| YE | 113 | 956 | 127 | 206750823997 | 99.88% |
| YT | 107 | 72 | 74 | 223293480 | 52.19% |
| ZA | 5112 | 116842 | 2293 | 41005892962227 | 85.48% |
| ZM | 337 | 6477 | 149 | 52365461330 | 93.97% |
| ZW | 256 | 955 | 264 | 65169178985 | 98.58% |

<!-- GEOIP-STATISTICS:END -->
