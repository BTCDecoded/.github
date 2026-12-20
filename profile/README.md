# BTCDecoded

**The cited record of Bitcoin.** Search. Read. Verify.

BTCDecoded builds:

- **Intelligence** gives search and cited answers from Bitcoin's public record. [btcdecoded.org/intelligence](https://btcdecoded.org/intelligence/)
- **BLVM** is an independent Bitcoin full node that implements the Bitcoin Commons spec. [btcdecoded.org/install](https://btcdecoded.org/install/)

**Bitcoin Commons** publishes the spec and its governance model. It is not another name for BLVM. [thebitcoincommons.org](https://thebitcoincommons.org)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/brand/btcdecoded-stacked-lockup-on-dark.svg?raw=true">
    <img alt="BTCDecoded" src="../assets/brand/btcdecoded-stacked-lockup-on-light.svg?raw=true" width="420">
  </picture>
</p>

> ## Governance is not activated
>
> Governance rules are not enforced. The keys are test keys. A governance signature does not block a merge.
>
> Release status is [System Status](https://github.com/BTCDecoded/.github/blob/main/SYSTEM_STATUS.md).

**🌐 [btcdecoded.org](https://btcdecoded.org)** | **📚 [Documentation](https://docs.btcdecoded.org/blvm)** | **📜 [Compact](https://github.com/BTCDecoded/governance/blob/main/COMPACT.md)** | **📊 [System Status](https://github.com/BTCDecoded/.github/blob/main/SYSTEM_STATUS.md)**

## The work

**BLVM** is the node and its stack: [blvm-consensus](https://github.com/BTCDecoded/blvm-consensus), [blvm-spec-lock](https://github.com/BTCDecoded/blvm-spec-lock), and the rest of the tiered stack below. Scope is in [System Status](https://github.com/BTCDecoded/.github/blob/main/SYSTEM_STATUS.md) and in each repository README.

**Bitcoin Commons** publishes the written consensus rules (the Orange Paper and the Consensus Spec) and a forkable governance model built on Elinor Ostrom's commons principles. What is verified and active today is in the [Compact](https://github.com/BTCDecoded/governance/blob/main/COMPACT.md) and [System Status](https://github.com/BTCDecoded/.github/blob/main/SYSTEM_STATUS.md).

## Architecture

![BLVM Stack Architecture](https://thebitcoincommons.org/assets/images/stack.png)

The stack has six tiers.

1. **Orange Paper** (blvm-spec), the mathematical foundation
2. **Consensus** ([blvm-consensus](https://github.com/BTCDecoded/blvm-consensus)), the consensus implementation, with BLVM Specification Lock and tests (scope per repository and [System Status](https://github.com/BTCDecoded/.github/blob/main/SYSTEM_STATUS.md))
3. **Protocol** (blvm-protocol), the core protocol abstraction
4. **Node** (blvm-node), the full Bitcoin node
5. **SDK** (blvm-sdk), tools and primitives
6. **Governance** (governance), the Bitcoin Commons framework

## Current Status

**Phase 1: Infrastructure Complete** ✅

The node is the beta product. Governance is not activated. Governance activation waits on Phase 2.

## Repositories

### Core Infrastructure
- [`blvm-spec`](https://github.com/BTCDecoded/blvm-spec) - Orange Paper (mathematical foundation)
- [`blvm-spec-lock`](https://github.com/BTCDecoded/blvm-spec-lock) - Formal verification tooling
- [`blvm-consensus`](https://github.com/BTCDecoded/blvm-consensus) - Consensus layer ([blvm-spec-lock](https://github.com/BTCDecoded/blvm-spec-lock), tests, and related assurance, scope per repository and **System Status**)
- [`blvm-protocol`](https://github.com/BTCDecoded/blvm-protocol) - Protocol abstraction layer
- [`blvm-node`](https://github.com/BTCDecoded/blvm-node) - Full Bitcoin node implementation
- [`blvm-sdk`](https://github.com/BTCDecoded/blvm-sdk) - Developer toolkit
- [`blvm-commons`](https://github.com/BTCDecoded/blvm-commons) - Cryptographic governance enforcement
- [`governance`](https://github.com/BTCDecoded/governance) - Governance configuration and fork registry
- [`blvm`](https://github.com/BTCDecoded/blvm) - Binary wrapper

### Official Modules
- [`blvm-governance`](https://github.com/BTCDecoded/blvm-governance) - Governance module ([docs](https://docs.btcdecoded.org/blvm/modules/governance-module.html))
- [`blvm-lightning`](https://github.com/BTCDecoded/blvm-lightning) - Lightning Network integration ([docs](https://docs.btcdecoded.org/blvm/modules/lightning.html))
- [`blvm-mesh`](https://github.com/BTCDecoded/blvm-mesh) - Mesh networking module ([docs](https://docs.btcdecoded.org/blvm/modules/mesh.html))
- [`blvm-stratum-v2`](https://github.com/BTCDecoded/blvm-stratum-v2) - Stratum V2 mining protocol ([docs](https://docs.btcdecoded.org/blvm/modules/stratum-v2.html))

## Getting Started

1. **Read** the [documentation](https://docs.btcdecoded.org/blvm).
2. **Install** pre-built `blvm` binaries and packages from [GitHub Releases](https://github.com/BTCDecoded/blvm/releases). The install walkthrough is [btcdecoded.org/install](https://btcdecoded.org/install).
3. **Status.** Check [SYSTEM_STATUS.md](https://github.com/BTCDecoded/.github/blob/main/SYSTEM_STATUS.md) for verified implementation status.
4. **Commons.** The governance subject is at [thebitcoincommons.org](https://thebitcoincommons.org).
5. **Explore** repository READMEs for component-specific information.

## Support

- **Issues**: GitHub issues for bugs and feature requests
- **Discussions**: GitHub discussions for questions
- **Security**: Report security issues privately to maintainers

## License

MIT License - see individual repository LICENSE files for details.
