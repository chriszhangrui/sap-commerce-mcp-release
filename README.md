# SAP Commerce MCP — installation for Joule Work Desktop

[中文](README_ZH.md) · [Latest release](https://github.com/chriszhangrui/sap-commerce-mcp-release/releases/latest)

## Which download should I use?

| Download | Contents / purpose |
| --- | --- |
| sap-commerce-mcp-macos-arm64.zip | Complete installation folder for Apple Silicon Macs |
| sap-commerce-mcp-windows-x64.zip | Complete installation folder for Windows x64 |
| sap-commerce-mcp-linux-x64.zip | Complete installation folder for Linux x86_64, glibc 2.35+ |
| Program without .zip (Windows: .exe) | Compiled executable only; download config and launcher separately |
| commerce_config.json | Editable default backend/storefront configuration |
| Source code (zip / tar.gz) | GitHub-generated snapshot of this distribution repository; not an installation package |

**The three platform ZIPs contain compiled executables, not the MCP Python source.** Each also contains commerce_config.json, the platform HTTP launcher and both READMEs. No separate Python installation is needed. The actual MCP source is maintained in a separate private source repository. GitHub's Source code links snapshot the release repository, which contains distribution documentation, configuration and installer scripts.

## Put these files together

Download one platform ZIP and extract it into a permanent folder. For example:

```text
SAP-Commerce-MCP/
  sap-commerce-mcp-macos-arm64    # Windows: sap-commerce-mcp-windows-x64.exe
                                # Linux: sap-commerce-mcp-linux-x64
  commerce_config.json
  start-http.command            # Windows: start-http.ps1; Linux: start-http.sh
  README.md
  README_ZH.md
```

Keep the executable, launcher and commerce_config.json in the **same folder** for the default setup. If downloading the executable alone, create this layout yourself. Do not run the program inside the ZIP.

Edit commerce_config.json before using Commerce tools:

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

Use the actual environment role (dev, stage or prod). backend_url is the full administration entry; a root deployment can use https://localhost:9002. Storefront origins contain only scheme, host and optional port. The supplied default points to localhost and has an empty password; replace it with your environment. domain_ip_bypass is optional and can remain empty.

## Start HTTP MCP with the configuration beside the program

Open a terminal in the extracted folder. The launcher sets COMMERCE_CONFIG_FILE to the absolute path of commerce_config.json beside it and prints the selected path.

macOS Apple Silicon:

```bash
chmod +x sap-commerce-mcp-macos-arm64 start-http.command
./start-http.command
```

Windows PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File ./start-http.ps1
```

Linux x64:

```bash
chmod +x sap-commerce-mcp-linux-x64 start-http.sh
./start-http.sh
```

The launcher asks you to choose an MCP API key (hidden input). Remember it for the Joule connection. Keep the terminal open; Ctrl+C stops the server. Launchers listen on 127.0.0.1:8080.

## Use a configuration in another folder

Set **COMMERCE_CONFIG_FILE to an absolute path** before starting the launcher. It respects this override. Examples:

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

When starting the executable directly, it also reads commerce_config.json beside the executable automatically; COMMERCE_CONFIG_FILE overrides that location. For direct Linux HTTP startup with explicit configuration and key:

```bash
export COMMERCE_CONFIG_FILE="/home/chris/commerce/commerce_config.json"
export MCP_ADMIN_KEY="replace-with-your-own-long-random-key"
./sap-commerce-mcp-linux-x64 --transport http --host 127.0.0.1 --port 8080
```

Use the corresponding executable on macOS or Windows. Existing SAP_COMMERCE_*, HAC_* and STOREFRONT_* environment variables can override JSON values. Restart after editing the config. Preserve your own JSON when upgrading; do not overwrite it with the next ZIP's default.

## When do I need an API key?

| Mode | API key requirement |
| --- | --- |
| HTTP / Streamable HTTP, default mode (including all supplied launchers) | Required; set MCP_ADMIN_KEY on the server and supply the same key in Joule |
| HTTP with MCP_LOCAL_NO_AUTH=true and a backend classified as local | No key; this local-only exception does not apply to a remote cloud backend |
| HTTP with explicitly configured MCP_NO_AUTH=true | Authentication disabled; no key. Use only in a trusted deployment; all reachable clients receive admin access |
| stdio, started by a client | No HTTP API key; Commerce credentials are still required |
| /health endpoint | No key; a successful health check does not verify MCP authentication |

**MCP_ADMIN_KEY and commerce.password are different.** commerce.password logs this program into your Commerce backend. MCP_ADMIN_KEY allows Joule to access this program; you choose it yourself, and no OpenAI/Gemini API key is needed for this connection. To reuse a key across restarts, set MCP_ADMIN_KEY in the launcher process environment before starting it. If you choose a different key on restart, update Joule too.

For an explicitly trusted local no-auth session, start the executable directly (the supplied launchers always request a key):

```bash
MCP_NO_AUTH=true ./sap-commerce-mcp-linux-x64 --transport http --host 127.0.0.1 --port 8080
```

## Connect Joule Work Desktop

Add a custom MCP connection using **HTTP / Streamable HTTP**:

```text
http://127.0.0.1:8080/mcp
```

For default authenticated startup, set the Authorization header to Bearer YOUR_MCP_API_KEY if headers are supported. For a URL-only connection, use:

```text
http://127.0.0.1:8080/mcp?api_key=YOUR_MCP_API_KEY
```

Replace the placeholder with the same key set on the server; percent-encode URL special characters. In an explicitly enabled no-auth mode, use the plain /mcp URL. UI labels vary by Joule version. Refresh the tools after connecting.

127.0.0.1 works only when Joule and the program are on the same computer. If the program runs on a Linux server and Joule on your Mac, use the server's reachable HTTPS MCP address, not your Mac's localhost; configure listening and a reverse proxy for that deployment. This host's existing deployed service keeps its configured listener.

## Verification and releases

Visit http://127.0.0.1:8080/health: status ok means the process is ready. A 401 from /mcp usually means a missing or incorrect key. Backend login errors require checking commerce_config.json, backend credentials and connectivity.

SHA256SUMS.txt covers the downloadable assets; SOURCE_COMMIT.txt records the private source commit used for the binaries. Weekly builds run Friday 12:00 Asia/Shanghai. Each binary expires **60 days after its own UTC build timestamp**, not 60 days after download or first installation. Documentation/ZIP refreshes do not extend the executable's expiry.
