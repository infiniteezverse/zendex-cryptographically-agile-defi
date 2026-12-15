# Principles

Status: **Proposed**. Reviewed by technical contributors before adoption, see [ZCIP-001](governance/ZCIP-001-cryptographic-agility-principles.md).

## 1. Cryptographic agility

Cryptographic systems should be designed to evolve.

- Verification mechanisms, proof systems, and cryptographic components have defined interfaces.
- Upgrade pathways exist wherever technically feasible.
- Verification policies are versioned.
- Upgrades are testable and auditable.
- Security assumptions are documented explicitly.

## 2. Truth-protecting modularity

Privacy should protect sensitive information without removing the ability to verify important claims and outcomes.

Modules have clear responsibilities for confidentiality, verification, execution, and settlement. Each module states what it protects and what it proves.

## 3. Privacy-preserving execution

Financial activity should not automatically require unrestricted public disclosure of every sensitive detail. Shielded and confidential execution can reduce unnecessary exposure while keeping appropriate verification.

## 4. Verifiable settlement

Privacy does not mean abandoning accountability. Systems should define how execution and settlement are checked against stated rules.

## 5. Future-ready security

DeFi infrastructure should anticipate changing security assumptions. This includes research into post-quantum cryptography, algorithm replacement, cryptographic migration, and long-term verification compatibility.

## What these principles do not claim

- They do not claim that any current system is quantum-resistant.
- They do not claim that privacy eliminates MEV or front-running.
- They do not claim that any proposed capability is deployed.
