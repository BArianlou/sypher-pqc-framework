# SYPHER: Post-Quantum Cryptographic Intelligence & Dynamic Routing Engine

**Architect:** Bijan Arianlou, MSEE  
**Role:** Principal Solutions & Systems Architect  
**Status:** Public Reference Architecture & Simulation Harness (v1.1)  
**Core Logic:** Hybrid Post-Quantum Key Encapsulation Interface (**ML-KEM / Kyber-768**, **X25519 + HKDF-SHA256** DHKEM baseline) + Deep Q-Network (DQN) Routing

---

## 1. Architectural Intent
`SYPHER` is a modular, reinforcement-driven cryptographic routing framework designed to prepare distributed data transport against Harvest Now, Decrypt Later (HNDL) quantum threats. Instead of relying solely on static cipher negotiation, `SYPHER` uses an adaptive Deep Q-Network (DQN) policy to evaluate cipher selection, encapsulation parameters, and routing behavior under changing network conditions such as packet variance, congestion, and denial-of-service pressure.

The architecture specifies a hybrid cryptographic protocol implemented in this repository via a deterministic DHKEM simulation harness (`Kyber-768-Orchestrator-Mock`) engineered for drop-in native `liboqs` / FIPS 203 binding:
- **ML-KEM / Kyber-768 Interface (NIST FIPS 203):** Post-quantum lattice-based Key Encapsulation Mechanism (KEM) interface contract (modeled via an X25519 + HKDF-SHA256 DHKEM baseline prior to native HSM/lattice library cutover).
- **X25519 Hybridization:** Classical elliptic-curve Diffie-Hellman baseline providing dual-layer security continuity.
- **AES-256-GCM:** Authenticated Encryption with Associated Data (AEAD) for payload confidentiality and tamper-evidence.
- **HKDF-SHA256:** Transcript-bound key derivation (`IKM = shared_key || ciphertext`) for deterministic symmetric key expansion.

### Cryptographic Viability Objective
The routing agent evaluates cryptographic and performance feasibility using a balanced scoring function:

$$\text{Viability\_Score}_t = (w_1 \cdot \text{Security\_Margin}_t) - (w_2 \cdot \text{Latency\_Overhead}_t) - (w_3 \cdot \text{Payload\_Overhead}_t)$$

Weights $w_1, w_2, w_3$ adjust dynamically based on congestion indicators and endpoint telemetry.

---

## 2. Multi-Runtime Architecture
`SYPHER` defines a polyglot execution topology separating RL decision logic, enterprise integration, and low-latency safety controls:
- **Python 3.10 — Adaptive Reinforcement Learning & KEM Core:** TensorFlow/Keras DQN policy model with Huber loss stabilization, experience replay, Gymnasium simulation, and the `SypherKEM` DHKEM simulation harness.
- **Java 17 — Enterprise Integration Gateway (Reference Specification):** Spring Boot and Kafka stream consumers handling encrypted state vectors and telemetry metadata through non-blocking reactive pipelines (`CompletableFuture`).
- **C++20 — Low-Latency Native Hardware Guard (Reference Specification):** Zero-allocation, cache-line-aligned (64-byte) atomic ring buffers providing deterministic $O(1)$ memory residency and real-time operational guardrails.

---

## 3. Protocol Handshake Sequence
`SYPHER` establishes authenticated, forward-secure sessions using a hybrid KEM workflow matching `SypherKEM`:
1. **Receiver Keypair Provisioning:** Provisions a 32-byte static receiving keypair (`generate_keypair()`).
2. **Sender Ephemeral Key Generation & Encapsulation:** Generates a fresh ephemeral keypair per session and executes scalar-product key exchange against the receiver's public key (`encapsulate()`).
3. **HKDF-SHA256 Transcript Binding:** Binds the shared secret and emitted ciphertext (`shared_key + ciphertext`) into a unified 32-byte symmetric key (`info=b"sypher-pqc-kem"`).
4. **AEAD Channel Encryption:** Encrypts payloads using `AES-256-GCM` with unique nonces/IVs and authenticated metadata.
5. **Adaptive Policy Evaluation:** The DQN agent monitors RTT, throughput, and drop rates to adjust encapsulation strategy and key refresh intervals.

---

## 4. Core Capabilities
- **PQC Migration Readiness:** `ML-KEM / Kyber-768` interface architecture aligned with NIST FIPS 203 migration standards, backed by an `X25519` DHKEM baseline harness.
- **Forward Secrecy & Ciphertext Binding:** Ephemeral sender keys with ciphertext-bound `HKDF-SHA256` derivation preventing ciphertext substitution.
- **Adaptive Routing Decisions:** DQN policy evaluates cipher and routing tradeoffs against real-time network telemetry.
- **Replay Protection & Nonce Hygiene:** `AES-256-GCM` authenticated headers enforce message integrity and replay defense.
- **Deterministic Guardrail Architecture:** Separates RL policy evaluation from low-latency native memory and SLA circuit breakers.

---

## 5. Repository Architecture
```text
sypher-pqc-framework/
├── .github/
│   └── workflows/
│       ├── polyglot_ci.yml         # Runtime validation and linting
│       └── security_audit.yml      # Static analysis and security checks
├── src/
│   ├── ml_engine/                  # Python DQN policy graphs, Gymnasium MDP & SypherKEM
│   ├── java_gateway/               # Spring Boot / Kafka integration reference wrappers
│   └── native_cpp/                 # C++20 lock-free ring buffer reference specifications
├── tests/
│   ├── test_kem_handshake.py       # KEM encapsulation & decapsulation equivalence checks
│   └── test_cpp_ring_buffer.cpp    # Concurrency and cache-alignment checks
├── Dockerfile                      # Multi-stage container build
├── requirements.txt                # Pinned Python dependencies
└── README.md                       # Architectural specification and documentation
