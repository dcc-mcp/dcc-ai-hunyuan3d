# DCC-MCP Hunyuan3D

<p align="center">
  <img src="docs/assets/dcc-ai-hunyuan3d.svg" alt="DCC-MCP · HUNYUAN3D" width="600">
</p>

## Agent workflow

AI agents should use installed package skills through the shared gateway. IDE
users may continue to use the MCP endpoint.

### Install or update the CLI

`dccmcp` is the primary command for shell-capable agents; `dcc-mcp-cli` remains
a compatibility command. Older Core installations may provide only the old
command. If `dccmcp` is missing, ask the user before installing the official
standalone CLI:

```bash
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
sh ./install-cli.sh
```

On Windows PowerShell:

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
& .\install-cli.ps1
```

Check `dccmcp --version` in a new terminal and verify the intended executable
is first on `PATH` if multiple installations are present.

Keep an official build current through the release manifest:

```bash
dccmcp update check
dccmcp update
```

`update` downloads and stages the latest CLI. In CLI v0.23.3, an eligible
command such as `dccmcp list` may apply it at startup. `--version`, `--help`,
`update inspect`, `update discover`, and `doctor` leave it staged; not every
read-only command has that behavior. A command that skips update maintenance does too.
This does not update a running `dcc-mcp-server`; update that server separately.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
dccmcp describe <tool-slug>
dccmcp call <tool-slug> --json '{"key":"value"}'
```

Follow the search result's `next_step` to load or describe a skill when needed.
After the task, query `dccmcp stats --range 24h --session-id <task-id>` and pass only
bounded evidence to the `review_skill_improvement` prompt from
`dcc-mcp-skills-creator`.


![Workflow showcase](docs/images/dcc-ai-hunyuan3d-showcase.webp)

Tencent Cloud Hunyuan 3D generation tools for DCC-MCP.

This skill is intentionally a thin wrapper around Tencent Cloud CLI. Configure
`tccli` and Tencent Cloud credentials in the runtime environment, then submit
and query Hunyuan 3D jobs from any DCC-MCP host.

## Install

Use the official marketplace catalog (enabled by default). Inspect the entry
to check its pinned source revision before installation:

```bash
dccmcp marketplace inspect dcc-ai-hunyuan3d
dccmcp marketplace install dcc-ai-hunyuan3d
```

## Requirements

- `tccli`
- Tencent Cloud credentials configured for `tccli`
- Optional `region` per call or `TENCENTCLOUD_REGION`; the fallback is
  `ap-guangzhou` when neither is set

## Tools

- `submit_hunyuan3d_job`
- `query_hunyuan3d_job`

With Core versions that place `skill_success` fields in `context`, the current
submit wrapper may omit the top-level `job_id`: it looks for `response` at the
top level rather than inside `context`. Inspect the returned response and the
provider's job status before retrying a submission; a job may already have
been created. Live cloud submission has not been verified by this repository.
