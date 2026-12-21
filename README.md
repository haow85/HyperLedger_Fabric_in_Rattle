# fabric-rt

A rewrite of the **Hyperledger Fabric core transaction pipeline** in
[Rattle](https://github.com/anthropics/rattle), Anthropic's Rust-like dependently typed
systems language (research preview, released 2026-12-17).

The port is written in Rattle's **Rust dialect** (`#![dialect(Rust)]`), so the compiler
proves memory safety automatically without hand-written contracts.

> **Scope.** This is a single-process model of Fabric's core ledger/endorsement/ordering
> pipeline, not a drop-in replacement for Fabric. See [Limitations](#limitations).

## What it does

The demo in `src/main.rt` simulates one channel with two organizations, two peers, an
orderer, and the `asset` sample chaincode:

1. Client builds and signs a proposal.
2. Endorsing peers simulate the chaincode against committed world state, record a
   read-write set (keys + versions), and sign the result.
3. Client assembles the transaction from endorsements, signs it, and broadcasts it to the
   orderer.
4. The orderer batches transactions and cuts a block when the batch limit is reached
   (or on `flush()`, the batch-timeout path).
5. Every peer validates the block and commits it: block-header chain, client signature,
   endorsement policy, then MVCC read-version checks.

The demo shows:

- normal transactions (`InitLedger`, `CreateAsset`) -> `VALID`
- a concurrent transfer pair -> first commits, second gets `MVCC_READ_CONFLICT`
- a transfer endorsed by only one organization -> `ENDORSEMENT_POLICY_FAILURE`, world
  state unchanged
- range query (`GetAllAssets`), key history, asset deletion, and per-peer ledger height

## Fabric component mapping

| Fabric (Go) | fabric-rt (Rattle) |
|---|---|
| `common.Block`, `BlockHeader`, `BlockData` | `src/fabric/block.rt` (`Block`, `BlockHeader`) |
| `protos.Transaction`, `ChannelHeader`, `SignatureHeader` | `src/fabric/block.rt` (`Transaction`) |
| `protos.ChaincodeInvocationSpec` | `src/fabric/block.rt` (`ChaincodeInvocation`) |
| `protos.Endorsement`, `ProposalResponse` | `src/fabric/block.rt`, `src/fabric/endorser.rt` |
| `kvrwset.KVRWSet` | `src/fabric/rwset.rt` (`ReadWriteSet`, `KVRead`, `KVWrite`) |
| `msp.MSPManager`, `msp.Identity`, BCCSP | `src/fabric/identity.rt` (simplified identity + toy MAC) |
| `common/policies.SignaturePolicyEnvelope` | `src/fabric/policy.rt` (`SignedBy`, `All`, `Any`, `NOf`) |
| `core/chaincode/shim` | `src/fabric/chaincode.rt` (`Chaincode`, `ChaincodeStub`) |
| `core/endorser` | `src/fabric/endorser.rt` |
| `orderer` (Broadcast/Deliver, block cut) | `src/fabric/orderer.rt` (single-process sequencer) |
| `core/committer`, `core/ledger/kvledger` | `src/fabric/committer.rt`, `src/fabric/ledger.rt` |
| `core/peer`, `core/comm` | `src/fabric/peer.rt`, `src/fabric/network.rt` (in-process) |
| sample chaincode (fabcar / commercial-paper) | `src/fabric/asset.rt` (`AssetChaincode`) |

## Project layout

```
.
├── BUILD.bazel            # rattle_library (fabric_core), rattle_binary (fabric_rt), rattle_test (tests)
├── MODULE.bazel           # Bazel module referencing a local Rattle checkout
├── .bazelversion          # 9.3.1
└── src/
    ├── lib.rt             # library crate root (pub mod fabric; #[cfg(test)] mod tests)
    ├── main.rt            # demo binary
    ├── tests.rt           # 10 unit tests
    └── fabric.rt          # module list
        └── fabric/
            ├── crypto.rt      # SHA-256, hex, toy authenticator
            ├── codec.rt       # deterministic binary encoding
            ├── rwset.rt       # versions, KV read/write sets, composite keys
            ├── identity.rt    # Role, Identity, Signer, MspRegistry
            ├── events.rt      # ChaincodeEvent
            ├── block.rt       # Transaction, Endorsement, Block, tx IDs/digests
            ├── policy.rt      # EndorsementPolicy
            ├── ledger.rt      # blocks, versioned world state, history, MVCC
            ├── chaincode.rt   # Chaincode trait, ChaincodeStub, ChaincodeRegistry
            ├── asset.rt       # sample asset chaincode
            ├── endorser.rt    # Proposal, endorse(), assemble_transaction()
            ├── orderer.rt     # batching orderer
            ├── committer.rt   # validation codes, commit_block()
            ├── peer.rt        # Peer
            └── network.rt     # FabricNetwork (submit / query / flush)
```

## Building and running

Rattle currently supports **x86-64 Linux with AVX2 only** and has no package registry;
building the compiler from source takes roughly 4-6 hours (12 cores, 32 GiB RAM, Bazel,
Rust, GCC). See the Rattle README for details.

```sh
# 1. Clone Rattle next to this repository and bootstrap its compiler.
git clone https://github.com/anthropics/rattle ../rattle
(cd ../rattle/rattle && ./bootstrap.sh)      # produces ../rattle/rattle/build/rattle

# 2. Build, test and run this project (Bazel 9.3.1, see .bazelversion).
bazel build //:fabric_rt
bazel-bin/fabric_rt/fabric_rt
bazel test //:tests
```

If your Rattle checkout is elsewhere, adjust `local_path_override` in `MODULE.bazel`.

## Verification status

- The logic was mirrored to a temporary Cargo project (`.rt` -> `.rs`, dialect attribute
  stripped) and checked with Rust 2024: **10/10 tests pass** and the demo output is
  deterministic.
- The project has **not yet been built or proved with the real `rattle` compiler** in this
  environment (Windows, no WSL/Bazel, no GitHub access from the shell). The Bazel rules
  and crate layout follow Rattle's documented external-module pattern.
- Rattle's Rust dialect provides automatic memory-safety proofs. Functional AnTT
  contracts/proofs (for example "transfer preserves total asset value") are not written
  yet.

## Limitations

Not covered by this port:

- Raft/BFT consensus and multi-node ordering, gossip and discovery
- gRPC/protobuf transport, TLS
- Docker chaincode containers and the full chaincode lifecycle
- Real X.509/CA/MSP certificates and BCCSP asymmetric cryptography (ECDSA, AES, PKCS11)
- CouchDB rich queries, private data collections
- `configtx`/genesis channel creation and config updates
- Event Deliver service, Gateway

The signing in `crypto.rt` is a **symmetric toy MAC** (`sha256(domain || secret || msg)`)
standing in for ECDSA. It is only meant for the single-process simulator and provides no
public-key security. Rattle itself is an unmaintained, unaudited research preview and is
not intended for production use.
