# Solidity best practices: sources

Curated 2026-10-30. Companion to `papers-smart-contracts-defi-payments.md`.
Tier 1 = primary, maintained, authoritative. Tier 2 = high-quality practitioner content. Tier 3 = research papers that measure what developers actually do. Tier 4 = 2026 blog roundups (skim for gaps, do not cite).

## Tier 1: primary references

| Source | What to pull from it | Status |
|---|---|---|
| [Solidity docs: Security Considerations](https://docs.soliditylang.org/en/latest/security-considerations.html) | Checks-Effects-Interactions, reentrancy, tx.origin, gas limits, call stack, `selfdestruct` caveats. The canonical statement of CEI. | todo |
| [Solidity docs: Style Guide](https://docs.soliditylang.org/en/latest/style-guide.html) | Layout order, naming, NatSpec. | todo |
| [Solidity docs: Common Patterns](https://docs.soliditylang.org/en/latest/common-patterns.html) | Withdrawal pattern, restricting access, state machine. | read |
| [Solidity Changelog](https://raw.githubusercontent.com/ethereum/solidity/develop/Changelog.md) | 0.8.30: transient storage state vars, default EVM = prague. 0.8.31 (Dec 2025): default EVM = osaka, CLZ opcode, `constant` in storage base slot, `.send()`/`.transfer()` deprecated for 0.9. 0.8.32/33: bugfix + hotfix. | todo |
| [Solidity blog: releases](https://soliditylang.org/blog/category/releases/) | Release announcements with security bug lists. | todo |
| [Trail of Bits: secure-contracts.com development guidelines](https://secure-contracts.com/development-guidelines/guidelines.html) | High-level design rules, NatSpec, custom Slither/Echidna checks, privileged-wallet hygiene. Recommends data-separation migration over delegatecall proxies. | todo |
| [Trail of Bits: Slither upgradeability checks](https://secure-contracts.com/program-analysis/slither/docs/src/tools/Upgradeability-Checks.html) | Storage layout mismatch, selector shadowing, no public vars in proxy. | todo |
| [Consensys Smart Contract Best Practices](https://consensys.github.io/smart-contract-best-practices/) | Still the most complete general-purpose guide. Check for staleness on post-Cancun topics. | todo |
| [OpenZeppelin Contracts docs](https://docs.openzeppelin.com/contracts) | ReentrancyGuard, AccessControl, Pausable, SafeERC20, Upgrades plugin. Read the "Writing Upgradeable Contracts" page for `_disableInitializers()` and storage layout rules. | todo |
| [Ethereum.org: EIP-7702 (Pectra)](https://ethereum.org/roadmap/pectra/7702) | `msg.sender == tx.origin` no longer proves an EOA. Design as if every caller can be a contract. | todo |

## Tier 2: checklists and practitioner guides

| Source | What to pull from it | Status |
|---|---|---|
| [Cyfrin / Solodit audit checklist](https://github.com/Cyfrin/audit-checklist) | ~380 checks aggregated from audit reports, JSON available. Use as a pre-audit gate. | todo |
| [Solodit checklist explained (Cyfrin blog series)](https://www.cyfrin.io/blog/solodit-checklist-explained-preface) | Each check paired with a Foundry PoC. | todo |
| [transmissions11/solcurity](https://github.com/transmissions11/solcurity) | Short opinionated checklist: variables, structs, functions, modifiers, code, external calls, DeFi-specific. | todo |
| [Nascent simple-security-toolkit](https://github.com/nascentxyz/simple-security-toolkit) | `audit-readiness-checklist.md`, pre-launch and incident response guides. Last updated 2023; treat as baseline. | todo |
| [Cyfrin Updraft: top security tools](https://updraft.cyfrin.io/courses/advanced-foundry/security/top-smart-contract-security-tools) | Tool landscape: Slither, Aderyn, Echidna, Medusa, Halmos, Certora. | todo |
| [RareSkills gas optimization book](https://www.rareskills.io/post/gas-optimization) | Deepest gas reference. Their [9 dangerous gas-golf techniques](https://dev.to/rareskills/9-dangerous-solidity-gas-optimization-techniques-for-gas-golf-contests-4n6) is the list of what NOT to ship. | todo |
| [Foundry Book](https://book.getfoundry.sh/) | Fuzz and invariant test configuration, `forge coverage`, cheatcodes. | todo |
| [Halmos (a16z)](https://github.com/a16z/halmos) | Symbolic testing on top of Foundry tests. v0.3.0 (Jul 2025) added stateful invariant testing. | todo |
| [CertiK: EIP-7702 and EOA trust assumptions](https://www.certik.com/blog/pectras-eip-7702-redefining-trust-assumptions-of-externally-owned-accounts) | Why `code.length == 0` is also an incomplete fix (constructor phase, delegated EOAs). | todo |
| [Quantstamp: Will EIP-7702 affect your code?](https://www.quantstamp.com/blog/will-eip-7702-affect-your-code) | Grep targets: `tx.origin`, `isContract()`, `extcodesize`, `code.length`. | todo |
| [Secureum](https://secureum.substack.com/) | Security pitfalls and best practices 101/201 posts. Race quizzes as self-test. | todo |

## Tier 3: research that measures real developer practice

| Paper | Finding relevant to best practices | Status |
|---|---|---|
| [Micro-Patterns in Solidity Code](https://arxiv.org/pdf/2505.01282) (May 2025) | 23k contracts across 5 chains. Recurring patterns mapped to code smells. Warns that popularity does not equal best practice. | todo |
| [Bridging the Gap: Academic vs Developer Approaches to Vulnerabilities](https://arxiv.org/abs/2504.12443) (2025) | How devs actually fix vulns in GitHub commits vs what academic guidance says. Direct evidence of the practice gap. | todo |
| [Empirical Study on Real Bug Fixes from Solidity Projects](https://arxiv.org/pdf/2210.11990) | Bug-fix taxonomies from real repos. | todo |
| [Impact of Solidity Compiler Updates on Vulnerabilities](https://dl.acm.org/doi/pdf/10.1145/3688812) (ACM 2025) | Which compiler upgrades removed which bug classes. Supports "lock pragma, stay recent". | todo |
| [Understanding Typing-Related Bugs in the Solidity Compiler](https://arxiv.org/pdf/2512.18182) (Dec 2025) | 146 compiler typing bugs. Compiler is part of your threat model. | todo |
| [An empirical analysis of vulnerability detection tools](https://arxiv.org/abs/2505.15756) (2025) | 20 tools from SmartBugs 2.0 on 2,182 annotated instances. No single tool is enough. | todo |
| [Comparing Smart Contract Paradigms: Security and Developer Experience](https://arxiv.org/pdf/2604.26727) (Apr 2026) | Solidity vs other paradigms, preliminary. | todo |
| [Identifying Semantic Clones of Solidity Functions](https://arxiv.org/pdf/2604.26526) (Apr 2026) | Copy-paste propagation of patterns, good and bad. | todo |
| [Demystifying Invariant Effectiveness](https://arxiv.org/pdf/2404.14580) (2024) | Which invariants would have blocked historical exploits. Justifies invariant testing as a practice. | todo |
| [SolEval: Benchmarking LLMs for Solidity](https://aclanthology.org/2025.emnlp-main.218.pdf) (EMNLP 2025) | How well LLM-generated Solidity follows best practice. | todo |

## Tier 4: 2026 blog roundups (skim only)

- [Dwellir: Smart Contract Security Best Practices 2026](https://www.dwellir.com/blog/smart-contract-security-best-practices)
- [Hacken: design, test, deploy, monitor in 2026](https://hacken.io/discover/smart-contract-security-guide/)
- [Metana: smart contract security 2026](https://metana.io/blog/smart-contract-security-guide/)
- [QuickNode: common Solidity vulnerabilities](https://www.quicknode.com/guides/ethereum-development/smart-contracts/common-solidity-vulnerabilities-on-ethereum)
- [Alchemy: 12 security best practices](https://www.alchemy.com/overviews/smart-contract-security-best-practices)
- [Fuzzer showdown 2026: Foundry vs Echidna vs Medusa](https://dev.to/ohmygod/the-smart-contract-fuzzer-showdown-foundry-vs-echidna-vs-medusa-vs-trident-2026-benchmark-4ofm) (single-author benchmark)
- [Halmos + Foundry symbolic testing](https://dev.to/ohmygod/halmos-foundry-how-symbolic-testing-catches-the-bugs-your-fuzzer-will-never-find-5693)
- [Transient storage guide (0.8.26+)](https://markaicode.com/solidity-0-8-26-transient-storage-guide/)

## Consensus practices across sources (draft, verify against Tier 1)

**Code**
- Lock pragma to a specific recent 0.8.x. Compiler upgrades removed whole bug classes.
- Checks-Effects-Interactions on every function with an external call. Add ReentrancyGuard on value-moving paths. Transient-storage locks (EIP-1153) cost ~200 gas vs ~5k for storage locks.
- Explicit visibility on everything. Ownable or AccessControl, never ad-hoc owner checks.
- SafeERC20 for all token calls. Assume fee-on-transfer, rebasing, and missing return values.
- Custom errors over revert strings. `calldata` for read-only external args. `immutable` and `constant` where possible.
- Do not use `tx.origin` for auth or EOA detection. Post-Pectra, assume any caller may be a contract.
- Avoid `.send()` and `.transfer()`; both deprecated for 0.9. Use `call` with CEI.
- Oracles: TWAP or decentralized feeds, never spot price from a single pool.
- Use the withdrawal pattern for sending funds after an effect. See below.

**Upgradeability**
- Prefer immutable contracts or data-separation migration. If using proxies: `_disableInitializers()` in implementation constructor, access control on `_authorizeUpgrade`, storage layout validated with OpenZeppelin upgrades plugin, no public state in the proxy, run slither-check-upgradeability.

**Testing**
- Layers: unit, fuzz, stateful invariant, fork. Raise fuzz runs well above Foundry defaults for critical paths.
- Static analysis (Slither, Aderyn) in CI. Stateful fuzzing (Echidna or Medusa) for multi-tx exploits Foundry misses. Halmos or Certora for the few invariants that matter most. slither-mutate to check test quality.
- Coverage target above 95% before external audit.

**Operations**
- Testnet first, verified source on explorer, multisig plus timelock for admin, pause switch, monitoring and incident runbook before mainnet.

## Withdrawal pattern

Source: [Solidity docs, Common Patterns](https://docs.soliditylang.org/en/latest/common-patterns.html#withdrawal-from-contracts)

Send funds after an effect by letting the recipient withdraw, not by sending directly from the state-changing function. Record the amount owed in a mapping; the recipient calls `withdraw` later.

```solidity
mapping(address => uint) pendingWithdrawals;

function becomeRichest() public payable {
    if (msg.value <= mostSent) revert NotEnoughEther();
    pendingWithdrawals[richest] += msg.value;
    richest = msg.sender;
    mostSent = msg.value;
}

function withdraw() public {
    uint amount = pendingWithdrawals[msg.sender];
    // Remember to zero the pending refund before
    // sending to prevent reentrancy attacks
    pendingWithdrawals[msg.sender] = 0;
    (bool success, ) = payable(msg.sender).call{value: amount}("");
    require(success);
}
```

Why: with direct sending, an attacker can make `richest` a contract whose `receive` or `fallback` fails. Every later `becomeRichest` then fails too and the contract is stuck forever. With the withdrawal pattern the attacker can only make their own `withdraw` fail.

## Open questions to resolve
- Has Consensys best practices been updated for Cancun/Pectra? Check its last commit date.
- Solidity 0.8.34 to 0.8.36 changelog entries not yet reviewed.
- Pectra gas changes beyond EIP-7702 (EIP-7623 calldata repricing) not yet covered.
