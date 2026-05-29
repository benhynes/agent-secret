# agent-secret

A tiny wrapper over the **macOS Keychain** for storing API keys that local
agents (or scripts) can fetch on demand. Single-machine, single-user by design
— zero dependencies, nothing to run, secrets encrypted at rest in your login
Keychain.

If you have a swarm of local AI agents or scripts that each need API keys, this
gives them one clean command (`agent-secret get NAME`) instead of scattering
keys across `.env` files, shell history, and dotfiles.

## Why not X?

| Option | Verdict for "static API keys, one Mac, frictionless agent access" |
|---|---|
| **macOS Keychain (this tool)** | ✅ Already on every Mac, auto-unlocks at login, no daemon, no master password to bootstrap. |
| Docker credential helper | ❌ Rejects non-`http(s)://` keys (`unsupported scheme`); built for registry logins, not general secrets. |
| HashiCorp Vault / OpenBao | ❌ Overkill for one machine — a server you must unseal on every boot. Worth it only for *dynamic*, short-lived, multi-client secrets. |
| 1Password CLI | ⚠️ Great with scoped **service accounts** (Teams/Business). On individual plans the CLI sees *all* vaults — no scoping. |
| KeePass | ⚠️ Fine as a portable encrypted file, but you must bootstrap its master password somewhere — back to square one for unattended agents. |

The Keychain wins for this specific use case because macOS unlocks it for you at
login, so there's no "unseal" / master-password problem for unattended agents.

> **Security note:** any process running as your user can read these secrets
> while the Keychain is unlocked. That's an acceptable tradeoff for a personal,
> single-machine setup. If you need hard per-agent scoping, audit logs, or
> revocable tokens, use 1Password service accounts or Vault instead.

## Install

Requires macOS (uses the built-in `security` CLI). No other dependencies.

```bash
git clone https://github.com/benhynes/agent-secret.git
cp agent-secret/bin/agent-secret ~/.local/bin/   # or anywhere on your PATH
chmod +x ~/.local/bin/agent-secret
```

## Usage

```bash
# store (hidden interactive prompt — nothing lands in shell history)
agent-secret set OPENAI_API_KEY

# store from stdin (e.g. piping from another tool)
printf '%s' "$KEY" | agent-secret set OPENAI_API_KEY

# read
agent-secret get OPENAI_API_KEY

# list stored names (never values)
agent-secret list

# delete
agent-secret rm OPENAI_API_KEY

# inject secrets as env vars into a command — key never touches disk
agent-secret run OPENAI_API_KEY=OPENAI_API_KEY GITHUB_TOKEN=GH_TOKEN -- python agent.py
```

### Notes

- Secrets live in your **login keychain** under the service name
  `agent-secret:<NAME>`. Browse them in **Keychain Access.app** (search
  `agent-secret:`). They do **not** appear in the consumer Passwords app —
  that's by design; it only shows website logins.
- `set` uses `-U`, so re-setting an existing name updates it in place.
- The first `get` after a reboot may prompt for Keychain access — click
  **Always Allow** to let your tooling read it unattended.
- Avoid the inline `agent-secret set NAME "value"` form — the value lands in
  your shell history. Use the prompt or stdin instead.

## License

MIT — see [LICENSE](LICENSE).
