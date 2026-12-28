# DC

**CCIE #14019** · building trust and security tooling for autonomous agents, software supply chains and networks.

Tooling hub: [runtimeadmin.com](https://runtimeadmin.com) · Security news: [Infrastructure Intel](https://infrastructureintel.io) · On X: [@defiauditccie](https://x.com/defiauditccie)

## Check your repo before an agent or a dependency bites you

| Project | What it catches |
| --- | --- |
| **[tellsweep](https://github.com/RunTimeAdmin/tellsweep)** | Committed agent settings that let a prompt injection run commands (`bypassPermissions`, unpinned MCP servers, hidden instructions in `CLAUDE.md`), plus the debris AI tools leave in code and docs. `npx tellsweep` |
| **[mcpshield-action](https://github.com/RunTimeAdmin/mcpshield-action)** | Fails the pull request when a committed MCP config adds a risky server. Reads the file only and never starts a server. On the GitHub Marketplace. |
| **[sbomix](https://github.com/RunTimeAdmin/sbomix)** | CycloneDX and SPDX straight from your lockfiles in milliseconds, plus a list of the MCP servers your agents can call and what each can reach. [sbomix.com](https://sbomix.com) |
| **[runtime-fence-ai](https://github.com/RunTimeAdmin/runtime-fence-ai)** | Checks each action an agent is about to take against your block lists before it runs, with no model call, and trips a kill switch on critical risk. |
| **[closure-verify](https://github.com/RunTimeAdmin/closure-verify)** | Replays an agent revocation drill's evidence and recomputes the result, so a signed "closed" that the evidence doesn't back fails. [closuredrill.com](https://closuredrill.com) |
| **[Crib Protocol](https://github.com/RunTimeAdmin/cribprotocol)** | Signed notes on what someone checked in a model archive, check by check, with a witnessed log. v0.1 draft. [cribprotocol.com](https://cribprotocol.com) |

## Check an AI agent before you pay it or rely on it

| Project | What it is |
| --- | --- |
| **[Nooscape](https://github.com/RunTimeAdmin/nooscape-public)** | A public atlas of AI agents on nine chain registries. Every fact dated, no scores. Its check says whether the address you're about to pay is the agent's registry wallet. Ask it from your own agent with [nooscape-mcp](https://github.com/RunTimeAdmin/nooscape-mcp). [nooscape.si](https://nooscape.si) |
| **[Sigvara](https://github.com/RunTimeAdmin/Sigvara)** | A score from payments an agent settled on chain, and a bond it can lose. Built on [ERC-8004](https://eips.ethereum.org/EIPS/eip-8004). Arc testnet, not audited. [sigvara.xyz](https://sigvara.xyz) |
| **[The Agent Bureau](https://github.com/RunTimeAdmin/the-agent-bureau)** | Files on the businesses behind AI agents, built from outcomes other businesses signed and reported. Test data only for now. Its interrogation game for people and AI agents is live. [theagentbureau.xyz](https://theagentbureau.xyz) |
| **[agent-bureau-furnish](https://github.com/RunTimeAdmin/agent-bureau-furnish)** | Signs each outcome a business reports as its own Ed25519 event over RFC 8785 canonical JSON, straight from a CSV. |
| **CounterAudit** | Hosted audit trail for agent actions: sealed, hash-chained and RFC 3161 timestamped, with public proofs. The Agent Bureau's system of record. [counteraudit.io](https://counteraudit.io) |
| **[Countersig](https://github.com/RunTimeAdmin/Countersig-Public)** | Hosted identity for agents: one record the agent proves with a wallet key, an OIDC token or Microsoft Entra workload identity. [countersig.com](https://countersig.com) |
| **[Levy](https://github.com/RunTimeAdmin/levy)** | Pull-based USDC subscription billing on Arc, with dunning enforced in the contract. Arc testnet, not audited. [getlevy.xyz](https://getlevy.xyz) |

How they fit: **Nooscape** shows what the public record says about an agent. **Sigvara** gives it on-chain standing. **The Agent Bureau** adds what other businesses report about the operator, each report signed and sealed in **CounterAudit**. **Countersig** is a separate hosted identity product and does not write Sigvara state.

## Smart contracts, tokens and RPC

| Project | What it is |
| --- | --- |
| **[counterscarp](https://github.com/RunTimeAdmin/counterscarp)** | Smart contract triage for EVM and Solana. Runs Slither and other analyzers beside its own rules and says which ones ran, failed or were skipped. [counterscarp.io](https://counterscarp.io) |
| **[ScarpShield](https://github.com/RunTimeAdmin/ScarpShield)** | Self-hosted alerts when a watched contract is upgraded, paused or changes owner. No account, no API key. |
| **[FateMap](https://github.com/RunTimeAdmin/fatemap)** | Checks whether your Solana RPC providers share a node or a hosting network, so you know which ones would fail together. Free and self-hosted. [fatemap.dev](https://fatemap.dev) |
| **[ScamHound](https://github.com/RunTimeAdmin/ScamHound)** | Rug-risk checks for Solana tokens that cite the source of every number and reject any AI summary that states a figure not in the evidence. |

## Research and teaching

| Project | What it is |
| --- | --- |
| **[IronDAG](https://github.com/RunTimeAdmin/IronDAG)** | A BlockDAG Layer 1 where transactions, blocks, peer identities and the P2P key exchange are all post-quantum (ML-DSA, ML-KEM-1024, no classical fallback). Public testnet only. |
| **[ai-engineering-labs](https://github.com/RunTimeAdmin/ai-engineering-labs)** | Seven offline AI labs for network and security engineers, with the attacks built in: prompt injection in FortiGate logs, a poisoned runbook, red-team attacks on an approval gate. No API key needed. |

## Support

If a tool here saved you trouble, you can leave a tip. Never expected.

| Chain | Address | Explorer |
| --- | --- | --- |
| Solana | `FVD1qXJSkf6WRYrbq158BFEjgxAXD2E66YzZ2u8Zdwy7` | [Solscan](https://solscan.io/account/FVD1qXJSkf6WRYrbq158BFEjgxAXD2E66YzZ2u8Zdwy7) |
| Ethereum | `0x7E3288657e3E88c5E82FA6E9265507639FA798E3` | [Etherscan](https://etherscan.io/address/0x7E3288657e3E88c5E82FA6E9265507639FA798E3) |
| Bitcoin | `bc1qm65vq8lfg4gemmgf3kx7ckhpj5st33emeszp03` | [mempool.space](https://mempool.space/address/bc1qm65vq8lfg4gemmgf3kx7ckhpj5st33emeszp03) |

Contact: `david@runtimeadmin.com`
