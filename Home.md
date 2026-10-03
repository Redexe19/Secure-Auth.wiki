<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SecureAuth Wiki</h1>
<p>Welcome to the SecureAuth wiki — the complete documentation for <strong>SecureAuth</strong>, the
server-side authentication mod for offline-mode <strong>Minecraft 26.2</strong> (Fabric) servers.</p>
<ul>
<li><strong>What it is</strong>: authentication enforced as a <em>server-side state machine</em> — unauthenticated
players are physically isolated in a sealed bedrock cell inside a dedicated void dimension
until they log in.</li>
<li><strong>For whom</strong>: offline-mode servers (<code>online-mode=false</code>) where Mojang/Microsoft
authentication is unavailable — LAN parties, isolated networks, offline events.</li>
<li><strong>Client requirements</strong>: <strong>none.</strong> Players join with completely unmodified vanilla
clients. No client mod, no custom packets, no resource packs.</li>
<li><strong>Other Minecraft versions</strong>: ports for 1.21 through 26.3 are published separately as
1.0.0 builds. This wiki documents the current 26.2 release (<strong>1.0.1-26.2</strong>); where the
ports behave differently, the difference is called out (notably the
<a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#session-resume-quick-re-login">session-resume default</a>).</li>
</ul>
<blockquote>
<p><strong>Quick links</strong>: <a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#getting-started">Getting started</a> · <a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#commands-reference">Commands</a> ·
<a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#configuration-reference">Configuration</a> · <a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#the-pre-auth-sandbox">The sandbox</a> ·
<a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#troubleshooting">Troubleshooting</a> · <a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#frequently-asked-questions">FAQ</a> ·
<a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#for-developers">For developers</a></p>
</blockquote>
<hr>
<h2>Table of contents</h2>
<ol>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#getting-started">Getting started</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#how-authentication-works">How authentication works</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#the-auth-dimension">The auth dimension</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#the-pre-auth-sandbox">The pre-auth sandbox</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#release-guarantees--nobody-stays-behind">Release guarantees — nobody stays behind</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#commands-reference">Commands reference</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#permissions">Permissions</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#configuration-reference">Configuration reference</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#session-resume-quick-re-login">Session resume (quick re-login)</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#password-security">Password security</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#brute-force-protection">Brute-force protection</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#security-log-and-events">Security log and events</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#database-schema">Database schema</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#the-chest-panels">The chest panels</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#localization">Localization</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#for-developers">For developers</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#frequently-asked-questions">Frequently asked questions</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#version-history">Version history</a></li>
</ol>
<hr>
<h2>Getting started</h2>
<h3>Requirements</h3>

Component | Version
-- | --
Minecraft server | 26.2
Fabric Loader | 0.19.5 or newer
Fabric API | any recent 26.2 build (developed against 0.160.0+26.2)
Java | 25
server.properties | online-mode=false


<hr>
<h2>Version history</h2>
<ul>
<li><strong>1.0.1-26.2</strong> — security-hardening update; drop-in over 1.0.0 (schema, config format,
command names and the auth dimension ID unchanged).
<ul>
<li><strong>Session resume now defaults to disabled</strong> for new configs (existing values are
preserved; startup logs a warning while resume is enabled).</li>
<li>Chest panel shows a password-safety tip (unique password; commands may remain in
chat history) in English, 简体中文, 日本語 and Русский.</li>
<li>Password hash and salt byte arrays are defensive copies; temporary password
character arrays are cleared after hashing.</li>
<li>Chest-click throttling uses a monotonic clock.</li>
<li>Fixed a rate-limiter cleanup race that could briefly reset an IP's allowance.</li>
<li>The same changes were applied to the 26.1, 26.1.1, 26.1.2 and 26.3 ports.</li>
</ul>
</li>
<li><strong>1.0.0</strong> — first stable public release: dimension quarantine with sealed bedrock cell,
pure void (fresh seed + wipe every boot), total sensory lockdown (blindness,
adventure, 2 Hz re-sync, damage immunity), symmetric release with tab/scoreboard/map
restore, release watchdog + trusted-rejoin rescue + ability reconciliation,
self-healing SQLite store, Argon2id + four brute-force layers, 12 h session resume,
chest panels for players and admins, four complete localizations, 22 security events.</li>
<li><em>Pre-release/Alpha testing development builds (never published): 1.1.x — message/sandbox repair and
the switch to server-side session resume; 1.2.0 — void sandbox + action bar + 12 h
sessions; 1.2.1 — pure-void guarantees (biome, birth guard, purifier); 1.2.2 — sensory
lockdown + fresh dimension per boot; 1.2.3 — clean release (tab list, save residue
self-heal, scoreboard/map re-send); 1.2.4 — bedrock cell, release watchdog, no-damage
sandbox, self-healing store.</em></li>
</ul>
<hr>
<p><em>SecureAuth is MIT-licensed. See <a href="https://claude.ai/chat/LICENSE">LICENSE</a> and the
<a href="https://claude.ai/README.md">README</a> for the security disclaimer — you are responsible for your
server's security posture.</em></p></body></html><!--EndFragment-->
</body>
</html># SecureAuth Wiki

Welcome to the SecureAuth wiki — the complete documentation for **SecureAuth**, the
server-side authentication mod for offline-mode **Minecraft 26.2** (Fabric) servers.

- **What it is**: authentication enforced as a *server-side state machine* — unauthenticated
  players are physically isolated in a sealed bedrock cell inside a dedicated void dimension
  until they log in.
- **For whom**: offline-mode servers (`online-mode=false`) where Mojang/Microsoft
  authentication is unavailable — LAN parties, isolated networks, offline events.
- **Client requirements**: **none.** Players join with completely unmodified vanilla
  clients. No client mod, no custom packets, no resource packs.
- **Other Minecraft versions**: ports for 1.21 through 26.3 are published separately as
  1.0.0 builds. This wiki documents the current 26.2 release (**1.0.1-26.2**); where the
  ports behave differently, the difference is called out (notably the
  [[session-resume default](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#session-resume-quick-re-login)](#session-resume-quick-re-login)).

> **Quick links**: [[Getting started](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#getting-started)](#getting-started) · [[Commands](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#commands-reference)](#commands-reference) ·
> [[Configuration](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#configuration-reference)](#configuration-reference) · [[The sandbox](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#the-pre-auth-sandbox)](#the-pre-auth-sandbox) ·
> [[Troubleshooting](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#troubleshooting)](#troubleshooting) · [[FAQ](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#frequently-asked-questions)](#frequently-asked-questions) ·
> [[For developers](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#for-developers)](#for-developers)

---

## Table of contents

1. [[Getting started](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#getting-started)](#getting-started)
2. [[How authentication works](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#how-authentication-works)](#how-authentication-works)
3. [[The auth dimension](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#the-auth-dimension)](#the-auth-dimension)
4. [[The pre-auth sandbox](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#the-pre-auth-sandbox)](#the-pre-auth-sandbox)
5. [[Release guarantees — nobody stays behind](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#release-guarantees--nobody-stays-behind)](#release-guarantees--nobody-stays-behind)
6. [[Commands reference](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#commands-reference)](#commands-reference)
7. [[Permissions](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#permissions)](#permissions)
8. [[Configuration reference](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#configuration-reference)](#configuration-reference)
9. [[Session resume (quick re-login)](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#session-resume-quick-re-login)](#session-resume-quick-re-login)
10. [[Password security](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#password-security)](#password-security)
11. [[Brute-force protection](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#brute-force-protection)](#brute-force-protection)
12. [[Security log and events](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#security-log-and-events)](#security-log-and-events)
13. [[Database schema](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#database-schema)](#database-schema)
14. [[The chest panels](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#the-chest-panels)](#the-chest-panels)
15. [[Localization](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#localization)](#localization)
16. [[For developers](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#for-developers)](#for-developers)
17. [[Frequently asked questions](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#frequently-asked-questions)](#frequently-asked-questions)
18. [[Troubleshooting](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#troubleshooting)](#troubleshooting)
19. [[Version history](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#version-history)](#version-history)

---

## Getting started

### Requirements

| Component | Version |
|---|---|
| Minecraft server | 26.2 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | any recent 26.2 build (developed against 0.160.0+26.2) |
| Java | 25 |
| `server.properties` | `online-mode=false` |

### Install in four steps

1. **Set offline mode** — `online-mode=false` in `server.properties`. (The mod also runs on
   online-mode servers, but there it only adds friction — see the
   [[FAQ](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#can-i-use-secureauth-on-an-online-mode-server)](#can-i-use-secureauth-on-an-online-mode-server).)
2. **Drop the jar** — put `secureauth-<version>.jar` into the server's `mods/` folder.
3. **Start once** — the mod generates its files:
   - `config/secureauth/config.yml` — fully commented configuration (every key has a
     safe default; you can run with zero edits),
   - `config/secureauth/secureauth.db` — the SQLite account database.
4. **Review the config** (optional) — then restart, or use `/auth reload` for
   non-structural values.

### Upgrading from 1.0.0

Replace the jar and restart. The SQLite schema, config format, command names and the
auth dimension ID are unchanged. **Your existing `sessionPersistSeconds` value is kept**,
so a server that was running the 1.0.0 default (12 hours) keeps session resume enabled
until you change it — the startup log prints a warning while it is on. To turn it off,
set `authentication.sessionPersistSeconds: 0` and run `/auth reload`. See
[[Session resume](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#session-resume-quick-re-login)](#session-resume-quick-re-login).

### Your first five minutes as an admin

- Join with any account → you are quarantined in the bedrock cell with a chat prompt and
  a chest panel.
- `/register MyPass123 MyPass123` → account created, you are logged in and teleported
  back to where you joined.
- `/logout` → back into the sandbox (this is how players "log out" deliberately).
- `/auth list` → see accounts; `/auth info <player>` → account metadata.
- Give yourself op (`/op <name>` from console) to use `/auth ...`.

The [[verification checklist](https://claude.ai/README.md#verification-checklist)](../README.md#verification-checklist) in the README is a
complete 31-point acceptance test you can run against a deployment.

---

## How authentication works

### The problem with classic login plugins

On an offline-mode server, anyone who knows a player's name can connect as that player.
Classic chat-plugins answer this with `/login <password>` — but until the moment the
password is accepted, the connection is **already fully loaded into the world**: the
server has streamed chunks, entities, tile entities, the tab list, the scoreboard and the
full command tree to a connection that has proven nothing. A modified client can walk,
x-ray, dump the command surface, read chat and enumerate players during that window.

### SecureAuth's answer: a state machine the server owns

```
UNREGISTERED → REGISTERING → REGISTERED_NOT_AUTHENTICATED → AUTHENTICATED
                                     │
                                     └─ too many failures ──► LOCKED
```

The state lives in a per-connection `AuthSession` **on the server**. The client is never
asked — and never allowed — to report its own authentication state. Everything the
connection can see or do is derived from that state, and every guard **fails closed**: a
missing session, a disabled mod, a locked account or an unavailable database always
counts as "not authenticated".

Full lifecycle:

```
player joins ──► per-IP join limiter (over limit ⇒ disconnect)
            ──► session created; account looked up (store down ⇒ quarantined, fail closed)
            ──► session-resume match? (only if resume is enabled: same UUID + name + IP
            │       inside the window)
            │       └─ yes ⇒ AUTHENTICATED immediately, no quarantine (SESSION_RESUMED)
            └─ no  ⇒ quarantined into the auth dimension (snapshot taken first)
                        │  movement leashed · adventure · blindness · damage immune
                        │  interaction/chat/commands blocked · info filtered
                        │  action-bar countdown ⇒ AUTH_TIMEOUT kick
                        ▼
            /login <password> (or /register)
                        │  cooldown → IP limit → lockout → constant-time verify
                        ▼
            AUTHENTICATED ──► snapshot restored (dimension, position, rotation, game type)
                             info isolation lifted (tab list, scoreboard, maps, commands)
                             release watchdog + ability reconciliation watching
                             disconnect ⇒ optional resume window (off by default)
```

### Why "server-side only" matters

Every player-visible feature (chat messages, the chest panels, the action-bar countdown)
is built from ordinary vanilla packets, resolved server-side. A modified client can:

- ignore the panel, macro-click it or render it wrong — the state machine does not care;
- spam hostile packets (movement, block breaks, container clicks) — they are rejected
  server-side;
- try to read what it is not supposed to see — the packets were simply never sent.

What no server can remove are **client-side overlays** like the F3 debug screen. The mod's
answer there is to make them useless: blindness hides the world, the void has no
information to show, and the sandbox leaks nothing worth reading.

---

## The auth dimension

`secureauth:auth` is a dedicated dimension shipped as datapack JSON inside the jar.

| Property | Value | Why |
|---|---|---|
| Generator | flat, **all air**, `features: false` | pure void — nothing generates, ever |
| Biome | custom `secureauth:auth_void` (exact `the_void` format, **all spawner lists empty**, no features) | immune to future vanilla changes to `the_void` |
| Dimension type | overworld-style (blue sky, day cycle) | a pleasant, boring waiting room |
| Terrain | nothing but the mod-placed bedrock cell | nothing to observe, mine or hide in |
| Seed | re-randomised **every boot** (crypto-random, never the overworld seed) | uncorrelated with the real world |
| Persistence | chunk files wiped on **every restart** | no state accumulation, no lag creep |
| Entities | non-player entities **refused at birth** (mixin guard) + swept every second | nothing to fight, no phantoms, no patrols |
| Damage | **all damage cancelled** inside the dimension | the sandbox is a waiting room, not a hazard |

### The holding cell

Players wait inside a **sealed bedrock box**:

- floor: `worldProtection.platformBlock` (bedrock by default) at `platformY` (200 by
  default — high in the sky, nothing below is observable),
- interior: `platformRadius` half-extent (3 ⇒ 7×7) with 3 blocks of head room —
  jump freely, **no suffocation**,
- walls + ceiling: bedrock one ring out.

The worst possible outcome of *any* failure (even a release teleport that keeps failing
under extreme lag) is "a player waits inside a sealed cell". They cannot fall off, cannot
fall out, cannot be hurt, cannot dig through — and the watchdogs are busy bringing them
home the whole time (see below).

### Void purity is self-healing

Three independent layers keep the dimension clean:

1. **Datapack generation** is provably pure (flat air, no features, empty spawners).
2. **Entity birth guard** — a mixin on `ServerLevel.addFreshEntity` refuses every
   non-player entity in the dimension.
3. **Block purifier** — once per second, a budgeted sweep removes any block that is not
   part of the cell from every loaded chunk (also repairs water/lava/legacy leftovers).

Plus the per-boot wipe + re-seed. If you ever see junk in the dimension, it is either
legacy saved chunks (auto-wiped on the next restart) or an *external* datapack overriding
the mod's dimension JSON — run `/datapack list` and disable anything that defines
`secureauth:auth`.

---

## The pre-auth sandbox

While a player is in any state other than `AUTHENTICATED`:

### What they cannot do

| Area | Enforcement |
|---|---|
| Be in the real world | Teleported into the auth dimension (or frozen in place in `freeze_in_place` fallback mode) |
| Move freely | Move packets cancelled server-side; 1.5-block leash; **2 Hz authoritative position re-sync** snaps client-side prediction home |
| Escape the dimension | Dimension-escape guard re-quarantines instantly |
| Break / place / use blocks | Adventure mode (the vanilla client itself refuses) + Fabric interaction events |
| Attack / interact with entities | Interaction events cancelled |
| Use items / drop / swap | Item-drop packets blocked |
| Pick up items | Pickup mixin blocks `playerTouch` |
| Open containers / click inventories | Container-click packets blocked |
| Chat | `ALLOW_CHAT_MESSAGE` denies everything |
| Run commands | Pre-execution command gate allows only the six SecureAuth roots |
| Take damage | All damage inside the sandbox is cancelled |
| See the world | Infinite ambient **blindness** (thick fog) |
| Be seen / see others | Tab-list entries of other players filtered; chat broadcasts, map data and the real command tree never sent |
| Stay forever | Action-bar countdown → timeout disconnect |

### What they can do

- look around (blind), jump in the cell, open chat;
- type `/register`, `/login` (and `/auth` roots for admins);
- use the chest panel's guidance (the panel is informational; the credential channel is
  the chat command).

### The information-isolation layer

An unauthenticated client never receives: other players' tab-list entries, system/player
chat broadcasts, map data packets, the real command tree (they get a minimal
auth-only tree — also a reconnaissance countermeasure), and optionally scoreboard
updates and other mods' custom payloads. SecureAuth's own messages travel through a
thread-local **bypass** so the outgoing filter can never eat them — all still ordinary
vanilla packets, which is why unmodified clients work.

---

## Release guarantees — nobody stays behind

Authentication is only *done* when the player is physically back in the real world with
**every** restriction lifted. Under extreme lag (or entity-recreation races — a
cross-dimension transfer can silently *replace* the `ServerPlayer` entity, leaving a
naive one-shot restore acting on a ghost) four mechanisms guarantee it:

1. **Teleport repair** — before every player teleport the mod clears the stale
   half-finished-transfer flag that makes `ServerPlayer.teleport()` silently no-op, and
   the session re-binds itself to the live entity every tick.
2. **Release watchdog** (5 s default, re-checked every second) — any authenticated player
   still *inside* the dimension is auto-rescued to their snapshot (or respawn anchor),
   with a chat notice and a `release_watchdog_rescued` security event. Repeats until the
   transfer sticks.
3. **Trusted-rejoin rescue** — a same-IP session-resume join whose save data still points
   into the auth dimension (they disconnected while a release was pending) is moved out
   immediately, before they can fall anywhere; fall distance is reset. (Only relevant
   when session resume is enabled.)
4. **Ability reconciliation** — the mirror image: an authenticated player *outside* the
   dimension still carrying sandbox restrictions (adventure game type, the mod's
   blindness signature, the invulnerable+no-gravity pair) — exactly what a restore that
   missed the live entity looks like ("the tab came back but I can't break blocks") — is
   repaired within one second, logged as `restricted_outside_sandbox; abilities_restored`.
   The game-type truth is the snapshot, or for a resumed session the auth-time game type
   the resume record remembered (corroborated by the residue signature, so operator
   changes are never fought). The check is **one-shot per quarantine**, so later operator
   game-mode/effect changes are never fought.

Symmetry also holds on the way *out*: the disconnect repair re-homes an unauthenticated
player's save data to the real world before it is written (no auth-dimension spawn, no
fall damage on rejoin), and any sandbox flag residue in old saves is detected and
self-healed at the next login.

---

## Commands reference

### Player commands

| Command | State | Effect |
|---|---|---|
| `/register <password> <confirm>` | unregistered | Creates the account (policy-checked, Argon2id-hashed) and by default logs in immediately |
| `/login <password>` | any unauthenticated | Verifies the password, performs the full release |
| `/logout` | authenticated | Ends the session: back into the sandbox, fresh snapshot, resume window invalidated |
| `/changepassword <old> <new> <confirm>` | authenticated | Changes the password (old required, policy-checked, drops the resume window) |
| `/unregister <password>` | authenticated | Deletes the account, returns to the register prompt |
| `/authpanel` | any with a session | Re-opens the chest panel (note: blocked by the pre-auth command gate — the panel auto-opens anyway) |

### Admin commands — `/auth`

Requires vanilla op level `administration.adminOpLevel` (default 2); the console always
qualifies and is exempt from panel-only actions.

| Command | Effect | Logged as |
|---|---|---|
| `/auth info <player>` | Registration date, last login, lock state, lockout end, failed attempts, hash algorithm — never salt/hash/params | — |
| `/auth reset <player> <newPassword>` | Force-sets a password (policy-checked), clears failures + lockout in a single transaction | `ADMIN_RESET` |
| `/auth unregister <player>` | Deletes the account; online target is re-sandboxed first | `ADMIN_UNREGISTER` |
| `/auth lock <player>` | Permanent lock until unlocked | `ACCOUNT_PERMANENTLY_LOCKED` |
| `/auth unlock <player>` | Lifts lock + lockout; online target re-prompted | `ACCOUNT_UNLOCKED` |
| `/auth forcelogout <player>` | Online authenticated target → sandbox; resume window invalidated | `ADMIN_FORCE_LOGOUT` |
| `/auth panel` | Opens the admin chest GUI (in-game only) | `PANEL_OPENED` + action events |
| `/auth list [page]` | Paginated accounts (10/page) with last-login | — |
| `/auth reload` | Re-reads `config.yml` into the live config | `CONFIG_ERROR` on failure |

Account lookups are case-insensitive (names are normalised to lowercase).

### Permissions

There are **no permission nodes**. The vanilla op level gates everything admin-side;
player commands need nothing. This is deliberate: one predictable gate beats a dozen
misconfigurable nodes on a security-sensitive surface.

---

## Configuration reference

File: `config/secureauth/config.yml` (generated at first start, fully commented).
`/auth reload` applies everything non-structural at runtime.

### `authentication`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Master switch; `false` = mod fully inert |
| `timeoutSeconds` | `60` | Idle limit before an unauthenticated player is kicked (min 5) |
| `autoLoginAfterRegister` | `true` | Log in immediately after registering |
| `warningIntervalSeconds` | `15` | Chat warning interval (when the action-bar timer is off) |
| `sessionPersistSeconds` | `0` (new configs) | Session-resume window. **`0` = off, which is the default for new configs since 1.0.1** (1.0.0 defaulted to `43200`, 12 h). Existing configs keep their stored value, and startup logs a warning while resume is enabled. Max 30 d |
| `sessionRequireSameIp` | `true` | Bind resume records to the disconnect IP |

### `password`

| Key | Default | Meaning |
|---|---|---|
| `algorithm` | `argon2id` | `argon2id` (recommended) or `pbkdf2` — applies to *new* hashes |
| `minimumLength` / `maximumLength` | `8` / `128` | Length-only policy |
| `argon2.memoryKiB` | `65536` | 64 MiB memory cost |
| `argon2.iterations` | `2` | Time cost |
| `argon2.parallelism` | `2` | Threads |
| `argon2.outputLength` | `32` | Hash bytes |
| `argon2.saltLength` | `16` | Salt bytes |
| `pbkdf2.*` | `210000 / 32 / 16` | PBKDF2 fallback parameters |

### `security`

| Key | Default | Meaning |
|---|---|---|
| `maxLoginAttempts` | `5` | Failed passwords before a temporary account lockout |
| `lockoutSeconds` | `60` | Lockout duration |
| `kickAfterFailures` | `10` | Failures within one connection before a kick |
| `perSessionCooldownMs` | `1000` | One attempt per second per connection |
| `ipRateLimit` | `true` | Enable the per-IP token buckets |
| `ipAuthAttemptsPerMinute` | `10` | Auth attempts per IP per minute |
| `ipJoinAttemptsPerMinute` | `20` | Joins per IP per minute |
| `permanentLockAfterRepeatedLockouts` | `false` | **Dangerous** — lets anyone permanently lock any account by brute force |
| `lockoutsForPermanentLock` | `5` | Lockouts in the window that trigger a permanent lock (if enabled) |
| `lockoutCountWindowSeconds` | `3600` | The window |

### `worldProtection` — the sandbox

| Key | Default | Meaning |
|---|---|---|
| `isolationMode` | `auth_dimension` | `auth_dimension` (recommended) or `freeze_in_place` |
| `platformBlock` | `minecraft:bedrock` | Holding-cell floor block |
| `platformRadius` | `3` | Interior half-extent (3 ⇒ 7×7 interior; 1–16) |
| `platformBox` | `true` | Bedrock walls + ceiling (hollow — no suffocation) |
| `platformY` | `200` | Cell height (1–250; the dimension spans 0–255) |
| `releaseWatchdogSeconds` | `5` | Auto-rescue window for authenticated players stuck inside (0 = off; 0–60) |
| `noDamageInSandbox` | `true` | Cancel ALL damage inside the dimension |
| `maxDriftBlocks` | `1.5` | Movement leash radius (min 1.0) |
| `movementCorrection` | `true` | Movement / escape correction at all |
| `clearAuthEntities` | `true` | Entity birth guard + sweep |
| `pureVoid` | `true` | Continuous block purifier |
| `quarantineBlindness` | `true` | Infinite blindness while quarantined |
| `resetOnRestart` | `true` | Wipe + re-seed the dimension every boot |
| `blockInteraction` | `true` | Break/use/attack gates |
| `blockChat` | `true` | Chat gate |
| `blockCommands` | `true` | Command gate |

### `worldInfo` — information isolation

| Key | Default | Meaning |
|---|---|---|
| `hideTabList` | `true` | Other players hidden from the unauthenticated viewer's tab list |
| `suppressChatBroadcasts` | `true` | Chat broadcasts dropped |
| `hideMaps` | `true` | Map data dropped |
| `minimalCommandTree` | `true` | Auth-only command tree (reconnaissance countermeasure) |
| `filterScoreboard` | `false` | Filter scoreboard packets (may desync other mods) |
| `filterCustomPayloads` | `false` | Filter other mods' payloads (may break them) |

### `ui`, `storage`, `identity`, `administration`, `logging`

| Key | Default | Meaning |
|---|---|---|
| `ui.actionBarTimer` | `true` | Countdown + hint on the action bar instead of chat spam |
| `ui.autoOpenAuthPanel` | `true` | Chest panel auto-opens on join / re-prompts |
| `ui.adminPanel` | `true` | `/auth panel` available |
| `storage.databasePath` | `config/secureauth/secureauth.db` | SQLite location (restart required) |
| `identity.strictUuidBinding` | `false` | Bind accounts to the offline UUID captured at registration |
| `administration.adminOpLevel` | `2` | Op level for `/auth` (1–4) |
| `logging.authenticationEvents` | `true` | Log auth events at all |
| `logging.logToFile` | `true` | Rotating file sink at `logs/secureauth` |
| `logging.maxFileBytes` / `maxFiles` | `5242880` / `5` | 5 MiB × 5 files |
| `logging.logToDatabase` | `true` | `security_events` table sink |

---

## Session resume (quick re-login)

> **Off by default since 1.0.1.** In 1.0.0 the default window was 12 hours, which on a
> shared IP could let someone using the same username skip the password. New configs now
> default to `sessionPersistSeconds: 0` (disabled). Existing configs keep whatever value
> they already had, and the server logs a warning at startup while resume is enabled.

When resume is enabled and a player **disconnects while authenticated**, the server
remembers UUID + normalised name + IP **in memory** for `sessionPersistSeconds`. A
re-join of the same UUID and name from the same IP inside the window is
auto-authenticated — no password, no quarantine, logged as `SESSION_RESUMED`.

- **To disable:** set `authentication.sessionPersistSeconds: 0` and run `/auth reload`.
- **To enable:** set it to the window you want in seconds (for example `3600` for one
  hour; the maximum is 30 days). Keep it as short as your players can tolerate.
- Nothing is stored client-side; nothing is written to the database — there is no token
  to leak or replay.
- Restarting the server clears every window (a restart is a natural "log everyone out").
- The window **rolls**: disconnecting while authenticated (including via a resumed
  session) re-records it; the hard limit is always *last authenticated disconnect +
  window*.
- Invalidated by `/logout`, `/changepassword`, `/unregister` and by any successful
  password login.
- **The IP check is a heuristic, not an identity.** Behind shared NAT, everyone shares
  the IP — anyone who can also take the same username can resume the session. Keep the
  window short, or leave it off, where that matters; every resume is in the security log.

---

## Password security

- **Argon2id** (Bouncy Castle, pure Java, bundled jar-in-jar): 64 MiB / 2 iterations /
  parallelism 2 / 32-byte output / 16-byte random salt per password.
- **PBKDF2-WithHmacSHA256** JDK fallback for new hashes when Argon2 is unavailable
  (210 000 iterations). Existing Argon2 hashes never downgrade — verification of an
  Argon2 hash without Argon2 *fails* (fail closed, no downgrade attack).
- Per-account stored: algorithm, format version, salt, hash and the exact derivation
  parameters — parameters are upgradeable without invalidating existing hashes.
- **Constant-time** verification (`MessageDigest.isEqual`).
- **Memory hygiene**: password hash and salt byte arrays are handled as defensive copies,
  and temporary password character arrays are cleared after hashing.
- Passwords, hashes and salts never appear in logs, `toString()` or exceptions — plus a
  defense-in-depth regex redactor on the security log.
- Passwords are typed in chat: the server never echoes or stores them, but the *client's
  own chat history* keeps what was typed (inherent to server-only mods; see the
  [[FAQ](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#can-players-type-their-password-into-the-chest-panel)](#can-players-type-their-password-into-the-chest-panel)). The chest panel shows a
  short password-safety tip for exactly this reason (see [[The chest panels](https://claude.ai/chat/6df21ade-8917-4790-bf51-8fd842615a69#the-chest-panels)](#the-chest-panels)).

---

## Brute-force protection

Four independent layers:

1. **Per-connection cooldown** — one attempt per second (`perSessionCooldownMs`).
2. **Per-IP token buckets** — 10 auth attempts and 20 joins per IP per minute. Bucket
   cleanup is race-safe: a cleanup pass can no longer briefly reset an IP's allowance
   (fixed in 1.0.1).
3. **Per-account temporary lockout** — 5 wrong passwords ⇒ 60 s lock.
4. **Session kick** — 10 failures in one connection ⇒ disconnect.

Lockouts are temporary *by default* so a third party cannot permanently lock someone
else's account by spamming (permanent locking is an explicit, dangerous opt-in or an
admin action). Failed attempts against non-existent names return the same error style as
wrong passwords (**anti-enumeration**), and every attempt is journaled with the source IP
in `login_attempts`.

---

## Security log and events

Two sinks: rotating text files (`logs/secureauth/*.log`) and the `security_events`
database table. Every entry: event type, actor, target, IP, scrubbed details. 22 event
types — see the [[README events table](https://claude.ai/README.md#security-events-22)](../README.md#security-events-22) for the full list.

Events worth knowing as an admin:

| Event | When you see it |
|---|---|
| `PLAYER_QUARANTINED` (details `mode=…`) | Every join without a resume match |
| `AUTH_STATE_RESTORED` | Every successful release |
| `SESSION_RESUMED` | Every auto-login rejoin (only when resume is enabled) |
| `SANDBOX_ESCAPE_CORRECTED` | Movement/escape corrections **and** watchdog rescues (`release_watchdog_rescued`), ability repairs (`restricted_outside_sandbox`), void purifier reports, save residue self-heals |
| `LOGIN_FAILURE` (with IP) | Every wrong password / unknown name |
| `DATABASE_UNAVAILABLE` | Store failures — with the exact SQLite root cause |
| `AUTH_TIMEOUT` | Idle kicks |

---

## Database schema

SQLite at `config/secureauth/secureauth.db` — WAL journaling, `synchronous=NORMAL`,
foreign keys on, 5 s busy timeout, all writes transactional with a close/reopen/retry-once
self-heal and a 30 s health probe.

```sql
accounts          (id, username_norm UNIQUE, username_display, uuid_offline,
                   algorithm, hash_version, salt, hash, hash_params,
                   created_at, last_login, failed_attempts, lockout_until, locked)
login_attempts    (id, account_id, username, ip, success, reason, timestamp)   -- audit journal
security_events   (id, event_type, actor, target, ip, details, timestamp)      -- audit log
schema_migrations (version, applied_at)
```

No sessions table — session resume is in-memory by design. The schema is unchanged
between 1.0.0 and 1.0.1.

---

## The chest panels

SecureAuth's GUIs are server-built chest menus (`MenuType.GENERIC_9x3` / `9x6`) — the
"economy shop plugin" pattern. Unmodified clients render them as ordinary chests.

**Player panel** (auto-opens on join / re-prompts): your head with live account state and
attempts-left, a "Log in" book and a "Create account" writable book whose *lore is the
guidance* (the exact command syntax), a lockout barrier with countdown, and a deadline
clock. It also carries a **password-safety tip**: use a unique password, and be aware that
commands may remain in chat history. The tip is shown in English, 简体中文, 日本語 and
Русский. The panel refreshes live on every state change and closes itself on success.
Passwords are **never** typed into the grid — items are visible and grid clicks are
blocked pre-auth anyway; the panel is the status/guidance surface, chat is the credential
channel.

**Admin panel** (`/auth panel`): live summary, online player heads with state/attempts/IP
lore (paginated), and a per-player detail page with Lock / Unlock / Force logout / Reset
password (prints the command syntax — a secret can't be typed into a grid). Every action
routes through the same code paths as the chat commands and logs the same events with
`details=panel`.

Safety properties of the base class: clicks are intercepted and never forwarded (items
can never be picked up, moved or smuggled), menus are viewer-bound, click-spam is
rate-limited (1 click / 100 ms, measured on a monotonic clock so system clock changes
cannot affect it; abuse logged as `INVALID_AUTH_PACKET`).

---

## Localization

Four complete catalogs ship in `assets/secureauth/lang/`: `en_us` (reference), `zh_cn`,
`ja_jp`, `ru_ru` — full key parity. The mod resolves every message **server-side** into
literal text (vanilla clients have no `auth.*` translations), per the player's client
language. To add a language: copy `en_us.json` to `<code>.json`, translate values, keep
`%s` placeholders and `§` color codes intact. No code changes needed.

---

## For developers

### Building

Standard Fabric Gradle project (Loom 1.17.20, Gradle 9.5.1 wrapper, JDK 25):

```console
$ git clone <repo> secureauth && cd secureauth
$ ./gradlew build        # → build/libs/secureauth-<version>.jar (+ sources jar)
$ ./gradlew test         # JUnit 5 suite
$ ./gradlew genSources   # decompiled Minecraft sources for IDE browsing
$ ./gradlew runServer    # dev server with the mod loaded
```

Minecraft 26.x is unobfuscated (official Mojang names — no mappings block). Three
pure-Java libraries are bundled jar-in-jar (`include(...)`) and fetched from Maven
Central: Bouncy Castle `bcprov-jdk18on` (Argon2id), SnakeYAML (config), `sqlite-jdbc`
(storage).

### Project layout

35 Java files, one source set (`src/main/java`), `environment: "server"`, seven server
mixins:

```
net.secureauth            SecureAuth (entrypoint: wiring + Fabric events)
├── auth/                 AuthManager, AuthSession, AuthState,
│                         LoginService, RegistrationService, PasswordService,
│                         PasswordPolicy, SessionResumeService
├── account/              AccountDatabase (self-healing SQLite),
│                         AccountRepository, Account, StoreException
├── security/             SecurityLogger, SecurityEvent (22), Redactor,
│                         RateLimiter, LoginAttemptTracker
├── world/                AuthWorldManager (quarantine/restore/cell/purifier/
│                         watchdogs), OriginalLocation (snapshot)
├── network/              PacketFilterService (info isolation + release resync),
│                         PacketBypass
├── ui/                   ChestGui, AuthPanel, AdminPanel
├── command/              AuthCommands
├── lang/                 Lang (server-side resolver)
├── mixin/                ServerCommonPacketListenerImpl (packet filter),
│                         ServerGamePacketListenerImpl (movement/action/container),
│                         Commands (command gate), ItemEntity (pickup),
│                         ServerLevel (entity birth guard),
│                         MinecraftServer (per-boot re-seed),
│                         Entity (stale-removal-flag repair)
└── config/               AuthConfig (typed YAML, clamped, self-writing)
```

### Design invariants (read before hacking)

- **Fail closed everywhere** — internal errors must never open the sandbox.
- **No custom packets** — compatibility with unmodified clients is a core contract.
- **The snapshot is the truth** — `OriginalLocation` is captured *before* quarantine and
  is the only source for restores (respawn fallbacks never trust sandbox-era state).
- **One-shot reconciliations** — safety nets that repair state must not fight later
  operator changes; they fire once per quarantine.
- **Vanilla packets only for UX** — panels are chest menus, messages are literal chat
  components, everything resolved server-side.
- CONTRACTS.md in the repository root documents the full set of behavioural contracts
  (isolation, release, nobody-stays-behind, etc.) — treat it as executable
  documentation.

---

## Frequently asked questions

### Can I use SecureAuth on an online-mode server?

You can, but it adds friction without adding security — Mojang/Microsoft already
authenticate everyone. Prefer leaving it off.

### Does SecureAuth make offline mode as safe as online mode?

No — and no server-side mod can. There is no Mojang identity, session server or name
ownership behind offline mode. SecureAuth is a well-hardened lock on a door that online
mode doesn't need: raise the bar, don't pretend it's the same door. If you can run
online mode, do that.

### Can players type their password into the chest panel?

No. A chest grid cannot hold a secret (items are visible; grid clicks are blocked
pre-auth). The panel carries guidance only; the credential channel is the chat command.
Note that anything typed in chat lands in the *client's own* chat history — use unique
passwords, clear history when sharing machines. The panel's password-safety tip says the
same thing to players.

### A player says they logged in but can't break blocks. What happened?

Old versions could leave the sandbox's adventure mode stuck on a player when the
login-time restore missed the live entity (a cross-dimension teleport can replace the
`ServerPlayer`). The ability reconciliation now repairs that within a second
(`restricted_outside_sandbox; abilities_restored` in the security log). If you still see
it: check `/data get entity <player> playerGameType` — an operator may have set the
player to adventure legitimately; the reconciliation never fights operator changes.

### Why do I get a fresh empty dimension every restart?

`worldProtection.resetOnRestart: true` — every boot wipes the dimension's chunk files and
re-seeds it with a new random seed. Nothing of value can exist there, state can never
accumulate, and unauthenticated traffic can never grow saved state.

### Why is session resume disabled by default?

Because the IP check is not an identity. On a shared IP (household, campus, CGNAT), anyone
who can also use your username could rejoin inside the window without the password. Since
1.0.1 new configs ship with resume off. If your players are on trusted, separate
connections and you want the convenience, set `authentication.sessionPersistSeconds` to a
short window and run `/auth reload`.

### Session resume: my friend got auto-logged-in as me!

Resume is enabled on your server (it is on in 1.0.0 configs and in any config where you
or an older default set it), and they joined from the same IP (household/campus/CGNAT)
with your username inside your resume window. Set `sessionPersistSeconds: 0` to turn it
off, or keep the window short, keep `sessionRequireSameIp: true`, and use `/logout` when
handing over a machine.

### Where do I see brute-force attempts?

`logs/secureauth/` and the `login_attempts` / `security_events` tables. Filter
`LOGIN_FAILURE` by IP.

### Can I migrate from AuthMe / LoginSecurity?

Not supported (every legacy hash format would need re-implementing). Have players
re-register once; `/auth reset` can pre-provision accounts if you accept handing out
initial passwords.

### Will quarantined players lag my server?

No. The dimension is pure void (empty chunks are nearly free), the purifier costs nothing
once clean, and the per-boot wipe prevents state accumulation.

### How do I completely disable it?

`authentication.enabled: false` (restart) — the mod becomes fully inert, no events, no
mixin enforcement.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Players fall into the void / "auth dimension missing" | Dimension datapack stripped (world import, datapack removal) | Mod falls back to `freeze_in_place` (fail closed). Keep the jar present / restore `data/secureauth/`; restart |
| Water/mobs/terrain in the auth dimension | Legacy saved chunks, or an external datapack overriding `secureauth:auth` | Auto-wiped on next restart; run `/datapack list` and disable conflicting packs |
| "Authentication service is unavailable" (persisting) | Store failure — but the store now self-heals and logs its root cause | Check `DATABASE_UNAVAILABLE` in `logs/secureauth/` for the SQLite reason (disk full, locked file, permissions) |
| Startup log warns that session resume is enabled | Your config still has a non-zero `sessionPersistSeconds` (the 1.0.0 default was 12 h and existing values are preserved on upgrade) | Set `authentication.sessionPersistSeconds: 0` and `/auth reload`, or accept the warning if you want resume |
| Player stuck without block interaction outside the sandbox | Residual sandbox state — auto-repaired within 1 s by the ability reconciliation | Verify `restricted_outside_sandbox` in the log; if genuinely adventure, an operator set it |
| Player stuck INSIDE the dimension after login | Lag ate the release teleport — auto-rescued within 5 s by the watchdog | Verify `release_watchdog_rescued` in the log; if persistent, file an issue with the log |
| Tab list empty after login | Fixed — the release re-sends vanilla's own join packet including the `listed` bit | If you see it, file an issue (indicates a regression) |
| "SQLite locked" errors | Two servers on one file, or an external tool holding a transaction | One server per database; stop the server before backing up |
| Argon2 unavailable warning | Bouncy Castle stripped from the jar / classpath conflict | Keep the bundled jar-in-jar intact; PBKDF2 covers *new* accounts |
| `/auth reload` didn't change the rate limit / DB path | Structural values are startup-captured | Restart the server |
| Panel won't re-open pre-auth | The command gate also covers `/authpanel` (known rough edge) | The panel auto-opens on every prompt; the lore and chat carry the syntax — `/login` works from chat alone |

---

## Version history

- **1.0.1-26.2** — security-hardening update; drop-in over 1.0.0 (schema, config format,
  command names and the auth dimension ID unchanged).
  - **Session resume now defaults to disabled** for new configs (existing values are
    preserved; startup logs a warning while resume is enabled).
  - Chest panel shows a password-safety tip (unique password; commands may remain in
    chat history) in English, 简体中文, 日本語 and Русский.
  - Password hash and salt byte arrays are defensive copies; temporary password
    character arrays are cleared after hashing.
  - Chest-click throttling uses a monotonic clock.
  - Fixed a rate-limiter cleanup race that could briefly reset an IP's allowance.
  - The same changes were applied to the 26.1, 26.1.1, 26.1.2 and 26.3 ports.
- **1.0.0** — first stable public release: dimension quarantine with sealed bedrock cell,
  pure void (fresh seed + wipe every boot), total sensory lockdown (blindness,
  adventure, 2 Hz re-sync, damage immunity), symmetric release with tab/scoreboard/map
  restore, release watchdog + trusted-rejoin rescue + ability reconciliation,
  self-healing SQLite store, Argon2id + four brute-force layers, 12 h session resume,
  chest panels for players and admins, four complete localizations, 22 security events.
- *Pre-release/Alpha testing development builds (never published): 1.1.x — message/sandbox repair and
  the switch to server-side session resume; 1.2.0 — void sandbox + action bar + 12 h
  sessions; 1.2.1 — pure-void guarantees (biome, birth guard, purifier); 1.2.2 — sensory
  lockdown + fresh dimension per boot; 1.2.3 — clean release (tab list, save residue
  self-heal, scoreboard/map re-send); 1.2.4 — bedrock cell, release watchdog, no-damage
  sandbox, self-healing store.*

---

*SecureAuth is MIT-licensed. See [[LICENSE](https://claude.ai/chat/LICENSE)](LICENSE) and the
[[README](https://claude.ai/README.md)](../README.md) for the security disclaimer — you are responsible for your
server's security posture.*