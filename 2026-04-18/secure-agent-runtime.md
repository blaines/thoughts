---
title: Building a Secure Local Coding Agent Runtime with SmolVM
author: Blaine Schanfeldt
date: 2026-04-18
---

# Building a Secure Local Coding Agent Runtime with SmolVM

By Blaine Schanfeldt

I’m excited about developing a secure local coding agent execution environment.

The basic idea is simple: coding agents are incredibly useful, but running them directly on the host with broad filesystem access, ambient credentials, and unrestricted network access is a bad default. I want a local workflow that still feels fast and practical, but has a much tighter trust boundary.

This project builds that workflow.

I’ve been building a local runtime around SmolVM that gives `codex`, `claude`, and `cursor-agent` a real Linux guest environment, a scoped project workspace, and only the host config and auth surfaces I intentionally choose to share. The goal is not to eliminate all credential sharing. In this project, selective credential reuse is a feature. The goal is to make that sharing explicit, minimally scoped, auditable, and paired with much stronger isolation than a normal host shell.

## Why This Matters

Modern coding agents can do real work:

- install dependencies
- inspect and edit large codebases
- run tests
- search the web
- call LLM APIs
- authenticate to git hosts and cloud services

That power is useful, but it also means the execution environment matters a lot. If an agent can read my whole home directory, write back into host config, and talk to any destination on the internet by default, the blast radius is too large.

I want something better:

- a secure local VM boundary
- the current project mounted at a predictable path
- no full host-home mount
- support for the auth surfaces that are actually needed
- one command to launch a usable coding session

## What Is Finished Today

This project is already more than a proposal. There is a working runtime in this repository today.

### 1. One launcher for all supported agents

I have a single launcher, `bin/smol-agent`, that can prepare, validate, and run:

- `codex`
- `claude`
- `cursor-agent`

Current flow:

```bash
bin/smol-agent doctor
bin/smol-agent prepare all
bin/smol-agent check all
bin/smol-agent run codex
```

### 2. Scoped workspace binding

The runtime mounts the current working project into the guest at `/workspace`.

- If I launch inside a git repo, it mounts the repo root.
- If I launch from a nested directory, the guest starts in the matching nested path.
- If I launch outside git, it mounts the current directory itself.

That means the runtime follows the project I am actually working in instead of assuming the sandbox repo is the thing to expose.

### 3. No full host-home mount

One of the most important completed changes is that I do **not** mount the full host home directory into the guest.

Instead, the runtime exposes:

- the active workspace at `/workspace`
- a curated host surface under `/mnt/host`

This is a major security improvement over the naive “just mount `~`” model.

### 4. Separate guest home

The guest uses its own Linux home directory instead of pointing `HOME` at the host home. That matters because it prevents guest-native Linux installs from colliding with host-native macOS installs and dotfiles.

### 5. Practical auth and config reuse

I intentionally reuse selected host auth/config surfaces for real-world workflows. That includes selected Codex, Claude, Cursor, AWS, npm, and git-related configuration. On macOS, the runtime can also mirror Cursor authentication into the Linux guest.

This is not an accidental leak. It is a deliberate product choice. The security question is not whether the guest has access to anything useful. It does. The question is whether that access is:

- intentional
- minimal
- documented
- mode-aware
- auditable

### 6. SSH-agent forwarding works

The runtime uses SSH-agent forwarding instead of copying private key files into the guest. That is exactly the kind of trust boundary I want more of: useful capability without exporting raw private key material.

### 7. End-to-end validation exists

I already have a validator, `scripts/validate-runtime.sh`, that exercises the environment end to end. It checks things like:

- nested workspace mapping
- guest working directory behavior
- curated mount behavior
- tool availability
- network availability
- SSH-agent forwarding
- guest Cursor authentication when available on the host

That matters because secure runtime work is easy to overstate and easy to regress. Validation makes the project concrete.

## What Is Not Finished Yet

The runtime works, but it is not at the final hardened product state yet. The current implementation is still in the middle of a transition from “working secure-ish launcher” to “reproducible secure harness.”

The biggest unfinished areas are:

### 1. Reproducible packed harness

Today, the runtime still depends on guest bootstrap and runtime installs. The target state is a canonical `Smolfile` plus a pre-baked packed harness artifact so the secure path does not depend on runtime downloads or installer drift.

That is one of the most important next steps.

### 2. Explicit network modes

Right now, the current runtime still grants broad outbound networking by default. That is convenient, but it is not the final design.

The PRD now makes the intended direction explicit:

- `open`
- `block-list`
- `allow-list`
- `offline`

Broad internet access is still a valid and necessary capability. Coding harnesses need it for dependency downloads, LLM API calls, web search, and similar workflows. But that reach should be an explicit operator choice, not an implicit machine default.

### 3. Host-side allowlists as the primary boundary

I’ve aligned the design around SmolVM host-side controls first:

- `--allow-host`
- `--allow-cidr`
- Smolfile `[network]` allowlists

Guest-local `nftables` and `dnsmasq` are still valuable, but they are supplementary controls. The primary non-bypassable boundary needs to live outside the guest.

### 4. Better mutability policy for shared surfaces

I do not want to pretend every non-workspace surface can be made read-only. Some harness paths still need to write. So the design has evolved toward:

- read-only by default
- explicit writable exceptions where required
- documented path-by-path mutability
- validation of those choices

That model is much better than either extreme.

### 5. Fresh ephemeral mode for sensitive sessions

I want explicit `--fresh` support so a higher-risk session can force a fresh ephemeral harness instead of reusing persistent guest state.

That is now part of the product definition, but not yet delivered in the runtime.

### 6. Prefer SSH agent over staged git credentials

Today, the runtime still supports staged credential material for practical workflows. The next step is to move the trust posture further toward:

- SSH agent first
- staged git credentials only as a fallback

That creates a cleaner and safer default for git-over-SSH workflows.

### 7. Recreate restricted machines when policy changes

I already recreate machines when the mount layout changes. I still need to extend that logic so restricted machines are also recreated when compiled hostname or CIDR allowlists change.

That closes an important “stale policy” gap.

### 8. Additional hardening

There are still several concrete hardening items left:

- scope guest git trust to `/workspace` instead of using global `safe.directory = *`
- harden runtime state and log permissions explicitly
- remove unintended write-through risk from hard-linked staged files
- move fully to the packed-harness model
- hit the sub-500ms fresh-start target

## The Current Shape of the Project

The best way to describe the project today is:

**working runtime first, hardened product next**

I have already proven that a local secure coding harness can be practical:

- one launcher
- scoped project mount
- curated host reuse
- SSH-agent forwarding
- working interactive agent sessions
- end-to-end validation

Now the project is shifting into the second phase:

- reproducible harness build
- explicit network policy
- stronger mount mutability rules
- fresh ephemeral mode
- tighter lifecycle and audit guarantees

## Why We’re Excited

This feels important.

There is a real opportunity to make local coding agents much safer without making them miserable to use. Too many “secure” environments fail because they are annoying, slow, or incomplete. Too many “practical” environments fail because they quietly hand agents far too much host access.

We think there is a middle path:

- strong local VM isolation
- scoped and intentional host sharing
- fast startup
- one-command ergonomics
- explicit policy instead of ambient trust

This project is building that middle path.

We’re not done yet, but we are well past the idea stage. The runtime works. The next steps are clear. And the direction feels right.

## Next Steps

The immediate next steps are:

1. Define the canonical `Smolfile` and build the packed harness artifact.
2. Replace unconditional broad networking with explicit `open`, `block-list`, `allow-list`, and `offline` modes.
3. Implement read-only-by-default host-surface policy with documented writable exceptions.
4. Add `--fresh` support for sensitive ephemeral sessions.
5. Prefer SSH-agent-based git workflows over staged git credentials where possible.
6. Recreate restricted machines when compiled network policy changes.
7. Expand validation to cover mutability, network-mode behavior, lifecycle behavior, and bypass cases.

This work turns a useful runtime into a defensible secure local coding platform.

If you are interested in secure local agent execution, reproducible development harnesses, or practical isolation boundaries for real coding workflows, this is exactly the kind of system we want to keep pushing forward.
