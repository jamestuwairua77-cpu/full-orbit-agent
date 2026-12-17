# Full Orbit Agent — Get Paid on Stellar

An autonomous invoice agent on Stellar testnet that connects all seven tracks of
Stellar's 2026 "mixtape" in one working build, submitted to **Stellar Hacks: Full Orbit**.

## The 7 tracks, honestly

| Track | How this build connects it | Real? |
|---|---|---|
| Agent payments | Agent creates invoices, watches the ledger, chases unpaid ones with escalating tones, marks paid from on-chain payments | Real, testnet |
| Stablecoins | Invoices priced and paid in a dollar stablecoin asset (`USDX`) | Test-issued asset, same mechanics as USDC |
| Smart accounts | Agent account has a delegated signer (multisig threshold), so the agent acts without the owner's key | Real multisig |
| Cross-chain rails | Accepts a bridged-asset representation (`BRDG`) alongside native assets | Representation token, not a live bridge |
| Real-world assets | Each invoice is tokenised as an on-chain receivable asset (`INV001`) | Real token |
| ZK-friendly crypto | Payment carries a SHA-256 hash commitment; agent verifies payment matches invoice without publishing invoice details | Hash commitment, not a full ZK proof system |
| Fast ledgers / post-quantum | Settlement timed live from submission to ledger inclusion; post-quantum signatures are protocol-level | Measured live; PQ is network-level |

## Run it

```bash
pip install stellar-sdk
python3 agent.py
```

Creates fresh testnet accounts via Friendbot, issues assets, sets the delegated
signer, runs the agent invoice/chase/pay/verify loop, and writes `run.json`
with account IDs and transaction hashes. Open `index.html` for the dashboard.

## Agent brain

Rule-based decision loop (no API key needed, judges can run it free):
invoice due → friendly reminder → firm chase → final notice → verify payment
on-ledger → mark paid. Chase messages escalate tone by days overdue.

## Chatbot

Open `chatbot.html` — Orbit, a personality chatbot front-end with a space-neon theme. Chat commands (create invoice for 120, chase them, who hasn't paid?, check payment, tracks) drive the agent and read live Stellar testnet balances from Horizon. Orbit also answers the normal questions people ask a bot — how are you, who made you, what time is it, tell me a joke, what is Stellar, explain stablecoins / smart accounts / cross-chain / RWA / ZK — all from its built-in personality brain. No API key, no key box, nothing to sign up for: judges just open the file and chat.

## Live demo

Chat with Orbit in your browser — no install, no API key:
https://jamestuwairua77-cpu.github.io/full-orbit-agent/chatbot.html

Dashboard: https://jamestuwairua77-cpu.github.io/full-orbit-agent/
