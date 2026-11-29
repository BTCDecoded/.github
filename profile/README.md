# BTCDecoded

> ## Governance is not activated
>
> Governance rules are not enforced. The keys are test keys. A governance signature does not block a merge.
>
> The `blvm` node is the product. Release status is [System Status](https://github.com/BTCDecoded/.github/blob/main/SYSTEM_STATUS.md).

This organization holds the BLVM stack, its modules, and the subjects that sit under that work.

**Bitcoin Commons** is one of those subjects. It is the forkable governance framework, the [Bitcoin Commons Compact](https://github.com/BTCDecoded/governance/blob/main/COMPACT.md), and the site at [thebitcoincommons.org](https://thebitcoincommons.org). The technical rules live in the [governance](https://github.com/BTCDecoded/governance) repository. Governance activation waits on Phase 2.

**🌐 [btcdecoded.org](https://btcdecoded.org)** | **📚 [Documentation](https://docs.btcdecoded.org/blvm)** | **📜 [Compact](https://github.com/BTCDecoded/governance/blob/main/COMPACT.md)** | **📊 [System Status](https://github.com/BTCDecoded/.github/blob/main/SYSTEM_STATUS.md)**

## The work

**BLVM** is the stack and the node. Specifications and implementations for a Bitcoin-compatible node: the Orange Paper, [blvm-consensus](https://github.com/BTCDecoded/blvm-consensus), [blvm-spec-lock](https://github.com/BTCDecoded/blvm-spec-lock), and the rest of the tiered stack below. Scope is in [System Status](https://github.com/BTCDecoded/.github/blob/main/SYSTEM_STATUS.md) and in each repository README.

**Bitcoin Commons**, under that stack, applies intended cryptographic enforcement to development governance, on Elinor Ostrom's commons principles. What is verified and active today is in the [Compact](https://github.com/BTCDecoded/governance/blob/main/COMPACT.md) and [System Status](https://github.com/BTCDecoded/.github/blob/main/SYSTEM_STATUS.md).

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
