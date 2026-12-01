# AI Agent Rules

A shared rule set for Flutter, Rust desktop, web frontends, and backend integration. Use it across projects with different stacks or combine the relevant rules in a monorepo.

`rules.mdc` is the always-applied entry point. It tells the agent which files to read for the task. The other rules have descriptions for relevance-based selection in Cursor, so platform and provider guidance loads when it applies.

## Start here

| Working on | Rules to apply |
| --- | --- |
| Flutter on Windows, macOS, or Linux | [Flutter](flutter.mdc), [Desktop UX](desktop-ux.mdc), [Flutter Desktop](flutter-desktop.mdc) |
| Flutter on Android or iOS | [Flutter](flutter.mdc), [Flutter Mobile](mobile-flutter.mdc) |
| Rust native desktop | [Desktop UX](desktop-ux.mdc), [Rust Desktop](rust-desktop.mdc) |
| Tauri desktop | [Rust Desktop](rust-desktop.mdc), [Desktop UX](desktop-ux.mdc), [Web Frontend](web-frontend.mdc) |
| Flutter with a Rust bridge | The Flutter rules for the target platform plus the FFI section in [Rust Desktop](rust-desktop.mdc) |
| REST, GraphQL, gRPC, Firebase, or a custom backend | [Backend Integration](backend-integration.mdc), [Data Sync and Security](data-sync-and-security.mdc) |
| Backend architecture, request or job flow, database relationships, or state diagrams | [Backend Diagrams](backend-diagrams.mdc) |
| Supabase | The backend rules plus [Supabase](supabase.mdc) |
| Browser frontend | [Web Frontend](web-frontend.mdc) for HTML/webview stacks, or [Flutter](flutter.mdc) and applicable browser guidance for Flutter Web |

[Engineering Quality](engineering-quality.mdc), [Architecture and State](architecture-and-state.mdc), and [Clean Main](clean-main.mdc) cover implementation and entry-point structure across stacks. For UI work, also read [Design System](mandatory-design.mdc) and [Interaction and UX](interaction-ux.mdc). [English Comments](english-comments-only.mdc) and [Git Commits](git-commits.mdc) cover source comments and commit messages. The full task-to-rule map lives in [the entry point](rules.mdc).

For example, a Flutter desktop feature backed by Supabase uses the Flutter, desktop, design, UX, and backend rules together. Its verification can include keyboard and resize behavior in the packaged app, expired sessions, and authorization for the affected Supabase resources.

## Draw a backend diagram

Ask for the flow and output you need. For example, “Trace `POST /orders` from auth through the database write and queue consumer. Draw a Mermaid sequence diagram showing the duplicate request path and link the relevant source.”

Mermaid works with a Markdown renderer that supports it. For interactive HTML, ask for Archify. Set it up in the consuming project if it is needed. [Archify project setup](https://github.com/tt-a1i/archify/blob/main/llms.txt#install-for-the-user).

## Install in Cursor

Keep the entire set of `.mdc` files in `.cursor/rules/` so the relative links resolve.

### Use a Git submodule

Run this from the consuming project's repository root when `.cursor/rules` is available as a new submodule path:

```sh
git submodule add https://github.com/mostafa-hashem/agents-rules.git .cursor/rules
```

Commit `.gitmodules` and the submodule reference in the consuming repository. Other contributors can initialize it with:

```sh
git submodule update --init --recursive
```

To adopt a newer rules revision, run the following, review the update, and commit the new submodule reference in the consuming repository:

```sh
git submodule update --remote .cursor/rules
```

### Copy the rules into the project

Copy every root-level `.mdc` file from this repository into the consuming project's `.cursor/rules/` directory. Review overlapping filenames before replacing existing project rules. Keep the filenames together so the entry point can find them.

## Use another coding agent

Use the agent's project-instructions mechanism to point it to `rules.mdc` and its companion files. If the agent does not understand MDC metadata, include an explicit instruction to read the entry point and follow its task-to-rule map.

For example, if a Codex project keeps the rules in `.cursor/rules/`, add this to its root `AGENTS.md`:

```md
Read `.cursor/rules/rules.mdc` and follow its task-to-rule map before editing.
```

## Extend the set

- Add a clearly named `.mdc` file with a task-specific `description` and `alwaysApply: false`.
- Register it in [the entry point](rules.mdc). Keep shared guidance in its existing file and link to it where needed.
- Document project-specific target OS versions, toolkit, design components, backend contracts, and release commands in the consuming project.
- Customize the reply preferences in `rules.mdc` for the project owner.

## Sources

- Diagram selection, tracing, and interactive delivery. [Archify](https://github.com/tt-a1i/archify), [Mermaid](https://mermaid.js.org/intro/).
- Web visual direction and browser review. [Taste Skill](https://github.com/Leonxlnx/taste-skill).
- Scope, reuse, and focused changes. [Ponytail](https://github.com/DietrichGebert/ponytail).
- Platform references. [Cursor rule activation](https://cursor.com/docs/rules), [Flutter desktop](https://docs.flutter.dev/platform-integration/desktop), [Cargo CI](https://doc.rust-lang.org/cargo/guide/continuous-integration.html), [Tauri capabilities](https://v2.tauri.app/security/capabilities/).
