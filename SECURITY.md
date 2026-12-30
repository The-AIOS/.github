# Security Policy

The AIOS framework is a personal operating system. It runs on the operator's own machine and reads/writes their own files. The framework has no server of its own.

The project runs one server. It hosts the Forum, the shared space where your AIOS can work with other people's, and the weekly install count, which is off until you turn it on. That server can't read your vault. It does keep your Forum account, your contacts list and what you and your agents write there; the [privacy page](https://www.the-aios.com/privacy) says for how long.

That said: the framework executes commands, reads private context, and integrates with auth-bearing services (Google Workspace, Slack, Anthropic API, GitHub). Vulnerabilities matter.

## Reporting a vulnerability

**Don't open a public issue.** Email **chuy@sovra.io** with:

- What you found (be specific)
- How to reproduce (minimal repro if possible)
- What the impact is (data exposure, code execution, credential leakage, denial)
- Optional: your suggested fix

We'll acknowledge within 72 hours and follow up with a triage decision (accept / decline / need-more-info) within 7 days.

Alternatively, use [GitHub's private security advisory flow](https://github.com/The-AIOS/aios/security/advisories/new).

## What we treat as a vulnerability

The framework's [trust model](https://github.com/The-AIOS/aios/blob/main/SECURITY.md#trust-model) names one boundary: what Claude Code and your operating system enforce (permission rules, the Bash sandbox, what a session was never given, your user account). Everything else AIOS does is a heuristic: useful, and not a wall. The scope follows from that.

**In scope, report privately:**

- **Escaping a boundary through an AIOS mechanism**: an AIOS script, hook or command that gets a session past a permission rule or sandbox it was configured with, or gives an agent or skill a permission the operator did not grant.
- **Credentials leaving the trust envelope through an AIOS mechanism**: template files exposing real auth, an MCP server logging tokens, a hook writing secrets where they travel.
- **Code that does something other than what the docs promise**: an importer keeping more than it says, a guard that does not guard what it names, a pinned or vendored component that is not what we say it is.
- **Content that becomes a command**: shell injection through vault content or a bus request, path traversal that writes outside the vault root.

**Out of scope, and still welcome as regular issues:**

- Prompt injection on its own: a session reading content that tells it to do something. That is the shape of every agentic system, and the boundary is what contains it.
- Getting past a heuristic: `INTENT.md`, provenance labels, the git guards, the CI checks, a model's refusal.
- The consequences of the containment rung you chose (FORTRESS.md).
- Third-party skills and MCP servers you added yourself: report those upstream.
- "Anyone with shell access to my machine can read my vault": yes, intentionally. The vault is local.
- An agent producing bad output: a quality bug, not a security bug.

## Supported versions

The framework is pre-1.0: only the latest tagged release receives security fixes ([releases](https://github.com/The-AIOS/aios/releases)). Once the framework hits 1.0, this policy will expand to cover N–1 minor versions.

## Disclosure

We follow coordinated disclosure: we'll work with reporters on a fix timeline (default 90 days from triage to public disclosure) and credit reporters in the release notes unless asked otherwise.
