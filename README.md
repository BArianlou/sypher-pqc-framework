# SYPHER: Post-Quantum Cryptographic Intelligence & Dynamic Routing Engine

[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![C++20](https://img.shields.io/badge/C%2B%2B-20%20Standard-blue.svg)](https://en.cppreference.com/w/cpp/20)
[![Java 17](https://img.shields.io/badge/Java-17%20LTS-orange.svg)](https://aws.amazon.com/corretto/)
[![Post--Quantum](https://img.shields.io/badge/PQC-NIST%20FIPS%20203%20(ML--KEM)-green.svg)](https://csrc.nist.gov/pubs/fips/203/final)
[![Kafka](https://img.shields.io/badge/Apache%20Kafka-Distributed%20Ingestion-black.svg)](https://kafka.apache.org/)

**Architect:** Bijan Arianlou, MSEE  
**Role:** Principal Solutions & Systems Architect  
**Status:** Reference Architecture & Simulation Framework (v1.1)  
**Core Logic:** Hybrid Post-Quantum Key Encapsulation (ML-KEM/Kyber) + Deep Q-Network (DQN) Routing  

---

## 1. Architectural Intent
`SYPHER` is a modular, reinforcement-driven cryptographic routing framework designed to secure distributed data transport against Harvest Now, Decrypt Later (HNDL) quantum threats. Instead of relying on static cipher negotiation, `SYPHER` uses an adaptive Deep Q-Network (DQN) policy to evaluate cipher selection, encapsulation parameters, and routing behavior under changing network conditions such as packet variance, congestion, and distributed denial-of-service pressure.

The architecture specifies a hybrid cryptographic protocol implemented in this repository via a deterministic DHKEM simulation harness (`Kyber-768-Orchestrator-Mock`) engineered for drop-in native `liboqs` / FIPS 203 binding:
- **ML-KEM / Kyber-768 Interface (NIST FIPS 203):** Lattice-based post-quantum key encapsulation mechanism (KEM) interface contract (modeled via an X25519 + HKDF-SHA256 DHKEM baseline prior to native HSM/lattice library cutover).
- **X25519 Hybridization:** Classical elliptic-curve Diffie-Hellman baseline providing dual-layer security continuity.
- **AES-256-GCM:** Authenticated Encryption with Associated Data (AEAD) for payload confidentiality and tamper-evidence.
- **HKDF-SHA256:** Transcript-bound key derivation (`IKM = shared_key || ciphertext`) for deterministic symmetric key expansion.

### Cryptographic Viability Objective
The routing agent evaluates cryptographic and performance feasibility using a balanced scoring function:

```math
\text{ViabilityScore}_t = (w_1 \cdot \text{SecurityMargin}_t) - (w_2 \cdot \text{LatencyOverhead}_t) - (w_3 \cdot \text{PayloadOverhead}_t)
