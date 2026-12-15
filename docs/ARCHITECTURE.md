# Architecture

Status: **Conceptual**. This is an architectural framework. It is not a description of a deployed ZENDEX implementation.

## Layered model

```
DeFi applications        Trading · structured utility · financial applications
        │
Privacy-preserving       Shielded execution · confidential computation
execution
        │
Modular verification     ZK proofs · proof systems · verifier packages
framework
        │
Verifiable settlement    Defined execution outcomes and verification rules
        │
Base and connected       Settlement environment and integrations
infrastructure
        ▲
        │  Cryptographic agility spans all layers:
        │  versioning · upgrades · algorithm replacement · post-quantum research
```

## Layer responsibilities

| Layer | Responsibility | Status |
|---|---|---|
| Privacy | Protect sensitive transaction and execution information | Proposed |
| Execution | Confidential or shielded execution, reducing unnecessary exposure | Proposed |
| Proof and verification | Prove validity of defined statements without disclosing underlying data | Research |
| Settlement | Establish and verify transaction outcomes | Proposed |
| Cryptographic agility | Interfaces, versioning, upgrade policy, migration procedures | Proposed |

## Required specifications

These documents define the interfaces the architecture depends on. None is final.

- **A. Proof-system interface.** Proof generation requirements, public inputs, verification inputs, proof formats, version identifiers, verification outcomes.
- **B. Verifier package interface.** Supported proof system, cryptographic dependencies, version, security assumptions, compatibility requirements, audit status, deprecation policy.
- **C. Cryptographic upgrade interface.** How an old verification method is replaced without silently changing the meaning of an existing financial operation.
- **D. Security and migration policy.** Upgrade authorization, backward compatibility, emergency response, key and parameter migration, deprecation and sunset.
- **E. Quantum readiness interface.** How new cryptographic algorithms are evaluated for compatibility with the stack.

## A note on post-quantum algorithms

Post-quantum algorithms are not automatically interchangeable with existing ZK proof systems. They can change performance, proof size, verification cost, circuit design, and interoperability. Trade-offs are documented per candidate. A single algorithm switch is not assumed to solve the problem.
