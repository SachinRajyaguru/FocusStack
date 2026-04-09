# Warning

This software modifies system-level network configurations
including PF firewall and /etc/hosts.

Misconfiguration can result in complete loss of internet access.

Use at your own risk.

# FocusStack

## Project Overview

FocusStack is a macOS system-level focus enforcement tool that blocks all outbound network traffic except an explicit allowlist.
It is designed for developers and knowledge workers who need enforced, non-trivial focus sessions.
It works by applying PF firewall rules and modifying `/etc/hosts`, controlled by a root LaunchDaemon and user CLI.
The daemon enforces rules continuously and restores them if tampered with.
Result: during an active session, only explicitly allowed domains/IPs are reachable; all other traffic fails at OS level.

---

## Problem Statement

* Users bypass app-level blockers via DNS change or VPN tunneling
* Browser extensions fail outside browser scope (CLI tools, APIs still accessible)
* Hosts-based blocking alone is bypassed by custom DNS resolvers
* Existing tools lack persistence (restart removes enforcement)
* Result: >30–60 min/day lost due to weak enforcement mechanisms

---

## Goals & Non-Goals

### Goals
* Make distraction costly, not impossible
* Block all outbound traffic except allowlist IPs/domains
* Enforcement persists across system restart
* Enforcement auto-recovers if modified
* CLI-controlled timed sessions enforce blocking
* All rules applied at OS/network level (not app-level)

### Non-Goals

* Does not prevent bypass via macOS Recovery Mode
* Does not prevent root user from disabling system manually
* Does not inspect or filter application-level traffic
* Does not provide parental control or monitoring

---

## 📊 Progress

- Layer 1 — Enforcement: 0/7
- Layer 2 — Control: 0/4
- Layer 3 — Discipline: 0/3

## 🧠 Focus Stack (High-Friction Design)

### 🔒 Enforcement
- [ ] Block domains via `/etc/hosts`
- [ ] Block IP ranges via PF firewall
- [ ] Enforce allowlist-only network mode
- [ ] Auto-reapply rules if modified
- [ ] Persist via LaunchDaemon
- [ ] Require friction to disable (no instant off)

### ⚙️ Control
- [ ] Start timed focus session
- [ ] Prevent early termination
- [ ] Schedule recurring sessions
- [ ] Store and restore session state

### 🧩 Discipline
- [ ] Pomodoro cycles
- [ ] Lock enforcement during focus blocks
- [ ] Optional break-time relaxation

## Key Features (Focus Stack)

```md
- [ ] PF firewall allowlist mode
  Done when: all outbound traffic fails except explicitly allowed IPs

- [ ] Hosts file secondary blocking
  Done when: blocked domains resolve to localhost

- [ ] LaunchDaemon persistence
  Done when: enforcement remains active after reboot

- [ ] Timed focus sessions
  Done when: rules auto-enable and disable based on duration

- [ ] Pomodoro discipline mode
  Done when: 25/5 cycles enforce block + break automatically

- [ ] Watchdog integrity check
  Done when: modified rules are restored within N seconds
```

---

## Architecture Overview

```text
[ focus-cli (user) ]
        │
        ▼
[ Config File (JSON) ]
        │
        ▼
[ focus-daemon (root) ]
 ├── PFManager
 ├── HostsManager
 └── Watchdog
        │
        ▼
[ macOS Network Stack ]
```

* CLI writes session/config state
* Daemon reads config and enforces rules
* Daemon runs as root (LaunchDaemon)
* CLI runs as user
* Enforcement is OS-level (PF + hosts)
* Watchdog re-applies rules if tampered

---

## System Design Decisions

**Decision:** Use PF firewall instead of NetworkExtension

* Alternatives: NetworkExtension API
* Reason: lower overhead, system-wide enforcement
* Tradeoff: complex rule management, risk of lockout

**Decision:** Allowlist instead of blocklist

* Alternatives: block specific domains
* Reason: prevents unknown bypass vectors
* Tradeoff: requires maintaining allowed services

**Decision:** LaunchDaemon for enforcement

* Alternatives: background app / LaunchAgent
* Reason: root privileges + persistence
* Tradeoff: harder debugging, system-level risk

---

## Threat Model & Assumptions

**Attacker capabilities:**

* Admin user access
* Ability to change DNS
* Ability to use VPN
* Ability to kill user processes

**Defends against:**

* Browser/app distraction
* DNS-based bypass
* casual system-level bypass attempts

**Accepted break points:**

* Root user can disable daemon
* Recovery Mode can remove protections
* Full VPN tunneling may bypass enforcement

---

## Installation

```bash
git clone <repo>
cd FocusStack

# Build binaries
swift build -c release

# Copy daemon
sudo cp Resources/plist/daemon.plist /Library/LaunchDaemons/

# Load daemon
sudo launchctl load /Library/LaunchDaemons/daemon.plist

# Verify
sudo launchctl list | grep focus
```

---

## Usage (CLI Commands)

```bash
focus start 60
# Result: blocks all traffic except allowlist for 60 minutes

focus stop
# Result: removes enforcement rules (if allowed by policy)

focus status
# Result: prints current session state and active rules

focus schedule --from 09:00 --to 13:00
# Result: automatically enforces rules during schedule
```

Failure cases:

* If daemon not running → command fails
* If config invalid → enforcement not applied
* If PF fails → no network (fail-closed)

---

## Configuration

File: `Config/default.json`

```json
{
  "mode": "allowlist",
  "allowed_domains": ["github.com"],
  "allowed_ips": ["140.82.112.0/20"],
  "duration": 60
}
```

Fields:

* `mode` → "allowlist" or "blocklist"
* `allowed_domains` → domains resolved via hosts
* `allowed_ips` → PF firewall allow rules
* `duration` → session length (minutes)

---

## Enforcement Model

* PF rules applied via `/etc/pf.conf`
* Hosts modified at `/etc/hosts`
* Applied at session start
* Persisted via LaunchDaemon
* Re-applied periodically by watchdog

---

## Limitations & Bypass Vectors

* VPN may bypass PF rules depending on interface
* Recovery Mode allows removal of daemon
* Root user can disable enforcement
* Incorrect PF rules can block all internet

---

## Safety & Recovery

If locked out:

```bash
# Disable daemon
sudo launchctl unload /Library/LaunchDaemons/daemon.plist

# Restore PF
sudo pfctl -d

# Restore hosts
sudo cp /etc/hosts.backup /etc/hosts
```

Always keep a backup before enabling enforcement.

---

## Tech Stack

* Swift (CLI + daemon)
* PF firewall (network enforcement)
* LaunchDaemon (persistence)

---

## Project Structure

```text
Packages/       → shared modules
Apps/focus-cli  → CLI entry
Apps/focus-daemon → enforcement engine
Config/         → configuration files
Resources/      → plist + templates
Scripts/        → install/uninstall
```

---

## Development Setup

* macOS 13+ required
* Admin (sudo) access required
* PF firewall enabled

Run locally:

```bash
swift run focus-cli
```

---

## Build & Packaging

```bash
swift build -c release
```

Output:

```text
.build/release/focus-cli
.build/release/focus-daemon
```

---

## Testing Strategy

* Start session → access blocked domain → must fail
* Allowlisted domain → must succeed
* Restart system → rules still active
* Modify hosts manually → daemon restores within interval

---

## Observability (Logs & Debugging)

Log location:

```bash
/var/log/focusstack.log
```

Example:

```text
[INFO] PF rules applied
[WARN] Hosts file modified externally, restoring
```

Debug:

```bash
sudo pfctl -sr
cat /etc/hosts
```

---

## Performance Considerations

* PF rules scale linearly with allowlist size
* Daemon CPU usage <1% (watchdog loop)
* Minimal network latency impact (<1ms)

---

## Security Considerations

* Requires root privileges → high risk if misused
* Incorrect PF config can break networking
* Immutable files may prevent manual recovery
* Misconfigured allowlist can expose unintended access

---

## Tech Debt

* No GUI (CLI only)
* No VPN interface detection
* No dynamic DNS resolution caching
* Limited error recovery automation

---

## Roadmap / Milestones

* v0.1 → hosts-based blocking + CLI
* v0.2 → PF firewall enforcement
* v0.3 → daemon + persistence
* v0.4 → watchdog + anti-tamper
* v1.0 → hardened enforcement + scheduling

---

## Contributing Guidelines

* Follow Swift formatting conventions
* All PRs must include test scenarios
* Do not commit local configs or binaries
* Changes affecting enforcement must include recovery steps

---

## License

MIT License — see LICENSE file
