# Subnet Sentinel
**A reproducible miner and validator resilience lab for Bittensor developers.**

2026 Bittensor Global Hackathon — Track 2: Developer Tools & Infrastructure.

## Quick start
Open `index.html` in a modern browser. The simulation engine is embedded in the standalone file. No installation, account, API key or wallet is required. Live demo: https://subnet-sentinel-samertalls-projects.vercel.app

## Features
- Four deterministic scenarios: baseline, outages, latency stress, injected duplicate behavior.
- Configure miner population, evaluation rounds, seed and duplicate penalty.
- Inspect availability, synthetic quality, p95 successful-response latency, duplicate rate and normalized proposed weights; export complete reproducible JSON.
- Read-only Bittensor testnet or mainnet RPC connectivity check using `chain_getFinalizedHead` (no wallet or signing).

## Model
For each synthetic miner, availability A = successes / attempts; quality Q = mean successful synthetic quality; L = max(0, 1 - p95_ms / 2000), and D = proportion of successful responses labeled duplicate by the generator. Raw score = A × (0.75 Q + 0.25 L). Adjusted score = raw × (1 - penalty × D). Proposed weights normalize adjusted scores across miners, with zero weights when every adjusted score is zero. The random seed makes identical configurations repeatable. A fixed prefix of miners is assigned synthetic duplicate behavior; this is not detection from real responses. Scores are illustrative, not Yuma Consensus or actual on-chain rewards. No real miner data is collected, no subnet is deployed, no transaction is submitted. The RPC probe is separate and does not feed simulation data. RPC URLs are fixed public endpoints; timeout is 10 seconds; the finalized head hash and corresponding header are requested. Browser access and endpoint availability can vary.

## Architecture
`index.html` UI → embedded deterministic simulation module → results + JSON. Separately, the browser opens a public Subtensor WebSocket and sends a read-only JSON-RPC request. No secrets, server, telemetry or third-party UI dependencies. Automated simulation assertions were run using Node.js.

## Validation
The automated simulation assertions in `test.js` passed in the build environment. They check reproducibility, normalization, bounds, scenario behavior, and invalid inputs. Chromium walkthrough completed without JavaScript errors; JSON export passed. The testnet RPC attempt timed out, so live connectivity is not verified. Before submission, run the RPC diagnostic on testnet and record the actual result, then verify the walkthrough on desktop and mobile. No claimed real-world performance gains.

## Differentiation and roadmap
Existing block explorers report observed network state. Sentinel focuses on pre-deployment what-if testing, reproducible fixtures and shareable diagnostic evidence. Next: validate against real anonymized response traces, introduce actual duplicate detection and stake/weight mechanics, integrate official SDK adapters and CI, add comparative runs and versioned benchmarks. Proposed GTM: open-source core; collaborate with subnet operators and developer communities; explore paid hosted regression reports only after demand is validated.

## Resources
- https://www.hackquest.io/hackathons/2026-Bittensor-Global-Hackathon
- https://guides.learnbittensor.org/concepts/bittensor-networks
- https://www.onfinality.io/en/rpc-assistant/bittensor-network-rpc-access

## Disclosure
New prototype prepared December 1, 2026 for this event. AI-assisted source code and documentation; no earlier project reused in this package. Participant should review and confirm attribution and competition compliance before publishing. No license has been assigned yet.