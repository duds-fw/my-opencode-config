# MCP security server catalogue

Verified 2 November 2026 against the GitHub API and the projects' own
documentation. Star counts move; the **status** column is the part that
decides whether a server may be installed.

The source article for this catalogue was published 18 June 2025 and lists
10 servers. Three of its entries have since changed or broken, and one was
never security tooling. The corrections are below.

## Status legend

| Status | Meaning |
|---|---|
| **Live** | Repository active, not archived, vendor-backed or actively maintained |
| **Stale** | Not archived, but no meaningful commits for months — treat as unmaintained |
| **Archived** | Repository archived; do not install |
| **Not security tooling** | Belongs to no security role; excluded from capability reviews |

## The catalogue

| Server | Repository | Status | Licence | What it gives an agent |
|---|---|---|---|---|
| **Snyk CLI MCP** | `snyk/cli` | Live (pushed 2026-10-30) | Apache-2.0 | 14 tools: code, secret, dependency, container, IaC and SBOM scanning, run locally |
| **Burp Suite MCP** | `PortSwigger/mcp-server` | Live (pushed 2026-10-30) | GPL-3.0 | HTTP/1.1 and HTTP/2 request crafting, Repeater tabs, Intruder, proxy history, scanner issues |
| **Shodan MCP** | `w0h1v/mcp-shodan` | Live (pushed 2026-10-31) | MIT | 7 tools: IP lookup, device search, CVE/CPE/DNS lookups |
| **VirusTotal MCP** | `w0h1v/mcp-virustotal` | Live (pushed 2026-10-31) | MIT | 8 tools: URL/file/IP/domain reports plus typed relationships |
| **WireMCP** | `0xKoda/WireMCP` | **Stale** (last push 2025-07-09) | MIT | 7 tools: live capture, PCAP analysis, protocol hierarchy, URLhaus threat checks, credential extraction |
| **nmap-mcp-server** | `PhialsBasement/nmap-mcp-server` | **Archived** (2026-06-01) | MIT | 1 tool: `run_nmap_scan` — do not install |
| **Container-MCP** | `54rt1n/container-mcp` | Live (pushed 2026-03-27) | Apache-2.0 | 23+ tools: sandboxed bash and Python, file operations, web search/scrape/browse, knowledge base |
| **Awesome Kali MCP** | `ccq1/awsome_kali_MCPServers` | Live (pushed 2025-11-16) | Apache-2.0 | 27 tools: nmap, `nm`, `objdump`, `strings`, wireshark, traceroute, in Docker |
| **Postman MCP** | `delano/postman-mcp-server` | Live (pushed 2026-02-11) | MIT | 80+ tools: workspaces, collections, environments, mocks, API schemas, access keys |
| ~~LeetCode MCP~~ | `doggybee/mcp-server-leetcode` | Live | MIT | **Not security tooling** — algorithm practice; belongs to no security role |

## Corrections to the June 2025 article

**`BurtTheCoder/*` is now `w0h1v/*`.** Both Shodan and VirusTotal servers were
renamed. The article's repository URLs are dead; use `w0h1v/mcp-shodan` and
`w0h1v/mcp-virustotal`.

**`nmap-mcp-server` is archived.** The article presented it as live with 11
stars. It was archived after its last push on 1 June 2026. The live path to
NMAP is the Kali collection.

**Snyk's tool list grew from 6 to 14.** The article's table predates the
`full` profile. Current set, from the CLI's own `tools/list`:

| Group | Tools |
|---|---|
| Source (2) | `snyk_code_scan`, `snyk_secret_scan` |
| Dependencies (3) | `snyk_sca_scan`, `snyk_package_health_check`, `snyk_breakability_check` |
| Artefacts (4) | `snyk_container_scan`, `snyk_iac_scan`, `snyk_sbom_scan`, `snyk_aibom` |
| Session (3) | `snyk_auth`, `snyk_logout`, `snyk_version` |
| Access (1, write) | `snyk_trust` |
| Reporting (1, write) | `snyk_send_feedback` |

**`--experimental` is gone.** The article's command was `snyk mcp -t sse
--experimental`. The current command is `snyk mcp -t stdio`, with a profile
flag: `--profile=lite|full|experimental`. `lite` carries 7 tools.

**Star counts moved.** Burp Suite MCP was 418 in the article and is 1,271
now. The article's figures are not a maintenance signal on their own.

## Configuration notes

**Snyk** — no credential in the client config; the CLI's stored token is
used. Authenticate with `snyk auth` in a terminal first.

```json
{ "mcpServers": { "snyk": { "command": "npx", "args": ["-y", "snyk", "mcp", "-t", "stdio"] } } }
```

**Burp Suite** — a Java extension jar, not an npm package. Burp must be
running with the extension loaded.

```json
{ "mcpServers": { "burp": {
  "command": "<path-to-java>",
  "args": ["-jar", "<path-to>/mcp-proxy-all.jar", "--sse-url", "http://127.0.0.1:9876"]
} } }
```

**Shodan / VirusTotal** — API key in the server's environment block.

```json
{ "mcpServers": { "shodan": {
  "command": "npx", "args": ["-y", "@w0h1v/mcp-shodan"],
  "env": { "SHODAN_API_KEY": "..." }
} } }
```

**Postman** — `POSTMAN_API_KEY`; optional `POSTMAN_API_BASE_URL` for the EU
region.

**Container-MCP** — no external key. Configure via environment: container
runtime, Firejail/AppArmor toggles, command restrictions, execution timeouts
and memory limits, domain allowlist for web access.

## Tool-count caveat

The article's comparison table ranks servers by tool count, which flatters
CRUD-heavy servers and understates focused ones. Postman's 80+ tools are
mostly workspace and collection management. Snyk's 14 include three session
tools and two reporting tools that are not scans at all. A focused server
with one well-bounded tool (the archived nmap server had exactly one) can
carry more capability than a server with 80 that mostly manage metadata.
