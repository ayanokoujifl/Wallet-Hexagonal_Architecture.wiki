# Wallet — Hexagonal Architecture

Short description: Project test for applying Hexagonal Architecture.

## Status / Badges
![build](https://img.shields.io/badge/build-passing-brightgreen)
![language](https://img.shields.io/badge/language-Java-orange)

## Overview
A quick summary of the architecture: core domain and use-cases in the center, inbound ports (controllers) and outbound ports (repositories, external clients) as interfaces, and adapters implementing those ports.

## Architecture diagram (Mermaid)
```mermaid
flowchart TB
  subgraph Core["Application Core"]
    Domain[Domain Model]
    UseCases[Use Cases / Services]
  end

  subgraph Ports["Ports (Interfaces)"]
    InboundPorts["Inbound Ports\n(e.g., Controller Interfaces)"]
    OutboundPorts["Outbound Ports\n(e.g., Repository Interfaces)"]
  end

  subgraph Adapters["Adapters / Infrastructure"]
    WebAdapter["Web Adapter\n(REST Controllers)"]
    RepoAdapter["Repository Adapter\n(JPA / DB)"]
    ExternalApiAdapter["External API Adapter"]
    TestAdapter["Test / Mock Adapters"]
  end

  Domain --> UseCases
  UseCases --> InboundPorts
  UseCases --> OutboundPorts
  InboundPorts --> WebAdapter
  OutboundPorts --> RepoAdapter
  OutboundPorts --> ExternalApiAdapter
  OutboundPorts --> TestAdapter

wallet-hexagonal/
├─ domain/
│  ├─ model/
│  └─ service/
├─ application/
│  ├─ port/
│  │  ├─ inbound/
│  │  └─ outbound/
│  └─ usecase/
├─ adapters/
│  ├─ inbound/
│  │  └─ rest/
│  └─ outbound/
│     └─ persistence/
├─ infrastructure/
│  └─ config/
├─ tests/
└─ README.md