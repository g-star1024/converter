# V2Ray ↔ Clash 代理转换工具集

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

一套轻量、纯前端、开源的代理配置转换工具，帮助您将 V2Ray 格式的节点链接（vmess://、vless://、trojan://、ss://）快速转换为 Clash 可用的 YAML 配置。无需任何后端服务，数据仅在本地处理，安全无隐私泄露。

## 🛠️ 工具列表

| 工具 | 文件名 | 作用 |
|------|--------|------|
| 通用转换器 | `converter.html` | 手动粘贴任意 V2Ray 链接，批量转换为 Clash YAML |
| 远程订阅转换器 | `fetcher.html` | 自动从 GitHub 订阅源（Base64）获取免费节点，解码并转换为 Clash 配置 |

> 两个功能相互独立，您可以根据需要单独使用。

## ✨ 功能特性

- ✅ **多协议支持**：完整解析 vmess://、vless://、trojan://、ss:// 标准 URI
- ✅ **批量处理**：一次处理成百上千条链接，自动去重
- ✅ **实时转换**：粘贴链接 → 点击转换 → 立即获得 Clash proxies 片段
- ✅ **独立前端**：纯 HTML/JS/CSS，无第三方依赖，可离线运行
- ✅ **隐私安全**：所有数据仅在您的浏览器中处理，不会上传到任何服务器
- ✅ **一键复制/下载**：转换结果可复制到剪贴板或保存为 `.yaml` 文件
- ✅ **GitHub 订阅拉取**（fetcher 特有）：直接获取 roosterkid/openproxylist 每日更新的免费节点池

## 📷 界面预览

| 通用转换器 | 远程订阅转换器 |
|------------|----------------|
| 左侧粘贴链接，右侧生成 YAML | 一键拉取订阅 → 自动解码 → 生成配置 |

## 🚀 快速开始

### 在线使用（推荐）

1. 克隆本仓库或下载两个 HTML 文件到本地
2. 直接用浏览器打开 `converter.html` 或 `fetcher.html`
3. 按照界面提示操作即可

### 部署到 GitHub Pages（获得公共订阅地址）

1. Fork 本仓库或将文件上传到您的 GitHub 仓库
2. 进入仓库 `Settings` → `Pages`
3. 选择 `main` 分支，点击 `Save`
4. 等待几分钟，访问 `https://你的用户名.github.io/仓库名/converter.html`

---

## 📖 详细使用说明

### 1. 通用转换器 (`converter.html`)

**适用场景**：您已有现成的 V2Ray 链接（如机场订阅、手动收集的节点）。

**步骤**：
- 在左侧文本框粘贴一个或多个代理链接（每行一个，支持 vmess://、vless://、trojan://、ss://）
- 点击 **“转换为 Clash YAML”**
- 右侧显示标准的 Clash `proxies:` 配置片段
- 点击 **“复制 YAML”** 或 **“下载 .yaml”** 保存结果

**示例输入**：
vmess://eyJ2IjoiMiIsInBzIjoi576O5Zu95aSn6ZmG5Zyw5Yy6IiwiYWRkIjoiY2EtbmV3LmV4YW1wbGUuY29tIiwicG9ydCI6IjQ0MyIsImlkIjoiMjIyMjIyMjItMjIyMi0yMjIyLTIyMjItMjIyMjIyMjIyMjIyIiwiYWlkIjoiMCIsIm5ldCI6IndzIiwidHlwZSI6Im5vbmUiLCJob3N0IjoiY2EtbmV3LmV4YW1wbGUuY29tIiwicGF0aCI6Ii92bWVzcyIsInRscyI6InRscyJ9
vless://bd53146a-9c9b-4f95-af0a-71de9f86f3bd@jp.example.com:2087?encryption=none&security=tls&sni=jp.example.com&type=tcp#日本东京
trojan://password123@us-example.com:443?security=tls&sni=us-example.com#美国节点


### 2. 远程订阅转换器 (`fetcher.html`)

**适用场景**：想获取 GitHub 上公开的免费节点池，快速测试。

**步骤**：
- 点击 **“获取并解析节点”**
- 工具自动拉取 `https://raw.githubusercontent.com/roosterkid/openproxylist/refs/heads/main/V2RAY_BASE64.txt` 并解码
- 解码后的标准 URI 会显示在左侧文本框
- 点击 **“转换当前URI -> Clash”** 生成 Clash 配置
- 后续操作同通用转换器

> ⚠️ 注意：公共免费节点通常更新频繁、稳定性一般，仅供测试或临时使用。

## 🔧 将 Clash 配置应用到客户端

生成的 YAML 内容是一个 **`proxies:` 字段片段**，您需要将其合并到 Clash 主配置文件中：

1. 打开您的 Clash 配置文件（如 `config.yaml`）
2. 找到 `proxies:` 部分（如果没有，手动添加）
3. 将生成的内容粘贴到 `proxies:` 下方（注意缩进）
4. 保存文件并重启 Clash

**示例合并后结构**：
```yaml
proxies:
  - name: "日本东京"
    type: vless
    server: jp.example.com
    port: 2087
    ...
  - name: "美国节点"
    type: trojan
    ...

proxy-groups:
  - name: PROXY
    type: select
    proxies:
      - 日本东京
      - 美国节点

rules:
  - MATCH,PROXY
```

## 📦 部署到 Git 仓库并获得订阅链接
如果您想将转换后的节点配置作为订阅链接供 Clash 客户端自动更新，可以：

用本工具将节点列表转换为完整的 Clash 配置文件（包含 proxies、proxy-groups、rules 等）

将生成的 YAML 保存为 clash.yaml

上传到 Git 仓库，获取 raw 链接（如 https://raw.githubusercontent.com/用户名/仓库/main/clash.yaml）

将 raw 链接填入 Clash 客户端的订阅 URL 中

本转换工具本身也可以部署为在线服务，方便随时转换。

## ⚠️ 注意事项
免费节点风险：公开的免费节点可能随时失效、速度慢，甚至存在安全隐患。建议仅在受信任的环境下使用，或自行搭建付费节点。

协议兼容性：转换工具尽力支持常见的传输配置（TCP、WS、gRPC、H2 等），但某些高级特性（如 Mux、uTLS 指纹）可能需要手动调整 Clash 配置。

CORS 限制：远程订阅转换器通过 fetch 请求 GitHub raw 内容，若浏览器提示跨域问题，请确保直接打开 HTML 文件（file:// 协议有时受限），最好部署到本地 Web 服务器或 GitHub Pages 上使用。

定期更新：fetcher.html 中的远程订阅源地址可能随时间变化，您可自行修改代码中的 remoteUrl 变量指向其他订阅。

## 🤝 贡献与反馈
欢迎提交 Issue 或 Pull Request 来改进工具：

增加更多协议字段的完整转换

优化 Base64 解码鲁棒性

支持 SSR 等其他格式

## 📄 许可证
本项目采用 MIT 许可证，您可以自由使用、修改和分发。

## 🙏 致谢
免费节点源： roosterkid/openproxylist

Clash 配置规范： Clash Wiki

