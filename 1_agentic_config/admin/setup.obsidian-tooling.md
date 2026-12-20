# Obsidian Tooling Setup

_The command-line tools, plugin, and skills the wiki agent uses. **Most ship with your clone** — you only confirm they're present. Only the two CLI **binaries** are per-machine, one-time installs. (The previous Local REST API / MCP setup has been **retired** — see [[HISTORY.explored-and-retired]] for why.)_

---

## What ships with the clone (confirm — do not reinstall)

Tracked in the framework repo, so a fresh clone already has them:

- **Dataview plugin** ([`blacksmithgu/obsidian-dataview`](https://github.com/blacksmithgu/obsidian-dataview), release `0.5.70` — the bundled `manifest.json` self-reports `0.5.68`, an upstream tag/manifest drift) — `.obsidian/plugins/dataview/`. The frontmatter **query engine**: it drives Repeat's due-note queries and the `priority:`-based sorting and status-tag queries the schema assumes. **Required whenever Repeat is enabled** — Repeat calls Dataview's API and is inert without it. Confirm enabled: Settings → Community Plugins → **Dataview** toggled on. (Default settings suffice for Repeat — "Enable JavaScript Queries" is *not* needed.)
- **Repeat plugin** ([`prncc/obsidian-repeat-plugin`](https://github.com/prncc/obsidian-repeat-plugin), v2.0.0) — `.obsidian/plugins/repeat-plugin/`. Spaced review of *filed* sources via the `repeat:` frontmatter field. **Depends on the Dataview plugin above** — enable Dataview too, or Repeat shows *"Repeat Plugin requires DataView Plugin to work."* Confirm enabled: Settings → Community Plugins → **Repeat** toggled on. *(Review scheduling is the optional bit — leave Repeat off if you don't want it and the `repeat:` field lies dormant; but if Repeat is on, Dataview is mandatory.)* Field reference + scheduling modes (periodic vs. spaced) and the `due_at` gotcha: [[guide.repeat-plugin-fields]].
- **Claude skills** — `.claude/skills/`: `obsidian-cli/`, `obsidian-bases/`, `defuddle/` (each a `SKILL.md`; MIT © Steph Ango / kepano, from [`kepano/obsidian-skills`](https://github.com/kepano/obsidian-skills)). Claude reads them on demand — nothing to enable. Confirm: `ls .claude/skills/`.

> **First open = Restricted Mode.** A genuinely fresh clone opens in **Restricted Mode**, which suppresses *all* community plugins until you trust them once for this vault — so shipping the plugins "enabled" in config is not the same as them running. On first open, Settings → **Community Plugins** → **Turn on community plugins** (Trust author & enable), then confirm both **Dataview** and **Repeat** are toggled on.
>
> **Smoke test (verify Repeat is *operating*, not merely present):** with a filed CTN that carries a `repeat:` field, run the command **"Repeat: Review due notes"** — it should surface that note. If it errors on Dataview, Dataview isn't enabled.

If any are missing, the clone didn't come through cleanly — re-clone per [[checklist.new-wiki-project]] §0.

---

## Per-machine binaries (one-time install)

System binaries the skills drive; they do **not** travel with a vault clone.

### Obsidian CLI
The official `obsidian` CLI gives the agent **authoritative graph queries** — `unresolved` (dangling links), `orphans`, `backlinks` — used during `lint`, plus general vault operations. It's what replaced MCP's one genuinely valuable capability. **No ports or API keys** (unlike the retired MCP path), but it is **built into the Obsidian desktop app** and enabled from inside it — *not* an `npm`/package install. Official docs: https://help.obsidian.md/cli

**Install (one-time):**
1. **Obsidian 1.12.7+ is required** (the CLI ships with the 1.12 installer). Check **Settings → About**; if older, update via the official installer. *(If you installed Obsidian via Flatpak/Snap and step 2's option is absent, that packaging is likely why — reinstall from the official installer.)*
2. **Enable it:** Obsidian → **Settings → General → Command line interface** → enable, then follow the **registration** prompt.
3. **Linux:** registration copies the `obsidian` binary to **`~/.local/bin`** — ensure that directory is on your `PATH`. *(macOS symlinks `/usr/local/bin/obsidian` and asks for admin approval; Windows adds a terminal redirector.)*
4. **Restart your terminal** so the updated `PATH` takes effect.

**Verify** (Obsidian must be **running** — the CLI talks to the live app, launching it if closed):
```bash
obsidian help                            # lists commands
obsidian backlinks file="<some note>"    # authoritative backlinks
```

**Flatpak / Snap install? You need a one-time socket bridge.** If `obsidian help` prints **"unable to find Obsidian"** even with the app running, your Obsidian is **sandboxed**. The CLI looks for its socket at `$XDG_RUNTIME_DIR/.obsidian-cli.sock`, but the sandboxed app creates it in its *private* run dir — for Flatpak: `/run/user/$UID/.flatpak/md.obsidian.Obsidian/xdg-run/.obsidian-cli.sock`. Bridge the two with a symlink. Because `/run/user/$UID` is **tmpfs** (wiped every reboot), it can't be a permanent file — recreate it at login with one guarded line appended to **`~/.profile`**:

```sh
# Obsidian CLI ⇄ Flatpak socket bridge — recreated at login (tmpfs is wiped each boot).
# TWO guards, both required:
#   [ -z "$FLATPAK_ID" ]  — HOST ONLY. ~/.profile is also sourced by a LOGIN SHELL
#       spawned *inside* the sandbox (e.g. the "Any AI CLI" plugin's agent terminal).
#       There /run/user/$UID/.obsidian-cli.sock IS Obsidian's live socket, so this
#       ln -sf would DESTROY it. FLATPAK_ID is set only in-sandbox → this skips there.
#   [ -d ... ]            — runs it ONLY when the Obsidian Flatpak is installed, so a
#       native install is never touched and it's a no-op if you switch/uninstall.
[ -z "$FLATPAK_ID" ] && [ -d "$HOME/.var/app/md.obsidian.Obsidian" ] && \
  ln -sf "/run/user/$(id -u)/.flatpak/md.obsidian.Obsidian/xdg-run/.obsidian-cli.sock" \
         "/run/user/$(id -u)/.obsidian-cli.sock" 2>/dev/null
```

- To activate it **now** without logging out, run that same `ln -sf` line once in a **host** shell — **never from an in-sandbox terminal** (the Any AI CLI panel), where it would destroy the live socket (see the two-context warning below).
- The wiki agent's **startup check self-heals this symlink — but ONLY on the host** (`$FLATPAK_ID` unset); see the two-context warning below. It's belt-and-suspenders with the `~/.profile` line for a host terminal.
- **Snap** uses a different run-dir path — adjust the source path accordingly.
- A **native** (non-Flatpak/Snap) Obsidian needs **none** of this: its socket lands at the standard `$XDG_RUNTIME_DIR` path, so the CLI just works. This is the simplest path if you don't need the sandbox. Full rationale for the sandbox quirk: [[HISTORY.explored-and-retired]].

> **⚠ Two execution contexts — the bridge is a HOST-ONLY repair.** The command above is written for an agent in a **host** terminal, where `/run/user/$UID/.obsidian-cli.sock` is a *side path* and the symlink is harmless. An agent running **inside** the Obsidian Flatpak sandbox (e.g. launched from the "Any AI CLI" plugin's terminal panel) sees a different `/run/user/$UID` — there that path **is Obsidian's own live socket**, so `ln -sf -f` **destroys it** and leaves a self-referential dead link, breaking the CLI for everyone until Obsidian is restarted (and re-breaking it on the next probe). **Never run the bridge `ln -sf` from inside the sandbox.** The agent's startup check (`AGENTS.md` step 2) branches on `$FLATPAK_ID` for exactly this reason: in-sandbox it waits, retries, and *reports* — it never mutates `/run`. Safety invariant: *write to the socket path only if it is not a live socket; `rm` only a dead symlink; never bridge from inside the sandbox.*
>
> **Path caveat:** the hard-coded `…/.flatpak/md.obsidian.Obsidian/xdg-run/…` source assumes a single, named instance dir. Some Flatpak versions instead use **numeric** instance dirs (`/run/user/$UID/.flatpak/<numeric-instance>/…`). If the bridge can't find the socket, locate it with `find /run/user/$(id -u)/.flatpak -name .obsidian-cli.sock -type s 2>/dev/null` and point the symlink at whatever that returns.

> **⚠ Web Clipper / `obsidian://` links silently do nothing? Check for orphaned Obsidian instances.** Obsidian is single-instance: an `obsidian://` deep link (how the Web Clipper saves) must hand off to *the one* running process. If a stuck, windowless Obsidian instance lingers (it can survive GUI "Quit" and even full restarts — confirmed in the field), the handoff fails with *"Unable to connect to main process"* and the clip is dropped — and it stays broken until the orphan is gone. Diagnose and clear it from a **host** terminal:
> ```bash
> flatpak ps | grep obsidian          # more than one instance? that's the problem
> flatpak kill md.obsidian.Obsidian   # kills the stuck instance(s); files are safe on disk
> ```
> Then relaunch **one** Obsidian. (Running an in-pane agent plugin across multiple concurrently-open vaults makes orphaned instances more likely — prefer a single vault per session if you rely on the Web Clipper.)

**For the wiki agent to use the CLI:** launch `claude` from a shell that already has `obsidian` on `PATH` (i.e. after the `~/.local/bin` PATH entry — see `~/.profile`). The agent's shells inherit **Claude's launch-time `PATH`**, so a Claude session started *before* the CLI was installed won't see `obsidian` until it's relaunched from a PATH-correct shell. (Fallback: the agent can always call the absolute path `~/.local/bin/obsidian`.)

### Defuddle
A standalone **Node** CLI for clean URL→markdown extraction — preferred over a raw fetch for cluttered web pages (strips nav/ads, saves tokens). **Prerequisite: Node.js / npm** (if `npm` is missing, install Node first).
```bash
npm install -g defuddle
defuddle parse https://example.com --md   # verify
```

---

## Optional — in-pane AI terminal (run the agent inside Obsidian)

**Not shipped. Install it yourself, per machine, if you want it.** This runs your AI coding CLI (e.g. Claude Code) in a terminal pane *inside* Obsidian, so you stop alt-tabbing between the editor and a separate terminal. It is a **curator-ergonomics** add-on — host-UX, like the `~/.claude/` statusline in [[setup.claude-code-UX]] — **not** knowledge-base machinery, so it is deliberately **kept out of the vendored plugin set** above. Why it is *not* vendored:

- **One upstream, all-or-nothing.** Every vault *and the public template* pull from a single framework upstream, so vendoring it would enable a **shell-exec, arbitrary-CLI, Obsidian-unreviewed** plugin by default for *every* downstream clone — a trust/governance posture not to impose on others.
- **Nothing useful would travel anyway.** The per-machine config (launch command, runtimes) lives in the gitignored `data.json`, and the plugin writes machine/ABI-specific PTY helpers on first run — only three static files would ship, and you'd still trust-enable + configure per vault.
- **Host-UX doesn't travel** (same rule as [[setup.claude-code-UX]] and the `~/.claude/` setup).

### Recommended plugin: **Any AI CLI**
[`blamouche/obsidian-any-ai-code`](https://github.com/blamouche/obsidian-any-ai-code) — **MIT**, desktop-only. Chosen over the alternatives (Agent Terminal, Claude Code Terminal, Termy, …) on **maturity** (actively maintained, far more adoption) and **supply chain**: it drops *readable* PTY helper scripts and uses `npm install node-pty` (Microsoft's real package, via npm) rather than fetching an author-built binary that is only hash-checked against the same author's own value. **Avoid the "bridge / IDE" plugins** (Agent MCP, Claude Code IDE, Code Workbench, …): they reintroduce the MCP / editor-bridge path this project deliberately retired ([[HISTORY.explored-and-retired]]).

### Install (per machine)
1. **Verify prerequisites** (a normal terminal): `node -v` (any current LTS — no minimum is documented) · `npm -v` · `python3 --version` (PTY fallback) · `claude --version` **and** `which claude` (note the absolute path — step 3 may need it).
2. **Install the plugin:** Settings → **Community plugins** → turn off Restricted Mode (**Turn on community plugins**) → **Browse** → search **`Any AI CLI`** → Install → Enable.
3. **Point it at your `claude`:** Settings → **Any AI CLI** → the **Claude** runtime → **Launch command**. Claude is a preset (`claude`), but if your `claude` is **nvm-managed** or otherwise off Obsidian's process PATH, set either the absolute path (e.g. `/home/<you>/.nvm/.../bin/claude`) or — more robust across nvm upgrades — `bash -lc 'claude'` (a login shell that sources your profile/nvm). This is the documented fix for `command not found: claude`.
4. **Use it:** click the **bot ribbon icon** (or command palette → *Open panel*) → **New session** → **Claude**. First start writes `pty-proxy.js` / `pty-bridge.py` into the plugin folder (expected, not an error). The CLI runs with the **vault as cwd**, and Obsidian hot-reloads the agent's edits.
   - *Degraded terminal / want native fidelity?* Optionally build the native backend: `npm install --omit=dev` inside `<vault>/.obsidian/plugins/any-ai-cli/`. Skipping it is fine — the plugin falls back (node-pty → python3 → pipe → `script`).

> **Trust note.** Any community terminal plugin has shell-exec + filesystem access. On an encrypted (Tier-1/2) vault especially, vet it before enabling. (A fuller evaluation with the rejected alternatives lives in the framework's dev notes, `_dev/DESIGN.obsidian-ai-terminal-plugins.md` — present in the dev repo, not in a vault clone.)

---

## Attachments — handled directly (no Obsidian command)

Web clips often carry **remote** images. During ingest the agent **localizes them itself** — fetch → save into `2_using_timeline/YYYY/MM/assets/` → rewrite links to `![[local]]` — via the localizer in `1_agentic_config/scripts/`. Headless, deterministic, needs no Obsidian running. This deliberately replaces the old MCP "Download attachments" command, which could only run through an interactive GUI modal. Full rationale: [[HISTORY.explored-and-retired]].

---

## Web Clipper Routing (multi-vault)

The Obsidian Web Clipper deposits clips into **whichever vault window is currently focused**. With several vaults open, route a clip to the correct wiki simply by focusing that Obsidian window before clipping — no configuration needed.

---

## Preserving a known-good Obsidian version

Obsidian is open-*data* but not open-*source*, and this KB depends on it. To keep a runnable copy of your exact version in case downloads ever vanish, see **[[guide.archive-obsidian]]** (archives the Flatpak bundle + native `.deb`/`.AppImage` into a dated folder under `~/my/installs/`).
