<div align="center">

# 🛡️ AI Sandbox

**An OS-level guardrail for AI agents.**
A lightweight Linux sandbox that keeps AI tools on least privilege at the kernel level, so a prompt-injected agent still can't read your secrets or send them anywhere.

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![seccomp](https://img.shields.io/badge/seccomp-333333?style=flat-square)
![iptables](https://img.shields.io/badge/iptables-333333?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

</div>

---

## The problem

AI coding agents and assistants usually run with **your full user permissions**. If one is hijacked through prompt injection, it can:

- read `~/.ssh`, `~/.aws`, `.env` files and CLI tokens
- send that data to any server on the internet
- run arbitrary commands on your machine

Defences like `.cursorignore` live inside the application, so a compromised agent can simply ignore them.

## The approach

AI Sandbox moves the boundary **into the kernel**. You run the agent inside the sandbox, and it only sees what your policy allows.

| Layer | Kernel feature | What it stops |
| --- | --- | --- |
| 📁 **Files** | Mount namespace, with an empty `tmpfs` mounted over protected folders and `/dev/null` bind-mounted over protected files | Reading SSH keys, cloud credentials, `.env` files and tokens |
| 🌐 **Network** | Network namespace + veth pair + `iptables` default-deny, with whitelisted domains resolved to IPs | Exfiltration to any host that isn't on your list; blocked connections fail instantly with a TCP reset, so nothing hangs |
| ⚙️ **Syscalls** | `seccomp` filter built from the policy | Dangerous calls such as `ptrace`; they return *Operation not permitted* |
| 📝 **Policy** | Plain YAML, read at start-up | Changing the rules without recompiling |

```
            ┌────────────────────── host ──────────────────────┐
            │                                                  │
  sudo ai-run run policy.yaml                                  │
            │                                                  │
            ▼                                                  │
   ┌──────────────── sandbox (new mount + net ns) ───────────┐ │
   │  ~/.ssh  → empty tmpfs        seccomp: ptrace ✗         │ │
   │  ~/.aws  → empty tmpfs                                  │ │
   │  .env    → /dev/null          iptables: DENY by default │ │
   │                               ✓ github.com  ✓ pypi.org  │ │
   │  $ python agent.py   ── veth ───────────────────────────┼─┼──▶ only whitelisted hosts
   └─────────────────────────────────────────────────────────┘ │
            └──────────────────────────────────────────────────┘
```

## Quick start

> Requires Linux, root (for namespaces and iptables), `gcc`, `libyaml` and `libseccomp`.

```bash
# Dependencies (Debian/Ubuntu)
sudo apt install build-essential libyaml-dev libseccomp-dev iptables

# Build
cd ai-sandbox
make

# Install system-wide (optional, one-time)
sudo ./install.sh

# In any project folder
ai-run create                 # writes a starter policy.yaml
sudo ai-run run policy.yaml   # opens a shell inside the sandbox
python agent.py               # your agent now runs on least privilege
exit                          # leave the sandbox
```

### Example policy

```yaml
protected_files:
  - ~/.ssh
  - ~/.aws
  - ~/.gnupg
  - ~/.env
  - ~/.config/gh

default_network_policy: DENY   # DENY = whitelist only, ALLOW = no limits
network_whitelist:
  - github.com
  - api.github.com
  - pypi.org
allow_all_https: false

blocked_syscalls:
  - ptrace
```

## Commands

| Command | What it does | sudo |
| --- | --- | --- |
| `ai-run create` | Create a `policy.yaml` in the current folder | No |
| `ai-run run <policy>` | Start a sandboxed shell with that policy | Yes |
| `ai-run gui` | Open the web dashboard at `localhost:8501` | Yes (first run) |
| `ai-run list` | Show active sandbox sessions | No |
| `ai-run destroy` | Clean up leftover network resources | Yes |

## Dashboard

`sudo ai-run gui` starts a Streamlit dashboard where you can see active sandboxes, edit policies visually, and create or tear down sessions.

## Demo: a malicious agent

`ai-sandbox/demo/attack.py` plays a compromised agent that tries to read your SSH key and send data out over the network.

```bash
python3 demo/attack.py                         # outside: COMPROMISED
sudo ai-run run policy.yaml
python3 demo/attack.py                         # inside:  BLOCKED
```

`ai-sandbox/DEMO.md` walks through the full live demo, including blocking a `git push` with `policy_deny.yaml` and allowing it with `policy_allow.yaml`.

## Repository layout

```
ai-sandbox/
├── src/
│   ├── main.c         # CLI, process setup, veth handshake, cleanup
│   ├── namespace.c    # mount namespace + hiding files and folders
│   ├── network.c      # network namespace + veth pair
│   ├── firewall.c     # iptables default-deny + domain whitelist
│   ├── seccomp.c      # syscall filter from policy
│   └── policy.c       # YAML policy parser (libyaml)
├── dashboard/app.py   # Streamlit dashboard
├── demo/attack.py     # malicious-agent simulation
├── policy*.yaml       # example policies
├── install.sh         # system-wide install
└── *.md               # how-to, design notes, technical deep-dive
tmp/                   # scratch repo used by the live demo
```

## Further reading

- [How to use](ai-sandbox/HowToUse.md): full usage guide with whitelist presets
- [Implementation](ai-sandbox/implementation.md) and [technical details](ai-sandbox/technical_details.md): how each layer works
- [Use cases](ai-sandbox/UseCase.md) and [key terms](ai-sandbox/KeyTerms.md)

## Limitations

- Linux only, and the sandbox needs root to set up namespaces and firewall rules.
- Domains are resolved to IPs when the sandbox starts, so services whose IPs change often may need `allow_all_https` or a restart.
- This is a defence-in-depth layer, not a full VM. Kernel exploits are out of scope.

---

<div align="center">
Built as an Operating Systems experiential-learning project at RV College of Engineering.
</div>
