# Personal Trust Agent

The **Personal Trust Agent (PTA)** is part of the **First Person Platform** — a user-owned identity, trust, and agent ecosystem where hosting is replaceable, identity is portable, and platform operators cannot impersonate users.

## What is this?

This repository is the home of the canonical specifications and (eventually) reference implementations for the First Person ecosystem, including:

- **DID-based identity** (`did:webvh`) generated and controlled client-side
- **Personal Network Manager (PNM)** — browser extension, mobile, and desktop clients that hold root control keys
- **Virtual Trust Agent (VTA)** — hosted, self-hosted, or third-party agents that act on behalf of the user without ever holding root keys
- **Credential Wallet** with encrypted storage and verifiable credentials
- **Recovery system** based on profiles (recovery cards, cloud keyrings, trusted contacts, hardware tokens, Shamir / future MPC)
- **Mediator services** for encrypted message routing
- **Portability guarantees** — export/import of wallet, DID history, recovery policy, and VTA configuration across providers, including self-hosting on a Raspberry Pi

## Goals

User ownership, portability, recovery without custody, hosted convenience, self-hosting, interoperability, DID-based authentication, and encrypted cloud wallets.

## Non-Goals

Building a blockchain, forcing self-hosting, requiring crypto expertise, or exposing users to raw keys.

## Status

Early draft. The current source of truth is the RFC master specification:

- [specs/RFCv0.9.md](specs/RFCv0.9.md)

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
