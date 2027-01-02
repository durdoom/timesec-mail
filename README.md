# TimeSec Mail

**Security-focused desktop email and groupware client for Windows and Linux.**

[![Status: pre-release](https://img.shields.io/badge/status-pre--release-orange)](#development-status) [![Core: Rust](https://img.shields.io/badge/core-Rust-black)](#architecture) [![Desktop: Tauri 2](https://img.shields.io/badge/desktop-Tauri%202-blue)](#architecture)

## Development status

TimeSec Mail Community is in active development. This public repository is currently a project landing page and initial scaffold. The application source and installers have not yet been published here. It is not a production-ready release.

The development branch has progressed through the desktop foundation, mail workflows, calendar and contacts integration, and is currently focused on mail reliability, including draft persistence and delivery recovery. Windows and Linux development builds and automated regression tests have been exercised outside this public repository; public reproducible build and release verification remain pending.

## Product scope

| Area | Development direction |
| --- | --- |
| Mail | Multi-account mail, IMAP/SMTP, folders, search, attachments, reply and forwarding, drafts and Outbox |
| Calendar | CalDAV, ICS, recurring events and calendar synchronization |
| Contacts | CardDAV, vCard, local address books, import/export and duplicate management |
| Security | Local encrypted storage, OS-backed credential storage, restricted HTML rendering, OpenPGP and S/MIME |
| Interoperability | POP3, JMAP and Microsoft Exchange integration are part of the broader protocol roadmap; availability will be documented against tested releases |

These describe the development scope, not a feature guarantee for a downloadable build.

## Architecture

- **Desktop:** Tauri 2, React and TypeScript, with a shared interface for Windows and Linux.
- **Core:** Rust, canonical data model, protocol adapters, synchronization engine and local persistence.
- **Security:** least-privilege native interfaces, content sanitization, restricted remote content and separation of secrets from application data.
- **Legacy UI:** GTK is maintained during the transition to the unified desktop client.

Community is designed to operate independently without an enterprise server. Enterprise is a separate edition built on the shared core, with centrally managed identity, policies and administration. Enterprise-specific implementation is outside the scope of this public repository.

## Roadmap

- [x] Desktop architecture and cross-platform development foundation
- [x] Calendar and contacts workflow development
- [ ] Mail reliability and desktop workflow completion
- [ ] Cross-platform acceptance and security regression
- [ ] Reviewed Community source export and public build documentation
- [ ] Packaging, release automation and first public preview

Completed items refer to development milestones, not published artifacts. No release date is committed.

## Build and installation

Build instructions and downloadable packages will be provided with the reviewed Community source publication. The current scaffold does not contain a complete buildable application.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Please use synthetic data when reporting problems. Never include credentials, private keys or real mailbox contents.

## License

The intended license for the Community source is GPL-3.0-or-later. The authoritative license text and third-party notices will accompany the source publication.

