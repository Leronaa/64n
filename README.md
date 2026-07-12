# Nintendo 64 CDN library

This repository hosts 176 emulator-ready games. `config.json`
contains commit-pinned jsDelivr links and Google's Android test interstitial ID.

Large ROMs are split into 10 MiB chunks with checksum manifests. Every served
file is below 20 MiB. Independent orphan branches keep each jsDelivr package
tree below 145 MiB:

- `main`: `18b7b916c71a5ffdacf4802d9925828d2137dea9`
- `shard-01`: `dcc9a409415ff2729bfa58546b676097bd71d95a`
- `shard-02`: `d08bd8cb5fc7f4413314db18b5f00580ebfa8826`
- `shard-03`: `5537626cf674aab81802d3df5a62697da3176454`
- `shard-04`: `2ef2d655aa04cb0967d83021535d2e7dc0b00438`
- `shard-05`: `90f3ea8f88eededa88617e56c4fda599b7d815c7`
- `shard-06`: `eba2e7597a19b082e79b9375db81711a20357b46`
- `shard-07`: `9907f35e4b037e3aaf4754c94c353e88af26be3c`
- `shard-08`: `8631a67db27731a7cf89cfaab7c18e227782e770`
- `shard-09`: `223dedb41171e4fe0dac7807bdcdcaa5b3566d21`
- `shard-10`: `68e441f2f137595158ddc78ca3b3b54a0d0c0537`
- `shard-11`: `4441efc312874890636c71c18feb48b89ff9eeb2`
- `shard-12`: `8559b68de244ef1a3975ac5f7b68b18ca72ee70e`
- `shard-13`: `5d693cdbd95cfb22020d0e4186fa30678e726d0c`
- `shard-14`: `a10cd340dad8adaa345ee0ff0421838df4a32a1b`
- `shard-15`: `a40a5962e33af57ac641af798899dff6a13d1b01`
- `shard-16`: `d9ea75d19d6d03efd0d5c807bf777057fb0bbec1`
- `shard-17`: `a0340635d6e1d9f0497bf5c1ce23c7271b72b717`
- `shard-18`: `63b8e1d9ab07ac68ad44d10a12a30d2978971b4d`

`Pokemon Jupiter` is excluded because its ZIP contains only an IPS patch.
The original source files were not modified.
