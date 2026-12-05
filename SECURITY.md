# Security policy

## Reporting a vulnerability

Please report security problems privately through GitHub's **Report a vulnerability** button (Security tab of this repository) instead of a public issue. Include steps to reproduce, the affected version, your browser and OS. You should get a reply within seven days.

## Scope

In scope:

- The Chrome extension: any way for a web page to run code in the extension, read its saved data, or make it open or download something you did not ask for.
- The local MCP server (`mcp/server.js`): any way for a web page or another machine to call its tools, read its results or write files through it. This includes the `--http` mode (DNS rebinding, cross-origin requests, requests not addressed to `127.0.0.1`, `localhost` or `[::1]`).
- Path problems in the Excel audit: writing outside your home folder or the default `Downloads/GBP-Sphere` folder.
- The one-line installers (`install.ps1`, `install.sh`): anything that installs something other than a release of this repository, or deletes files outside a GBP Sphere install folder.

Out of scope:

- Someone who already controls your computer or user account.
- Problems in Google Search, Google Maps or Chrome itself.
- Exposing the HTTP server to the internet yourself (for example through a tunnel) without the Host-header rewrite described in [docs/MCP.md](docs/MCP.md).

## Design commitments

- No account, API key or server of ours. The extension reads public Google pages in your own browser and sends nothing to us.
- Saved data (audits, rank history, settings) stays in the browser's extension storage on your computer.
- The MCP server has no dependencies, listens only on the loopback interface, checks the Host and Origin headers, accepts only JSON POSTs for actions, and never runs the Excel audit from a plain GET.
- Links collected from Google pages open only if they are http(s) addresses.
