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

Last run: `2026-12-15T18:21:49Z`

Input rows: **50635755** · Published blocks: **2265588**

### Source availability

| Source | Status | IPv4 rows | IPv6 rows | Rejected | No country | Bytes | Details |
|---|---:|---:|---:|---:|---:|---:|---|
| DB-IP via sapics IPv4 | fresh | 602571 | 0 | 0 | 0 | 11167819 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv4.csv |
| DB-IP via sapics IPv6 | fresh | 0 | 791028 | 0 | 0 | 19913416 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/dbip-country/dbip-country-ipv6.csv |
| DB-IP via tdulcet IPv4 | fresh | 602571 | 0 | 0 | 0 | 7676198 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false |
| DB-IP via tdulcet IPv6 | fresh | 0 | 791028 | 0 | 0 | 23768430 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false |
| GeoLite2 via sapics IPv4 | fresh | 573530 | 0 | 0 | 0 | 11344062 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv4.csv |
| GeoLite2 via sapics IPv6 | fresh | 0 | 492233 | 0 | 0 | 15511494 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/geolite2-country/geolite2-country-ipv6.csv |
| GeoLite2 via tdulcet IPv4 | fresh | 575008 | 0 | 0 | 0 | 12041608 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false |
| GeoLite2 via tdulcet IPv6 | fresh | 0 | 492337 | 0 | 0 | 33971253 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false |
| Server-Country via sapics IPv4 | fresh | 413751 | 0 | 0 | 0 | 9027510 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv4.csv |
| Server-Country via sapics IPv6 | fresh | 0 | 495089 | 0 | 1 | 16318112 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/server-country/server-country-ipv6.csv |
| Geo-Whois-ASN-Country IPv4 | fresh | 413046 | 0 | 0 | 0 | 6151366 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false |
| Geo-Whois-ASN-Country IPv6 | fresh | 0 | 492931 | 0 | 1 | 19138737 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false |
| User-Country IPv4 | fresh | 432927 | 0 | 0 | 0 | 9441780 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv4.csv |
| User-Country IPv6 | fresh | 0 | 588489 | 0 | 1 | 17571497 | https://raw.githubusercontent.com/sapics/ip-location-db/refs/heads/main/user-country/user-country-ipv6.csv |
| IP to ASN Country IPv4 | fresh | 723572 | 0 | 0 | 1487 | 9631726 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false |
| IP to ASN Country IPv6 | fresh | 0 | 288172 | 0 | 116 | 8266337 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false |
| IPtoASN via sapics IPv4 CSV | fresh | 321327 | 0 | 0 | 0 | 7039331 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv4.csv |
| IPtoASN via sapics IPv6 CSV | fresh | 0 | 84215 | 0 | 0 | 3672965 | https://github.com/sapics/ip-location-db/releases/download/latest/iptoasn-country-ipv6.csv |
| IPINFO via tdulcet IPv4 | fresh | 1158580 | 0 | 0 | 0 | 14548920 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false |
| IPINFO via tdulcet IPv6 | fresh | 0 | 1795828 | 0 | 0 | 42985137 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false |
| IPinfo via xream MMDB | fresh | 955329 | 2063526 | 0 | 17 | 18149674 | https://github.com/xream/geoip/releases/latest/download/ipinfo.country.mmdb |
| IPINFO Lite CSV | fresh | 1517791 | 2039625 | 0 | 0 | 169475830 | https://github.com/alice39s/ipinfo-csv-lite/releases/latest/download/ipinfo-lite.csv |
| IP2Location IPv4 | fresh | 389281 | 0 | 0 | 0 | 6108431 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false |
| IP2Location IPv6 | fresh | 0 | 1693254 | 0 | 0 | 27299712 | https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false |
| IP2Location Lite via xream MMDB | fresh | 384815 | 1499498 | 0 | 314195 | 13193749 | https://github.com/xream/geoip/releases/latest/download/ip2location.country.mmdb |
| IPLocate | fresh | 597689 | 1385999 | 0 | 0 | 15877112 | https://github.com/iplocate/ip-address-databases/raw/refs/heads/main/ip-to-country/ip-to-country.mmdb |
| IPGeo | fresh | 179717 | 70072 | 0 | 0 | 3418158 | https://github.com/analogic/ipgeo/raw/refs/heads/master/ipgeo-country.mmdb |
| IPRanges | fresh | 304860 | 325451 | 0 | 8 | 29402170 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.json |
| IPRanges country CSV | fresh | 304860 | 325451 | 0 | 8 | 13467594 | https://raw.githubusercontent.com/hexydec/ip-ranges/main/output/countries.csv |
| Clang CN | fresh | 4300 | 1953 | 0 | 0 | 101641 | https://ispip.clang.cn/all_cn_ipv46.txt |
| CHNRoutes2 | fresh | 3861 | 0 | 0 | 0 | 81981 | https://github.com/misakaio/chnroutes2/raw/refs/heads/master/chnroutes.mmdb |
| SYPEX Country | fresh | 327987 | 0 | 0 | 0 | 537802 | https://sypexgeo.net/files/SxGeoCountry.zip |
| IP66 | fresh | 13454246 | 438220 | 0 | 502137 | 108702405 | https://downloads.ip66.dev/db/ip66.mmdb |
| IANA IP Blocks | fresh | 263492 | 71350 | 0 | 9 | 34740030 | https://raw.githubusercontent.com/HotCakeX/Official-IANA-IP-blocks/refs/heads/main/JSON/global.json |
| IP-Geolocation-DB | fresh | 923960 | 763194 | 0 | 1370 | 15398223 | https://github.com/HostByBelle/IP-Geolocation-DB/releases/latest/download/cc0-pddl-country-asn-both-variant-1.mmdb |
| IPAPI.IS IPv4 | fresh | 4957269 | 0 | 0 | 0 | 66550081 | https://ipapi.is/data/geolocationDatabaseIPv4.csv.zip |
| IPAPI.IS IPv6 | fresh | 0 | 1380534 | 0 | 0 | 11707152 | https://ipapi.is/data/geolocationDatabaseIPv6.csv.zip |
| IP2Region | fresh | 803015 | 0 | 0 | 0 | 11123858 | https://github.com/adysec/IP_database/raw/refs/heads/main/ip2region/ip2region.xdb |
| gaoyifan China operator IPv4+IPv6 | fresh | 4138 | 1582 | 0 | 0 | 91584 | https://raw.githubusercontent.com/gaoyifan/china-operator-ip/ip-lists/china46.txt |
| Iran CIDRs by parsamoh | fresh | 1751 | 578 | 0 | 0 | 36111 | https://github.com/parsamoh/geoip/releases/latest/download/iran-cidr.txt |
| GeoLite2 Country via P3TERX | fresh | 575795 | 493079 | 0 | 0 | 3407355 | https://github.com/P3TERX/GeoLite.mmdb/releases/latest/download/GeoLite2-Country.mmdb |

### Assignment evidence

| Method | IPv4 blocks | IPv4 addresses | IPv6 blocks | IPv6 addresses |
|---|---:|---:|---:|---:|
| geolocation | 600557 | 3702257408 | 1664781 | 293421847207842436812546030166054273024 |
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
| AD | 230 | 305 | 185 | 43595028548 | 93.10% |
| AE | 2921 | 25653 | 2171 | 12864759632922 | 90.56% |
| AF | 246 | 879 | 480 | 120925209455 | 97.50% |
| AG | 169 | 315 | 200 | 40361905208 | 65.29% |
| AI | 49 | 46 | 100 | 5530797110 | 81.81% |
| AL | 574 | 1400 | 1287 | 2504568661656 | 95.03% |
| AM | 440 | 2401 | 531 | 1344800714952 | 95.03% |
| AO | 542 | 5125 | 400 | 147385897560 | 98.76% |
| AQ | 67 | 7 | 372 | 168053305 | 42.73% |
| AR | 3787 | 77038 | 2082 | 23592270104601 | 98.95% |
| AS | 46 | 29 | 329 | 8656536770 | 99.76% |
| AT | 4680 | 45401 | 4037 | 10574510306966 | 97.27% |
| AU | 13454 | 220393 | 72421 | 2314324932195318233 | 100.00% |
| AW | 49 | 450 | 96 | 11221943347 | 94.38% |
| AX | 67 | 120 | 133 | 69187880012 | 75.83% |
| AZ | 405 | 3065 | 361 | 1964000625272 | 97.66% |
| BA | 340 | 3268 | 234 | 829438225802 | 95.31% |
| BB | 197 | 509 | 112 | 69083614766 | 99.96% |
| BD | 2726 | 8333 | 2243 | 3596044857827 | 96.38% |
| BE | 8887 | 59498 | 2699 | 35225064358285 | 60.30% |
| BF | 138 | 1630 | 158 | 90614310197 | 99.82% |
| BG | 2346 | 16719 | 1378 | 5116230986598 | 96.31% |
| BH | 325 | 4984 | 263 | 401970985810 | 98.03% |
| BI | 71 | 168 | 116 | 26271300137 | 93.69% |
| BJ | 102 | 624 | 138 | 56219725104 | 97.18% |
| BL | 25 | 10 | 86 | 730940461 | 64.22% |
| BM | 300 | 501 | 116 | 43160601912 | 99.74% |
| BN | 122 | 877 | 188 | 25987807284 | 99.58% |
| BO | 328 | 4742 | 228 | 167838433888 | 98.21% |
| BQ | 41 | 103 | 76 | 21533770801 | 91.93% |
| BR | 11268 | 333795 | 34633 | 37206802842347 | 99.43% |
| BS | 151 | 637 | 180 | 17667300944 | 84.86% |
| BT | 132 | 226 | 160 | 60532669007 | 99.65% |
| BV | 0 | 0 | 11 | 18022405 | 34.38% |
| BW | 218 | 719 | 149 | 82795374891 | 97.76% |
| BY | 396 | 7411 | 433 | 700052470058 | 99.49% |
| BZ | 240 | 470 | 174 | 188424884042 | 89.68% |
| CA | 20421 | 283981 | 22076 | 6417887391198 | 96.07% |
| CC | 13 | 0 | 50 | 443434005 | 41.69% |
| CD | 266 | 942 | 201 | 150970384725 | 99.83% |
| CF | 62 | 41 | 103 | 418940969 | 47.62% |
| CG | 85 | 582 | 125 | 36743063599 | 97.36% |
| CH | 7131 | 98891 | 55557 | 15878800075599137303 | 99.98% |
| CI | 350 | 6838 | 173 | 194641802551 | 99.05% |
| CK | 42 | 41 | 85 | 8650114095 | 99.77% |
| CL | 2081 | 41405 | 1408 | 1411126886176 | 96.91% |
| CM | 205 | 2426 | 166 | 67772200013 | 98.26% |
| CN | 6991 | 1347588 | 13388 | 294839988811337 | 99.94% |
| CO | 3195 | 70381 | 1826 | 2011655503534 | 98.10% |
| CR | 625 | 9167 | 342 | 461373398634 | 97.40% |
| CU | 69 | 1017 | 128 | 26412302648 | 99.21% |
| CV | 90 | 241 | 112 | 13570755631 | 97.64% |
| CW | 138 | 720 | 104 | 62810326060 | 92.68% |
| CX | 13 | 0 | 75 | 444285985 | 41.75% |
| CY | 704 | 4139 | 702 | 6212307560053 | 94.43% |
| CZ | 3807 | 33817 | 7015 | 13296853566175 | 97.64% |
| DE | 38363 | 552941 | 82029 | 115273221170945 | 96.18% |
| DJ | 79 | 287 | 135 | 9429470256 | 96.02% |
| DK | 4265 | 50379 | 1927 | 9568705499222 | 93.35% |
| DM | 78 | 71 | 124 | 44085038637 | 73.30% |
| DO | 738 | 8165 | 639 | 945351663072 | 99.05% |
| DZ | 240 | 18717 | 241 | 48041153710 | 93.26% |
| EC | 1107 | 11308 | 626 | 1171281401674 | 98.85% |
| EE | 1310 | 6509 | 1582 | 2908896964323 | 93.92% |
| EG | 821 | 94828 | 386 | 17726535139990 | 100.00% |
| EH | 11 | 0 | 52 | 28001303 | 51.30% |
| ER | 54 | 29 | 104 | 469064746 | 54.98% |
| ES | 11252 | 139499 | 6870 | 26176903899075 | 97.26% |
| ET | 113 | 1485 | 134 | 1117101057079 | 99.99% |
| FI | 3916 | 59031 | 46338 | 6806823618302 | 97.47% |
| FJ | 119 | 590 | 131 | 43051536172 | 99.92% |
| FK | 46 | 26 | 81 | 194266151 | 48.19% |
| FM | 61 | 48 | 119 | 8653982779 | 79.90% |
| FO | 54 | 183 | 84 | 107836556587 | 99.76% |
| FR | 24837 | 325749 | 17266 | 67831462820985 | 98.39% |
| GA | 96 | 1557 | 109 | 35365297446 | 94.85% |
| GB | 40559 | 497460 | 43308 | 106330705174817 | 92.65% |
| GD | 109 | 128 | 114 | 82388995627 | 97.15% |
| GE | 500 | 5127 | 371 | 1827366277239 | 96.22% |
| GF | 314 | 298 | 78 | 22881972263 | 97.63% |
| GG | 107 | 266 | 94 | 111745942830 | 81.79% |
| GH | 375 | 8925 | 270 | 1232150035042 | 99.80% |
| GI | 158 | 330 | 108 | 197625168938 | 90.93% |
| GL | 99 | 144 | 173 | 43305116098 | 99.57% |
| GM | 90 | 1098 | 118 | 39408623401 | 99.04% |
| GN | 90 | 172 | 124 | 52158815273 | 96.14% |
| GP | 255 | 871 | 104 | 54037615670 | 73.82% |
| GQ | 70 | 95 | 99 | 9058491433 | 97.67% |
| GR | 1531 | 23160 | 798 | 2587923105508 | 96.81% |
| GS | 7 | 2 | 39 | 39923732 | 72.17% |
| GT | 728 | 2906 | 398 | 327626004083 | 99.42% |
| GU | 108 | 1008 | 131 | 34613716168 | 99.64% |
| GW | 68 | 42 | 106 | 8957697069 | 98.43% |
| GY | 68 | 288 | 115 | 30315727916 | 99.58% |
| HK | 12917 | 96358 | 8082 | 5320202416096 | 86.48% |
| HM | 1 | 2 | 4 | 33619969 | 46.65% |
| HN | 851 | 2004 | 291 | 404881954457 | 93.94% |
| HR | 907 | 9703 | 470 | 1556696330235 | 97.11% |
| HT | 80 | 624 | 147 | 26156289599 | 93.74% |
| HU | 2016 | 23363 | 1166 | 3247194922576 | 98.41% |
| ID | 7132 | 79450 | 5421 | 3841627407384 | 98.03% |
| IE | 7713 | 70246 | 8086 | 5046547436807 | 88.40% |
| IL | 2525 | 36334 | 1955 | 4334236094500 | 97.59% |
| IM | 420 | 492 | 225 | 365434119230 | 95.64% |
| IN | 13415 | 197593 | 16198 | 29263245855664 | 97.59% |
| IO | 36 | 14 | 76 | 4352836647 | 99.56% |
| IQ | 635 | 3343 | 897 | 3552886100546 | 96.25% |
| IR | 1972 | 42746 | 1020 | 17026540487226 | 98.39% |
| IS | 344 | 3640 | 473 | 1562920439747 | 97.27% |
| IT | 10041 | 227360 | 9214 | 47054038026416 | 99.00% |
| JE | 145 | 641 | 126 | 219286979888 | 95.83% |
| JM | 277 | 1133 | 153 | 1121797705300 | 99.97% |
| JO | 444 | 2700 | 268 | 1121523291488 | 97.91% |
| JP | 12203 | 782355 | 12961 | 53236297424438 | 88.25% |
| KE | 1255 | 25174 | 739 | 717939002179 | 98.66% |
| KG | 254 | 1189 | 218 | 528811380326 | 99.41% |
| KH | 552 | 2002 | 313 | 426016883315 | 81.41% |
| KI | 83 | 36 | 147 | 13488770125 | 97.65% |
| KM | 74 | 52 | 89 | 8940828709 | 98.48% |
| KN | 92 | 101 | 115 | 35512995127 | 55.51% |
| KP | 10 | 12 | 405 | 355074366 | 41.97% |
| KR | 3986 | 454512 | 3447 | 22759615020953 | 99.80% |
| KW | 435 | 7578 | 221 | 873402901436 | 99.94% |
| KY | 123 | 452 | 111 | 17547150641 | 99.78% |
| KZ | 1359 | 14024 | 1168 | 3201874948898 | 86.35% |
| LA | 154 | 398 | 156 | 120897616175 | 88.26% |
| LB | 403 | 2392 | 306 | 2981321358145 | 98.48% |
| LC | 114 | 168 | 104 | 78094486821 | 97.67% |
| LI | 300 | 456 | 223 | 399516882986 | 94.28% |
| LK | 274 | 2329 | 1844 | 76964364665 | 96.80% |
| LR | 95 | 443 | 116 | 26325867821 | 99.07% |
| LS | 80 | 508 | 99 | 26506922025 | 98.60% |
| LT | 1474 | 11789 | 1016 | 4320004382852 | 83.24% |
| LU | 1572 | 6638 | 756 | 2226897589386 | 96.69% |
| LV | 1250 | 8184 | 771 | 3059851394102 | 67.06% |
| LY | 157 | 1924 | 116 | 99184726077 | 89.74% |
| MA | 365 | 48142 | 273 | 1166408392348 | 99.94% |
| MC | 272 | 284 | 126 | 146147120684 | 98.99% |
| MD | 759 | 4937 | 999 | 5983018138981 | 72.04% |
| ME | 161 | 819 | 150 | 343714654010 | 99.99% |
| MF | 64 | 107 | 85 | 5125391403 | 94.38% |
| MG | 94 | 2307 | 126 | 22532903476 | 98.07% |
| MH | 57 | 105 | 89 | 4492589097 | 97.72% |
| MK | 268 | 2796 | 206 | 1134192867157 | 97.84% |
| ML | 87 | 388 | 97 | 22245244973 | 98.28% |
| MM | 459 | 1170 | 354 | 352809140606 | 97.90% |
| MN | 233 | 734 | 282 | 133557155944 | 99.35% |
| MO | 109 | 1494 | 748 | 38737576529 | 99.55% |
| MP | 23 | 7 | 80 | 4489162796 | 97.76% |
| MQ | 278 | 807 | 74 | 104503084066 | 89.79% |
| MR | 88 | 233 | 107 | 26272222251 | 99.16% |
| MS | 33 | 15 | 77 | 329925932 | 44.85% |
| MT | 324 | 2669 | 239 | 491271624504 | 94.27% |
| MU | 2002 | 23723 | 8252 | 4455140278307131 | 100.00% |
| MV | 121 | 404 | 140 | 17544966197 | 98.88% |
| MW | 122 | 2199 | 150 | 1241650153521 | 99.87% |
| MX | 4630 | 122765 | 2650 | 3672027540887 | 96.79% |
| MY | 2783 | 34942 | 1747 | 911276926695 | 96.17% |
| MZ | 188 | 1910 | 212 | 69272571966 | 97.50% |
| NA | 232 | 1861 | 193 | 28789295412 | 99.92% |
| NC | 85 | 571 | 117 | 47598011700 | 99.75% |
| NE | 69 | 218 | 100 | 21726378021 | 99.46% |
| NF | 36 | 2 | 80 | 42943533 | 60.09% |
| NG | 1112 | 12933 | 756 | 600014473106 | 98.31% |
| NI | 175 | 1735 | 128 | 94841818427 | 98.35% |
| NL | 22985 | 214976 | 434708 | 8406622871979423 | 99.95% |
| NO | 3341 | 64079 | 2595 | 10998624320375 | 97.02% |
| NP | 467 | 2399 | 354 | 426039287907 | 94.38% |
| NR | 58 | 53 | 102 | 8651295790 | 89.83% |
| NU | 35 | 11 | 78 | 4354688040 | 99.55% |
| NZ | 2251 | 28858 | 1785 | 1352431888184 | 95.93% |
| OM | 309 | 4425 | 216 | 590866399311 | 96.00% |
| PA | 573 | 7063 | 476 | 426884468327 | 93.54% |
| PE | 1310 | 14779 | 920 | 1081275153258 | 96.55% |
| PF | 94 | 313 | 152 | 21847688285 | 99.13% |
| PG | 242 | 349 | 166 | 73153329485 | 91.91% |
| PH | 2250 | 26782 | 1513 | 1059299904279 | 97.57% |
| PK | 1424 | 23356 | 755 | 906972221694 | 98.13% |
| PL | 8676 | 83219 | 5006 | 28673069564572 | 97.08% |
| PM | 37 | 25 | 84 | 4371531052 | 99.31% |
| PN | 12 | 3 | 47 | 190923797 | 47.62% |
| PR | 670 | 4569 | 388 | 230391911068 | 98.76% |
| PS | 330 | 3303 | 177 | 979311220044 | 93.84% |
| PT | 1928 | 27045 | 1443 | 3370119622984 | 93.12% |
| PW | 49 | 40 | 92 | 8800974892 | 98.76% |
| PY | 458 | 5090 | 284 | 451320146742 | 97.56% |
| QA | 524 | 5173 | 342 | 560643752682 | 95.18% |
| RE | 474 | 2244 | 107 | 129602674327 | 88.82% |
| RO | 4009 | 28359 | 2087 | 5642544707552 | 95.64% |
| RS | 1053 | 9080 | 1306 | 1917319548323 | 96.29% |
| RU | 13577 | 181137 | 16621 | 54400081327492 | 91.87% |
| RW | 142 | 1270 | 137 | 1147280378154 | 99.91% |
| SA | 1698 | 48955 | 858 | 2810908846741 | 97.05% |
| SB | 68 | 71 | 108 | 17664527655 | 98.64% |
| SC | 777 | 2620 | 2761 | 2211663264068 | 66.64% |
| SD | 128 | 7412 | 119 | 69323669812 | 97.59% |
| SE | 12009 | 123694 | 54733 | 30463469053657 | 79.91% |
| SG | 10295 | 112385 | 52301 | 134121419608759 | 98.77% |
| SH | 14 | 2 | 130 | 224478212 | 48.24% |
| SI | 1107 | 10297 | 686 | 2069682005328 | 96.22% |
| SJ | 13 | 2 | 45 | 39928850 | 80.02% |
| SK | 1297 | 11128 | 913 | 3006094691373 | 97.25% |
| SL | 139 | 358 | 121 | 26305842224 | 97.74% |
| SM | 84 | 180 | 119 | 201959233062 | 92.19% |
| SN | 126 | 1644 | 148 | 26764420166 | 98.52% |
| SO | 79 | 218 | 154 | 47836531007 | 99.47% |
| SR | 63 | 340 | 114 | 17417255219 | 99.34% |
| SS | 93 | 134 | 114 | 30433380397 | 99.52% |
| ST | 58 | 60 | 97 | 4373171243 | 99.44% |
| SV | 344 | 2792 | 202 | 211119128157 | 97.18% |
| SX | 56 | 128 | 81 | 30258709541 | 94.93% |
| SY | 290 | 5168 | 129 | 945271656498 | 99.68% |
| SZ | 88 | 239 | 112 | 34291288117 | 99.70% |
| TC | 44 | 57 | 85 | 1269908780 | 81.43% |
| TD | 89 | 132 | 111 | 13151325229 | 99.05% |
| TF | 6 | 0 | 41 | 39268354 | 51.24% |
| TG | 81 | 1403 | 119 | 26254941479 | 99.18% |
| TH | 2347 | 43354 | 1355 | 595814580379 | 95.87% |
| TJ | 176 | 410 | 168 | 640774852157 | 98.39% |
| TK | 28 | 15 | 87 | 4487070767 | 97.78% |
| TL | 98 | 123 | 113 | 43284379693 | 96.58% |
| TM | 76 | 125 | 117 | 68903259447 | 99.85% |
| TN | 157 | 30816 | 157 | 112324021820 | 99.78% |
| TO | 63 | 57 | 96 | 17241290793 | 99.88% |
| TR | 3675 | 68091 | 2776 | 23925441493094 | 92.60% |
| TT | 164 | 2232 | 164 | 1176962059844 | 70.56% |
| TV | 57 | 46 | 121 | 12241292327 | 84.09% |
| TW | 9253 | 160403 | 3469 | 11564561964750 | 98.77% |
| TZ | 459 | 4500 | 240 | 262690554742 | 98.81% |
| UA | 4932 | 34848 | 3259 | 11577764649119 | 94.22% |
| UG | 274 | 5772 | 277 | 131592687931 | 95.24% |
| UM | 11 | 2 | 69 | 54084647 | 67.02% |
| US | 132924 | 5874307 | 522897 | 4835772373710720 | 99.81% |
| UY | 257 | 10107 | 191 | 177210423290 | 99.90% |
| UZ | 552 | 1668 | 276 | 1083006035563 | 99.45% |
| VA | 64 | 56 | 117 | 103294190892 | 99.89% |
| VC | 84 | 103 | 95 | 69185784870 | 99.85% |
| VE | 940 | 30403 | 661 | 2274864091584 | 99.52% |
| VG | 317 | 304 | 300 | 306660959281 | 83.18% |
| VI | 106 | 549 | 155 | 30300611655 | 97.28% |
| VN | 2243 | 65541 | 1829 | 1886724891643 | 98.87% |
| VU | 85 | 88 | 305 | 51635081007 | 82.73% |
| WF | 26 | 16 | 90 | 8783414314 | 89.08% |
| WS | 76 | 97 | 102 | 21553101099 | 93.24% |
| XK | 151 | 624 | 77 | 107511939066 | 66.37% |
| YE | 121 | 956 | 136 | 206750826557 | 99.88% |
| YT | 102 | 83 | 74 | 223293480 | 52.19% |
| ZA | 5165 | 116867 | 2013 | 41005859266299 | 85.48% |
| ZM | 417 | 6487 | 157 | 52365398354 | 93.97% |
| ZW | 275 | 954 | 271 | 65169115497 | 98.58% |

<!-- GEOIP-STATISTICS:END -->
