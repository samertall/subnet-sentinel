# 90-second demo walkthrough
0–15s: "Building Bittensor infrastructure means understanding how your scoring approach responds to unreliable miners and adversarial behavior. Subnet Sentinel makes those experiments repeatable."
15–30s: Open the baseline scenario, seed 42, 12 miners, 40 rounds. Run and show availability and normalized proposed rewards.
30–45s: Switch to miner outages. Run again and show the availability decrease. Explain that these are synthetic experiments, not live miner observations.
45–60s: Choose synthetic duplication, set penalty 0, run; then set penalty 0.35 and rerun with the same seed. Show affected miners' raw versus adjusted scores. Duplicate flags are generated ground truth.
60–75s: Export JSON and show the configuration and results. Click the read-only testnet RPC diagnostic; report the actual response or failure honestly.
75–90s: "Our open-source lab helps subnet teams test assumptions before deployment. Next we want real response-trace adapters, CI regression checks and validation against production mechanics." Show the actual published repository URL once available.