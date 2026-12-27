# TimeSec Mail

Secure, high-performance, cross-platform email and groupware client by TimeSec.

**Initial target:** Arch Linux  
**Core:** Rust  
**Linux UI:** GTK4 + libadwaita  
**Repository:** private

## Development

This repository is intended for implementation-first development. Keep documentation concise and prioritize working software, automated checks, and tested protocol adapters.

### Initial engineering priorities

- Rust workspace and runnable application shell.
- Modular provider/protocol adapters.
- IMAP and SMTP baseline.
- Microsoft Exchange ecosystem: Exchange ActiveSync (EAS), Microsoft Graph, and applicable on-premises EWS compatibility.
- MIME processing, local storage, synchronization, and security boundaries.
- CI on every push and pull request.

Do not claim protocol support until the implementation has meaningful automated tests. Never store credentials, OAuth tokens, private keys, or real mailbox data in the repository.

## Build

The workspace and exact build commands will be established by the initial implementation. See CI for the checks currently enforced.
