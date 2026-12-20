# frconfig

代理内核配置文件集合，基于 [XTLS/Xray-rules-dat](https://github.com/XTLS/Xray-rules-dat) 和 [zephyrx42/geodata](https://github.com/zephyrx42/geodata) 的 Geo 数据分流

## 目录结构

```text
mihomo/
  general-fakeip.yaml          mihomo 完整配置（fake-ip 模式）
xray/
  general-fakeip.json          Xray 完整配置（fake-ip 模式）
  general-realip.json          Xray 完整配置（real-ip 模式）
  onexray-template/            OneXray 模板（自定义路由 → 高级 JSON）
    fakeip.json
    realip.json
  v2rayn-template/             v2rayN 完整配置模板，附详细说明
    README.md
    xtun-fakeip.json / xtun-realip.json    Xray 原生 TUN
    stun-fakeip.json / stun-realip.json    经 28000 端口转发至 Xray
```

## 说明

- `fakeip` 与 `realip` 是两种 DNS 分流方案：前者用 FakeDNS 劫持域名解析、按域名分流，后者解析真实 IP、按 IP 分流
- 所有配置都使用 `geoip:in-cn` / `geosite:blocked-in-cn` 等分类，Geo 文件由配置内的 `geodata` 定时任务自动下载并热重载
- 配置内包含个人 DNS 上游和端口约定，使用前按自己的环境调整

## 使用

将对应文件粘贴到客户端或在启动时指定为配置即可：

- **mihomo**：作为配置文件加载
- **Xray / OneXray**：完整配置直接加载，模板粘贴到对应客户端的配置模板中
- **v2rayN**：按 [xray/v2rayn-template/README.md](xray/v2rayn-template/README.md) 中的步骤粘贴到完整配置模板
