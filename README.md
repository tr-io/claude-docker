# claude-docker

`claude-docker` is a small CLI that runs **Claude Code in a Docker container** with:

- 🔐 **Persistent Claude auth & settings** (no repeated `/login`)
- 🧠 **YOLO mode support** (`--dangerously-skip-permissions`)
- 🐍 **Language-aware toolchains** (Python / Go / base / full)
- 🧰 **Zero per-repo Docker setup**
- 🧑‍💻 **Optional VS Code Dev Containers integration**

It’s designed for workflows where Claude is trusted to execute scoped tasks (linting, refactors, TODO execution, etc.) inside a container that only has access to the current repo.

---

## Requirements

- macOS
- Docker Desktop
- Git
- Claude Code CLI account (Claude Max, etc.)

Claude state must exist on the host at:

- `~/.claude/`
- `~/.claude.json`

---

## Installation (one-time, per machine)

Clone this repo or copy the `claude-docker` script somewhere locally, then run:

```bash
bash claude-docker install
```

This will:

1. Install `claude-docker` into your PATH  
   - (`/usr/local/bin`, `/opt/homebrew/bin`, or `~/bin`)
2. Create a global Dockerfile at:
   ```
   ~/.config/claude-docker/Dockerfile
   ```
3. Build Docker images:
   - `claude-code-yolo:base`
   - (others built on demand)

After installation, restart your shell or ensure the install directory is on your `PATH`.

Verify:

```bash
claude-docker help
```

---

## Basic Usage

From **any git repo**:

```bash
claude-docker run
```

This drops you into a shell inside the container with the repo mounted.

---

## YOLO Mode (most common)

Run Claude directly in YOLO mode:

```bash
claude-docker run --yolo
```

This is shorthand for:

```bash
claude --dangerously-skip-permissions
```

Your Claude login and settings persist across runs.

---

## Language Toolchains (auto-detected)

`claude-docker` inspects the repo to decide which tools to include:

| Repo contains…                              | Profile used |
|--------------------------------------------|--------------|
| `pyproject.toml`, `requirements.txt`, etc. | `python`     |
| `go.mod`                                   | `go`         |
| Python + Go                                | `full`       |
| None of the above                          | `base`       |

You can override manually:

```bash
claude-docker run --profile python --yolo
claude-docker run --profile go --yolo
claude-docker run --profile full --yolo
```

Images are built automatically the first time they’re needed.

---

## Common Workflow Example

```bash
cd my-repo
claude-docker run --yolo
```

Inside the container:

```text
/login      # only needed occasionally
/yolo       # your custom Claude command
```

Typical `/yolo` flow:
- Read `plan.md`
- Execute TODOs
- Run formatters / linters
- Iterate until clean
- Commit changes

---

## VS Code Dev Container (optional)

If you want VS Code to attach to the same environment:

### Generate devcontainer config

```bash
claude-docker init-devcontainer
```

This creates:

```text
.devcontainer/devcontainer.json
```

The config:
- Uses the same `claude-code-yolo:<profile>` image
- Mounts your Claude state
- Lets VS Code manage the workspace mount

> ⚠️ The workspace is mounted automatically by VS Code.  
> Do **not** add it manually.

---

### Keep devcontainer local-only (recommended)

To avoid committing `.devcontainer/`:

```bash
claude-docker init-devcontainer --gitignore
```

This adds `.devcontainer/` to `.git/info/exclude`.

---

## Rebuilding Images

Force rebuild (for upgrades or debugging):

```bash
claude-docker rebuild-image --profile base
claude-docker rebuild-image --profile python
claude-docker rebuild-image --profile full
```

---

## Debugging & Inspection

### Dry run (see what would happen)

```bash
claude-docker --dry-run run --yolo
```

### Verbose logs

```bash
claude-docker --verbose run
```

---

## Uninstall

Remove the CLI:

```bash
claude-docker uninstall
```

Optional cleanup:

```bash
rm -rf ~/.config/claude-docker
docker images | grep claude-code-yolo
```

---

## Design Notes

- Containers only see:
  - the current repo
  - Claude config files
- No other filesystem access
- No Docker socket access
- Safe by default, powerful by intent

This makes it suitable for “trusted automation” workflows where Claude is allowed to execute changes without repeated prompts.

---

## License

MIT
