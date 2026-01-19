# Curvium NATS Training

Welcome to the Curvium NATS Training repository. This hands-on training lab provides base files and configuration templates to help you learn NATS.io through practical lessons and exploration sessions.

**Note:** This repository contains supplementary lab files only. Complete classroom notes and instructor-led materials are provided separately during authorized training sessions.

## What is NATS?

[NATS](https://nats.io) is a high-performance, lightweight messaging system designed for cloud-native applications, IoT messaging, and microservices architectures. It supports multiple messaging patterns including:

- **Publish/Subscribe** - One-to-many message distribution
- **Request/Reply** - Synchronous communication patterns
- **Queue Groups** - Load-balanced message consumption
- **JetStream** - Persistence, replay, and exactly-once delivery

## Prerequisites

Before starting the training, ensure you have the following installed:

- **NATS Server** - [Installation guide](https://docs.nats.io/running-a-nats-service/introduction/installation)
- **NATS CLI** - [Installation guide](https://docs.nats.io/using-nats/nats-tools/nats_cli)
- **nsc** (NATS Security Tool) - For managing accounts and users: [Installation guide](https://docs.nats.io/using-nats/nats-tools/nsc)

### Quick Install (macOS)

```bash
brew install nats-server nats-io/nats-tools/nats nats-io/nats-tools/nsc
```

### Locations of NATS assets

NATS server: https://github.com/nats-io/nats-server 
NATS CLI: https://github.com/nats-io/natscli 
NATS NSC: https://github.com/nats-io/nsc

We need `nsc` for account and user management.
We need the `nats` CLI for everything else.

The NATS server `nats-server`, is a binary that contains the server. This server component contains the core and JetStream functionality.

### Verify Installation

```bash
nats-server --version
nats --version
nsc --version
```

## Repository Structure

```
nats-training/
├── README.md                       # This file
├── base/                           # Base cluster configuration (JWT-based auth)
│   ├── server1.config              # Server 1 cluster configuration
│   ├── server2.config              # Server 2 cluster configuration
│   └── server3.config              # Server 3 cluster configuration
└── imp_exp/                        # Import/Export lab exercises
    ├── server1_direct.config       # Direct account config (static accounts)
    ├── server2_direct.config
    ├── server3_direct.config
    ├── server1_indirect.config     
    ├── server2_indirect.config
    └── server3_indirect.config
```

## Base Configuration (`/base`)

The `base/` directory contains configuration files for a 3-node NATS cluster. These configurations provide a foundation for learning about:

- NATS clustering and high availability
- Server configuration options
- Security setup (accounts, users, and authorization)

**Note:** The base configurations do not include resolver pre-load configuration. You will configure authentication and authorization as part of the training exercises.

## Import/Export Lab (`/imp_exp`)

The `imp_exp/` directory contains configurations for learning cross-account communication:

- **Direct configs** - Static account definitions with inline users, exports, and imports
- **Indirect configs** - JWT-based authentication using `nsc`-managed accounts

These exercises cover:
- Service and stream exports/imports between accounts
- Cross-account JetStream and KV access
- Subject remapping with the `to:` clause

## Getting Started

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd nats-training
   ```

2. Review the base configuration files in the `base/` directory

3. Start a single NATS server for initial exploration:
   ```bash
   nats-server
   ```

4. In another terminal, test connectivity:
   ```bash
   nats pub test "Hello NATS"
   nats sub test
   ```

## Training Topics

The files used in this training covers the following areas:

1. **NATS Fundamentals** - Core concepts, messaging patterns
2. **Clustering** - Setting up and managing a NATS cluster
3. **Security** - Authentication, authorization, and TLS
4. **JetStream** - Persistent messaging and streaming
5. **Observability** - Monitoring and troubleshooting

This directory only contains the base files.

## Useful Resources

- [NATS Documentation](https://docs.nats.io)
- [NATS by Example](https://natsbyexample.com)
- [NATS GitHub](https://github.com/nats-io)

---

## License and Ownership

Copyright Curvium Group Limited. All rights reserved.

This repository and its contents are privately owned by Curvium Group Limited and are provided for use in authorized training sessions only. Redistribution or use outside of official Curvium training is not permitted without written consent.
