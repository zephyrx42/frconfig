# v2rayN 完整配置模板

## 首次使用

模板使用 XTLS/Xray-rules-dat 的 `geoip:in-cn`、`geosite:blocked-in-cn` 等分类，v2rayN 自带的 Geo 文件（Loyalsoldier）没有这些分类，Xray 启动时会报 `list not found in geoip.dat: IN-CN` / `list not found in geosite.dat: BLOCKED-IN-CN` 并拒绝启动。模板里的 `geodata` 只按 `cron` 更新**已存在**的文件，不会在启动时补下载缺失的文件或分类，所以首次使用前需要手动放入这两个文件：

1. 下载 `.dat` 文件（以下两组地址均可用，任选其一）：
   - `geoip.dat`(**下载后重命名为 `geoip.dat`**)：<https://cdn.jsdelivr.net/gh/XTLS/Xray-rules-dat@release/geoip/geoip-lite.dat>（备选 <https://github.com/XTLS/Xray-rules-dat/releases/latest/download/geoip-lite.dat>）
   - `geosite.dat`：<https://cdn.jsdelivr.net/gh/zephyrx42/geodata@release/geosite/geosite.dat>（备选 <https://github.com/zephyrx42/geodata/releases/latest/download/geosite.dat>）
2. 覆盖到 v2rayN 程序目录下的 `bin/geoip.dat` 和 `bin/geosite.dat`（不是 `bin/xray/`，文件名全小写）
3. 重启 v2rayN / 内核

之后模板里的 `geodata` 会在每天 04:00 自动下载并热重载这两个文件，无需再手动更新

> **不要用 v2rayN 自己的 Geo 文件更新覆盖它们**：`设置` 里的 `自动更新 Geo 文件的间隔 (小时)` 保持 `0`；不要勾选检查更新里的 `GeoFiles`；也不要使用区域预设（Default / Russia / Iran），它们会重新下载并覆盖 `bin` 下的两个文件。若已执行，按上面步骤重新放置即可

同时在 `设置` 里将本地混合监听端口设为 28000

## 方案选择

v2rayN 可选 TUN 提供方，`Legacy TUN Protect / 旧版 Tun 保护`：

- **开启（默认）= sing-box 提供 TUN**，用 `stun-*`

- **关闭 = xray 提供 TUN**，用 `xtun-*`

使用 Xray 原生 TUN 更简洁，但性能逊于 sing-box TUN，使用 sing-box TUN 需参照下一节进行设置

| 文件               | 粘贴位置                                            | TUN 提供方         |
| ------------------ | --------------------------------------------------- | ------------------ |
| `xtun-fakeip.json` | 完整配置模板 → V2ray 标签页 → **右侧 TUN 配置模板** | Xray 原生          |
| `xtun-realip.json` | 同上                                                | Xray 原生          |
| `stun-fakeip.json` | 完整配置模板 → V2ray 标签页 → **左侧普通配置模板**  | sing-box（预内核） |
| `stun-realip.json` | 同上                                                | sing-box（预内核） |

V2ray 标签页下方的 **`不添加非代理协议出站` 需设为 `on`**；`设置上游代理 tag` 留空

## 仅当 sing-box 提供 TUN 时

sing-box 预内核默认把 TUN 里的 DNS 劫持进自身 DNS 模块，需要配置 singbox tun config template json，将其送入 28000 由 xray 处理

打开完整配置模板 → sing-box 标签页 → **右侧 TUN 配置模板**，去除注释填入：

```jsonc
{
  "log": {
    "level": "warn",
    "timestamp": true
  },
  "dns": {
    "servers": [
      {
        "tag": "xray-dns",
        "type": "udp",
        "server": "8.8.8.8",
        "server_port": 53,
        "detour": "proxy"
      },
      {
        "tag": "direct-dns",
        "type": "udp",
        "server": "223.5.5.5",
        "server_port": 53
      }
    ],
    "rules": [
      {
        "domain_suffix": [], // 填入节点的主域名(如 address 为 abc.example.com，则填入 example.com)
        "server": "direct-dns"
      }
    ],
    "final": "xray-dns",
    "strategy": "prefer_ipv4",
    "cache_capacity": 0
  },
  "inbounds": [
    {
      "type": "tun",
      "tag": "tun",
      "interface_name": "singbox_tun",
      "address": ["172.18.0.1/30", "3fff::172:18:0:1/126"],
      "mtu": 1500,
      "auto_route": true,
      "strict_route": true,
      "stack": "gvisor"
    }
  ],
  "outbounds": [],
  /*
  出站自动填充
  {
    "type": "socks",
    "tag": "proxy",
    "server": "127.0.0.1",
    "server_port": 28000,
    "version": "5"
  },
  {
    "type": "direct",
    "tag": "direct"
  }
  */
  "endpoints": [],
  "route": {
    "auto_detect_interface": true,
    "default_domain_resolver": "direct-dns", // 防报错
    "rules": [
      {
        "network": ["udp"],
        "port": [135, 137, 138, 139, 5353],
        "action": "reject"
      },
      {
        "ip_cidr": ["224.0.0.0/3", "ff00::/8"],
        "action": "reject"
      },
      {
        "ip_cidr": ["172.18.0.1/32", "3fff::172:18:0:1/128"],
        "action": "reject",
        "method": "drop"
      },
      {
        "outbound": "direct",
        "process_path": [
          "D:\\v2rayN-windows-64\\bin\\xray\\xray.exe", // 示例，替换为真实路径
          "D:\\v2rayN-windows-64\\bin\\sing_box\\sing-box.exe"
        ]
      },
      {
        "action": "sniff"
      },
      {
        "type": "logical",
        "mode": "or",
        "action": "hijack-dns",
        "rules": [{ "port": [53] }, { "protocol": ["dns"] }]
      },
      {
        "outbound": "proxy",
        "ip_cidr": ["198.19.0.0/16", "2001:2::/48"]
      }
    ],
    "final": "proxy",
    "rule_set": []
  },
  "experimental": {
    "clash_api": {
      "external_controller": "127.0.0.1:28006"
    }
  }
}
```

sing-box 标签页下方的 **`不添加非代理协议出站` 保持 `off`**；`设置上游代理 tag` 留空
