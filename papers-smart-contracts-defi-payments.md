# Research papers: smart contract vulnerabilities, DeFi, payments

Curated 2026-10-30. Status column: `todo` / `skimmed` / `read` / `notes`.
Most entries are arXiv preprints; venue is listed where known. Verify the submission date on each arXiv page before citing.

## 1. Smart contract vulnerability detection

| Paper | Venue / date | Why it matters | Status |
|---|---|---|---|
| [When LLM Architectures Meet Smart Contract Vulnerability Detection: a Replication Study](https://arxiv.org/abs/2610.38621) | arXiv, Oct 2026 | Replicates the GPT-4 detection study on other model families. Confirms high-recall / low-precision pattern. Good baseline for what LLM auditors actually do. | todo |
| [SAEFUZZ: Statically Guided Evolutionary Fuzzing](https://arxiv.org/pdf/2608.15151) | arXiv, Aug 2026 | Static analysis steers a fuzzer toward likely-vulnerable paths. | todo |
| [Knowledge Over Parameters: Evolving Smart Contract Vulnerability Detection (EvoVuln)](https://arxiv.org/abs/2607.01742) | arXiv, Jul 2026 | Few-shot detection by evolving procedural knowledge instead of fine-tuning. 71% macro F1 across 5 vuln classes. | todo |
| [Knowdit: Agentic Vulnerability Detection with Auditing Knowledge Summarization](https://arxiv.org/abs/2603.26270) | arXiv, Mar 2026 | Builds a knowledge graph from historical human audit reports and uses it to drive an agent. Closest to how real audit firms work. | todo |
| [Robust Detection via Contrastive Learning-Enhanced Granular-ball Training (CGBC)](https://arxiv.org/abs/2603.27734) | arXiv, Mar 2026 | DL detector robust to scarce labels. | todo |
| [An empirical analysis of vulnerability detection tools for Solidity](https://arxiv.org/abs/2505.15756) | arXiv, rev. May 2026 | Head-to-head of Slither, Mythril, etc. Large accuracy variance between tools. Read before trusting any single scanner. | todo |
| [Penetrating the Hostile: Detecting DeFi Exploits through Cross-Contract Analysis](https://arxiv.org/pdf/2511.00408) | arXiv, Nov 2025 | Vulnerabilities that only appear across contract boundaries. | todo |
| [Enforcing Control Flow Integrity on DeFi Smart Contracts](https://arxiv.org/pdf/2504.05509) | arXiv, 2025 | CFI as a runtime defense against reentrancy-style control hijacks. | todo |
| [Demystifying Invariant Effectiveness for Securing Smart Contracts](https://arxiv.org/pdf/2404.14580) | arXiv, 2024 | Which runtime invariants would actually have stopped past exploits. Foundational. | todo |

## 2. LLM / agent-based auditing

| Paper | Venue / date | Why it matters | Status |
|---|---|---|---|
| [Demystifying Agent Skills for Smart Contract Auditing](https://arxiv.org/abs/2609.29454v1) | arXiv, Sep 2026 | Evaluates 83 audit "skills" for Claude Code and Codex on EVMBench. Finds skill triggering is the bottleneck. | todo |
| [Decoupled Smart Contract Audits: Lightweight LLM Framework via Distillation and Aggregation](https://arxiv.org/abs/2606.03128) | IEEE ICWS 2026 | Four-stage pipeline using 0.6B to 4B open models. Reports "severity centrality bias". | todo |
| [Benchmarking LLM-Based Static Analysis for Secure Smart Contract Development](https://arxiv.org/pdf/2605.11163) | IEEE COMPSAC 2026 | Shows lexical bias: suggestive identifier names fool LLM auditors. Compares local 4-bit vs API models. | todo |
| [CHAINTRIX: Multi-pipeline LLM-augmented framework for automated auditing](https://arxiv.org/abs/2605.09350) | arXiv, May 2026 | Cross-checks LLM output against a deterministic Solidity IR. Evaluated on EVMbench. | todo |
| [LiquiLM: Bridging the Semantic Gap in Liquidity Flaw Audit](https://arxiv.org/pdf/2604.03860) | arXiv, Apr 2026 | Liquidity-specific flaws, which generic detectors miss. | todo |
| [Beyond Detection: Agentic Attack Synthesis and Simulation](https://arxiv.org/pdf/2607.15673) | arXiv, Jul 2026 | Agents that go from "possible bug" to a working exploit. | todo |
| [EvoPoC: Automated Exploit Synthesis for DeFi via Hierarchical Knowledge Graphs](https://arxiv.org/html/2605.02868v1) | NDSS 2026 | PoC generation for DeFi exploits. Pair with the one above. | todo |
| [Adaptive Plan-Execute Framework (SmartAuditFlow)](https://arxiv.org/pdf/2505.15242) | arXiv, 2025 | Earlier agentic auditing design. | todo |
| [SmartLLM: Auditing using Custom Generative AI](https://arxiv.org/pdf/2502.13167) | arXiv, 2025 | Fine-tuned auditor baseline. | todo |

## 3. DeFi attacks, MEV, oracles, flash loans

| Paper | Venue / date | Why it matters | Status |
|---|---|---|---|
| [Flash in the pan? Analyzing flash loan attacks on the DeFi ecosystem](https://www.emerald.com/jfc/article-abstract/doi/10.1108/JFC-12-2025-0468/1394789/) | J. Financial Crime, 2026 | 254 DeFi attacks, $6.57B lost; 72 flash-loan attacks, $1.21B. Splits 14 attack types into price-feed manipulation vs protocol-logic exploits. Logic exploits now dominate. | todo |
| [Protecting DeFi Platforms against Non-Price Flash Loan Attacks](https://arxiv.org/pdf/2503.01944) | CODASPY 2025 | Most defenses target price manipulation; this models the non-price class. | todo |
| [Light into Darkness: Demystifying Profit Strategies of MEV bots](https://www.ndss-symposium.org/wp-content/uploads/2026-s506-paper.pdf) | NDSS 2026 | First systematic study of 2,052 MEV bots on Ethereum. Introduces APOLLO. | todo |
| [MEVisor: High-Throughput MEV Discovery in DEXs with GPU Parallelism](https://www.ndss-symposium.org/wp-content/uploads/2026-f93-paper.pdf) | NDSS 2026 | GPU genetic search for cyclic arbitrage. Directly relevant to solver / searcher work. | todo |
| [HOUSTON: Real-Time Anomaly Detection of Attacks against Ethereum DeFi Protocols](https://github.com/wzx442/NDSS-2026-Papers) | NDSS 2026 | Runtime detection. Link is to a community paper index; find the official PDF on the NDSS site. | todo |
| [There Will Be Spam: State-Invariant Transactions and Speculative MEV](https://arxiv.org/pdf/2607.24172) | arXiv, Jul 2026 | Spam from speculative MEV searching. | todo |
| [MAD-DAG: Protecting Blockchain Consensus from MEV](https://sp2026.ieee-security.org/accepted-papers.html) | IEEE S&P 2026 | Consensus-level MEV mitigation. | todo |
| [Weighted Batched Threshold Encryption with Applications to Mempool Privacy](https://sp2026.ieee-security.org/accepted-papers.html) | IEEE S&P 2026 | Encrypted mempools as an MEV defense. | todo |
| [A Liveness Attack to Ethereum PoS with No Additional Cost](https://sp2026.ieee-security.org/accepted-papers.html) | IEEE S&P 2026 | Consensus layer, not contracts, but affects settlement guarantees. | todo |
| [Blockchain Attacks and Defenses: A Layered and Cross-Domain Survey](https://arxiv.org/pdf/2607.06593) | arXiv, Jul 2026 | Up-to-date survey. Good for the repo's taxonomy. | todo |

## 4. Cross-chain, bridges, intents, solvers

| Paper | Venue / date | Why it matters | Status |
|---|---|---|---|
| [Exploiting Liquidity Exhaustion Attacks in Intent-Based Cross-Chain Bridges](https://arxiv.org/abs/2602.17805) | arXiv, Feb 2026 | Attacks on solvers that front liquidity (Across, Mayan Swift, deBridge). Exploits the fulfillment-to-settlement gap. Proposes rate limiting, faster refunds, solver rebalancing. Most relevant to solver infra. | todo |
| [The Walls Have Ears: Cross-Chain Sandwich Attacks in DeFi](https://arxiv.org/pdf/2511.15245) | USENIX Security 2025 | Bridges on liquidity pools leak intent early. ~$5.27M extracted on Symbiosis in 2 months. | todo |
| [Bunny Hops and Blockchain Stops: Cross-Chain Multihop Arbitrage](https://arxiv.org/pdf/2511.17527v2) | arXiv, Nov 2025 | Finds multi-chain arbitrage is rare across 12 networks. | todo |

## 5. Stablecoins and payments

| Paper | Venue / date | Why it matters | Status |
|---|---|---|---|
| [SoK: Stablecoin Designs, Risks, and the Stablecoin LEGO](https://arxiv.org/pdf/2506.17622) | arXiv, 2025 | 157 studies, 95 stablecoins, 44 incidents. Start here for the payments section. | todo |
| [Operational risks of GENIUS-compliant stablecoins](https://arxiv.org/html/2604.17167) | arXiv, Apr 2026 (BoE-affiliated authors) | Contract bugs, bridges, oracles, custody, governance as stablecoins scale. | todo |
| [Defending the Peg: Real-Time Protection and Anomaly Detection in DeFi Stablecoins](https://arxiv.org/pdf/2608.25600) | arXiv, Aug 2026 | Runtime peg defense. Verify the arXiv ID. | todo |
| [Stablecoin research survey (gaps in security/privacy)](https://arxiv.org/abs/2507.13883) | arXiv, 2025 | Lists open problems: security, failure cases, governance. | todo |
| [Threat model for stablecoin chains](https://www.certora.com/blog/threat-model-stablecoin-chains) | Certora blog, Jul 2026 | Practitioner threat model for payment flows on stablecoin-native chains. Not peer reviewed. | todo |
| [NISTIR 8408: Understanding Stablecoin Technology and Security](https://www.nist.gov/publications/understanding-stablecoin-technology-and-related-security-considerations) | NIST, 2023 | Reference baseline. | todo |

## 6. Privacy and formal methods (adjacent)

| Paper | Venue / date | Why it matters | Status |
|---|---|---|---|
| [Jigsaw: Doubly Private Smart Contracts](https://sp2026.ieee-security.org/accepted-papers.html) | IEEE S&P 2026 | Private contracts; relevant to payments. | todo |
| [Liquefaction: Privately Liquefying Blockchain Assets](https://www.arijuels.com/publications/) | IEEE S&P 2025 | Juels group. | todo |
| [Voting-Bloc Entropy: A New Metric for DAO Decentralization](https://www.arijuels.com/publications/) | USENIX Security 2025 | Governance attack surface. | todo |

## Where to keep looking

- arXiv `cs.CR` with keywords: `smart contract`, `DeFi`, `MEV`, `stablecoin`. New papers weekly.
- Venue accepted-paper pages: [IEEE S&P 2026](https://sp2026.ieee-security.org/accepted-papers.html), [NDSS 2026 index](https://github.com/wzx442/NDSS-2026-Papers), USENIX Security 2026, CCS 2026, Financial Cryptography 2026 (not yet checked).
- Industry: TRM Labs reports 32 price-manipulation exploits through Aug 2026 vs 12 in all of 2025. Useful for motivation sections, not for citations.
- Benchmarks referenced across papers: EVMBench, SmartBugs. Worth a page of their own.
