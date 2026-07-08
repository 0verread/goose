### Goose

A Rust CLI that wraps common git workflows into short, memorable commands.
Built with [clap](https://github.com/clap-rs/clap).

---

#### Installation

```bash
cargo build --release
# binary will be at ./target/release/goose
```

---

#### Git Workflow

- [x] `goose push` → `git add . + commit msg <user-input> + git push origin head`
- [ ] `goose switch <branch_name>` → `git checkout main + git checkout <branch_name>`
- [ ] `goose new <branch_name>` → `git checkout main + git pull origin main + git checkout -b <branch_name>`

---

#### LICENSE
This project is under [MIT LICENSE](./LICENSE) so feel free to make it your own.
