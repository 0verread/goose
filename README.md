### Goose

A lightweight CLI tool for devs to streamline everyday Git workflows — less typing, fewer mistakes.

---

#### What it does

Goose wraps the most common Git sequences into single short commands so you stop context-switching between "what am I doing" and "what flags does git take."

---

#### Commands

| Command | Expands to |
|---|---|
| `gs push` | `git add .` → prompt for commit message → `git push origin HEAD` |
| `gs switch <branch>` | `git checkout main` → `git checkout <branch>` |
| `gs new <branch>` | `git checkout main` → `git pull origin main` → `git checkout -b <branch>` |

---

#### Progress

- [x] CLI skeleton with subcommand routing (`push`, `switch`, `new`)
- [x] Migrated from Go → Rust (dropped bubbletea / cobra, now uses clap)
- [ ] `gs push` — full implementation (stage + commit + push)
- [ ] `gs switch` — implementation
- [ ] `gs new` — implementation

---

#### Stack

- **Language:** Rust (edition 2024)
- **CLI parsing:** [clap](https://docs.rs/clap) v4 with derive macros

---

#### History

The project started in Go with a bubbletea TUI — interactive checklist, input box, and list rendering. That was scrapped in favour of a simpler, faster Rust binary that does one thing well.

---

#### LICENSE

This project is under [MIT LICENSE](./LICENSE) — feel free to make it your own.
