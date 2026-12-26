# soft3

> one mind, many languages, open world

Developer surface for the soft3 stack. Default network: **spacepussy-test**.

```bash
cargo install --git https://github.com/cyberia-to/cybernode cybernode   # the node (rung 7); the crates.io name is not published yet
cargo install soft3           # crates.io still serves 0.10.0 — the version that carries the node itself
cybernode sync
```

0.11 makes this crate a facade over `cybernode` and forwards the node verbs for one
release, but it cannot be published while `cybernode` is a path dependency
(`Cargo.toml` features, `projects/cybernode.md` § 7.6): crates.io keeps serving
**0.10.0**, so that is what `cargo install soft3` installs. The 0.11 facade builds
only in a checkout with `cybernode` beside `soft3`, so install the node above.

Product entry (recommended):

```bash
cargo install true-cyber
cyber sync
```

- Site: https://soft3.org  
- Docs: https://cyber.page/soft3/  
- Repo: https://github.com/cyberia-to/soft3  

`space-pussy` / `bostrom`, run on the apparatus hosts (the cybernode.ai instance), are cosmos bootloader chains, not this crate's default.
