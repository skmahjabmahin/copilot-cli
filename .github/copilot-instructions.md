# Copilot Instructions for copilot-cli

## Project Overview

**copilot-cli** is the GitHub Copilot CLI - a terminal-native AI coding agent that brings GitHub Copilot capabilities directly to the command line. This is a public preview project that primarily contains documentation, issue templates, and release/workflow automation.

The actual CLI implementation is a Node.js-based application (not in this repo) distributed via npm (`@github/copilot`) and WinGet on Windows.

## Key Architecture & Components

### Distribution & Release Management
- **Primary distribution**: npm package (`npm install -g @github/copilot`)
- **Windows distribution**: WinGet package via community repository
- **Release process**: Triggered by GitHub Releases (see [winget.yml](.github/workflows/winget.yml))
  - Release artifacts include x64 and arm64 Windows installers (`.zip` files)
  - WinGet submission happens automatically on release publication
  - Stable releases use `GitHub.Copilot` package ID; pre-releases use `GitHub.Copilot.Prerelease`

### Core Features (from changelog patterns)
The CLI centers on agentic capabilities with these key components:
- **Model selection**: Claude Sonnet 4.5 (default), Claude Sonnet 4, Claude Haiku 4.5, GPT models (4.1, 5, 5.1 variants)
- **Tool ecosystem**: 
  - GitHub MCP server (default, with ~20 limited tools for context efficiency)
  - Custom MCP servers via `~/.copilot/mcp-config.json`
  - Shell tool with interactive execution and safety guards
  - File operations (read/write/diff) with user confirmation
  - Search tools: `grep`, `glob`, bundled `ripgrep` (via `USE_BUILTIN_RIPGREP` env var)
- **Agent tools**: Custom agents from `~/.copilot/agents` or `.github/agents` (invoked with `/agent` command)
- **Interactive features**: `/model`, `/delegate` (async task delegation), `/session`, `/usage`, `/mcp add`, `/share` (save as markdown/gist)

### Configuration & State
- **Config location**: `~/.copilot/config` (persistent settings, log levels)
- **Session state**: `~/.copilot/session-state/` (new format as of v0.0.342)
- **Legacy sessions**: `~/.copilot/history-session-state/` (auto-migrated on resume)
- **MCP config**: `~/.copilot/mcp-config.json` (requires `${VAR_NAME}` syntax for env var interpolation as of v0.0.340)

### User Workflows

#### Authentication Modes (priority order)
1. `COPILOT_GITHUB_TOKEN` env var (v0.0.354+)
2. `GH_TOKEN` env var
3. `GITHUB_TOKEN` env var
4. OAuth via device flow (`/login` command)
5. `GITHUB_ASKPASS` env var (v0.0.363+) for passwordless auth

#### Command-line Modes
- **Interactive**: `copilot` (default terminal UI with streaming output, slash commands)
- **Non-interactive**: `copilot -p "prompt"` (single response, no streaming, no permission prompts unless `--allow-all-paths`)
- **Silent mode**: `--silent` flag to suppress stats output for scripting (v0.0.365+)
- **Session resume**: `copilot --resume` (picker UI) or `copilot --continue` (most recent)
- **Model override**: `/model <name>` or config file setting

#### Special Input Methods
- **Direct shell execution**: Prefix prompt with `!` to bypass model (v0.0.333+)
- **File mentioning**: `@filename` syntax to include file content
- **Image support**: Drag/drop or paste image files (v0.0.355+)
- **Multi-line input**: Shift+Ctrl on Kitty-protocol terminals, or `/terminal-setup` for VSCode/forks
- **Paste handling**: Large pastes (>10 lines) shown as compact tokens `[Paste #N - X lines]`

## Project-Specific Patterns & Conventions

### Release & Versioning
- **Semver convention**: v0.x.y for public preview (rapid iteration expected)
- **Changelog discipline**: Detailed changelog.md with every release noting new models, fixes, and breaking changes
- **Platform-specific artifacts**: Release assets include platform-specific zips (win32-x64, win32-arm64, etc.)

### Issue Triage & Automation
- Issue templates: `bug_report.yml` and `feature_request.yml`
- Automated workflows handle: issue closing (invalid/single-word), stale issue management, triage labeling
- No-response workflow enforces follow-up on contributor questions

### Path & Permissions Model (Critical)
- Shell commands parsed for readonly detection (npmm test, git api, etc. don't need write approval)
- Redirections (`> file`, `2>&1`) tracked for existing permissions
- Temp directory and standard paths pre-approved
- Env var expansion before permission checks (`${VAR}` syntax)
- Windows paths properly handled in prompts since v0.0.351

### Performance Optimizations (Recent)
- Limited GitHub MCP tools (v0.0.350): Significantly reduced default tool set to conserve context
  - Flag: `--enable-all-github-mcp-tools` to restore all tools
  - Rationale: Users typically use `gh` CLI if needed tools disabled
- Token consumption reductions (v0.0.336) through prompt improvements
- Parallel tool execution (v0.0.349): Model can call multiple tools, each confirmed separately
  - Flag: `--disable-parallel-tools-execution` to disable
- Streaming output (v0.0.348): Token-by-token streaming (disable: `--stream off`)

### Windows-Specific Considerations
- Multi-line input requires `/terminal-setup` (VSCode/forks) or Kitty protocol
- PowerShell v6+ required; native PowerShell commands prioritized over bash equivalents
- Bundled `node-pty` and `sharp` for shell and image handling (v0.0.348+)
- Cmd/PowerShell auto-detection for shell execution
- Fix in v0.0.356+: Proper Windows Terminal keyboard input handling

## Integration Points & External Dependencies

### GitHub API & OAuth
- Uses Copilot API endpoints (per-subscription in v0.0.332+)
- OAuth device flow for interactive auth
- GitHub Actions environment variables: `GITHUB_WORKSPACE` auto-used by MCP servers

### Model Providers
- **Anthropic**: Claude Sonnet (4, 4.5), Haiku 4.5
- **OpenAI**: GPT-4.1, GPT-5, GPT-5.1 variants (Codex, CodeMax available)
- **Model fallback**: `/model` command fails gracefully if user lacks access (policy, region, plan)

### MCP (Model Context Protocol)
- Built-in GitHub MCP server (default)
- Custom server support via config + CLI flag `--additional-mcp-config @file.json`
- Server configuration: `mcpServers` object, supports `env` section with literal or `${VAR}` values
- Notifications support (v0.0.354+)

## Developer Knowledge for Common Tasks

### Debugging
- **Debug logs**: Set `log_level` in `~/.copilot/config` (`["none", "error", "warning", "info", "debug", "all", "default"]`)
- **Session debugging**: `/session` command shows detailed session info
- **Token tracking**: `/usage` command tracks per-model token usage and premium request consumption
- **API request IDs**: Included in error messages for support troubleshooting

### Testing Custom Agents & MCP Servers
- Place agent definitions in `.github/agents/` (repo) or `~/.copilot/agents/` (user)
- Test with `--additional-mcp-config` flag for server overrides
- Check `~/.copilot/session-state/` for session logs after debugging
- Use `--screen-reader` mode to simplify output for testing

### Performance Tuning
- **Reduce context**: Use `--enable-all-github-mcp-tools` sparingly (increases token usage)
- **Batch operations**: Use `/delegate` for async tasks to free up terminal
- **Proxy support**: `HTTPS_PROXY`/`HTTP_PROXY` env vars (Node 24+ native, v0.0.336+ with workaround)

## Known Patterns to Preserve

1. **Shell safety-first**: Commands are analyzed before execution; users approve path access and tool calls
2. **Agentic planning**: Model can self-correct and call multiple tools before completing tasks
3. **Context-aware defaults**: Tools hidden by default (except key ones) to preserve LLM context window
4. **Rapid iteration**: Expect frequent updates; changelog is the source of truth for behavior changes
5. **Cross-platform**: All features tested on Linux, macOS, Windows with platform-specific handling
