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

Last run: `2026-12-02T20:04:58Z`

Input rows: **38438399** · Published blocks: **2182645**

### Source availability

| Source | Status | IPv4 rows | IPv6 rows | Rejected | No country | Bytes | Details |
|---|---:|---:|---:|---:|---:|---:|---|
| DB-IP via sapics IPv4 | fresh | 602571 | 0 | 0 | 0 | 11167819 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv4.csv |
| DB-IP via sapics IPv6 | fresh | 0 | 791028 | 0 | 0 | 19913416 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv6.csv |
| DB-IP via tdulcet IPv4 | fresh | 596718 | 0 | 0 | 0 | 7595747 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false |
| DB-IP via tdulcet IPv6 | fresh | 0 | 814011 | 0 | 0 | 25515786 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false |
| GeoLite2 via sapics IPv4 | fresh | 573189 | 0 | 0 | 0 | 11313513 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv4.csv |
| GeoLite2 via sapics IPv6 | fresh | 0 | 507336 | 0 | 0 | 15582773 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv6.csv |
| GeoLite2 via tdulcet IPv4 | fresh | 574158 | 0 | 0 | 0 | 12023818 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false |
| GeoLite2 via tdulcet IPv6 | fresh | 0 | 506965 | 0 | 0 | 34980585 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false |
| Server-Country via sapics IPv4 | fresh | 411329 | 0 | 0 | 0 | 8969903 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv4.csv |
| Server-Country via sapics IPv6 | fresh | 0 | 490812 | 0 | 1 | 16188176 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv6.csv |
| Geo-Whois-ASN-Country IPv4 | fresh | 410904 | 0 | 0 | 0 | 6117570 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false |
| Geo-Whois-ASN-Country IPv6 | fresh | 0 | 489556 | 0 | 1 | 19060629 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false |
| User-Country IPv4 | fresh | 430311 | 0 | 0 | 0 | 9381321 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv4.csv |
| User-Country IPv6 | fresh | 0 | 584105 | 0 | 1 | 17437432 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv6.csv |
| IP to ASN Country IPv4 | fresh | 723572 | 0 | 0 | 1487 | 9631726 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false |
| IP to ASN Country IPv6 | fresh | 0 | 288172 | 0 | 116 | 8266337 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false |
| IPtoASN via sapics IPv4 CSV | fresh | 321327 | 0 | 0 | 0 | 7039331 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv4.csv |
| IPtoASN via sapics IPv6 CSV | fresh | 0 | 84215 | 0 | 0 | 3672965 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv6.csv |
| IPINFO via tdulcet IPv4 | fresh | 1047830 | 0 | 0 | 0 | 13529278 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false |
| IPINFO via tdulcet IPv6 | fresh | 0 | 2193266 | 0 | 0 | 61172985 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false |
| IPinfo via xream MMDB | fresh | 955329 | 2063526 | 0 | 17 | 18149674 | https://github.com/xream/geoip/releases/latest/download/ipinfo.country.mmdb |
| IPINFO Lite CSV | fresh | 1411933 | 2103375 | 0 | 0 | 167884093 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 379075 | 0 | 0 | 0 | 5961290 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1687156 | 0 | 0 | 27157503 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 773744 | 1379894 | 0 | 0 | 17236712 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 179533 | 69986 | 0 | 0 | 3413868 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 303716 | 326367 | 0 | 8 | 29412119 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 303716 | 326367 | 0 | 8 | 13480251 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4354 | 1861 | 0 | 0 | 100963 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3871 | 0 | 0 | 0 | 82467 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 327987 | 0 | 0 | 0 | 537802 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 819805 | 437619 | 0 | 412991 | 18687362 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 262907 | 71263 | 0 | 9 | 34670145 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4957269 | 0 | 0 | 0 | 66550081 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1380534 | 0 | 0 | 11707152 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803015 | 0 | 0 | 0 | 11123858 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 4133 | 1269 | 0 | 0 | 86724 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1751 | 577 | 0 | 0 | 36096 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 575432 | 508193 | 0 | 0 | 3434397 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 634458 | 3702257408 | 1547937 | 293421847207842436812546030166054273024 |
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
| AD | 225 | 306 | 200 | 43717644360 | 92.58% |
| AE | 2999 | 25640 | 2264 | 12860854864531 | 90.62% |
| AF | 234 | 880 | 501 | 121076431213 | 97.45% |
| AG | 155 | 312 | 224 | 40395621430 | 65.28% |
| AI | 49 | 46 | 107 | 5581325367 | 81.54% |
| AL | 572 | 1402 | 1246 | 2504655920042 | 95.00% |
| AM | 356 | 2391 | 544 | 1345170335957 | 95.01% |
| AO | 585 | 5121 | 215 | 147587483736 | 98.68% |
| AQ | 70 | 8 | 356 | 370526782 | 42.76% |
| AR | 3825 | 77037 | 2678 | 23588070405517 | 98.95% |
| AS | 48 | 29 | 346 | 8977138889 | 97.71% |
| AT | 4823 | 45170 | 4501 | 10575971120258 | 97.24% |
| AU | 13651 | 220467 | 72188 | 2314325239410112164 | 100.00% |
| AW | 49 | 449 | 104 | 11540907060 | 92.93% |
| AX | 88 | 105 | 614 | 73836812108 | 73.78% |
| AZ | 403 | 3069 | 353 | 1964001097845 | 97.66% |
| BA | 336 | 3262 | 233 | 829538829740 | 95.31% |
| BB | 198 | 508 | 111 | 69402576430 | 99.69% |
| BD | 2696 | 8286 | 2235 | 3591833959474 | 96.42% |
| BE | 9774 | 59449 | 2965 | 35229564591740 | 60.30% |
| BF | 127 | 1382 | 161 | 91017026359 | 99.58% |
| BG | 2382 | 16680 | 1543 | 5120606838524 | 96.28% |
| BH | 327 | 4978 | 333 | 406366684112 | 97.62% |
| BI | 66 | 169 | 119 | 26942517801 | 92.83% |
| BJ | 103 | 624 | 156 | 56605795631 | 96.82% |
| BL | 27 | 16 | 95 | 1051083821 | 57.44% |
| BM | 321 | 497 | 119 | 43429102905 | 99.37% |
| BN | 115 | 877 | 188 | 26206548020 | 99.12% |
| BO | 329 | 4744 | 246 | 168208119915 | 98.09% |
| BQ | 44 | 103 | 80 | 21835826225 | 91.24% |
| BR | 11682 | 333902 | 14726 | 37189787410844 | 99.41% |
| BS | 141 | 633 | 186 | 18002974295 | 84.08% |
| BT | 133 | 226 | 164 | 60902289999 | 99.41% |
| BV | 0 | 0 | 12 | 18087941 | 34.37% |
| BW | 166 | 720 | 138 | 83232129329 | 97.49% |
| BY | 399 | 7408 | 437 | 700165601586 | 99.49% |
| BZ | 232 | 468 | 177 | 192887621450 | 88.54% |
| CA | 20317 | 284123 | 19523 | 6523343454468 | 95.42% |
| CC | 13 | 0 | 59 | 795952149 | 42.56% |
| CD | 263 | 942 | 215 | 151641720661 | 99.65% |
| CF | 55 | 40 | 106 | 1090158633 | 59.81% |
| CG | 97 | 585 | 124 | 36944584751 | 97.21% |
| CH | 7219 | 98827 | 56292 | 15878800185745793347 | 99.98% |
| CI | 357 | 6843 | 182 | 194877401912 | 98.98% |
| CK | 43 | 41 | 99 | 8969012271 | 97.71% |
| CL | 2101 | 41366 | 4810 | 1415478287726 | 96.79% |
| CM | 198 | 2426 | 177 | 68158192205 | 97.95% |
| CN | 7146 | 1348035 | 13627 | 294840606934440 | 99.94% |
| CO | 3291 | 70375 | 1886 | 1999051535334 | 98.16% |
| CR | 597 | 9166 | 368 | 461423302241 | 97.39% |
| CU | 80 | 1021 | 136 | 26462765371 | 99.13% |
| CV | 93 | 241 | 154 | 13939786799 | 96.24% |
| CW | 146 | 720 | 112 | 63129289773 | 92.44% |
| CX | 13 | 0 | 91 | 494732323 | 42.83% |
| CY | 702 | 4125 | 695 | 6001150157413 | 95.53% |
| CZ | 4081 | 33819 | 6955 | 13302649056556 | 97.61% |
| DE | 44050 | 551568 | 80677 | 115328575370470 | 96.27% |
| DJ | 71 | 286 | 133 | 9647637552 | 94.94% |
| DK | 3777 | 50137 | 2031 | 9675627054718 | 93.15% |
| DM | 71 | 71 | 122 | 44403934765 | 73.08% |
| DO | 741 | 8168 | 645 | 941410341799 | 99.12% |
| DZ | 244 | 18717 | 258 | 48429714094 | 92.87% |
| EC | 1146 | 11300 | 658 | 1171381194122 | 98.85% |
| EE | 1322 | 6539 | 1561 | 2838956963536 | 94.88% |
| EG | 838 | 94831 | 299 | 17726704728216 | 100.00% |
| EH | 11 | 0 | 61 | 413942807 | 45.22% |
| ER | 56 | 29 | 105 | 1106809898 | 57.22% |
| ES | 11974 | 139676 | 5526 | 26169511911634 | 97.35% |
| ET | 107 | 1485 | 146 | 1117503887927 | 99.97% |
| FI | 4324 | 58968 | 39420 | 6806743360022 | 97.48% |
| FJ | 123 | 590 | 130 | 43387209516 | 99.47% |
| FK | 46 | 26 | 92 | 564085799 | 45.39% |
| FM | 61 | 49 | 118 | 8957215803 | 78.62% |
| FO | 53 | 182 | 97 | 108206507307 | 99.57% |
| FR | 31903 | 325715 | 10800 | 67763729317029 | 98.42% |
| GA | 100 | 1558 | 115 | 35752547622 | 94.31% |
| GB | 45082 | 498860 | 46452 | 106156610585907 | 92.71% |
| GD | 100 | 128 | 112 | 82707891755 | 96.94% |
| GE | 503 | 5132 | 365 | 1831781107832 | 96.21% |
| GF | 327 | 287 | 88 | 23251267623 | 96.77% |
| GG | 150 | 267 | 109 | 112098702900 | 81.66% |
| GH | 367 | 8929 | 279 | 1232385812578 | 99.85% |
| GI | 161 | 329 | 113 | 197927289898 | 90.89% |
| GL | 112 | 145 | 202 | 43624159275 | 99.27% |
| GM | 85 | 1099 | 121 | 39811470634 | 98.65% |
| GN | 88 | 172 | 126 | 52544820265 | 95.45% |
| GP | 238 | 842 | 114 | 54415234103 | 73.72% |
| GQ | 64 | 95 | 102 | 9427784746 | 96.14% |
| GR | 1575 | 23166 | 913 | 2592570013175 | 96.77% |
| GS | 8 | 2 | 48 | 392441876 | 59.09% |
| GT | 762 | 2906 | 405 | 327775951979 | 99.41% |
| GU | 110 | 1007 | 146 | 34797610056 | 99.50% |
| GW | 62 | 42 | 107 | 9310213165 | 97.01% |
| GY | 60 | 288 | 117 | 30685021228 | 99.09% |
| HK | 13623 | 96408 | 7776 | 5158980457032 | 85.96% |
| HM | 1 | 2 | 4 | 33619969 | 46.65% |
| HN | 873 | 1994 | 269 | 400537373883 | 94.24% |
| HR | 845 | 9687 | 489 | 1595718645889 | 96.30% |
| HT | 80 | 626 | 144 | 26475120191 | 93.33% |
| HU | 2059 | 23370 | 1450 | 3212932785662 | 98.62% |
| ID | 6936 | 79396 | 5434 | 3839726894096 | 98.06% |
| IE | 8187 | 70283 | 8789 | 5063762882395 | 88.31% |
| IL | 2572 | 36395 | 1926 | 4295566384513 | 97.74% |
| IM | 400 | 478 | 216 | 361474892862 | 96.15% |
| IN | 13642 | 197586 | 9912 | 28942940522686 | 98.01% |
| IO | 52 | 16 | 87 | 4470555688 | 98.30% |
| IQ | 695 | 3349 | 900 | 3518629251397 | 96.40% |
| IR | 1969 | 42740 | 2287 | 16992299125668 | 98.43% |
| IS | 341 | 3640 | 507 | 1563023202518 | 97.32% |
| IT | 10624 | 227405 | 7218 | 47036231801420 | 99.07% |
| JE | 190 | 638 | 142 | 219622929711 | 95.78% |
| JM | 274 | 1131 | 162 | 1122150024794 | 99.96% |
| JO | 446 | 2705 | 282 | 1122177600351 | 97.89% |
| JP | 12766 | 782248 | 8769 | 53230475640386 | 88.26% |
| KE | 1298 | 25148 | 711 | 705155055939 | 99.12% |
| KG | 247 | 1192 | 232 | 529231906407 | 99.38% |
| KH | 549 | 2008 | 323 | 430684317795 | 81.38% |
| KI | 88 | 36 | 151 | 13539099726 | 97.81% |
| KM | 74 | 52 | 91 | 9326833701 | 96.83% |
| KN | 84 | 101 | 113 | 35831891255 | 56.74% |
| KP | 9 | 11 | 451 | 425197886 | 55.96% |
| KR | 4128 | 454481 | 2598 | 22759738908930 | 99.80% |
| KW | 445 | 7578 | 230 | 873470122567 | 99.93% |
| KY | 131 | 450 | 117 | 17865983282 | 99.07% |
| KZ | 1407 | 14031 | 1223 | 3197615860002 | 86.59% |
| LA | 150 | 401 | 161 | 121267302703 | 88.17% |
| LB | 402 | 2389 | 295 | 3016016753475 | 97.70% |
| LC | 109 | 169 | 101 | 78413317413 | 97.52% |
| LI | 289 | 460 | 221 | 395574435882 | 94.91% |
| LK | 262 | 2328 | 1851 | 77050378106 | 96.75% |
| LR | 95 | 443 | 117 | 27215189293 | 97.78% |
| LS | 75 | 507 | 104 | 26792394793 | 98.26% |
| LT | 1585 | 11927 | 3239 | 4280411618956 | 84.65% |
| LU | 1584 | 6724 | 796 | 2231576334736 | 96.59% |
| LV | 1285 | 8191 | 841 | 3244105572414 | 65.60% |
| LY | 160 | 1924 | 117 | 99570730557 | 89.62% |
| MA | 368 | 48136 | 283 | 1171123623078 | 99.77% |
| MC | 292 | 285 | 124 | 146465902127 | 98.91% |
| MD | 768 | 4968 | 1006 | 5764077698426 | 63.60% |
| ME | 153 | 816 | 146 | 348076744506 | 99.49% |
| MF | 64 | 107 | 93 | 5444289581 | 92.54% |
| MG | 94 | 2308 | 128 | 22902261812 | 97.43% |
| MH | 64 | 93 | 87 | 4811419690 | 95.14% |
| MK | 266 | 2797 | 199 | 1138609336181 | 97.69% |
| ML | 90 | 388 | 103 | 22698358318 | 97.48% |
| MM | 461 | 1157 | 353 | 353161459583 | 97.86% |
| MN | 237 | 738 | 287 | 133927825512 | 99.23% |
| MO | 112 | 1496 | 768 | 39108522324 | 98.25% |
| MP | 24 | 7 | 88 | 4808060974 | 95.17% |
| MQ | 274 | 735 | 80 | 104822047777 | 89.69% |
| MR | 84 | 233 | 107 | 26507232299 | 98.90% |
| MS | 38 | 15 | 83 | 648824108 | 51.26% |
| MT | 362 | 2672 | 239 | 490550398776 | 94.49% |
| MU | 2019 | 23777 | 8261 | 4455153599426623 | 100.00% |
| MV | 121 | 404 | 145 | 18216249397 | 97.41% |
| MW | 131 | 2200 | 154 | 1242271563826 | 99.85% |
| MX | 4754 | 122733 | 2453 | 3655751875659 | 96.82% |
| MY | 2811 | 34780 | 1662 | 911378360094 | 96.16% |
| MZ | 191 | 1913 | 209 | 69658641982 | 97.37% |
| NA | 339 | 1861 | 196 | 29158654260 | 99.38% |
| NC | 85 | 571 | 123 | 47916795191 | 99.48% |
| NE | 68 | 218 | 98 | 22078697509 | 98.80% |
| NF | 44 | 3 | 96 | 377504813 | 58.59% |
| NG | 1176 | 12919 | 903 | 604697378453 | 98.16% |
| NI | 175 | 1737 | 132 | 95177426241 | 98.21% |
| NL | 24348 | 214917 | 424827 | 8406748929850925 | 99.95% |
| NO | 3700 | 64065 | 2558 | 11041813268236 | 97.02% |
| NP | 458 | 2394 | 356 | 430220547685 | 94.05% |
| NR | 51 | 53 | 99 | 8970126382 | 88.73% |
| NU | 35 | 11 | 83 | 4673520680 | 96.76% |
| NZ | 2292 | 28859 | 2061 | 1356558535185 | 95.72% |
| OM | 322 | 4429 | 252 | 595263721528 | 95.88% |
| PA | 570 | 7068 | 488 | 427236771436 | 93.51% |
| PE | 1315 | 14776 | 981 | 1085916361840 | 96.39% |
| PF | 94 | 313 | 160 | 22166586463 | 98.55% |
| PG | 245 | 349 | 164 | 73472225613 | 91.77% |
| PH | 2269 | 26795 | 1471 | 1059434342955 | 97.57% |
| PK | 1425 | 23333 | 774 | 903047628156 | 98.10% |
| PL | 9057 | 83279 | 5379 | 28686157867798 | 97.36% |
| PM | 45 | 25 | 89 | 4673652012 | 96.83% |
| PN | 12 | 3 | 56 | 374555670 | 59.87% |
| PR | 712 | 4576 | 396 | 230694490779 | 98.71% |
| PS | 307 | 3293 | 186 | 979395302733 | 93.84% |
| PT | 2073 | 27049 | 1464 | 3359470813225 | 93.11% |
| PW | 44 | 43 | 92 | 9104207917 | 97.46% |
| PY | 460 | 5094 | 295 | 451707187733 | 97.53% |
| QA | 516 | 5170 | 372 | 560778050274 | 95.18% |
| RE | 476 | 2208 | 112 | 95645773868 | 96.42% |
| RO | 4098 | 28357 | 2084 | 5637582867697 | 95.63% |
| RS | 1114 | 9077 | 1236 | 1887368975776 | 97.60% |
| RU | 14026 | 181035 | 19924 | 54875455908293 | 91.39% |
| RW | 138 | 1269 | 130 | 1147532247338 | 99.91% |
| SA | 1703 | 48905 | 948 | 2815388507272 | 96.99% |
| SB | 64 | 71 | 113 | 17967170855 | 97.99% |
| SC | 711 | 2417 | 3396 | 3189155039298 | 62.76% |
| SD | 121 | 7412 | 122 | 69726517044 | 97.37% |
| SE | 15129 | 123753 | 54456 | 30431681520164 | 79.90% |
| SG | 10874 | 112277 | 53441 | 133733943334854 | 98.93% |
| SH | 14 | 2 | 140 | 578044932 | 54.71% |
| SI | 1076 | 10304 | 635 | 2079484501327 | 96.23% |
| SJ | 13 | 2 | 53 | 409093138 | 59.90% |
| SK | 1321 | 11147 | 1005 | 3009713982656 | 97.00% |
| SL | 133 | 359 | 123 | 26574406704 | 97.44% |
| SM | 82 | 180 | 116 | 202294775334 | 92.49% |
| SN | 125 | 1642 | 164 | 27150801478 | 98.14% |
| SO | 80 | 222 | 168 | 48239296833 | 99.13% |
| SR | 55 | 341 | 113 | 17736216883 | 98.63% |
| SS | 99 | 134 | 118 | 31071178797 | 98.69% |
| ST | 57 | 60 | 100 | 4759241771 | 96.15% |
| SV | 347 | 2793 | 212 | 211471365725 | 97.11% |
| SX | 55 | 144 | 88 | 30577673253 | 94.55% |
| SY | 299 | 5171 | 148 | 945674358834 | 99.67% |
| SZ | 82 | 242 | 116 | 34677424181 | 99.24% |
| TC | 51 | 57 | 91 | 1455637804 | 80.26% |
| TD | 100 | 133 | 113 | 13772342317 | 97.26% |
| TF | 6 | 0 | 43 | 307703826 | 59.79% |
| TG | 81 | 1403 | 121 | 26490082599 | 98.91% |
| TH | 2364 | 43373 | 1469 | 595952281906 | 95.75% |
| TJ | 173 | 409 | 178 | 641177552444 | 98.37% |
| TK | 33 | 15 | 123 | 4806755375 | 95.18% |
| TL | 87 | 120 | 120 | 43620053037 | 96.41% |
| TM | 70 | 126 | 114 | 68802790712 | 99.95% |
| TN | 153 | 30815 | 159 | 112477176892 | 99.73% |
| TO | 56 | 57 | 94 | 17543475241 | 99.19% |
| TR | 3739 | 68122 | 3182 | 23449743978610 | 92.51% |
| TT | 169 | 2226 | 169 | 1177297536581 | 70.56% |
| TV | 49 | 46 | 114 | 12222809127 | 79.20% |
| TW | 9336 | 160456 | 3204 | 11551238186946 | 98.78% |
| TZ | 496 | 4521 | 253 | 267356010870 | 98.37% |
| UA | 4917 | 34607 | 12156 | 11722138620581 | 93.75% |
| UG | 271 | 5771 | 289 | 132398094140 | 95.69% |
| UM | 11 | 2 | 85 | 338183209 | 60.20% |
| US | 136359 | 5875109 | 438372 | 4835430269584063 | 99.81% |
| UY | 251 | 10115 | 198 | 177579978819 | 99.81% |
| UZ | 564 | 1667 | 293 | 1083157470319 | 99.45% |
| VA | 42 | 51 | 122 | 103329006892 | 99.88% |
| VC | 84 | 103 | 95 | 69504730150 | 99.66% |
| VE | 1004 | 30412 | 678 | 2279260312001 | 99.47% |
| VG | 330 | 283 | 321 | 255457092658 | 90.51% |
| VI | 108 | 549 | 183 | 30619390027 | 96.85% |
| VN | 2265 | 65539 | 1821 | 1886294735220 | 98.88% |
| VU | 77 | 88 | 283 | 51953747759 | 82.19% |
| WF | 30 | 16 | 96 | 9102312490 | 87.99% |
| WS | 69 | 97 | 100 | 21856268587 | 92.77% |
| XK | 187 | 621 | 77 | 107511939066 | 67.02% |
| YE | 125 | 958 | 132 | 207086368317 | 99.82% |
| YT | 91 | 51 | 85 | 609366056 | 55.94% |
| ZA | 5363 | 116812 | 2097 | 41001985015020 | 85.49% |
| ZM | 325 | 6481 | 173 | 52818626386 | 93.66% |
| ZW | 274 | 951 | 275 | 65589107049 | 98.32% |

<!-- GEOIP-STATISTICS:END -->
