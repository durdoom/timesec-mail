# Contributing

- Use feature branches and pull requests for changes intended for `main`.
- Follow Conventional Commits (for example, `feat:`, `fix:`, `perf:`, `test:`, `ci:`).
- Run `cargo fmt --all`, `cargo clippy --workspace --all-targets -- -D warnings`, and `cargo test --workspace` when applicable.
- Add tests for behavior changes and protocol edge cases.
- Never commit credentials, tokens, private keys, mailbox contents, or personal data.
- Keep changes focused; avoid documentation-only work unless it directly enables implementation or safe maintenance.
