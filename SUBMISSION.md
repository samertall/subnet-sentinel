# Subnet Sentinel — HackQuest submission draft

**Track:** Developer Tools & Infrastructure

**Tagline:** Stress-test decentralized AI before it goes live.

**Short description:** Subnet Sentinel is a lightweight browser-based resilience lab that helps Bittensor developers reproduce miner failures, latency spikes and synthetic duplicate behavior, evaluate illustrative incentive weights, export experiment evidence, and check public Subtensor RPC connectivity without a wallet.

## Problem and solution
Subnet developers need a repeatable way to reason about how candidate scoring functions behave under unreliable or adversarial workloads before they commit to live infrastructure. Sentinel offers controlled synthetic experiments with configurable seeds and scoring penalties. Rather than presenting synthetic metrics as on-chain facts, it separates modeled outcomes from an optional live read-only network probe.

## Current implementation
The prototype implements seeded simulations, four stress scenarios, p95 latency, response quality and availability summaries, duplicate penalty analysis, normalized proposed rewards, JSON export, a finalized-head RPC probe and a responsive interface. Eleven automated assertions pass. Synthetic duplicate labels are injected, not inferred from actual miner outputs. The scoring function is not production consensus. Live RPC and browser end-to-end validation remain pending.

## Market and commercialization
Target users: subnet developers, validator engineers and Bittensor educators. Initial acquisition: open-source distribution, documentation, community demonstrations, and direct feedback from subnet teams. Test demand through pilot use and measure experiment setup time, reproducibility, regression coverage and repeat usage. Potential business model: hosted CI experiments, scheduled benchmarks and team reports; pricing and willingness to pay remain unvalidated.

## Judging alignment
- Problem relevance: pre-deployment reliability and scoring experimentation.
- Practical utility: repeatable, configurable experiments without wallet setup; portable reports.
- Technical execution: modular engine, validation, timeouts, automated tests; live integration validation pending.
- Originality: focus on experiments and evidence rather than another market-data explorer; competitive research still needed.
- Developer experience: static browser app, accessible form controls, no installation for simulation.
- Interoperability: JSON export and standard read-only Subtensor RPC; SDK adapters planned.

## Required links — complete before submitting
- GitHub public repository: PENDING publication
- Working prototype: PENDING public hosting (local version included)
- Demo video: PENDING recording and upload
- Testnet NetUID: not applicable to Track 2

## Development disclosure
AI-assisted new prototype prepared during the hackathon on December 1, 2026. No pre-existing application code is reused in this package. No live deployment or traction claimed. Review source and terms before submission.