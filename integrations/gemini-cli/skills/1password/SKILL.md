---
name: 1password
description: |
  Interact with 1Password CLI (op) — auth recovery, secret retrieval, SSH agent,
  git commit signing, shell plugins, service accounts, and troubleshooting. Use this
  skill when the user mentions 1Password, op CLI, or when you know their environment
  uses the 1Password SSH agent.
when_to_use: |
  Trigger on SSH "Permission denied" errors when the 1Password agent is configured,
  secret retrieval requests mentioning vaults or op://, git signing with SSH keys
  stored in 1Password, or non-interactive/CI access to 1Password secrets.
  Trigger phrases: '1password', 'op cli', 'op account get', 'op run', 'op read',
  'op inject', 'secret reference', 'op://', 'ssh agent 1password',
  'git signing 1password', 'biometric prompt', 'vault', '1password ssh',
  'service account', 'op plugin', 'authorization timeout', 'windows ssh-agent',
  'approval prompt'.
license: Apache-2.0
compatibility: |
  Requires 1Password CLI (op) 2.30.0+ with the 1Password desktop app integration
  enabled, or a service account token for non-interactive use.
---

> Requires: `op` CLI 2.30.0+ with desktop app integration enabled — 2.30.0 made human-readable
> output concealed by default and added the `--reveal` flag this skill depends on.
> Run `op --version` to check.

# 1Password CLI — Decision Router

| You're seeing... | Go to |
|---|---|
| "Permission denied (publickey)" / git push auth fails | → Auth Recovery |
| Need a secret value at runtime | → Runtime Access |
| Don't know the vault, item, or field name | → Runtime Access |
| Setting up op:// in config files / .env | → Config File Patterns |
| SSH agent not responding / wrong socket path | → SSH Agent |
| Native Windows, including Git Bash: any `git push` / `ssh` auth failure (use the Windows list there, before Auth Recovery) | → SSH Agent |
| Git commit signing setup or failures | → Git Signing |
| Approval prompt on every agent tool call, or `authorization timeout` | → Agent Sessions |
| `gh`, `aws`, or `claude` should authenticate through 1Password | → Shell Plugins |
| Headless / CI / no desktop app available | → Service Accounts |
| `op` hangs, times out, or biometric won't appear | → Troubleshooting |
| Wrong account / multi-account confusion | → Troubleshooting |
| `op` not found / not installed | → Troubleshooting |
| Specific error message | → Error Catalog |

## Security Rules

1. Prefer `op run` over `op read`: it keeps the secret off the command line and out of your files, and masks it in output. Masking is best effort, a safety net and not a guarantee (`op run --help`, op 2.40.0+): a secret can still print in plaintext if the program transforms it or splits it across writes. Do not run commands that echo the environment. Never add `--no-masking`, and never set `OP_RUN_NO_MASKING` (op 2.30.3+), which also disables masking; if it is already set in the environment, masking is off.
2. Never run `op` commands speculatively — a command that needs authentication raises a biometric prompt on the user's desktop and physically interrupts them. An already-unlocked session answers silently (`op signin --help`: "'op signin' is idempotent. It only prompts for authentication if you aren't already authenticated"), so you cannot tell in advance which one you will get. Run `op` only when the user's request requires it.
3. Scope with `--vault` on `op item get` / `op item list` — prevents exposing item names across all vaults. `op read` and `op run` have no `--vault` flag; for those the vault is the first segment of the `op://` reference.
4. Never store secrets in files — use `op run --env-file` or `op inject` for templating.
5. Don't bypass security hooks — if a hook blocks `.1password/` paths, fix the approach (set `SSH_AUTH_SOCK` in shell profile, not per-command).
6. 1Password's Secure AI access guidance: strip hardcoded secrets out of AI/MCP tool configs and let `op run` supply them at launch. See the MCP server pattern under Config File Patterns. This keeps secrets out of the config file; it does not stop the launched program from printing them.
7. Ask before changing the user's machine or credentials: disabling services, editing shell profiles or global git config, creating a service account, or bypassing commit signing. Show the command and wait for approval.

## Auth Recovery

The most common use case: SSH or git operations fail with auth errors after 1Password locked.

**Native Windows, including Git Bash:** go to SSH Agent → Windows first. Do not run `ssh-add` or
`ssh -T` until its service check passes.

**Step 1: Trigger biometric unlock**
```bash
op account get
```
Prompts appear on the desktop (NOT in the terminal). Wait for user to approve.

**Important:** With desktop app integration (system auth, op 2.30+), do NOT reach for `op whoami`
from an agent shell — it has been observed reporting no authenticated account while every other
`op` command in the same shell works. Use `op account get` instead; it is the reliable check.
Two carve-outs: under `OP_SERVICE_ACCOUNT_TOKEN`, `op whoami` is the check to use — its help says
it "Returns the currently active account or service account", while `op account list --help`
scopes itself to "users and accounts set up on this device". CLI-only sign-in via
`op account add` is unaffected.

**Step 2: Verify SSH agent is alive**
```bash
ssh-add -l
```
Should list keys.
- "Could not open a connection to your authentication agent" → `SSH_AUTH_SOCK` not set or wrong. See SSH Agent.
- Keys listed, but not the one you need → the agent only offers keys from your default Personal/Private/Employee vault unless `agent.toml` says otherwise. See SSH Agent → agent.toml.

**Step 3: Retry the failed operation** (git push, ssh, etc.)

**Multi-account:** if `op account get` returns the wrong account, `op signin` is idempotent and
sets the account for later terminals; account selection resolves in this order:

1. the `--account` flag on the command
2. the `OP_ACCOUNT` environment variable
3. the account most recently signed in to with `op signin` in any terminal

```bash
op account list                            # list accounts configured on this device
op signin --account my.1password.com       # idempotent; sets the most-recent account
op account get --account my.1password.com  # or target one command at a time
export OP_ACCOUNT=my.1password.com         # or pin it for this shell
```

In an agent context each Bash call is a separate process, so `eval $(op signin --account ...)` —
the interactive-terminal idiom — exports a session token that dies with that call. Rely on
`--account` / `OP_ACCOUNT` instead.

## Runtime Access

**Discovery — you need exact names before any of this works.** Neither of these prints a secret
value:
```bash
op vault list                       # vaults this account can read
op item list --vault "VaultName"    # items in that vault
```
For field names, use the `--fields type=concealed` listing under `op item get` below — it returns
field labels, not values.

Three methods in preference order. Always start with `op run`.

**Preferred: `op run`**: keeps the secret off your command line and out of files; masks it in output
```bash
op run --env-file=<(echo "API_KEY=op://<vault>/<item>/<field>") -- your-command
# Fish: op run --env-file=(echo "API_KEY=op://<vault>/<item>/<field>" | psub) -- your-command
```

`op run` conceals secrets printed to stdout/stderr by default. A masked placeholder in the output
means the secret loaded correctly, not that it failed. Masking is best effort: per `op run --help` (op 2.40.0+),
a secret can still appear in plaintext when an application transforms it before printing or splits
it across separate writes or streams. Treat masking as a safety net, not a guarantee, and do not
run commands that print the secret. `--no-masking` and `OP_RUN_NO_MASKING` (op 2.30.3+) turn masking off. Do not use or set either: they print the
secret into this conversation and defeat Security Rule 1. If `OP_RUN_NO_MASKING` is already set, masking is off.

**Fallback: `op read`** — prints to stdout. Warn user: "This will display the secret value in this conversation."
```bash
op read --no-newline "op://<vault>/<item>/credential"
```

**`op item get`** — `--reveal` is what returns actual values, and it prints them to stdout exactly
like `op read`. Same handling: warn the user "This will display the secret value in this
conversation" before running it, and prefer `op run` when the value only has to reach a command.
`--otp` prints a live one-time code the same way.
```bash
op item get "ItemName" --vault "VaultName" --fields label=password --reveal
# To see WHICH fields exist without their values, omit --reveal and filter by type:
#   op item get "ItemName" --vault "VaultName" --fields type=concealed
```

`--format json` returns cleartext for every field — concealment applies only to human-readable
output — so it places the entire item in this conversation. Treat it like `op read`: warn first,
and prefer the `type=concealed` listing above or the desktop app when you only need field labels.

Note: `--fields password` without `label=` may return wrong field. Use `label=fieldname`.

**Basic auth** (username+password, not token) — never use `curl -u` (mangles special chars):
```bash
OP_USER=$(op item get "ItemName" --vault "VaultName" --fields label=username --reveal)
PASS=$(op item get "ItemName" --vault "VaultName" --fields label=password --reveal)
# Warning: OP_USER and PASS persist in the shell environment for the session — run `unset OP_USER PASS` after use or wrap in a subshell.
HOST="api.example.com"
# <(...) creates a file descriptor, not a disk file — no cleanup needed
curl -s --netrc-file <(echo "machine $HOST login $OP_USER password $PASS") \
  "https://$HOST/api/endpoint"
```

> **Fish shell:** Use `(echo "machine $HOST login $OP_USER password $PASS" | psub)` instead of `<(...)`.

> **Note:** Fish's `psub` creates a temporary file in `/tmp` (unlike bash's `<(...)` which uses an anonymous pipe). The file is cleaned up automatically but briefly exists on disk. For sensitive credentials, prefer `op run` with an `.env.tpl` file instead.

## Config File Patterns

The `op://` URI format: `op://<vault>/<item>/[<section>/]<field>`

The section segment is optional but **required when the field lives in a named section** — common
for one-time passwords and custom sections. Without it the reference does not resolve.

Secret references are **case-insensitive**. The supported characters are alphanumerics (`a-z`,
`A-Z`, `0-9`) plus `-`, `_`, `.` and whitespace. Any part of a reference containing an unsupported
character cannot be written by name — refer to it by its 26-character ID instead. Item and vault
IDs come from `op item list --vault "VaultName" --format json` and `op vault list --format json`;
section and field IDs are in the item's own JSON
(`op item get "ItemName" --vault "VaultName" --format json`, which is cleartext — see the warning
above). Always quote a reference that contains whitespace.

These references are safe to commit — they contain no secrets. Resolution happens at runtime.

**Three resolution methods:**

```bash
# 1. op run with .env file — preferred for apps
# .env.tpl (safe to commit):
# DATABASE_URL=op://<vault>/PostgreSQL/connection-string
# API_KEY=op://<vault>/ExternalAPI/key
op run --env-file=.env.tpl -- ./start-server

# 2. op inject for config file templating
# config.yml.tpl contains: api_key: "{{ op://<vault>/<item>/<field> }}"
op inject -f -i config.yml.tpl -o config.yml
# -f/--force skips the overwrite confirmation — without it, a re-run with config.yml
# already present blocks on a prompt in any non-interactive context.
# Output file mode defaults to 0600 (--file-mode to change).
# WARNING: config.yml now contains live secrets — add to .gitignore, delete after use

# 3. op read for single exported values
export TOKEN=$(op read --no-newline "op://<vault>/<item>/<field>")
# Warning: TOKEN persists in the shell environment for the session — run `unset TOKEN` after use.
```

**Query parameters** on a secret reference:
```bash
# One-time password — the non-interactive counterpart to `op item get --otp`
op read --no-newline "op://<vault>/<item>/one-time password?attribute=otp"

# SSH private key in OpenSSH format — write to a file; do not strip the trailing newline:
#   op read --out-file ./key.pem "op://<vault>/SSH Key/private key?ssh-format=openssh"
```
Other field attributes: `type`, `value`, `id`, `purpose`, and `otp` (used above). 1Password's
secret-references page also lists `title`; the secret-reference-syntax page does not. File
attachments use `type`, `content`, `size`, `id`, `name`.

**MCP server pattern:** `.env` with `op://` references, safe to commit. The variable name is
whichever one the MCP server itself reads; the launch command is unchanged apart from the
`op run` prefix:
```bash
# .env contents: GITHUB_TOKEN=op://<vault>/GitHub/token
op run --env-file=.env -- npx -y your-mcp-server
```

1Password's Secure AI access guidance applies the same shape inside an MCP host's config file:
make `op` the `command`, wrap the original server command in `run` args, and delete every
hardcoded secret from the `env` block — its worked example is
`{"command": "op", "args": ["run", "--environment", "<environmentID>", "--", "npx", ...]}`.
`--environment` loads secrets from one or more 1Password Environments by ID (op 2.41.0+).
Per `op run --help`, precedence from highest to lowest is: Environments (`--environment`), then
`--env-file`, then shell environment variables. When several Environment IDs are given and the same
secret name appears in several Environments, the last one specified wins. Masking gap: the help's example shows non-concealed values printed unmasked (`DB_HOST=localhost`); assume only concealed values are masked. Do not run `op run --environment ... -- printenv` or similar. The `--env-file` form above
works on every version.

`op environment secret list <name or ID>` (op 2.42.0+) prints each secret's name and value.
Only concealed values are withheld, and only unless `--reveal` is passed, so the bare command already
prints every non-concealed value. Apply the same warn-first rule as `op read` to the bare command, not
only to `--reveal`.

Gotcha: some MCP hosts (Claude Desktop on Mac is the one 1Password calls out) launch as GUI apps
and may not inherit your shell's `$PATH`. If `op` can't be found, use its full path as the
`command` value instead.

## SSH Agent

**Step 1 — turn the agent on.** 1Password app → Settings → Developer → **Use the SSH Agent**.
Nothing below works until that toggle is on; the socket is not created otherwise.

**Step 2 — socket paths by OS.** On macOS the real socket lives inside the app group container and
the path contains spaces — always double-quote it. On Linux `~/.1password/agent.sock` is the actual
default. A short macOS path only ever exists if the user created a symlink. Confirm the socket is
really there with `ls -l "$SSH_AUTH_SOCK"` before debugging anything else.

```bash
# Linux (most distros)
export SSH_AUTH_SOCK="$HOME/.1password/agent.sock"

# macOS — canonical path, inside the app group container
export SSH_AUTH_SOCK="$HOME/Library/Group Containers/2BUA8C4S2C.com.1password/t/agent.sock"

# Optional: give macOS a short path (user-created symlink, not a default)
mkdir -p ~/.1password
ln -s "$HOME/Library/Group Containers/2BUA8C4S2C.com.1password/t/agent.sock" ~/.1password/agent.sock

# Auto-detect in bash/zsh
case "$(uname -s)" in
  Darwin)
    export SSH_AUTH_SOCK="$HOME/Library/Group Containers/2BUA8C4S2C.com.1password/t/agent.sock"
    ;;
  Linux)
    if grep -qi microsoft /proc/version 2>/dev/null; then
      echo "WSL: use the 1Password WSL integration (ssh.exe), not a Unix socket" >&2
    else
      export SSH_AUTH_SOCK="$HOME/.1password/agent.sock"
    fi
    ;;
  MINGW*|MSYS*|CYGWIN*)
    echo "Windows: agent uses the named pipe //./pipe/openssh-ssh-agent, not SSH_AUTH_SOCK" >&2
    ;;
esac
```

**Fish shell** (`config.fish`):
```fish
set -gx SSH_AUTH_SOCK ~/.1password/agent.sock   # Linux
# macOS (quote it — the path contains spaces):
# set -gx SSH_AUTH_SOCK "$HOME/Library/Group Containers/2BUA8C4S2C.com.1password/t/agent.sock"
```

Best practice: set `SSH_AUTH_SOCK` in your shell profile (`~/.bashrc`, `~/.zshrc`, `config.fish`), not per-command. This prevents conflicts with security hooks that block commands containing `.1password/` paths.

**Windows / WSL:** on Windows there is no `SSH_AUTH_SOCK` — the agent is the fixed named pipe
`\\.\pipe\openssh-ssh-agent`, and git needs
`git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"`.

**Windows (native, not WSL) — the four things that break a working agent.** All of them surface
as `Permission denied (publickey)`, which looks like an authentication problem and is not one.

1. **The Windows `ssh-agent` service competes for the same pipe.** Windows ships its own
   "OpenSSH Authentication Agent" service, which listens on `\\.\pipe\openssh-ssh-agent` too.
   Named pipes let both servers hold instances at once and each client connection lands on
   whichever accepts first, so `ssh-add -l` can list every 1Password key while the very next
   `git push` reaches the empty Windows agent. Check its state first — this is read-only and
   raises no prompt:
   ```powershell
   Get-Service ssh-agent | Select-Object Status, StartType   # want: Stopped, Disabled
   ```
   If it is not both, ask the user before fixing it: this disables the Windows agent machine-wide,
   including any non-1Password keys loaded in it. With their approval, from an elevated PowerShell
   started with `-NoProfile`:
   `Stop-Service ssh-agent -Force; Set-Service ssh-agent -StartupType Disabled`.
   While it is still `Manual`, do not "diagnose" with `ssh-add` or `ssh -T`: they can
   demand-start the service and take the pipe from a healthy 1Password agent.
2. **Shell profiles can restart that service.** Some PowerShell prompt modules (pshazz, for one)
   enable and start `ssh-agent` on every shell startup, so the fix above silently undoes itself
   — and an elevated shell opened to fix it re-breaks it through its own profile. Use
   `powershell -NoProfile` / `pwsh -NoProfile` for scripted or elevated work, and check the
   profile (`$PROFILE`) if the service keeps coming back.
3. **Git Bash / MSYS2 `ssh` cannot reach the named pipe.** Its `ssh-add -l` reports
   "Could not open a connection to your authentication agent", and `ssh` falls back to key files
   on disk. With a ProxyJump the error names the **jump host**, which is misleading. Agent
   harnesses hit this constantly — on Windows, Claude Code's Bash tool runs Git Bash. Fix: set
   `core.sshCommand` as above for git, and call `/c/Windows/System32/OpenSSH/ssh.exe` explicitly
   (or run from PowerShell) for plain `ssh`.
4. **Leave `IdentityAgent` unset on Windows.** Windows OpenSSH finds the pipe by itself; an
   `IdentityAgent` line pointing at the backslash pipe path has been observed to be mis-parsed,
   after which ssh silently falls back to key files on disk. `IdentityAgent none` (a keyword, not
   a path) is fine for opting a host out.

Diagnose from the `Will attempt key:` lines, not the agent's key count — the count looks healthy
even when every key is being filtered out. From Git Bash on Windows, replace `ssh` with
`/c/Windows/System32/OpenSSH/ssh.exe` in both commands; the bundled `ssh` never sees the agent:
```bash
ssh -G <host> | grep -E '^identit'        # identitiesonly yes? see the caveat below
# the next line attempts authentication, so it can raise an approval prompt
ssh -v -o BatchMode=yes <host> exit 2>&1 | grep 'Will attempt key'
# lines ending in "agent" = the agent's keys are being offered
```

WSL has a supported 1Password integration and needs no pipe forwarding — it covers both WSL 1 and
WSL 2 and authenticates SSH and git commands against the 1Password SSH agent running on the
Windows host. In WSL, point git at the Windows client with
`git config --global core.sshCommand ssh.exe`. For commit signing, use the desktop app's
Configure Commit Signing → WSL option; the WSL signer is `op-ssh-sign-wsl`, not `op-ssh-sign`.
Setup steps: https://www.1password.dev/ssh/integrations/wsl

**SSH config** (`~/.ssh/config`). If `~/.ssh` or the config file does not exist yet, create it
first: `mkdir -p ~/.ssh && chmod 700 ~/.ssh`.

Linux:
```text
Host *
  IdentityAgent ~/.1password/agent.sock
```

macOS:
```text
Host *
  IdentityAgent "~/Library/Group Containers/2BUA8C4S2C.com.1password/t/agent.sock"
```
Per-host opt-out: `IdentityAgent none`. If a server rejects you with "Too many authentication
failures", the agent offered more than its `MaxAuthTries` (default 6) before the right key — pin
the key for that host with `IdentityFile` plus `IdentitiesOnly yes`, or narrow the agent's key
list in `agent.toml`.

> **`IdentitiesOnly yes` needs a matching `IdentityFile`.** It tells ssh to use only agent keys
> that match a configured identity file (or the default `~/.ssh/id_*` paths). When keys live only
> in 1Password and nothing is on disk, that set is empty and every agent key is rejected with
> `Permission denied (publickey)`. Pin it to the key's **public** half — save the public key from
> 1Password as `~/.ssh/<name>.pub` and set `IdentityFile ~/.ssh/<name>.pub`. A `Host *` block
> carrying `IdentitiesOnly yes` left over from when private keys were on disk is a common cause
> of the agent "suddenly" not working after those keys are deleted. If ssh reports `invalid format`
> for the `.pub` file, first confirm that this ssh client can reach the agent and that the agent
> offers that key; only then drop `IdentitiesOnly` and narrow `agent.toml` instead.

**agent.toml — which keys the agent offers.** Without this file the agent offers only SSH key items
in your default Personal, Private, or Employee vault, so a key in a Work or shared vault is
silently never offered even though `ssh-add -l` succeeds.

- Mac/Linux: `~/.config/1Password/ssh/agent.toml` (or `$XDG_CONFIG_HOME/1Password/ssh/agent.toml`)
- Windows: `%LOCALAPPDATA%/1Password/config/ssh/agent.toml`

> **Creating this file replaces the default configuration wholesale.** Once the file exists at that
> path, 1Password overrides the default agent behavior *even if the file is empty* — an empty
> `agent.toml` offers zero keys. Keys in your Personal, Private, or Employee vault stop being
> offered unless you add an explicit entry for that vault too.

```toml
[[ssh-keys]]
item = "Deploy Key"
vault = "Work"

[[ssh-keys]]
vault = "Work"          # every SSH key item in a vault

[[ssh-keys]]
account = "ACME"        # every SSH key item in an account
```
Keys are offered in file order (relevant for `MaxAuthTries`). Edits take effect immediately — no
agent restart.

**Flatpak / Snap:** the 1Password SSH agent does not work with Flatpak or Snap Store installs of
1Password for Linux — the socket is never created. Choose a different install method; reinstall
from the `.deb`/`.rpm` package.

**Health check:** `ssh-add -l` (should list your keys); `ssh -T git@github.com 2>&1 || true` (should print "Hi <username>! You've successfully authenticated...")

"Could not open a connection to your authentication agent": check `$SSH_AUTH_SOCK`, confirm app is running, `op account get` to verify auth.

## Git Signing

Requires Git 2.34+.

**Setup:**
```bash
# Configure git to use SSH signing via 1Password
git config --global gpg.format ssh
git config --global user.signingkey "ssh-ed25519 AAAA..."  # your public key
git config --global commit.gpgsign true
git config --global gpg.ssh.program "/opt/1Password/op-ssh-sign"         # Linux (.deb/.rpm install)
# macOS: "/Applications/1Password.app/Contents/MacOS/op-ssh-sign"
# WSL: use the desktop app's Configure Commit Signing → WSL option (signer is op-ssh-sign-wsl)
# Flatpak/Snap: the 1Password SSH agent is unsupported there — reinstall from the .deb/.rpm package

# Local verification needs an allowed-signers file AND a line in it for your own email.
# Creating the file empty is NOT enough — see the acceptance criterion under Verify below.
mkdir -p ~/.ssh && chmod 700 ~/.ssh
printf '%s %s\n' "$(git config user.email)" \
  "$(op read --no-newline "op://<vault>/SSH Key/public key")" >> ~/.ssh/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
# Format is one line per signer: <email> <keytype> <keydata>
# wendy@appleseed.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA...
# The email must match the user.email on the commits you want to verify.
```

Get the public key from the 1Password desktop app (SSH key item → public key field), or from the
CLI with `op read --no-newline "op://<vault>/SSH Key/public key"`. Register it as a
**signing key** on GitHub/GitLab/Forgejo (separate from auth keys).

Need a key first? `op item create --category ssh --title "My SSH Key" --vault "VaultName"`
generates one (Ed25519 by default; RSA 2048/3072/4096 also supported). Imports accept PKCS#1,
PKCS#8, and OpenSSH formats — anything else, or sub-2048 RSA, is the usual cause of the
"invalid format" error below.

**Verify:** `git log --show-signature -1`. Read the output carefully — two of the three outcomes
look like success:

- `Good "git" signature for <your-email> with ED25519 key ...` — verified. This is the pass.
- `Good "git" signature with ED25519 key ...` followed by `No principal matched.` — **verified
  nothing**, and git still exits 0. Your email has no line in the allowed-signers file.
- `error: gpg.ssh.allowedSignersFile needs to be configured and exist for ssh signature
  verification`, with the commit shown as `No signature` — the config is unset or the file is
  missing.

**Common errors:**
- "Couldn't find key in agent" → `op account get` to verify auth, `ssh-add -l` to confirm; if the key is in a non-default vault, add it to `agent.toml`
- "Load key ... invalid format" → wrong key type or corrupted `user.signingkey`
- "No principal matched" → the allowed-signers file has no line for the committer email; git still exits 0, so treat this as a failure even though the line above it says "Good ... signature"
- "Unverified" on GitHub → signing key not registered, or `user.email` mismatch
- "failed to fill whole buffer" → usually an unanswered approval prompt; do not retry in a loop. See Agent Sessions
- Signing fails despite `op account get` working → check `gpg.ssh.program` path (differs by OS)

## Shell Plugins

Shell plugins let third-party CLIs (`gh`, `aws`, `claude`, ...) authenticate from 1Password instead
of plaintext config. `op plugin init` writes a `plugins.sh` that defines shell **aliases**.

```bash
op plugin list           # every available plugin
op plugin init gh        # configure one; it prints the source command for your plugins.sh
# Use the path it prints — add that source line to ~/.bashrc / ~/.zshrc / config.fish
```

**In a Claude Code session ($CLAUDECODE is set) call the plugin explicitly:**
```bash
op plugin run -- gh pr list
```
The blocker is alias expansion, not biometrics: agent tool calls run non-interactive shells, which
do not source `plugins.sh` and do not expand aliases, so a bare `gh` runs with no credentials at
all. `op plugin run --` does not depend on aliases and still raises the desktop biometric prompt
normally. For headless/CI use where no desktop app exists, use a service account instead.

**AI CLIs, including Claude Code:** op 2.34.0 added a 1Password shell plugin for the Claude Code
CLI itself (`op plugin init claude`), and 2.35.0 added 14 more shell plugins, seven of them AI CLIs
(OpenCode, Cursor, Cline, Kiro, JetBrains Junie, GitHub Copilot, and the Google Gemini CLI, listed in 2.35.0 as the Google Gemini AI API CLI),
plus bash/zsh tab completion for plugins. The OpenAI plugin has covered the Codex CLI since
2.34.0. op 2.42.0 added xAI Grok and moved the Hugging Face plugin to the new `hf` command.
The executable name is what `op plugin init` takes, and it is not always the product name:

| Tool | Executable |
|---|---|
| Claude Code (Anthropic) | `claude` |
| OpenCode | `opencode` |
| Cursor | `agent` |
| Cline | `cline` |
| Kiro | `kiro-cli` |
| JetBrains Junie | `junie` |
| GitHub Copilot | `copilot` |
| Google Gemini CLI | `gemini` |
| OpenAI Codex | `codex` |
| xAI Grok | `grok` |
| Hugging Face | `hf` |

Confirm the exact executable name with `op plugin list` before running `op plugin init`.
2.35.0 also fixed `op` hanging when a shell plugin was run from outside `$HOME` — if you see that
hang, update.

## Service Accounts

The non-interactive path: a token, no desktop app, no biometrics. The `op service-account create`
and `op service-account ratelimit` management commands require op 2.26.0+, which the 2.30.0 floor
this skill already assumes satisfies.

```bash
# Create — the token is shown ONCE, save it to 1Password immediately
op service-account create "ci-deploy" --expires-in 90d --vault "VaultName:read_items"

# Use — assignment and command in the SAME shell invocation (see note below)
OP_SERVICE_ACCOUNT_TOKEN="ops_..." op run --env-file=.env.tpl -- ./deploy.sh

op service-account ratelimit   # check quota usage
```

**Each agent Bash call is a separate process.** An `export OP_SERVICE_ACCOUNT_TOKEN=...` in one
tool call is gone by the next one, and `op run` then fails as unauthenticated. Put the assignment
and the command on the same line, as above. The same applies to the `TOKEN=`, `OP_USER=` and
`PASS=` assignments in Runtime Access and Config File Patterns — consume the value in the same
Bash call that creates it.

- **You cannot grant a service account access to your built-in Personal, Private, or Employee vault, or your default Shared vault.** Move the item into a purpose-created vault first.
- **Permissions and vault access are immutable.** A mis-scoped service account cannot be widened — create a new one.
- Vault permissions: `read_items`, `write_items` (implies `read_items`), `share_items` (implies `read_items`). `--can-create-vaults` is optional and off by default.
- Under a service account you **must** pass `--vault` on `op item get` (or supply the item on stdin).
- Use `op whoami` for the identity check — it reports the active account *or service account*, while `op account list` lists accounts set up on this device.

**Three auth modes, pick deliberately:**

- **Desktop app integration** — interactive, biometric, one developer's machine. The default this skill assumes.
- **Service account** — token in `OP_SERVICE_ACCOUNT_TOKEN`, non-interactive, scoped to vaults, rate-limited. CI, agents, headless boxes.
- **1Password Connect** — self-hosted server that caches your data in your own infrastructure; unlimited re-requests, no per-item rate limit. Kubernetes and high-volume infra. Configured via `OP_CONNECT_HOST` / `OP_CONNECT_TOKEN`; managed with the `op connect` command family.
  - Narrow command surface: with a Connect server only `op run`, `op inject`, `op read`, and `op item get --format json` are supported. The `--reveal` idiom used everywhere else in this skill does not apply, and `--format json` returns every field in cleartext — Security Rule 1 applies to each read.

## Agent Sessions

How the desktop-app approval model behaves when the caller is an agent rather than a person at
a terminal.

**The SSH agent and `op` authorize differently.** By default the SSH agent authorizes "a specific
application (including all of its subprocesses)" for each key, for the agent session duration. The
`op` CLI authorizes per terminal session, expiring after 10 minutes of inactivity with a 12 hour
hard limit; on macOS and Linux that extends to sub-shells, while on Windows "commands executed in a
sub-shell require separate authorization". Sources: https://www.1password.dev/ssh/agent/security and
https://www.1password.dev/cli/app-integration-security.

An agent harness starts a fresh shell for each tool call, and on Windows prompts have been observed to
recur on nearly every `op`, `ssh` or signed `git` call, even with the SSH agent's "Ask approval for
each new" set to **application**. On macOS approvals have been observed to persist across agent calls far more often than on
Windows, so a fix "verified on the Mac" may not carry over — test each platform separately.

What actually reduces prompts:

1. **Batch.** One `op run` with every reference in one env file usually costs one approval; ten tool
   calls can cost ten. A script can still prompt once per SSH key, separately for `op`, and on Windows
   once per sub-shell. If prompts continue, stop and tell the user. Keep signing on one machine
   rather than signing on several.
2. **Service account** for anything that must run unattended (see Service Accounts) — no desktop
   app, no prompt. Creating one is the user's decision and the user's command: do not run
   `op service-account create` yourself, because it prints the token. It does not cover the SSH agent
   or commit signing, which always go through the desktop app.
3. **"Approve for all applications"** on the SSH authorization prompt (also available as a setting)
   lets every process running under your OS user use that key for the rest of the agent session, not
   just the agent harness. It weakens the approval control: leave it to the user to choose, and do
   not recommend it on a shared or untrusted machine. It does not apply to `op` CLI approvals.

**Commands nobody can approve.** A command started in the background, or while nobody is at the
machine, raises a prompt that may open behind other windows and then expires. `op` fails with
`authorization timeout`; signed commits and tags fail with
`error: 1Password: failed to fill whole buffer` and `fatal: failed to write commit object`, which
read like key corruption but are commonly an unanswered dialog. Do not retry in a loop — each retry
raises another prompt. Ask the user to run the command themselves while they are at the desk: in
Claude Code, `! <command>` runs it in the session so the output lands in the conversation and the
approval is tied to their own action.
Never use that for a command that prints a secret (`op read`, `--reveal`): the value would land in
the conversation too.

If the user is away, leave the changes uncommitted, report it and stop. Do not bypass signing
(`--no-gpg-sign`, `commit.gpgsign=false`) unless the user says so.

**Pending approvals can look like other faults.** `-o BatchMode=yes` turns off ssh's own password,
passphrase and host key prompts. It does not turn off public key authentication through the agent,
so do not rely on it to avoid an approval dialog. While an approval is pending, a ProxyJump
connection can report `Connection timed out during banner exchange`, which reads like a network
fault.

**`ssh-add -l` proves nothing about signing.** Listing keys needs no authorization; using one does.
A healthy key list followed by a failed push or signature can mean a missing approval rather than a
missing key. Also rule out `IdentitiesOnly`, `MaxAuthTries` and, on Windows, the competing service.

## Error Catalog

```text
op prefixes its own errors as [ERROR] YYYY/MM/DD HH:MM:SS <message> — verified on op 2.35.0,
which answers an unknown command with a line of exactly that shape. Match on the distinctive
substring rather than a whole error line. Entries below quote that substring, or describe the
symptom where the exact wording is not something this skill verified.

"Permission denied (publickey)"
→ 1Password locked or SSH agent not configured (native Windows: see SSH Agent → Windows before
  running ssh-add)
→ Fix: `op account get` (triggers biometric), `ssh-add -l` to verify keys loaded

"Permission denied (publickey)" on Windows while ssh-add -l lists the 1Password keys
→ The Windows ssh-agent service is answering on the same pipe, or IdentitiesOnly yes is
  filtering every agent key out
→ Fix: follow SSH Agent → Windows (service check, then ssh -G <host> for identitiesonly yes)

"Could not open a connection to your authentication agent" in Git Bash / MSYS2 on Windows
→ MSYS ssh cannot reach the named pipe; the 1Password agent may be fine
→ Fix: git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe", and call
  that ssh.exe directly (or use PowerShell) for plain ssh

"Could not open a connection to your authentication agent"
→ SSH_AUTH_SOCK not set, or pointing at a socket that does not exist
→ Fix: run ls -l "$SSH_AUTH_SOCK" and branch on it. No such file → the "Use the SSH Agent"
  toggle is off (1Password → Settings → Developer). Socket present → the app is locked, see
  Auth Recovery. Then set the path in your shell profile. Linux: ~/.1password/agent.sock
  macOS: "$HOME/Library/Group Containers/2BUA8C4S2C.com.1password/t/agent.sock" (quote it)

ssh-add -l reports no agent connection on Linux while the desktop app is running
→ 1Password installed via Flatpak or Snap — the SSH agent is unsupported there and the
  socket is never created
→ Fix: reinstall 1Password from the .deb/.rpm package

"Too many authentication failures"
→ Agent offered more keys than the server's MaxAuthTries (default 6) before the right one
→ Fix: narrow agent.toml, or pin the key per host with `IdentitiesOnly yes` and an IdentityFile
  that is the key's public half saved on disk (see SSH Agent; without it every key is rejected)

op fails at startup mentioning 1Password Connect, with OP_CONNECT_HOST/OP_CONNECT_TOKEN set
→ OP_CONNECT_HOST/OP_CONNECT_TOKEN route op at a Connect server, whose supported command
  surface is far narrower (see Service Accounts), so unsupported commands fail. Connect
  credentials are documented to take precedence over OP_SERVICE_ACCOUNT_TOKEN
→ Fix: `unset OP_CONNECT_HOST OP_CONNECT_TOKEN` — only if you are not intentionally using Connect

Commands that worked start failing / op asks to authenticate again mid-session
→ Desktop app locked or the session timed out
→ Fix: `op account get` (re-auth), retry command

"no account found"
→ op installed but not linked to the desktop app
→ Fix: 1Password desktop → Settings → Security (turn on Touch ID / Windows Hello / Linux system
  authentication), then Settings → Developer → enable CLI integration

"isn't an item in the" (`op item get` / `op item list`)
→ Item or vault name wrong, or the item is archived (op excludes the Archive by default)
→ Fix: `op item list --vault "VaultName"` to find the exact name; add --include-archive to that
  command (or set OP_INCLUDE_ARCHIVE=true) if it was archived

"isn't an item in the" (`op read`)
→ Same causes, minus case: secret references are documented case-insensitive, so wrong case is
  not it. But `op read` has no --include-archive flag and there is no global one, so an archived
  item cannot be resolved through a secret reference at all
→ Fix: unarchive the item, or fetch the value with
  `op item get "ItemName" --vault "VaultName" --include-archive --reveal` instead

"could not read secret 'op://...'" while the item itself resolves
→ Field name wrong, or the field sits in a named section the reference omits
→ Fix: use op://<vault>/<item>/<section>/<field>; right-click the field in 1Password →
  Copy Secret Reference

"sign_and_send_pubkey: signing failed ... agent refused operation"
→ Biometric denied or 1Password not running
→ Fix: check for prompt on desktop, restart app, then `op account get`

"authorization timeout"
→ The approval prompt was raised and nobody answered it — common for background or unattended
  commands, whose prompt can open behind other windows
→ Fix: have the user run the command while at the desk (Claude Code: `! <command>`, but
  never for a command that prints a secret). See Agent Sessions

"failed to fill whole buffer" followed by "fatal: failed to write commit object"
→ Usually op-ssh-sign's approval prompt went unanswered
→ Fix: re-run once while the user is present, not in a loop (see Agent Sessions). If it recurs,
  check that the 1Password app is running and unlocked. A service account does not help — signing always
  goes through the desktop app

"Connection timed out during banner exchange" through a ProxyJump
→ Can be an approval pending on the desktop
→ Fix: check for the prompt (see Agent Sessions); if there is none, treat it as a network fault

"No principal matched" from git log --show-signature (GitHub may still show Verified)
→ The allowed-signers file exists but has no line for the committer email. git still prints
  Good "git" signature with <key> on the line above and exits 0, so this reads like a pass
→ Fix: append your own line, then re-run the verify —
  printf '%s %s\n' "$(git config user.email)" "$(op read --no-newline "op://<vault>/SSH Key/public key")" >> ~/.ssh/allowed_signers

"gpg.ssh.allowedSignersFile needs to be configured and exist for ssh signature verification"
→ gpg.ssh.allowedSignersFile is unset or points at a file that does not exist; git log reports
  the commit as "No signature"
→ Fix: mkdir -p ~/.ssh && chmod 700 ~/.ssh, create the file with your signer line, then
  git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers

403 Forbidden / access denied while OP_SERVICE_ACCOUNT_TOKEN is set
→ The service account has no access to that vault. If it is a built-in Personal, Private or
  Employee vault, or the default Shared vault, it cannot be granted at all
→ Fix: grant it at creation (--vault "VaultName:read_items") — access is immutable, so a
  mis-scoped account must be recreated. For a built-in vault, move the item to another vault

"unknown flag: --reveal"
→ op CLI older than 2.30.0
→ Fix: update op — https://www.1password.dev/cli/get-started/

`op item get` returns a masked/placeholder value instead of the actual secret
→ Missing --reveal (human-readable output is concealed by default since 2.30.0)
→ Fix: `op item get "ItemName" --vault "VaultName" --fields label=password --reveal` (warn the user first: this prints the secret)

`op run` prints a masked placeholder where the secret should be
→ Expected behavior: op run conceals stdout/stderr by default. The secret loaded correctly.
→ Fix: none. Do not add --no-masking, it prints the secret into the conversation. Masking is best
  effort, so also avoid commands that print or transform the secret.

`op inject` (or `op read` with --out-file) appears to hang with no output
→ Blocked on an overwrite confirmation prompt for an existing output file
→ Fix: pass -f/--force in non-interactive contexts
```

## Troubleshooting

**`op` not found / not installed:**
Install from https://www.1password.dev/cli/get-started/, then turn on the app integration in this order:

1. Open the 1Password app and sign in.
2. Settings → Security → turn on Touch ID, Windows Hello, or a Linux system authentication option.
3. Settings → Developer → select "Integrate with 1Password CLI".

Step 2 is the one that gets skipped, and without it no biometric prompt is ever raised. Verify the install with `op --version`; verify the *integration* with `op account get`, which fires the desktop prompt — approving it is the confirmation. `op --version` prints a version happily with no account configured at all, so it proves nothing about the integration.

**op hangs / no biometric prompt:**
Prompt appears on the desktop, not in the terminal. On Linux/Wayland: check all workspaces. If no prompt ever appears — not late, never — system authentication is not turned on under Settings → Security (step 2 above); restarting the app will not fix that. If hung 30s+: Ctrl+C, restart 1Password app, retry.

**op fails in Claude Code sandbox:**
Claude Code's bubblewrap sandbox strips setgid bits; `op` requires the `onepassword-cli` group. Symptom: works in terminal but fails as a Claude tool call. Fix: `sudo usermod -aG onepassword-cli $(whoami)`, then log out and log back in (or fully restart your terminal/IDE) so a new login shell picks up the supplementary group. `source ~/.bashrc` will NOT work, since Unix loads supplementary groups via `setgroups()` at login, not from shell config. (`newgrp onepassword-cli` works for the current shell only and does not propagate to other open terminals.) Alternatives: use `op run` to inject secrets before launching Claude so the session inherits them (warning: the agent can then read every injected value through any `env` or `printenv` call, unmasked, because masking covers only the subprocess's stdout and stderr; never print the environment), or use a service account token, which needs no desktop app or group membership.

**Wrong account:**
`op account get` → shows active account. List: `op account list`. Resolution order is `--account` flag, then `OP_ACCOUNT`, then the most recent `op signin`. Prefer `--account` or `OP_ACCOUNT` in agent contexts — an `eval $(op signin ...)` session export does not survive into the next tool call.

**1Password locked mid-session:**
Auto-locks after inactivity (10-30 min typical). SSH fails silently with "Permission denied." Fix: `op account get` to verify auth, then retry. Prevention: Settings → Security → Auto-lock.

**`op item get` returns masked values:**
`--fields password` without `--reveal` returns a placeholder. Add `--reveal` for actual values only after warning the user that it prints the secret, and prefer `op run`.

**Multiple accounts / ambiguous results:**
Always use `--vault "VaultName"` to scope. Add `--account` flag if multi-account confusion persists.

**Docs:** https://www.1password.dev/cli/get-started/ · https://www.1password.dev/service-accounts/ · https://www.1password.dev/ssh/get-started/
