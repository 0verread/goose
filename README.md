# Goose

A lightweight Rust CLI tool (`gs`) that shortens common Git workflows into single commands.

---

## Overview

Goose wraps repetitive Git sequences — staging, committing, pushing, branching — into short, memorable commands so you can stay focused on code rather than Git ceremony.

- **Language:** Rust (edition 2024)
- **CLI library:** [`clap`](https://docs.rs/clap) 4.6.1
- **Binary name:** `goose` (invoked as `gs`)
- **Version:** 0.1.0

---

## Installation

```bash
# Clone the repo
git clone https://github.com/<your-username>/goose.git
cd goose

# Build and install
cargo install --path .
```

Requires [Rust](https://rustup.rs/) 1.85+ (edition 2024).

---

## Commands

### `gs push`
Stage everything, commit with a message you provide, and push to the current branch's remote.

```
gs push
```

Equivalent to:
```bash
git add .
git commit -m "<your message>"
git push origin HEAD
```

---

### `gs switch <branch>`
Jump to an existing branch (switches back to `main` first to keep things clean).

```
gs switch <branch_name>
```

Equivalent to:
```bash
git checkout main
git checkout <branch_name>
```

---

### `gs new <branch>`
Pull the latest `main` and cut a fresh branch from it.

```
gs new <branch_name>
```

Equivalent to:
```bash
git checkout main
git pull origin main
git checkout -b <branch_name>
```

---

## Project Structure

```
goose/
├── Cargo.toml          # Package manifest (clap dependency)
├── Cargo.lock
├── LICENSE
├── README.md
└── src/
    ├── main.rs         # CLI definition (clap Parser + Subcommand)
    └── commands/
        └── push.rs     # Push command implementation (WIP)
```

---

## Implementation Status

| Command | Defined | Implemented |
|---------|---------|-------------|
| `gs push` | ✅ | 🚧 In progress |
| `gs switch` | ✅ | ⬜ Not started |
| `gs new` | ✅ | ⬜ Not started |

---

## License

This project is under the [MIT License](./LICENSE) — feel free to make it your own.
