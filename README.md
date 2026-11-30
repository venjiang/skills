# Skills

A collection of reusable development skills.

## Supported Tools

Both skills use the standard `SKILL.md` format. `dev` can also use a dedicated Codex subagent.

Verified install targets for `zig-dev`:

| Tool | skills CLI agent name |
| --- | --- |
| Codex | `codex` |
| Claude Code | `claude-code` |
| OpenCode | `opencode` |
| OpenClaw | `openclaw` |
| Cursor | `cursor` |
| Windsurf | `windsurf` |
| Cline | `cline` |
| Continue | `continue` |
| Goose | `goose` |
| OpenHands | `openhands` |
| Roo Code | `roo` |
| Amp | `amp` |
| AiderDesk | `aider-desk` |
| Gemini CLI | `gemini-cli` |
| Qwen Code | `qwen-code` |
| Kiro CLI | `kiro-cli` |
| GitHub Copilot | `github-copilot` |
| Tabnine CLI | `tabnine-cli` |
| Warp | `warp` |
| Zed | `zed` |
| Trae | `trae` |
| Zencoder | `zencoder` |
| Augment | `augment` |
| Antigravity | `antigravity` |

Use the all-agent command below to install into every supported target detected on your machine. The exact target set depends on your local skills CLI version and installed agent directories.

## Skills

- `zig-dev`: Zig 0.16 and 0.17 development guidance for source files, build files, tests, C interop, cross-compilation, and migration.
- `dev`: Plan, implement, verify, and review code changes within the confirmed scope.

### `zig-dev`

Use this skill when working with:

- `.zig` source files
- `build.zig` and `build.zig.zon`
- Zig tests and build failures
- C interop with `b.addTranslateC`, the external `translate_c` package, C ABI types, and `zig cc`
- Cross-compilation, WASM, and embedded targets
- Zig 0.15 to 0.16 migration issues
- Zig 0.16 to 0.17 migration issues

The skill selects version-specific guidance from the project's toolchain requirements and the actual compiler version.
Skill support for both versions does not require each project to support both versions.

## Install `dev`

Install `dev` from the latest `main` branch.

```bash
npx skills add venjiang/skills --skill dev
```

Use `--agent codex`, `--agent claude-code`, or `--agent opencode` to select a tool.
Use `--agent '*'` to install to all supported tools. Add `-g` to use the skill across projects.
For a local checkout, run `npx skills add . --skill dev` from the repository root.

Use the `v0.3.1` tag to install a fixed release.

```bash
npx skills add https://github.com/venjiang/skills/tree/v0.3.1 --skill dev
```

### Optional Codex subagent

The skill uses the project's instructions and the tools available in your agent.
`scope_reviewer` gives Codex a dedicated role for independent checks. Install it separately from the skill.

```bash
mkdir -p ~/.codex/agents
curl -fsSL https://raw.githubusercontent.com/venjiang/skills/v0.3.1/agents/scope_reviewer.toml -o ~/.codex/agents/scope_reviewer.toml
```

From a local checkout, copy `agents/scope_reviewer.toml` to `~/.codex/agents/`.
Use `/skills` in Codex to find **Development and Review**. Type `$dev` in a project session to select the skill.

## Install `zig-dev`

Release `v0.2.0` includes guidance for Zig 0.16 and 0.17. Earlier release tags retain their published contents.

Install the current tagged release:

```bash
npx skills add https://github.com/venjiang/skills/tree/v0.2.0 --skill zig-dev
```

Install the latest `main` branch:

```bash
npx skills add venjiang/skills --skill zig-dev
```

Install for Codex:

```bash
npx skills add https://github.com/venjiang/skills/tree/v0.2.0 --skill zig-dev --agent codex
```

Install for Claude Code:

```bash
npx skills add https://github.com/venjiang/skills/tree/v0.2.0 --skill zig-dev --agent claude-code
```

Install for OpenCode:

```bash
npx skills add https://github.com/venjiang/skills/tree/v0.2.0 --skill zig-dev --agent opencode
```

Install for OpenClaw:

```bash
npx skills add https://github.com/venjiang/skills/tree/v0.2.0 --skill zig-dev --agent openclaw
```

Install for other supported tools:

```bash
npx skills add https://github.com/venjiang/skills/tree/v0.2.0 --skill zig-dev --agent <agent-name>
```

Install for every supported local agent detected by the skills CLI:

```bash
npx skills add https://github.com/venjiang/skills/tree/v0.2.0 --skill zig-dev --agent '*'
```

## Compatibility

`zig-dev` is a plain `SKILL.md` skill with bundled Markdown references. It does not require a runtime plugin, background service, or tool-specific API.

The skill has been verified with:

- `npx skills add venjiang/skills --skill zig-dev --list`
- `npx skills use venjiang/skills@zig-dev`
- `npx skills add venjiang/skills --skill zig-dev --agent codex --copy -g -y`
- `npx skills add venjiang/skills --skill zig-dev --agent claude-code --copy -g -y`
- `npx skills add venjiang/skills --skill zig-dev --agent opencode --copy -g -y`
- `npx skills add venjiang/skills --skill zig-dev --agent openclaw --copy -g -y`
- `npx skills add venjiang/skills --skill zig-dev --agent '*' --copy -g -y`

The all-agent installation check copied `zig-dev` into multiple supported agent skill directories. One target reported that it does not support global skill installation; this does not affect the `zig-dev` skill content or the other supported targets.

## GitHub

Repository:

```text
https://github.com/venjiang/skills
```

Expected skills.sh page after indexing:

```text
https://www.skills.sh/venjiang/skills/zig-dev
```

## Releases

- `v0.3.1`: Checks evidence for each affected entry point before a review passes.
- `v0.3.0`: Adds the first versioned release of `dev`, with support for multiple coding agents.
- `v0.2.0`: Adds Zig `0.17` guidance and version-specific toolchain selection while retaining Zig `0.16` support.
- `v0.1.5`: Pins agent install commands and refines skills.sh repository grouping metadata.
- `v0.1.4`: Updates repository docs and skill metadata after the Zig `0.16` C interop refinements.
- `v0.1.3`: Adds C enum wrapper mapping guidance and validates translated C enum handling.
- `v0.1.2`: Adds CI and the Zig `0.16` C interop fixture.
- `v0.1.1`: Aligns C interop guidance with Zig `0.16` `b.addTranslateC`.
- `v0.1.0`: Initial `zig-dev` release.

## Validation

The repository includes a Zig `0.16.0` C interop fixture at `tests/zig-0.16-c-interop-addtranslatec`. It validates the official `b.addTranslateC` plus `@import("c")` path for new Zig `0.16` C interop code.

GitHub Actions validates the Zig 0.16 fixture:

- `npx skills add . --skill zig-dev --list`
- `zig fmt --check`
- `zig ast-check build.zig`
- `zig build`
- `zig build test`
- `zig build run`
- `zig build -Dtarget=x86_64-linux-musl -Doptimize=ReleaseSmall`
- `zig cc -target x86_64-linux-musl`

Additional local checks used Zig `0.16.0` and `0.17.0` on macOS.
They covered shared builds, tests, argument forwarding, process I/O, version-specific C translation, and WASM object compilation.

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).
