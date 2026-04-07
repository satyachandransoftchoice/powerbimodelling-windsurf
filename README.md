# Power BI Modeling MCP Server for Windsurf

Enable AI-powered Power BI semantic modeling in Windsurf IDE using [Microsoft's official MCP server](https://github.com/microsoft/powerbi-modeling-mcp).

This repo provides the configuration and setup instructions for your team to get started.

---

## Quick Start (2 minutes)

1. Install [Node.js v18+](https://nodejs.org/en/download)
2. Copy `mcp_config.json` from this repo to:
   - **Windows:** `%USERPROFILE%\.codeium\windsurf\mcp_config.json`
   - **macOS/Linux:** `~/.codeium/windsurf/mcp_config.json`
3. Restart Windsurf
4. Open a `.pbix` file in Power BI Desktop, then ask Cascade:
   ```
   Connect to 'YourFile.pbix' in Power BI Desktop
   ```

That's it. The MCP server binary downloads automatically on first launch via `npx`.

---

## Cascade Agent Prompt (Automated Setup)

Instead of following the manual steps, you can paste this prompt directly into Windsurf's Cascade chat and it will set everything up for you:

> **Copy and paste the entire block below into Cascade:**

````
Clone the repo at https://github.com/satyachandransoftchoice/powerbimodelling-windsurf.git and configure Windsurf to use the Power BI Modeling MCP server. Here's what to do:

1. Clone the repo: git clone https://github.com/satyachandransoftchoice/powerbimodelling-windsurf.git
2. Read the mcp_config.json file from the cloned repo.
3. Check if the Windsurf MCP config file already exists at:
   - Windows: %USERPROFILE%\.codeium\windsurf\mcp_config.json
   - macOS/Linux: ~/.codeium/windsurf/mcp_config.json
4. If it exists, merge the "powerbi-modeling-mcp" entry from the repo's mcp_config.json into the existing file's "mcpServers" object — do NOT overwrite other servers.
5. If it does not exist, copy the repo's mcp_config.json to that path.
6. Confirm the config is correct by reading back the file.
7. Tell me to restart Windsurf to activate the MCP server.
````

After Cascade completes the setup and you restart Windsurf, verify by asking:

```
What Power BI modeling tools are available?
```

---

## Prerequisites

### Required

| Requirement | Download |
|---|---|
| **Windsurf IDE** | [codeium.com/windsurf](https://codeium.com/windsurf/download) |
| **Node.js v18+** | [nodejs.org](https://nodejs.org/en/download) (includes `npm` and `npx`) |
| **Power BI Desktop** | [Microsoft Store](https://aka.ms/pbidesktopstore) or [Download Center](https://www.microsoft.com/en-us/download/details.aspx?id=58494) |

### Optional (for Fabric workspace connections)

- **Azure AD credentials** — one of:
  - Interactive login (default) — browser-based sign-in
  - Service principal — requires `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, and `AZURE_CLIENT_SECRET`
  - Pre-supplied token — set `PBI_MODELING_MCP_ACCESS_TOKEN` environment variable
- **Fabric workspace access** — Contributor role or higher on the target workspace

---

## Installation

### Step 1: Verify Node.js

```sh
node --version
```

Confirm output is `v18.x.x` or higher.

### Step 2: Clone This Repo

```sh
git clone https://github.com/satyachandransoftchoice/powerbimodelling-windsurf.git
```

### Step 3: Copy MCP Config

Copy the `mcp_config.json` file from this repo to your Windsurf config directory.

**Windows (PowerShell):**
```powershell
Copy-Item .\mcp_config.json "$env:USERPROFILE\.codeium\windsurf\mcp_config.json"
```

**macOS/Linux:**
```sh
cp mcp_config.json ~/.codeium/windsurf/mcp_config.json
```

> **Note:** If you already have an `mcp_config.json`, merge the `powerbi-modeling-mcp` entry into your existing `mcpServers` object rather than overwriting.

### Step 4: Restart Windsurf

Close and reopen Windsurf. First launch downloads the MCP server binary (~30-60 seconds).

### Step 5: Verify

In Cascade chat, type:

```
What Power BI modeling tools are available?
```

You should see the MCP tools listed.

---

## Connecting to a Semantic Model

### Power BI Desktop (local)

1. Open your `.pbix` file in Power BI Desktop
2. Wait for the model to fully load
3. In Cascade chat:

```
Connect to 'YourFileName.pbix' in Power BI Desktop
```

### Fabric Workspace (cloud)

```
Connect to semantic model 'Model Name' in Fabric Workspace 'Workspace Name'
```

### Power BI Project Files (PBIP/TMDL)

```
Open semantic model from PBIP folder 'C:\path\to\project\definition'
```

---

## What Can You Do?

Once connected, ask Cascade to:

```
List all tables and their columns
```
```
Create a measure 'Total Sales' with expression SUM(Sales[Amount])
```
```
Analyze my model's naming conventions and suggest renames for consistency
```
```
Add descriptions to all measures and columns
```
```
Generate a French translation for my model
```
```
Refactor measures into a calculation group
```
```
Generate full Markdown documentation for the semantic model
```

---

## Configuration Options

### mcp_config.json

The included `mcp_config.json` uses default settings:

```json
{
  "mcpServers": {
    "powerbi-modeling-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "@microsoft/powerbi-modeling-mcp@latest",
        "--start"
      ],
      "env": {}
    }
  }
}
```

### Command-Line Flags

Add flags to the `args` array:

| Flag | Description |
|---|---|
| `--start` | **Required.** Starts the MCP server |
| `--skipconfirmation` | Skip write/query confirmation prompts |
| `--readonly` | Prevent all write operations |
| `--readwrite` | Explicitly enable read-write mode (default) |
| `--authmode interactive` | Browser-based Azure AD login (default) |
| `--authmode serviceprincipal` | Service principal authentication |
| `--compatibility Full` | Full compatibility mode |

### Service Principal Authentication

```json
{
  "mcpServers": {
    "powerbi-modeling-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "@microsoft/powerbi-modeling-mcp@latest",
        "--start",
        "--authmode",
        "serviceprincipal"
      ],
      "env": {
        "AZURE_CLIENT_ID": "your-client-id",
        "AZURE_TENANT_ID": "your-tenant-id",
        "AZURE_CLIENT_SECRET": "your-client-secret"
      }
    }
  }
}
```

---

## Troubleshooting

| Issue | Solution |
|---|---|
| MCP tools not appearing | Restart Windsurf; verify `mcp_config.json` path and JSON syntax |
| "Transport closed" error | Restart Windsurf; ensure Node.js v18+ is installed |
| Can't connect to PBI Desktop | Ensure the `.pbix` file is fully loaded in Power BI Desktop |
| Fabric auth fails | Check Azure AD credentials; try `--authmode interactive` first |
| npx download hangs | Check internet; run `npx -y @microsoft/powerbi-modeling-mcp@latest --start` manually in terminal to diagnose |

For detailed diagnostics, see the [official troubleshooting guide](https://github.com/microsoft/powerbi-modeling-mcp/blob/main/TROUBLESHOOTING.md).

---

## Data Privacy

This MCP server runs **locally**. Data retrieved (metadata, schemas, query results) is sent to Windsurf/Cascade and may be forwarded to the configured LLM provider. The server does not bypass Power BI security controls, but accessed data may be transmitted to the LLM provider. See [Microsoft's data privacy guidance](https://github.com/microsoft/powerbi-modeling-mcp#data-privacy-and-llm-providers).

---

## References

- [Microsoft Power BI Modeling MCP Server](https://github.com/microsoft/powerbi-modeling-mcp)
- [npm Package](https://www.npmjs.com/package/@microsoft/powerbi-modeling-mcp)
- [MCP Protocol Specification](https://modelcontextprotocol.io/)

## License

MIT
