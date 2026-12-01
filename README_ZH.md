# SAP Commerce MCP — Joule Work Desktop 安装说明

[English](README.md) · [下载最新版本](https://github.com/chriszhangrui/sap-commerce-mcp-release/releases/latest)

## 应该下载哪个文件？

| 文件 | 内容与用途 |
| --- | --- |
| sap-commerce-mcp-macos-arm64.zip | Apple Silicon Mac 完整安装文件夹 |
| sap-commerce-mcp-windows-x64.zip | Windows x64 完整安装文件夹 |
| sap-commerce-mcp-linux-x64.zip | Linux x86_64 完整安装文件夹，要求 glibc 2.35 或更新版本 |
| 不带 .zip 的程序（Windows 为 .exe） | 只有编译程序；配置和启动脚本需另行下载 |
| commerce_config.json | 可编辑的后台、账号密码及前台默认配置 |
| Source code (zip / tar.gz) | GitHub 自动生成的发行仓库快照，不是安装包 |

**三个平台 ZIP 包含编译程序，不包含 MCP 的 Python 源代码。** ZIP 同时包含配置、对应平台 HTTP 启动脚本和中英文 README，无需安装 Python。实际 MCP 源码保存在另一个私有源码仓库。页面底部 GitHub 自动显示的 Source code 链接，是本发行仓库的文档、配置及安装脚本快照。

## 配置、程序、脚本怎么放？

下载对应平台 ZIP，解压到固定文件夹，例如：

```text
SAP-Commerce-MCP/
  sap-commerce-mcp-macos-arm64    # Windows: sap-commerce-mcp-windows-x64.exe
                                # Linux: sap-commerce-mcp-linux-x64
  commerce_config.json
  start-http.command            # Windows: start-http.ps1；Linux: start-http.sh
  README.md
  README_ZH.md
```

默认把**程序、启动脚本、commerce_config.json 放在同一个文件夹**。只下载单独程序时，也按此结构放置配置和脚本。不要直接在 ZIP 内运行。

调用 Commerce 工具前，编辑 commerce_config.json：

```json
{
  "commerce": {
    "backend_url": "https://your-backend.example.com/hac",
    "username": "your-commerce-user",
    "password": "your-commerce-password",
    "env_role": "dev"
  },
  "storefronts": {
    "b2b_origin": "https://your-b2b.example.com",
    "b2c_origin": "https://your-b2c.example.com",
    "default_origin": "https://your-b2b.example.com"
  },
  "network": {"domain_ip_bypass": {}}
}
```

填实际环境角色 dev、stage 或 prod。backend_url 是后台管理完整入口；根路径部署可填 https://localhost:9002。前台地址只包含协议、域名及端口，不加站点路径。随包默认地址是 localhost，密码为空，使用前改成自己的环境。domain_ip_bypass 可留空。

## 使用同目录配置启动 HTTP MCP

在解压文件夹打开终端。脚本自动将 COMMERCE_CONFIG_FILE 指向脚本旁边配置文件的绝对路径，启动时打印实际配置路径。

macOS Apple Silicon：

```bash
chmod +x sap-commerce-mcp-macos-arm64 start-http.command
./start-http.command
```

Windows PowerShell：

```powershell
powershell -ExecutionPolicy Bypass -File ./start-http.ps1
```

Linux x64：

```bash
chmod +x sap-commerce-mcp-linux-x64 start-http.sh
./start-http.sh
```

脚本会隐藏输入，提示你自行设置 MCP API key。记住此 key，稍后在 Joule 填同一个。保持终端打开，Ctrl+C 停止服务。脚本默认监听 127.0.0.1:8080。

## 配置放在其他文件夹时，怎么指向它？

启动前设置 **COMMERCE_CONFIG_FILE 为配置文件绝对路径**；脚本会保留此覆盖值。例如：

```bash
# macOS
COMMERCE_CONFIG_FILE="/Users/chris/Commerce Config/commerce_config.json" ./start-http.command
# Linux
COMMERCE_CONFIG_FILE="/home/chris/commerce/commerce_config.json" ./start-http.sh
```

```powershell
$env:COMMERCE_CONFIG_FILE = 'C:\Commerce Config\commerce_config.json'
powershell -ExecutionPolicy Bypass -File ./start-http.ps1
```

直接运行可执行程序时，也会自动读取程序旁边的 commerce_config.json；COMMERCE_CONFIG_FILE 优先于同目录文件。Linux 直接启动并指定配置和 key 的例子：

```bash
export COMMERCE_CONFIG_FILE="/home/chris/commerce/commerce_config.json"
export MCP_ADMIN_KEY="replace-with-your-own-long-random-key"
./sap-commerce-mcp-linux-x64 --transport http --host 127.0.0.1 --port 8080
```

macOS、Windows 换成对应可执行文件。已有 SAP_COMMERCE_*、HAC_*、STOREFRONT_* 环境变量会覆盖 JSON 中的值。修改配置后重启。升级时保留自己的 JSON，不要用新 ZIP 的默认配置覆盖。

## 什么情况下需要 API key？

| 模式 | 是否需要 key |
| --- | --- |
| HTTP / Streamable HTTP 默认模式，包括随包脚本 | 需要；服务端设置 MCP_ADMIN_KEY，Joule 填同一个 key |
| HTTP，设置 MCP_LOCAL_NO_AUTH=true 且后台被判定为本地 | 无需；这个本地例外不适用于远程云后台 |
| HTTP，明确设置 MCP_NO_AUTH=true | 关闭鉴权，无需 key；只适用于可信部署，所有能访问的客户端均有管理员权限 |
| stdio，由客户端启动进程 | 不需要 HTTP API key，但仍需 Commerce 后台凭证 |
| /health 健康检查 | 不需要；健康检查成功不代表 MCP 鉴权成功 |

**MCP_ADMIN_KEY 与 commerce.password 是两回事。** commerce.password 用于程序登录 Commerce 后台；MCP_ADMIN_KEY 用于 Joule 访问本程序，由你自行设置，这个连接不需要 OpenAI 或 Gemini API key。希望重启后使用同一个 key，可以启动前在进程环境中设置 MCP_ADMIN_KEY。每次重启若换了 key，Joule 也要同步修改。

明确启用可信本地免鉴权时，直接运行程序（随包脚本始终要求 key）：

```bash
MCP_NO_AUTH=true ./sap-commerce-mcp-linux-x64 --transport http --host 127.0.0.1 --port 8080
```

## Joule Work Desktop 怎么连接？

新增自定义 MCP 连接，选择 **HTTP / Streamable HTTP**，地址：

```text
http://127.0.0.1:8080/mcp
```

默认鉴权启动时，若支持 Header，将 Authorization 设置为 Bearer YOUR_MCP_API_KEY。只有 URL 输入框时填写：

```text
http://127.0.0.1:8080/mcp?api_key=YOUR_MCP_API_KEY
```

替换为服务端设置的同一个 key；URL 特殊字符需百分号编码。明确启用免鉴权后使用不带 key 的 /mcp 地址。不同版本 Joule 的界面名称可能不同，连接后刷新工具列表。

127.0.0.1 仅适用于 Joule 与程序在同一台电脑。程序在 Linux 服务器、Joule 在 Mac 时，应填服务器可访问的 HTTPS MCP 地址，而不是 Mac 的 localhost，并配置服务器监听和反向代理。本机已有服务保持其已配置的监听方式。

## 校验与有效期

访问 http://127.0.0.1:8080/health 返回 status ok 表示进程就绪。/mcp 返回 401 通常表示 key 缺失或不匹配。后台登录错误则检查配置、后台凭证与网络。

SHA256SUMS.txt 用于校验下载文件，SOURCE_COMMIT.txt 记录编译程序对应的私有源码 commit。每周五北京时间 12:00 构建。程序到期时间是**各自 UTC 构建时间起 60 天**，不是下载或首次安装起 60 天；更新文档或重打 ZIP 不会延长程序有效期。
