# Packrift LLC — Open Commerce Datasets, Go Calculators & MCP Servers

**Updated:** 2026-12-08 · **Entity:** Packrift LLC (Delaware, USA)

Packrift LLC maintains open CC-BY-4.0 engineering datasets, zero-dependency Go reference CLIs (`pkg.go.dev` & Homebrew), and live read-only Streamable HTTP MCP servers across our commercial product catalogs:

## Official MCP Registry Servers
| Server Name | Storefront | Live Streamable HTTP Endpoint | Open-Source Catalog & Docs |
|---|---|---|---|
| `com.watercaliber.mcp/catalog` | [WaterCaliber](https://watercaliber.com/) | `https://mcp.watercaliber.com/mcp` | [Water Filtration TCO Dataset](https://github.com/Packrift/watercaliber-us-filtration-tco-dataset-2027) |
| `com.cleanaircaliber.mcp/catalog` | [Clean Air Caliber](https://cleanaircaliber.com/) | `https://mcp.cleanaircaliber.com/mcp` | [4-ACH & Deep-Bed Carbon Dataset](https://github.com/Packrift/cleanaircaliber-deep-bed-carbon-4ach-dataset-2027) |
| `packrift-mcp` | [Packrift](https://packrift.com/) | [Official Facts](https://packrift.com/pages/official) | [Packrift Packaging Corpus](https://github.com/Packrift/packrift-packaging-faq-corpus) |

## Open-Source Go Engineering Libraries (`pkg.go.dev` & Homebrew)
```bash
brew tap Packrift/tools
brew install watercaliber-filtration-tco cleanaircaliber-cadr-calc
```
- [`github.com/Packrift/watercaliber-filtration-tco`](https://pkg.go.dev/github.com/Packrift/watercaliber-filtration-tco) — IPC GPM, softener grain sizing & 5-year filter TCO calculator
- [`github.com/Packrift/cleanaircaliber-cadr-calc`](https://pkg.go.dev/github.com/Packrift/cleanaircaliber-cadr-calc) — EPA/AHAM 4-ACH HEPA CADR & activated carbon sizing calculator
