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

Edit commerce_config.json before using Commerce tools. Obtain the complete backend endpoint and Commerce credentials from the service operator; copy the full URL including its path exactly as supplied. The server does not add or discover a missing path. The example endpoint below is a placeholder:

```json
{
  "mcp": {"api_key": "replace-with-your-own-long-random-key"},
  "commerce": {
    "backend_url": "https://your-commerce-endpoint.example.com/operator-provided-path",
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

Fill mcp.api_key in commerce_config.json with your own long random key. The launcher reads it without prompting; use the same key in Joule. Keep the terminal open; Ctrl+C stops the server. Launchers listen on 127.0.0.1:8080.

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
./sap-commerce-mcp-linux-x64 --transport http --host 127.0.0.1 --port 8080
```

Use the corresponding executable on macOS or Windows. Existing SAP_COMMERCE_* and STOREFRONT_* environment variables, as well as legacy connection overrides, can override JSON values. Restart after editing the config. Preserve your own JSON when upgrading; do not overwrite it with the next ZIP's default.

## Authentication: one setting

Set mcp.api_key in commerce_config.json:

| Value | HTTP behavior |
| --- | --- |
| Empty string | No authentication; connect using the plain /mcp URL |
| Nonempty string | Authentication required; Joule must provide this key |

The supplied default is empty, so HTTP starts without authentication. For authentication, choose your own long random key and save it in the JSON. The launchers read this file without prompting. This setting applies to local and remote backends. Legacy MCP_NO_AUTH and MCP_LOCAL_NO_AUTH flags no longer bypass a nonempty key.

mcp.api_key protects access to the MCP service; commerce.password logs the service into Commerce. MCP_ADMIN_KEY remains an optional environment override; explicitly empty means no authentication. Restart after editing the JSON. No OpenAI/Gemini key is needed for this connection. /health and stdio do not require an HTTP key.

## Connect Joule Work Desktop

Add a custom MCP connection using **HTTP / Streamable HTTP**:

```text
http://127.0.0.1:8080/mcp
```

For default authenticated startup, set the Authorization header to Bearer YOUR_MCP_API_KEY if headers are supported. For a URL-only connection, use:

```text
http://127.0.0.1:8080/mcp?api_key=YOUR_MCP_API_KEY
```

Replace the placeholder with the same key set on the server; percent-encode URL special characters. When api_key is empty, use the plain /mcp URL. UI labels vary by Joule version. Refresh the tools after connecting.

127.0.0.1 works only when Joule and the program are on the same computer. If the program runs on a Linux server and Joule on your Mac, use the server's reachable HTTPS MCP address, not your Mac's localhost; configure listening and a reverse proxy for that deployment. This host's existing deployed service keeps its configured listener.

## Verification and releases

Visit http://127.0.0.1:8080/health: status ok means the process is ready. A 401 from /mcp usually means a missing or incorrect key. Backend login errors require checking commerce_config.json, backend credentials and connectivity.

SHA256SUMS.txt covers the downloadable assets; SOURCE_COMMIT.txt records the private source commit used for the binaries. Weekly builds run Friday 12:00 Asia/Shanghai. Each binary expires **60 days after its own UTC build timestamp**, not 60 days after download or first installation. Documentation/ZIP refreshes do not extend the executable's expiry.
