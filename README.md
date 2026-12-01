# SAP Commerce MCP — standalone distribution

[中文说明](README_ZH.md) · [Download the latest build](https://github.com/chriszhangrui/sap-commerce-mcp-release/releases/latest)

Run SAP Commerce MCP on your computer and connect **Joule Work Desktop through HTTP MCP (Streamable HTTP)**. The macOS Apple Silicon, Windows x64 and Linux x64 programs include their Python runtime. No Python installation is required.

## Install and configure

1. Download the ZIP for your platform from Releases and extract it into a permanent folder.
2. Edit the included **commerce_config.json** with your Commerce backend URL, login credentials and storefront origins.
3. Start the included HTTP launcher and choose an MCP API key for this run.
4. Keep the terminal open while Joule Work Desktop uses the service.

The ZIP includes the program, commerce_config.json, an HTTP launcher and both README files. The JSON is an editable sidecar; upgrades do not require rebuilding the program. Preserve your existing configuration when extracting a newer build.

| Field | Meaning |
| --- | --- |
| commerce.backend_url | Full administration entry URL, such as https://backend.example.com/hac; a root deployment may use https://localhost:9002 |
| commerce.username / commerce.password | Your target Commerce account; the supplied password is empty |
| commerce.env_role | Actual environment role: dev, stage or prod; production protections depend on this setting |
| storefronts.b2b_origin / storefronts.b2c_origin | Storefront scheme, host and optional port; omit site paths |
| storefronts.default_origin | Default storefront origin |
| network.domain_ip_bypass | Optional domain-to-IP map; empty by default |

The supplied configuration points to localhost. Change it to your own environment before calling Commerce tools. The MCP API key authenticates Joule to this service; it is separate from commerce.password.

## Start HTTP MCP

On macOS Apple Silicon, open Terminal in the extracted folder:

```bash
chmod +x sap-commerce-mcp-macos-arm64 start-http.command
./start-http.command
```

On Windows x64, open PowerShell in the extracted folder:

```powershell
powershell -ExecutionPolicy Bypass -File ./start-http.ps1
```

The launcher asks for an MCP API key without displaying it. You can instead set MCP_ADMIN_KEY in the process environment before starting it. The server listens on 127.0.0.1:8080.

## Connect Joule Work Desktop

Add a custom MCP connection in Joule Work Desktop. Choose HTTP / Streamable HTTP and use:

```text
http://127.0.0.1:8080/mcp
```

Where the client supports headers, set Authorization to Bearer followed by your MCP API key. For a URL-only connection, use the service's supported query parameter:

```text
http://127.0.0.1:8080/mcp?api_key=YOUR_MCP_API_KEY
```

Replace the placeholder; percent-encode characters that have special meaning in a URL. Connect and refresh the tool list. UI labels can differ between Joule Work Desktop versions. A ready service returns status ok at http://127.0.0.1:8080/health; connecting to /mcp also verifies MCP authentication.

These addresses work when Joule Work Desktop and the program run on the same computer. To host the service elsewhere, use a reachable HTTPS endpoint and configure the listener/reverse proxy for that deployment.

## Change configuration or upgrade

The program reads commerce_config.json beside its executable. COMMERCE_CONFIG_FILE can point to another JSON file using an absolute path. Existing SAP_COMMERCE_*, HAC_* and STOREFRONT_* environment variables override file values. Restart the service after editing the configuration, then reconnect Joule.

If macOS blocks a downloaded program, follow your organization's approved application-opening process. If connection fails, check that the process is running, the URL ends in /mcp, and the API key matches. Backend login failures require checking the backend URL, credentials and network access.

## Linux x64

Download the Linux ZIP, edit commerce_config.json, then run chmod +x sap-commerce-mcp-linux-x64 start-http.sh and ./start-http.sh. Linux x86_64 with glibc 2.35 or newer is supported, including this SUSE 15 SP6 host. The Ubuntu 22.04 build includes its Python runtime and needs a writable temporary directory.

## Releases

The weekly release job is intended for Friday at 12:00 Asia/Shanghai. Release assets include SHA256SUMS.txt; verify downloaded files against it. Compiled evaluation builds expire 60 days after their UTC build timestamp; download a newer release before expiry. A failed build must not be reported as a published release.
