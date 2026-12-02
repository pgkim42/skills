---
name: ground-the-rec
description: >-
  Grounds code changes and recommendations in the current repository before the first edit.
  Use when proposing or implementing a feature, endpoint, schema change, migration, or refactor in an existing
  repository, or when choosing or upgrading a library, API, pattern, or version. This includes
  small behavior changes and renames that affect callers, public interfaces, or stored data.
  Typical requests include "구현해줘", "추가해줘", "만들어줘", "붙여줘", "넣어줘",
  "어떻게 하는 게 좋아?", "뭐 쓰면 돼?", "업그레이드", "마이그레이션".
  Skip pure explanations, local renames with no effect on callers or stored data, cosmetic edits,
  and requests that only run an existing command.
---

# Ground the rec

A recommendation ("rec") is the approach, library, API, or code you are about to propose or write. It is **grounded** when each applicable check below is backed by evidence the user can verify: a repo path or symbol, a lockfile entry, or an official source link. Recs from memory tend to copy deprecated patterns, target the wrong library version, or skip the error paths this codebase already handles; this skill exists to catch that before the first edit.

Ground before the first rec or edit. If the user asked for code, ground and then implement in the same turn; grounding is not a reason to stop and ask.

Start with Fit. Check external behavior when the implementation depends on it (Stale). Trace affected outcomes when a change touches runtime behavior or stored data (Paths). For a small change, stop investigating once the applicable rules and a nearby example answer those questions. Cite the example and proceed.

## 1. Fit: follow what this repo already does

Read the repository-wide instructions and any rules that apply to the files you will change. Look for scoped instructions such as AGENTS.md along the path from the root through the target directory. Consult CONTRIBUTING or decision records when they govern the change.

Find the closest existing feature in the same layer (route, service, migration, component). Follow its pattern where it fits the task and the current rules. If a decision supersedes the example, follow the decision. If the task is to replace a pattern, look for an example of the intended replacement.

For a rename that crosses a boundary, trace who calls the old name and where it is serialized or stored. Check any compatibility requirements before changing it.

If a name search turns up nothing, inspect a neighboring feature and how it handles the relevant data, auth, or errors before concluding there is no precedent. If the relevant code is large and unfamiliar, you can delegate the Fit code tour to a subagent.

## 2. Stale: verify external behavior at the version this repo uses

Applies when the rec relies on a third-party library, framework, external API, or runtime behavior. Reusing a repo-owned abstraction within its contract is grounded by its own code.

- Existing dependency: use the affected project's lockfile or package manager to identify the dependency version it resolves to. Check the installed source or the docs or changelog for that version. If only a declared range is available, report the range and flag any claim that depends on knowing the exact version.
- New dependency or upgrade: cite current official docs for support and compatibility with this repo's runtime and peer dependencies, and follow the repo's rules for adding dependencies.
- Claims of absence ("no lockfile", "no precedent") need a search that would have found the thing.
- Memory is not a source. When no source is reachable, name the claim that is unverified.

## 3. Paths: design the failure cases, not just the happy path

For changes with runtime behavior, identify what happens on success and on each affected failure path. Consider invalid input, empty or not found, unauthenticated or forbidden, duplicate or retried request. Use the repo's existing handling for them (error type, status codes, middleware). Include paths the change itself creates. Mention a deferred failure path only if the requested change can reach it, and explain why it is deferred.

For schema changes and data migrations, check what happens to existing rows, how a fresh database is initialized, and how the current schema is upgraded. Check how the migration runner handles a second run.

## Output

Put evidence inline where it is used: in the recommendation, or in a short note before the first edit. No separate checklist or gate report, and no grounding comments in code. Example note before editing:

> Following `orders/views.py::OrderCreateView` (serializer validation + `ApiError`), as CONTRIBUTING.md requires. djangorestframework resolves to 3.14.0 (poetry.lock); `UniqueTogetherValidator` checked against the 3.14 docs. Paths: 400 invalid payload, 403 non-owner via `IsOwner`, 409 duplicate via the existing `IntegrityError` handler.

An applicable check without evidence is open: say what is unverified and mark the recommendations that depend on it as provisional.
