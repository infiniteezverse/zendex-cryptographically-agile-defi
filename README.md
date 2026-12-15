# ZENDEX: Cryptographically Agile DeFi

Documentation for ZENDEX's architecture: privacy-preserving execution, zero-knowledge verification, and upgradeable cryptography for DeFi on Base.

> **Status.** This repository describes a design and research direction. It is not a product manual. Every capability is labeled **Implemented**, **In development**, **Proposed**, or **Research**. Only **Implemented** items run in a live product. For current functionality, see the official website.

## Why this exists

DeFi infrastructure should not be permanently tied to today's cryptographic assumptions. Verification methods, privacy requirements, and threats change, so the architecture has to change with them.

The goal is to protect sensitive information (positions, order flow, strategy) while keeping outcomes verifiable against defined rules.

## Principles

| Principle | Meaning |
|---|---|
| Cryptographic agility | Components can be upgraded or replaced through defined interfaces. |
| Truth-protecting modularity | Sensitive data can stay private while the claims about it remain verifiable. |
| Privacy-preserving execution | Strategy and transaction details need not all be public. |
| Verifiable settlement | Outcomes can be checked independently against stated rules. |
| Future-ready security | The design anticipates changing assumptions, including post-quantum migration. |

Full text: [docs/PRINCIPLES.md](docs/PRINCIPLES.md).

## Architecture at a glance

```
DeFi applications        Trading · structured utility · financial applications
Privacy-preserving       Shielded execution · confidential computation
execution
Modular verification     ZK proofs · proof systems · verifier packages
Verifiable settlement    Defined outcomes and verification rules
Base and connected       Settlement environment and integrations
infrastructure
Cryptographic agility spans every layer: versioning, upgrades, migration.
```

Details and the five required interface specifications: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Where to start

- [docs/PRINCIPLES.md](docs/PRINCIPLES.md): the five principles.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): layers and interfaces.
- [docs/GLOSSARY.md](docs/GLOSSARY.md): definitions used throughout.
- [ROADMAP.md](ROADMAP.md): what is implemented, in development, proposed, or research.
- [governance/](governance/): ZENDEX Cryptographic Improvement Proposals (ZCIPs).
- [docs/CITATION-GUIDE.md](docs/CITATION-GUIDE.md): how to cite this repository.

## Proposals

Design changes are written as ZCIPs. [ZCIP-000](governance/ZCIP-000-process.md) defines the process and template. [ZCIP-001](governance/ZCIP-001-cryptographic-agility-principles.md) is the first proposal.

## Links

- Testnet: https://testnet.zendex.fi
- X: https://x.com/zendexfi
- This repository: https://github.com/infiniteezverse/zendex-cryptographically-agile-defi

## Contributing and security

- Changes: [CONTRIBUTING.md](CONTRIBUTING.md). Every technical claim needs a status label and a primary source.
- Vulnerabilities: do not open a public issue. Use the **Security** tab and choose **Report a vulnerability**. See [SECURITY.md](SECURITY.md).

## License

Business Source License 1.1 (BSL 1.1). Source-available: non-production use is permitted. Production use requires a commercial license until the Change Date (2030-12-15), after which the work converts to BSD-2-Clause. See [LICENSE](LICENSE).
