# v2rayN 完整配置模板

本地混合监听端口 28000

v2rayN 可选 TUN 提供方，`Legacy TUN Protect / 旧版 Tun 保护`：

- **开启（默认）= sing-box 提供 TUN**，用 `stun-*`

- **关闭 = xray 提供 TUN**，用 `xtun-*`

| 文件               | 粘贴位置                                            | TUN 提供方         |
| ------------------ | --------------------------------------------------- | ------------------ |
| `xtun-fakeip.json` | 完整配置模板 → V2ray 标签页 → **右侧 TUN 配置模板** | Xray 原生          |
| `xtun-realip.json` | 同上                                                | Xray 原生          |
| `stun-fakeip.json` | 完整配置模板 → V2ray 标签页 → **左侧普通配置模板**  | sing-box（预内核） |
| `stun-realip.json` | 同上                                                | sing-box（预内核） |

`不添加非代理协议出站` 设为 `off`；`设置上游代理 tag` 留空

## DNS 劫持（开启旧版 Tun 保护时）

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
      }
    ],
    "rules": [],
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
      "mtu": 9000,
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
          "D:\\v2rayN-windows-64\\bin\\xray\\xray.exe",    // 示例，替换为内核绝对路径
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
