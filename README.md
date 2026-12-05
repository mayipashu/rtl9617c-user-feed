# rtl9617c-user-feed

User application packages for the TYFZA1 (RTL9617C) ImmortalWrt build, ported
from `mayipashu/PonWRT-TYFZA1`.  Add to `feeds.conf.default`:

```
src-git user https://github.com/mayipashu/rtl9617c-user-feed.git
```

## Packages

| Package | Notes |
| --- | --- |
| `lucky` | aarch64: vendored 3.0.0; arm/armv7: official 3.5.0 pinned by hash. Pinned so upstream swaps cannot change the image |
| `luci-app-lucky` | LuCI frontend |
| `rtp2httpd` | IPTV RTP/RTSP -> HTTP; source pinned to `mayipashu/rtp2httpd@687c125c` (`--proxy-logo` default-on) |
| `luci-app-rtp2httpd` | LuCI frontend |
| `filebrowser` | file browser, pinned 2.43.0 (arm64 for TYFZA1, armv7 for HL202) |
| `luci-app-filebrowser-service` | LuCI frontend |
| `easytier` | mesh VPN, pinned 2.7.0 (prebuilt from EasyTier releases; armv7hf on 32-bit ARM) |
| `luci-app-easytier` | LuCI frontend |
| `luci-app-mesh` | mesh control panel |
| `luci-app-syncthing` | syncthing LuCI frontend (daemon from packages feed) |
| `luci-app-timecontrol` | internet time control |
| `tinc` | tinc 1.1pre18 fork `mayipashu/tinc@91a118aa` (config.toml, shared-secret, TCPOnly) |
| `luci-app-tinc` | LuCI frontend for the tinc fork |

## Conflicts

`tinc` intentionally overrides the `immortalwrt/packages` feed version.  After
`scripts/feeds install -a`, force the local copy with:

```sh
scripts/feeds install -a -f -p user
```

`easytier` reads its version from `version.mk` at the feed root.
