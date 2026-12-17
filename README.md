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

Last run: `2026-12-17T04:47:56Z`

Input rows: **50689821** · Published blocks: **2252283**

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
| Server-Country via sapics IPv4 | fresh | 414379 | 0 | 0 | 0 | 9042922 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv4.csv |
| Server-Country via sapics IPv6 | fresh | 0 | 495418 | 0 | 1 | 16328799 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv6.csv |
| Geo-Whois-ASN-Country IPv4 | fresh | 413686 | 0 | 0 | 0 | 6164534 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false |
| Geo-Whois-ASN-Country IPv6 | fresh | 0 | 491577 | 0 | 1 | 19221192 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false |
| User-Country IPv4 | fresh | 433589 | 0 | 0 | 0 | 9457637 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv4.csv |
| User-Country IPv6 | fresh | 0 | 588904 | 0 | 1 | 17584524 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv6.csv |
| IP to ASN Country IPv4 | fresh | 723572 | 0 | 0 | 1487 | 9631726 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false |
| IP to ASN Country IPv6 | fresh | 0 | 288172 | 0 | 116 | 8266337 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false |
| IPtoASN via sapics IPv4 CSV | fresh | 321327 | 0 | 0 | 0 | 7039331 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv4.csv |
| IPtoASN via sapics IPv6 CSV | fresh | 0 | 84215 | 0 | 0 | 3672965 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv6.csv |
| IPINFO via tdulcet IPv4 | fresh | 1158580 | 0 | 0 | 0 | 14548920 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false |
| IPINFO via tdulcet IPv6 | fresh | 0 | 1795828 | 0 | 0 | 42985137 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false |
| IPinfo via xream MMDB | fresh | 955329 | 2063526 | 0 | 17 | 18149674 | https://github.com/xream/geoip/releases/latest/download/ipinfo.country.mmdb |
| IPINFO Lite CSV | fresh | 1518056 | 2038563 | 0 | 0 | 169430159 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 389281 | 0 | 0 | 0 | 6108431 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1693254 | 0 | 0 | 27299712 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 598807 | 1388288 | 0 | 0 | 15904232 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 180474 | 70099 | 0 | 0 | 3423888 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 305020 | 325819 | 0 | 8 | 29427292 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 305020 | 325819 | 0 | 8 | 13479244 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4301 | 1780 | 0 | 0 | 99054 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3847 | 0 | 0 | 0 | 81861 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 327987 | 0 | 0 | 0 | 537802 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 13491788 | 441184 | 0 | 502605 | 109125349 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 263815 | 71379 | 0 | 9 | 34776551 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4957269 | 0 | 0 | 0 | 66550081 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1380534 | 0 | 0 | 11707152 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803015 | 0 | 0 | 0 | 11123858 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 4134 | 1293 | 0 | 0 | 87191 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1752 | 578 | 0 | 0 | 36127 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 576038 | 495509 | 0 | 0 | 3405558 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 602714 | 3702257408 | 1649319 | 293421847207842436812546030166054273024 |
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
| AE | 2986 | 25761 | 2169 | 12830399763483 | 90.63% |
| AF | 246 | 879 | 479 | 120925209454 | 97.50% |
| AG | 169 | 315 | 1348 | 40362003512 | 65.29% |
| AI | 49 | 46 | 100 | 5530797110 | 81.81% |
| AL | 575 | 1399 | 1323 | 2504572987031 | 95.09% |
| AM | 436 | 2454 | 530 | 1344800649416 | 94.18% |
| AO | 533 | 5125 | 400 | 147385897560 | 98.76% |
| AQ | 67 | 7 | 372 | 168053305 | 42.73% |
| AR | 3789 | 77040 | 2077 | 23592269973528 | 98.95% |
| AS | 46 | 29 | 329 | 8656536770 | 99.76% |
| AT | 4681 | 45401 | 4034 | 10570215274134 | 97.29% |
| AU | 13451 | 220393 | 73003 | 2314324919294166678 | 100.00% |
| AW | 49 | 450 | 96 | 11221943347 | 94.38% |
| AX | 67 | 120 | 132 | 69187814476 | 75.83% |
| AZ | 405 | 3065 | 361 | 1998360298104 | 97.36% |
| BA | 340 | 3268 | 233 | 829438160266 | 95.31% |
| BB | 197 | 509 | 112 | 69083614766 | 99.96% |
| BD | 2781 | 8373 | 2244 | 3600339825123 | 96.39% |
| BE | 8926 | 59483 | 2682 | 35220769333645 | 60.30% |
| BF | 139 | 1631 | 158 | 90614245685 | 99.82% |
| BG | 2371 | 16722 | 1386 | 5116230919936 | 96.20% |
| BH | 332 | 4984 | 328 | 401970920274 | 98.03% |
| BI | 71 | 168 | 115 | 26271234601 | 93.69% |
| BJ | 102 | 624 | 138 | 56219660592 | 97.18% |
| BL | 25 | 10 | 86 | 730940461 | 64.22% |
| BM | 300 | 501 | 115 | 43160601911 | 99.74% |
| BN | 121 | 878 | 187 | 25987807284 | 99.58% |
| BO | 329 | 4742 | 228 | 167838433888 | 98.21% |
| BQ | 41 | 103 | 76 | 21533770801 | 91.93% |
| BR | 11320 | 334048 | 34583 | 37206802776810 | 99.43% |
| BS | 152 | 640 | 180 | 17667300944 | 84.86% |
| BT | 131 | 225 | 159 | 60532603471 | 99.65% |
| BV | 0 | 0 | 5 | 17891329 | 34.33% |
| BW | 265 | 720 | 148 | 82795309355 | 97.76% |
| BY | 388 | 7411 | 432 | 700052404522 | 99.49% |
| BZ | 240 | 470 | 174 | 188424884042 | 89.68% |
| CA | 20782 | 284111 | 22040 | 6413592616201 | 96.11% |
| CC | 13 | 0 | 50 | 443434005 | 41.69% |
| CD | 264 | 946 | 201 | 150970384725 | 99.83% |
| CF | 62 | 41 | 103 | 418940969 | 47.62% |
| CG | 85 | 582 | 125 | 36743063599 | 97.36% |
| CH | 7128 | 98920 | 55638 | 15878800071303955767 | 99.98% |
| CI | 350 | 6838 | 173 | 194641802551 | 99.05% |
| CK | 42 | 41 | 85 | 8650114095 | 99.77% |
| CL | 2086 | 41405 | 1408 | 1411126820641 | 96.91% |
| CM | 206 | 2427 | 167 | 67772201037 | 98.26% |
| CN | 6971 | 1347516 | 13373 | 294839988024894 | 99.94% |
| CO | 3197 | 70385 | 1814 | 2011655241390 | 98.10% |
| CR | 626 | 9167 | 342 | 461373398634 | 97.40% |
| CU | 69 | 1017 | 128 | 26412302648 | 99.21% |
| CV | 91 | 242 | 112 | 13570755631 | 97.64% |
| CW | 141 | 725 | 104 | 62810326060 | 92.68% |
| CX | 13 | 0 | 75 | 444285985 | 41.75% |
| CY | 700 | 4134 | 701 | 6212307494517 | 94.43% |
| CZ | 3807 | 33816 | 7008 | 13266788729567 | 97.68% |
| DE | 39127 | 552867 | 81938 | 115265705698637 | 96.16% |
| DJ | 79 | 287 | 136 | 9429471280 | 96.02% |
| DK | 4266 | 50380 | 1920 | 9568067965270 | 93.36% |
| DM | 78 | 71 | 124 | 44085038637 | 73.30% |
| DO | 739 | 8166 | 639 | 945351663072 | 99.05% |
| DZ | 241 | 18717 | 241 | 48041153710 | 93.26% |
| EC | 1108 | 11308 | 626 | 1171281401674 | 98.85% |
| EE | 1303 | 6478 | 1581 | 2908896898788 | 93.92% |
| EG | 822 | 94828 | 305 | 17726535008918 | 100.00% |
| EH | 11 | 0 | 52 | 28001303 | 51.30% |
| ER | 54 | 29 | 104 | 469064746 | 54.98% |
| ES | 11749 | 139489 | 6878 | 26176903774276 | 97.26% |
| ET | 112 | 1483 | 134 | 1117101057079 | 99.99% |
| FI | 3916 | 59112 | 46352 | 6806823421710 | 97.47% |
| FJ | 119 | 590 | 131 | 43051536172 | 99.92% |
| FK | 46 | 26 | 81 | 194266151 | 48.19% |
| FM | 61 | 48 | 119 | 8653982779 | 79.90% |
| FO | 54 | 183 | 83 | 107836491051 | 99.76% |
| FR | 24631 | 325557 | 17278 | 67831463372668 | 98.39% |
| GA | 96 | 1557 | 109 | 35365297446 | 94.85% |
| GB | 40230 | 497317 | 43389 | 106331032496523 | 92.65% |
| GD | 109 | 128 | 114 | 82388995627 | 97.15% |
| GE | 495 | 5125 | 371 | 1827366277239 | 96.22% |
| GF | 314 | 298 | 78 | 22881972263 | 97.63% |
| GG | 102 | 268 | 94 | 111745878318 | 81.79% |
| GH | 367 | 8923 | 271 | 1232150036066 | 99.80% |
| GI | 158 | 330 | 107 | 197625103402 | 90.93% |
| GL | 101 | 144 | 172 | 43305050562 | 99.57% |
| GM | 90 | 1098 | 117 | 39408623913 | 99.04% |
| GN | 89 | 171 | 125 | 52158816297 | 96.14% |
| GP | 256 | 871 | 104 | 54037615670 | 73.82% |
| GQ | 70 | 95 | 99 | 9058491433 | 97.67% |
| GR | 1527 | 23157 | 797 | 2587923039972 | 96.81% |
| GS | 7 | 2 | 39 | 39923732 | 72.17% |
| GT | 728 | 2906 | 398 | 327626004083 | 99.42% |
| GU | 108 | 1008 | 131 | 34613716168 | 99.64% |
| GW | 68 | 42 | 107 | 8957698093 | 98.43% |
| GY | 68 | 288 | 115 | 30315727916 | 99.58% |
| HK | 12839 | 96152 | 8070 | 5324498494192 | 86.48% |
| HM | 1 | 2 | 2 | 33554432 | 46.67% |
| HN | 852 | 2012 | 291 | 404881954457 | 93.94% |
| HR | 835 | 9688 | 468 | 1556696199163 | 97.11% |
| HT | 80 | 624 | 147 | 26156289599 | 93.74% |
| HU | 2020 | 23361 | 1166 | 3247463407185 | 98.40% |
| ID | 7064 | 79440 | 5398 | 3841627407382 | 98.03% |
| IE | 7719 | 70243 | 8542 | 5046546978055 | 88.40% |
| IL | 2531 | 36333 | 1963 | 4334253077652 | 97.59% |
| IM | 421 | 492 | 225 | 365434054718 | 95.64% |
| IN | 13407 | 197592 | 16142 | 29263246033414 | 97.59% |
| IO | 36 | 14 | 76 | 4352836647 | 99.56% |
| IQ | 635 | 3343 | 897 | 3552886100546 | 96.25% |
| IR | 1971 | 42747 | 1021 | 17026540487227 | 98.39% |
| IS | 347 | 3645 | 474 | 1562920374725 | 97.27% |
| IT | 10003 | 227426 | 9194 | 47054037895090 | 99.00% |
| JE | 149 | 641 | 127 | 219286980912 | 95.83% |
| JM | 276 | 1132 | 153 | 1121797705300 | 99.97% |
| JO | 445 | 2699 | 267 | 1121523225952 | 97.91% |
| JP | 12294 | 782692 | 13005 | 53201938210359 | 88.26% |
| KE | 1268 | 25170 | 583 | 717938936643 | 98.66% |
| KG | 253 | 1188 | 217 | 528811314790 | 99.41% |
| KH | 552 | 2001 | 313 | 426016883315 | 81.41% |
| KI | 83 | 36 | 147 | 13488770125 | 97.65% |
| KM | 73 | 51 | 89 | 8940828709 | 98.48% |
| KN | 92 | 101 | 115 | 35512995127 | 55.51% |
| KP | 10 | 12 | 401 | 354943292 | 41.97% |
| KR | 3992 | 454508 | 3450 | 22759614900379 | 99.80% |
| KW | 435 | 7578 | 221 | 873402901436 | 99.94% |
| KY | 125 | 452 | 111 | 17547150641 | 99.78% |
| KZ | 1359 | 14024 | 1168 | 3201874883874 | 86.35% |
| LA | 154 | 398 | 156 | 120897616175 | 88.26% |
| LB | 403 | 2392 | 306 | 2981321358145 | 98.48% |
| LC | 114 | 168 | 104 | 78094486821 | 97.67% |
| LI | 298 | 455 | 223 | 399516882986 | 94.28% |
| LK | 280 | 2329 | 1844 | 76964364665 | 96.80% |
| LR | 95 | 443 | 117 | 26325868845 | 99.07% |
| LS | 80 | 508 | 99 | 26506922025 | 98.60% |
| LT | 1475 | 11790 | 1015 | 4320004317316 | 83.24% |
| LU | 1576 | 6639 | 756 | 2226897524874 | 96.69% |
| LV | 1250 | 8169 | 731 | 3059851197495 | 67.06% |
| LY | 157 | 1924 | 116 | 99184726077 | 89.74% |
| MA | 364 | 48141 | 288 | 1166408262300 | 99.94% |
| MC | 272 | 284 | 125 | 146147055148 | 98.99% |
| MD | 753 | 4872 | 976 | 5983017944401 | 71.02% |
| ME | 156 | 814 | 149 | 343714588474 | 99.99% |
| MF | 64 | 107 | 85 | 5125391403 | 94.38% |
| MG | 95 | 2308 | 126 | 22532903476 | 98.07% |
| MH | 57 | 105 | 89 | 4492589097 | 97.72% |
| MK | 268 | 2796 | 205 | 1134192801621 | 97.84% |
| ML | 87 | 388 | 97 | 22245244973 | 98.28% |
| MM | 458 | 1170 | 354 | 352809140606 | 97.90% |
| MN | 233 | 734 | 282 | 133557155944 | 99.35% |
| MO | 109 | 1494 | 744 | 38737527375 | 99.55% |
| MP | 23 | 7 | 80 | 4489162796 | 97.76% |
| MQ | 275 | 803 | 74 | 104503084066 | 89.79% |
| MR | 88 | 233 | 107 | 26272222251 | 99.16% |
| MS | 33 | 15 | 77 | 329925932 | 44.85% |
| MT | 325 | 2670 | 238 | 491271558968 | 94.27% |
| MU | 2018 | 23723 | 8245 | 4455140278307131 | 100.00% |
| MV | 121 | 404 | 140 | 17544966197 | 98.88% |
| MW | 123 | 2200 | 150 | 1241650153521 | 99.87% |
| MX | 4637 | 122754 | 2649 | 3672027516311 | 96.82% |
| MY | 2778 | 34974 | 1682 | 911276861157 | 96.17% |
| MZ | 191 | 1907 | 212 | 69272571966 | 97.50% |
| NA | 232 | 1861 | 193 | 28789295412 | 99.92% |
| NC | 86 | 571 | 117 | 47598011700 | 99.75% |
| NE | 69 | 218 | 100 | 21726378021 | 99.46% |
| NF | 36 | 2 | 80 | 42943533 | 60.09% |
| NG | 1109 | 12933 | 755 | 600014407570 | 98.31% |
| NI | 175 | 1735 | 128 | 94841818427 | 98.35% |
| NL | 23027 | 215026 | 424471 | 8406584855400372 | 99.95% |
| NO | 3356 | 64084 | 2563 | 10998624254839 | 97.02% |
| NP | 467 | 2400 | 354 | 426039287907 | 94.38% |
| NR | 58 | 53 | 102 | 8651295790 | 89.83% |
| NU | 35 | 11 | 78 | 4354688040 | 99.55% |
| NZ | 2254 | 28857 | 1777 | 1352433149755 | 95.93% |
| OM | 310 | 4426 | 216 | 590866399311 | 96.00% |
| PA | 567 | 7062 | 476 | 426884468327 | 93.54% |
| PE | 1313 | 14781 | 920 | 1081275153258 | 96.55% |
| PF | 94 | 313 | 152 | 21847688285 | 99.13% |
| PG | 242 | 349 | 166 | 73153329485 | 91.91% |
| PH | 2249 | 26781 | 1512 | 1063594806039 | 97.50% |
| PK | 1431 | 23135 | 754 | 906972221693 | 98.13% |
| PL | 8689 | 83217 | 4851 | 28707429310231 | 97.01% |
| PM | 39 | 25 | 84 | 4371531052 | 99.31% |
| PN | 12 | 3 | 47 | 190923797 | 47.62% |
| PR | 672 | 4571 | 388 | 230391911068 | 98.76% |
| PS | 330 | 3303 | 176 | 979311154508 | 93.84% |
| PT | 1931 | 27043 | 1444 | 3370119557449 | 93.12% |
| PW | 49 | 40 | 92 | 8800974892 | 98.76% |
| PY | 458 | 5090 | 284 | 451320146742 | 97.56% |
| QA | 524 | 5173 | 342 | 560643752682 | 95.18% |
| RE | 473 | 2236 | 107 | 129602674327 | 88.82% |
| RO | 4007 | 28356 | 2089 | 5642544642016 | 95.64% |
| RS | 1058 | 9079 | 1299 | 1917319662503 | 96.29% |
| RU | 13408 | 181220 | 16764 | 54404375934337 | 90.80% |
| RW | 145 | 1269 | 137 | 1147280378154 | 99.91% |
| SA | 1700 | 48956 | 873 | 2810908716693 | 97.05% |
| SB | 68 | 71 | 108 | 17664527655 | 98.64% |
| SC | 786 | 2617 | 2762 | 2211663329604 | 66.64% |
| SD | 128 | 7412 | 119 | 69323669812 | 97.59% |
| SE | 12006 | 123683 | 55235 | 30463468042027 | 79.91% |
| SG | 10304 | 112298 | 52334 | 134121418969532 | 98.77% |
| SH | 14 | 2 | 130 | 224478212 | 48.24% |
| SI | 1106 | 10314 | 685 | 2069681939792 | 96.22% |
| SJ | 13 | 2 | 44 | 39863314 | 80.10% |
| SK | 1296 | 11126 | 989 | 3006077783085 | 96.97% |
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
| TH | 2348 | 43356 | 1353 | 595864584347 | 95.86% |
| TJ | 175 | 409 | 167 | 640774786621 | 98.39% |
| TK | 28 | 15 | 87 | 4487070767 | 97.78% |
| TL | 98 | 123 | 113 | 43284379693 | 96.58% |
| TM | 76 | 125 | 116 | 68903193911 | 99.85% |
| TN | 158 | 30817 | 157 | 112324021820 | 99.78% |
| TO | 63 | 57 | 96 | 17241290793 | 99.88% |
| TR | 3672 | 68071 | 2776 | 23925440378981 | 92.60% |
| TT | 164 | 2232 | 159 | 1176961961539 | 70.56% |
| TV | 57 | 46 | 121 | 12241292327 | 84.09% |
| TW | 9230 | 160070 | 3460 | 11564310437580 | 98.77% |
| TZ | 459 | 4500 | 240 | 262690554742 | 98.81% |
| UA | 4830 | 34851 | 3258 | 11577764714652 | 94.22% |
| UG | 273 | 5770 | 277 | 131592687931 | 95.24% |
| UM | 11 | 2 | 69 | 54084647 | 67.02% |
| US | 134018 | 5874540 | 515250 | 4835861116844802 | 99.81% |
| UY | 257 | 10107 | 191 | 177210423290 | 99.90% |
| UZ | 550 | 1666 | 275 | 1083005970027 | 99.45% |
| VA | 64 | 56 | 115 | 103294059820 | 99.89% |
| VC | 84 | 103 | 95 | 69185784870 | 99.85% |
| VE | 939 | 30402 | 660 | 2274864091583 | 99.52% |
| VG | 328 | 324 | 300 | 306660959281 | 83.18% |
| VI | 106 | 549 | 155 | 30300611655 | 97.28% |
| VN | 2245 | 65544 | 1827 | 1886724826106 | 98.87% |
| VU | 85 | 88 | 305 | 51635081007 | 82.73% |
| WF | 26 | 16 | 90 | 8783414314 | 89.08% |
| WS | 76 | 97 | 102 | 21553101099 | 93.24% |
| XK | 154 | 624 | 77 | 107511939066 | 66.37% |
| YE | 120 | 955 | 136 | 206750826557 | 99.88% |
| YT | 103 | 83 | 74 | 223293480 | 52.19% |
| ZA | 5201 | 116883 | 2095 | 41005859332602 | 85.48% |
| ZM | 417 | 6487 | 157 | 52365398354 | 93.97% |
| ZW | 275 | 954 | 271 | 65169115497 | 98.58% |

<!-- GEOIP-STATISTICS:END -->
