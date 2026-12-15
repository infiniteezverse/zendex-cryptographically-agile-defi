# ZENDEX: Cryptographically Agile DeFi

A ZK stack for future-proof DeFi, truth-protecting modularity, and verifiable private execution.

> **Status notice.** This repository describes ZENDEX's architectural vision and research direction. Proposed capabilities are not necessarily implemented or deployed. Every section is labeled **Implemented**, **In development**, **Proposed**, or **Research**. For current product functionality, integration status, and security assumptions, see the official product documentation.

## What this is

ZENDEX is building toward a model of decentralized finance in which privacy, cryptographic verification, and modular security infrastructure can change over time without rewriting the whole system.

DeFi infrastructure should not be permanently tied to today's cryptographic assumptions. It should be designed to evolve as verification methods, privacy requirements, threats, and computing capabilities change.

Cryptographic agility is not a claim that every future threat is already solved. It is a commitment to designing for change.

## The five principles

| Principle | Meaning |
|---|---|
| Cryptographic agility | Cryptographic components can be upgraded or replaced through defined interfaces. |
| Truth-protecting modularity | Sensitive information can stay private while important claims and outcomes remain verifiable. |
| Privacy-preserving execution | Transaction and strategy details need not all be publicly exposed. |
| Verifiable settlement | Execution outcomes can be checked independently against defined rules. |
| Future-ready security | Architecture anticipates changing cryptographic assumptions, including quantum-era risks. |

See [PRINCIPLES.md](docs/PRINCIPLES.md) for the full text.

## Where to start

- [ARCHITECTURE.md](docs/ARCHITECTURE.md): the layered model and its components.
- [ROADMAP.md](ROADMAP.md): what is implemented, in development, proposed, or research.
- [GLOSSARY.md](docs/GLOSSARY.md): consistent definitions for terms used here.
- [governance/](governance/): ZENDEX Cryptographic Improvement Proposals (ZCIPs).
- [SECURITY.md](SECURITY.md): disclosure process and security assumptions.
- [CITATION-GUIDE.md](docs/CITATION-GUIDE.md): how to cite this repository and its sources.
- [CONTRIBUTING.md](CONTRIBUTING.md): how to propose changes.

## Ecosystem context

- **ZENDEX** is the project this repository documents.
- **ZEN** and the **Horizen** ecosystem supply the underlying privacy and verification technology context.
- **Base** is the blockchain environment in which ZENDEX is developing its DeFi utility.

Exact technical responsibilities and integrations are defined in the official documentation, not here.

## Official links

- Website: *not yet listed here; see the official ZENDEX channels*
- X: https://x.com/zendexfi
- GitHub: https://github.com/infiniteezverse/zendex-cryptographically-agile-defi

## License

BSD-2-Clause. See [LICENSE](LICENSE).
