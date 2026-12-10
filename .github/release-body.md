## mihomo-tray {{TAG}}

Windows 10/11 平台下**开箱即用、100% 绿色便携（Portable）** 的 [mihomo](https://github.com/MetaCubeX/mihomo) 系统托盘控制程序，基于 **Rust 1.100**（`edition = "2024"`）构建，无安装依赖、无常驻 Windows 服务、不写入 `%APPDATA%`。

---

### {{TAG}} 内置便携包组件

- **托盘主程序**：`mihomo-tray.exe`（已嵌入应用图标与 DPI 清单）
- **mihomo 内核**：`core/mihomo-windows-amd64-v3.exe`（`{{MIHOMO_TAG}}`）
- **WebUI 面板**：`ui/`（`Zephyruso/zashboard` `{{ZASHBOARD_TAG}}` `dist-no-fonts`）
- **默认配置与轻量化分流数据**：`config/config.yaml` + `rules/*.mrs`（`private` / `private-ip` / `cn` / `cn-ip` / `category-ai-!cn` / `google` / `binance` 二进制 `.mrs` 规则集，无需 `Country.mmdb` 与 `category-ads`，支持 24h 自动更新且大幅降低内存与安装包体积）

### 本次更新（{{TAG}}）

- **默认规则与分组增强**：
  - 新增 **`🟡Binance`** 独立 `fallback` 分组（按 `fapi.binance.com/fapi/v1/ping` 健康检查并自动排除受限地区节点，支持多订阅自动挂载与占位恢复），`binance` 规则直连该分组；
  - 新增 `google` 二进制 `.mrs` 规则集并指向 **`🤖AI`** 分组。
- **默认配置轻量化与内存优化**：
  - 移除超大广告规则集 `category-ads.mrs`；
  - 用轻量化 `geoip/private.mrs`（`private-ip`）与 `geoip/cn.mrs`（`cn-ip`）替换 `Country.mmdb` 及 `GEOIP` 规则，启动不再加载 GeoIP 库；
  - 将默认日志级别调整为 `log-level: warning`，并精简冗余的默认 `geo*` 与重复 `dns` 配置项。

---

### 下载与使用

1. 下载 **`mihomo-tray-windows-amd64.zip`** 并解压到任意文件夹。
2. 双击运行 **`mihomo-tray.exe`**。
3. 右键点击托盘图标，选择 **`Profiles -> Set Subscription`** 填入订阅名称与链接并保存，即可开始使用（左键单击托盘图标或点击 `Open WebUI` 打开控制面板）。
4. 日后如需升级或替换内核/WebUI，先通过 `Quit` 退出托盘（停止内核），直接替换 `core/` 或 `ui/` 目录文件后再重新打开 `mihomo-tray.exe` 即可（上次的 `System Proxy` / `TUN Mode` 等状态会自动恢复）。
