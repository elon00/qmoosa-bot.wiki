# ⚡ Welcome to the Qmoosa Bot Wiki

> **Qmoosa Bot** is an enterprise-grade, decentralized **Autonomous Agentic Super-OS** engineered with Full Computer Screen Control, Conway Automaton Workflow Engine, Multi-Model Routing, Post-Quantum Cryptography, RFC HTTP 402 Micropayment Bazaar, and Dynamic QR Multi-Wallet Rails.

[![CI Pipeline](https://github.com/elon00/qmoosa-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/elon00/qmoosa-bot/actions)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Framework: Flutter](https://img.shields.io/badge/Frontend-Flutter_3.47-02569B.svg)](https://flutter.dev)
[![Backend: Serverpod](https://img.shields.io/badge/Backend-Serverpod_Dart-00E676.svg)](https://serverpod.dev)
[![PQC: FIPS 203/204](https://img.shields.io/badge/Security-PQC_ML--KEM_%2F_ML--DSA-9C27B0.svg)](https://csrc.nist.gov/pubs/fips/203/final)
[![Protocol: RFC x402](https://img.shields.io/badge/Protocol-x402_Payment_Required-00f0ff.svg)](https://github.com/x402/standards)

---

## 🏛️ Master Architecture Diagram

```mermaid
flowchart TD
    subgraph UI ["Client Layer (Flutter Cross-Platform)"]
        F1["Live Screen Canvas (WebRTC)"]
        F2["Conway Swarm Visualizer"]
        F3["x402 Bazaar Storefront"]
        F4["Multi-Wallet & Dynamic QR Pay"]
    end

    subgraph Backend ["Backend & Middleware Layer (Serverpod / Dart)"]
        S1["Agent Endpoint (WebSockets)"]
        S2["Screen Control Endpoint"]
        S3["x402 Bazaar Endpoint"]
        S4["Wallet & QR Endpoint"]
    end

    subgraph Core ["Cognitive & Emergent Swarm Core"]
        C1["Conway Automaton Lattice Engine"]
        C2["Multi-Model Router (Claude, Gemini, Grok, DeepSeek)"]
        C3["Agent Mesh Team (CEO, Scout, Operator, Auditor)"]
    end

    subgraph Screen ["Execution & Action Plane"]
        E1["Visual Grounding Engine (x, y)"]
        E2["Screen Driver (Bézier Trajectory & Jitter)"]
        E3["Anti-Detect / Stealth Sandbox"]
    end

    subgraph Economy ["Autonomous Economic & Security Mesh"]
        EC1["x402 Bazaar Protocol (RFC HTTP 402)"]
        EC2["NIST PQC Suite (ML-KEM & ML-DSA)"]
        EC3["Multi-Wallet Rail (Solana, Algorand, EVM, Lightning)"]
        EC4["Dynamic QR Generator (UPI, Crypto Pay)"]
        EC5["Global Tokenomics (50% Fee Burn & Staking)"]
    end

    UI <--> Backend
    Backend <--> Core
    Core <--> Screen
    Screen <--> Economy

