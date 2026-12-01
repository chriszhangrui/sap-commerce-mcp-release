# SAP Commerce MCP 独立安装包

[English](README.md) · [下载最新版本](https://github.com/chriszhangrui/sap-commerce-mcp-release/releases/latest)

在自己的电脑上运行 SAP Commerce MCP，并让 **Joule Work Desktop 通过 HTTP MCP（Streamable HTTP）连接**。提供 macOS Apple Silicon、Windows x64 和 Linux x64 独立程序，包含 Python 运行环境，无需另外安装 Python。

## 安装与配置

1. 从 Releases 下载对应平台的 ZIP，解压到固定目录。
2. 修改随包提供的 **commerce_config.json**，填写自己的 Commerce 后台地址、账号密码及前台地址。
3. 运行 HTTP 启动脚本，为本次运行设置 MCP API key。
4. Joule Work Desktop 使用服务期间，保持终端运行。

ZIP 包含程序、commerce_config.json、HTTP 启动脚本和中英文说明。JSON 是程序外部的可编辑文件，修改配置无需重新 build。升级时保留自己的配置，避免被默认文件覆盖。

| 配置字段 | 用途 |
| --- | --- |
| commerce.backend_url | 后台管理完整入口，例如 https://backend.example.com/hac；根路径部署可填 https://localhost:9002 |
| commerce.username / commerce.password | 目标 Commerce 账号密码；默认密码为空，使用前需填写 |
| commerce.env_role | 环境的实际角色：dev、stage 或 prod；生产保护依赖此配置 |
| storefronts.b2b_origin / storefronts.b2c_origin | 前台协议、域名及端口，不包含站点路径 |
| storefronts.default_origin | 默认前台地址 |
| network.domain_ip_bypass | 可选的域名到 IP 映射，默认留空 |

默认配置指向 localhost。调用 Commerce 工具前请改成自己的环境。MCP API key 用于 Joule 连接本服务，与 commerce.password 是两个不同的凭证。

## 启动 HTTP MCP

macOS Apple Silicon：在解压目录打开 Terminal，执行：

```bash
chmod +x sap-commerce-mcp-macos-arm64 start-http.command
./start-http.command
```

Windows x64：在解压目录打开 PowerShell，执行：

```powershell
powershell -ExecutionPolicy Bypass -File ./start-http.ps1
```

脚本会隐藏输入，提示设置本次运行的 MCP API key。也可预先通过进程环境设置 MCP_ADMIN_KEY。服务监听 127.0.0.1:8080。

## 在 Joule Work Desktop 中连接

新增自定义 MCP 连接，选择 HTTP / Streamable HTTP，填写：

```text
http://127.0.0.1:8080/mcp
```

若客户端支持自定义 Header，将 Authorization 设置为 Bearer 加上你的 MCP API key。只有 URL 输入框时，可使用服务支持的查询参数：

```text
http://127.0.0.1:8080/mcp?api_key=YOUR_MCP_API_KEY
```

替换占位符，key 中有 URL 特殊字符时需做百分号编码。连接后刷新工具列表。不同 Joule Work Desktop 版本的界面名称可能不同。访问 http://127.0.0.1:8080/health 返回 status ok 表示服务已启动；连接 /mcp 会进一步检查 MCP 鉴权。

上述地址适用于 Joule Work Desktop 与程序运行在同一台电脑。部署在其他机器时，应使用 Joule 可访问的 HTTPS 地址，并按部署环境设置监听地址和反向代理。

## 修改配置与升级

程序自动读取可执行文件旁边的 commerce_config.json。也可通过 COMMERCE_CONFIG_FILE 指定其他 JSON 文件的绝对路径。已有 SAP_COMMERCE_*、HAC_*、STOREFRONT_* 环境变量会覆盖文件值。修改后重启服务，再重新连接 Joule。

macOS 若拦截下载的程序，请按所在组织允许的应用打开流程处理。连接失败时先检查进程是否运行、地址是否以 /mcp 结尾、API key 是否一致。后台登录失败则检查后台入口、账号密码及网络连通性。

## Linux x64

下载 Linux ZIP，修改 commerce_config.json，执行 chmod +x sap-commerce-mcp-linux-x64 start-http.sh，然后执行 ./start-http.sh。支持 x86_64、glibc 2.35 或更新版本，包括本机 SUSE 15 SP6。Ubuntu 22.04 构建包含 Python 运行环境，需要可写临时目录。

## 版本发布

周发布任务的计划时间为每周五北京时间 12:00（Asia/Shanghai）。Release 提供 SHA256SUMS.txt，供校验下载文件。编译评估版在 UTC 构建时间起 60 天后到期，到期前下载新版本。构建失败时必须报告失败，不能标记为发布成功。
