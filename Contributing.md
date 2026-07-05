<html><head></head><body><h1>Contributing</h1>
<p>Thanks for your interest in Kernel Borderlands. This page covers the practical mechanics of contributing; see [[Team]] for who owns what, and [[Getting Started]] to get a dev environment running first.</p>
<h2>Before You Start</h2>
<ol>
<li>Read [[Getting Started]] and confirm your environment meets the minimums.</li>
<li>Read [[Architecture]] to understand where your change fits in the four-layer model.</li>
<li>Check [[Team]] for the relevant subsystem's Primary Maintainer — cross-subsystem changes should loop in both maintainers.</li>
<li>If touching the eBPF ↔ Go boundary, read [[Wire Protocol]] and [[Event Contract]] first — these are <strong>locked contracts</strong>; changes need coordination across <code>kb-core</code> and <code>kb-control-plane</code>, and a version bump (<code>KB_WIRE_VERSION</code>).</li>
</ol>
<h2>Recommended Reading Order</h2>
<ol>
<li><code>docs/README.md</code></li>
<li>[[Getting Started]] (installation + requirements)</li>
<li>[[Architecture]]</li>
<li>[[Kernel Hook Points]]</li>
<li>[[Team]]</li>
<li><code>docs/project/KB.pdf</code> (full whitepaper)</li>
<li><code>docs/project/KB_Synopsis-1.pdf</code> (condensed overview)</li>
</ol>
<h2>Filing Issues</h2>
<p>Use the repository's issue templates:</p>
<ul>
<li><strong>Bug report</strong> — steps to reproduce, expected vs. actual behavior, environment details (OS/kernel version matters a lot here — see [[Cross Kernel Portability]]).</li>
<li><strong>Feature request</strong> — the problem being solved, the proposed solution, and alternatives considered.</li>
</ul>
<h2>Pull Requests — Subsystem-Specific Checks</h2>

Subsystem | Test command | Notes
-- | -- | --
kb-core | ./scripts/test.sh | eBPF changes must stay CO-RE compatible — see [[Cross Kernel Portability]] guidelines
kb-control-plane | go test ./... | Wire protocol changes need a corresponding wire_test.go update pinning the new byte layout
kb-aads | pytest tests/ | Activate the venv first
kb-dashboard | (project's lint/test scripts) |  
kb-tui | go test ./... |  
kb-checker | cargo test | New Lua-facing capabilities should ship with a matching event_sets/ scenario


<h2>Wire/Contract Changes</h2>
<p>If you change <code>ProcessStateMsg</code>, <code>ZoneTransitionMsg</code>, or any [[Event Contract]] value:</p>
<ol>
<li>Bump <code>KB_WIRE_VERSION</code> on both the C side (<code>kb_bridge.c</code>) and Go side (<code>wire.go</code>).</li>
<li>Update the struct layout comment with the verified <code>sizeof()</code> byte count — never hand-count.</li>
<li>Update <code>wire_test.go</code>'s frame-builder helpers and add a round-trip test for any new field.</li>
<li>Cross-post the change to both <code>kb-core</code> and <code>kb-control-plane</code> maintainers (see [[Team]]) — this is exactly the kind of change that has drifted silently before (see the history note in [[Wire Protocol]]).</li>
</ol>
<h2>Code of Conduct</h2>
<p>This project follows the <a href="https://www.contributor-covenant.org/version/2/0/code_of_conduct.html">Contributor Covenant</a> v2.0 — see <code>CODE_OF_CONDUCT.md</code> in the repository root. Report concerns to <code>teamkbdevelopers@gmail.com</code>.</p>
<h2>License</h2>
<p>Kernel Borderlands is licensed under the <strong>GNU Affero General Public License v3.0 (AGPLv3)</strong> — see <code>LICENSE</code> in the repository root. Notably, AGPLv3's network-use clause requires that modified versions running on a publicly accessible server make their source available to users of that server.</p>
<p>See also: [[Team]], [[Architecture]], <code>.github/ISSUE_TEMPLATE/</code>.</p></body></html># Contributing

Thanks for your interest in Kernel Borderlands. This page covers the practical mechanics of contributing; see [[Team]] for who owns what, and [[Getting Started]] to get a dev environment running first.

## Before You Start

1. Read [[Getting Started]] and confirm your environment meets the minimums.
2. Read [[Architecture]] to understand where your change fits in the four-layer model.
3. Check [[Team]] for the relevant subsystem's Primary Maintainer — cross-subsystem changes should loop in both maintainers.
4. If touching the eBPF ↔ Go boundary, read [[Wire Protocol]] and [[Event Contract]] first — these are **locked contracts**; changes need coordination across `kb-core` and `kb-control-plane`, and a version bump (`KB_WIRE_VERSION`).

## Recommended Reading Order

1. `docs/README.md`
2. [[Getting Started]] (installation + requirements)
3. [[Architecture]]
4. [[Kernel Hook Points]]
5. [[Team]]
6. `docs/project/KB.pdf` (full whitepaper)
7. `docs/project/KB_Synopsis-1.pdf` (condensed overview)

## Filing Issues

Use the repository's issue templates:
- **Bug report** — steps to reproduce, expected vs. actual behavior, environment details (OS/kernel version matters a lot here — see [[Cross Kernel Portability]]).
- **Feature request** — the problem being solved, the proposed solution, and alternatives considered.

## Pull Requests — Subsystem-Specific Checks

| Subsystem | Test command | Notes |
|---|---|---|
| `kb-core` | `./scripts/test.sh` | eBPF changes must stay CO-RE compatible — see [[Cross Kernel Portability]] guidelines |
| `kb-control-plane` | `go test ./...` | Wire protocol changes need a corresponding `wire_test.go` update pinning the new byte layout |
| `kb-aads` | `pytest tests/` | Activate the venv first |
| `kb-dashboard` | (project's lint/test scripts) | |
| `kb-tui` | `go test ./...` | |
| `kb-checker` | `cargo test` | New Lua-facing capabilities should ship with a matching `event_sets/` scenario |

## Wire/Contract Changes

If you change `ProcessStateMsg`, `ZoneTransitionMsg`, or any [[Event Contract]] value:

1. Bump `KB_WIRE_VERSION` on both the C side (`kb_bridge.c`) and Go side (`wire.go`).
2. Update the struct layout comment with the verified `sizeof()` byte count — never hand-count.
3. Update `wire_test.go`'s frame-builder helpers and add a round-trip test for any new field.
4. Cross-post the change to both `kb-core` and `kb-control-plane` maintainers (see [[Team]]) — this is exactly the kind of change that has drifted silently before (see the history note in [[Wire Protocol]]).

## Code of Conduct

This project follows the [[Contributor Covenant](https://www.contributor-covenant.org/version/2/0/code_of_conduct.html)](https://www.contributor-covenant.org/version/2/0/code_of_conduct.html) v2.0 — see `CODE_OF_CONDUCT.md` in the repository root. Report concerns to `teamkbdevelopers@gmail.com`.

## License

Kernel Borderlands is licensed under the **GNU Affero General Public License v3.0 (AGPLv3)** — see `LICENSE` in the repository root. Notably, AGPLv3's network-use clause requires that modified versions running on a publicly accessible server make their source available to users of that server.

See also: [[Team]], [[Architecture]], `.github/ISSUE_TEMPLATE/`.