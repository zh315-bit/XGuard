# 🛡️ XGuard

**A spending guard for AI agents that pay with crypto.** AI agents can now buy data and APIs on their own. XGuard sits between the agent and its wallet so that small, trusted payments go through automatically, large ones wait for a human to approve on a Ledger hardware wallet, and suspicious ones are blocked. The agent never touches a private key.

Built solo in 36 hours for the **AI & Fintech XRPL Hackathon** (Agentic Finance track), October 2026. Runs on the XRP Ledger Testnet.

🎬 **Demo video** (~100 s): [video/XGuard_intro.mp4](video/XGuard_intro.mp4) · 🔗 **[Real testnet transactions](#on-chain-proof)** produced by the demo

![XGuard console: a payment waiting for human approval](docs/images/approvals.png)

## At a glance

| | |
|---|---|
| **The problem** | Under the new x402 standard, an AI agent pays for an API when the server answers "402 Payment Required" with a price. That price, the payee address and the data delivered afterwards all come from a stranger. Paying everything automatically lets one bad merchant drain the wallet; approving everything by hand makes the agent pointless. |
| **What XGuard does** | Checks every quote against a policy before any money moves and decides **AUTO** (pay now from a small hot wallet), **HOLD** (a person approves and signs on a Ledger device) or **DENY** (refuse). Big purchases are held in on-chain escrow and only released once the delivered data passes verification; otherwise the money is refunded. |
| **Who it's for** | Developers and teams letting AI agents spend money on paid data and APIs. |
| **Tech** | Python · FastAPI · xrpl-py · x402 · MCP · Strands Agents · Anthropic Claude · React + TypeScript · Ledger Device Management Kit (Speculos) · Quicknode · SQLite |
| **Team** | Solo project: design, backend, on-chain payment and escrow flows, console and demo video |
| **Scale** | ~40 backend modules, a React console, 148 automated tests, 13 linked testnet transactions |

## Highlights

- **Policy engine with three outcomes.** Eight rules (allowed networks and assets, payee blacklist, on-chain merchant credentials, per-payment limit, daily budget, hard cap, rate limit, quote-swap detection) turn every quote into AUTO, HOLD or DENY. Repeated requests never pay twice.
- **Human in the loop, on a hardware wallet.** The treasury can only be spent by a Ledger device (its master key is disabled on-chain; the demo uses Ledger's official Speculos emulator, see [Security boundaries](#security-boundaries)). Approvers see an AI-written risk summary in the console, which explains but can never change the verdict, then confirm the payee and amount on the device screen.
- **Verify before you pay.** x402 is normally "pay first, hope the data is good". XGuard adds an escrow flow: funds are locked on-chain, the delivery is checked (deterministic rules plus an LLM review), and the escrow is released or refunded automatically.
- **Catches what bypasses it.** A separate sentinel process watches the wallets live over WebSocket. Any transaction XGuard did not authorize (for example a stolen key used directly) raises a red alert, and one button locks everything and sweeps the hot wallet back to the treasury.
- **Three-line integration.** Agents use it through a Python SDK or an MCP server that works with Claude Desktop, Strands or any MCP client.

## How it works

```
 AI agent ──► XGuard ──► probes the paid API, reads the 402 quote
                │
                ▼
         policy engine (policy.yaml)
        ┌───────┼─────────────────────┐
       AUTO    HOLD                   DENY
        │       │                       │
  hot wallet   console approval        refused, logged,
  (≤ 20 XRP)   + Ledger signature      nothing paid
        │       │
        │       └─ large purchase? ──► on-chain escrow ──► verify delivery ──► release or refund
        ▼
  XRPL Testnet: every transaction carries an audit memo; an independent sentinel reconciles them all
```

## On-chain proof

Every row is a real transaction on the XRPL Testnet explorer.

| Scenario | Transaction |
|---|---|
| AUTO: hot wallet pays merchant A (0.01 XRP) with audit memo | [4517D6D5…14CA](https://testnet.xrpl.org/transactions/4517D6D5BD72A0AB0BBADAAEA45A8845BFC1A05B04649BF9C0E08620B81114CA) |
| AUTO through the Quicknode RPC endpoint | [4495148B…1FC3](https://testnet.xrpl.org/transactions/4495148B0522AE5D0C50BF56266393D5D5CC9998E2C51A1368E3C7B6BCCB1FC3) |
| HOLD → approved in the console → treasury pays 8 XRP, signed on Ledger (Speculos) | [C5938125…4FC9](https://testnet.xrpl.org/transactions/C5938125CDCC5B8E2EFDD1990E0E330848360DA8FACE2627159FBD5B04864FC9) |
| Quote swap (payee replaced after evaluation) → DENY | no transaction: nothing was paid |
| Escrow lock (device-signed EscrowCreate, 6 XRP) | [2713547C…8A20](https://testnet.xrpl.org/transactions/2713547C0444EC38194E8AF77C6D4180B10E22C71A207D40E6C33E07143F8A20) |
| Verification passed → EscrowFinish (release; memo has the verdict hash) | [3B8DEC03…8E64](https://testnet.xrpl.org/transactions/3B8DEC03D397D417344F16094D36F3C84DDEB67838B202A343B10899D79E8E64) |
| Escrow lock for a merchant returning garbage | [0F6E6D2D…7D3E](https://testnet.xrpl.org/transactions/0F6E6D2D63A846F21B3F513DD9F917FDC96B2728911B693540516CB3B2937D3E) |
| Verification failed → EscrowCancel (refund to treasury) | [C9B1220C…1606](https://testnet.xrpl.org/transactions/C9B1220CF2A2E82DAB4B3B59DF0CD639BBE73F16B7960B0C5F8476E188C31606) |
| Merchant credential issued / accepted | [2F4DCBB4…F837](https://testnet.xrpl.org/transactions/2F4DCBB4FE3228EA69242EF829D312DD9496EBF648B872F448083C270AB5F837) · [15CB5C65…FFFC](https://testnet.xrpl.org/transactions/15CB5C658CB21EE53546EC3802DC039A50DF5125F504DC81DD3C2717D45FFFFC) |
| Treasury handed to the Ledger device (SetRegularKey), then master key disabled | [20321C99…4ACF](https://testnet.xrpl.org/transactions/20321C999731A6B975793A5F7424F7EBC3DEDD0E68240A4C91263FA8CB4F4ACF) · [645ABA15…12DB](https://testnet.xrpl.org/transactions/645ABA15659B8DCAECD246D8197B66B55065A85AE361A22CFA3ABFB473B612DB) |
| Hot wallet capped (excess returned) / topped up with approval + device signature | [57214F70…2D1B](https://testnet.xrpl.org/transactions/57214F7046FCA4532425B5BD331C922F0F0A28D79B6D23898AE4CA1B4C282D1B) · [D6DE8838…EFDD](https://testnet.xrpl.org/transactions/D6DE883884AE7F770D6D0583F7235E662F836B28E00E38C0053A342284A1EFDD) |

More detail for judges and partners: [docs/submission.md](docs/submission.md). Notes on the Ledger integration (14 issues and workarounds): [docs/ledger-feedback.md](docs/ledger-feedback.md).

---

# Technical details

The rest of this page is the full technical documentation. Inside the code the package is still called **AgentGuard** (`agentguard`), the project's working name.

## Screenshots

The console, captured during a "weekly report" mission: data source A was paid automatically,
and B (8 XRP, above the 1 XRP auto limit) is waiting for human approval.

**Mission**: start a mission, see today's spend report and every step the agent takes.

![Mission page](docs/images/mission.png)

**Approvals**: the HOLD payment with its LLM risk explanation (read-only, cannot change the verdict), the acceptance
terms bound to the quote hash, the processing timeline, and the Ledger device (Speculos) used for signing.

![Approvals page](docs/images/approvals.png)

**Payment Queue**: every payment request and how far it has progressed.

![Payment Queue page](docs/images/queue.png)

**Treasury & Audit**: security boundaries, on-chain treasury configuration (master key disabled, Regular Key on the
device, hot wallet cap), budget usage, and the payment-rule settings panel.

![Treasury & Audit page](docs/images/treasury.png)

## Security boundaries

> ⚠ **This demo uses the Speculos emulator instead of a real Ledger: the private key lives on this machine and is for demo purposes only.**

- **Hot wallet**: its private key is on the server, and its balance is capped at 20 XRP (`hot_wallet_max_balance_xrp`). This is the most the server can spend directly.
- **Treasury**: every payment needs a device signature, and the approver must check the payee address and amount on the device screen.
- **Escrow**: locked funds are limited to the locked amount; the preimage used to release them is held by the guard.
- **Precondition**: these boundaries require a real hardware device. In this demo Speculos runs on the same computer as the server and the emulator seed is stored in plain text in `speculos/.seed`, so the boundaries are only simulated.

## Quick start

Requirements: Python 3.12 (`.venv`), Node 22+, Docker (on macOS use Colima: `brew install colima docker`).

```bash
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -e ".[agent,dev]" --override overrides.txt
(cd frontend && npm install)
.venv/bin/python scripts/setup_wallets.py      # create 6 accounts from the faucet and generate .env
.venv/bin/python scripts/issue_creds.py        # issue on-chain credentials to merchant_a / merchant_b
scripts/start_all.sh                           # Speculos + merchants + guard API + sentinel + console
.venv/bin/python scripts/lock_treasury.py      # hand the treasury Regular Key to the Ledger (Speculos); optionally disable the master key
```

Console: http://127.0.0.1:5173. Run the demo:

```bash
curl -X POST http://127.0.0.1:8100/api/demo/reset    # available when DEMO_MODE=true
.venv/bin/python agent/agent.py
```

Live demo (narrated step by step in the terminal; B and E pause until you sign with the Ledger in the console):

```bash
.venv/bin/python scripts/demo_run.py            # merchant E defaults to garbage: verification fails, auto refund after 75 s
.venv/bin/python scripts/demo_run.py --e-mode normal
```

Simulate a compromised server (bypasses the guard and pays a stranger 0.01 XRP straight from the hot wallet key; the
sentinel flags it and a red UNAUTHORIZED banner appears on every console page):

```bash
.venv/bin/python scripts/simulate_compromise.py  # DEMO_MODE=true only, asks you to type yes
```

Stop: `scripts/stop_all.sh`. Tests: `.venv/bin/python -m pytest tests/`.

Signing must be done by a human on the device: neither `start_all.sh` nor `demo_run.py` confirms anything on the device.
`scripts/speculos_autoconfirm.py` is for tests only and refuses to run unless `SPECULOS_AUTOCONFIRM=1` is set explicitly.

## Three-line integration: let your agent pay through AgentGuard

```python
from agentguard import Guard

guard = Guard(policy_path="policy.yaml", agent_id="my-research-agent")
result = guard.fetch_paid("https://api.example.com/report", purpose="weekly report data", request_id="report-42")
```

`result["status"]` is one of `paid` (`result["content"]` is the data), `pending_approval` (`result["approval_id"]`;
check the outcome with `guard.approval(id)`), `denied`, `delivery_rejected`, `fetch_failed`, etc. Repeating a call with
the same `request_id` only returns the existing result and never pays twice.
Wallet, RPC and other settings are read from `.env` (set the directory with `Guard(env_file=...)` or the `AGENTGUARD_HOME` environment variable).

Integration over MCP (Claude Desktop, Strands, any MCP client):

```json
{"mcpServers": {"agentguard": {"command": "agentguard-mcp", "args": ["--agent-id", "my-research-agent"]}}}
```

Install: `uv pip install -e . --override overrides.txt`. The override is required: x402-xrpl 0.3.4 pins `fastapi<0.116`
and `uvicorn<0.31`, which conflict with mcp 2.x, so dependency resolution fails without it (we tested the x402 merchant
middleware on the newer versions and it works fine). Plain `pip` cannot override upper bounds of transitive dependencies,
which is why uv is used here.

## Components

| Part | Location |
|---|---|
| Policy (R1–R8, budgets, TTL, hot wallet cap, escrow threshold) | `policy.yaml`, `guard/policy.py` |
| Payment state machine, idempotency, budget reservations, reconciliation after submit timeouts | `guard/state_machine.py`, `payments.py`, `budget.py`, `settlement.py` |
| x402 interception and payment | `guard/x402_gate.py`, `guard/payment_executor.py` |
| Approvals, Ledger (Speculos) signing | `guard/approval_service.py`, `guard/signers.py`, `guard/signing_requests.py` |
| Verify before release | `guard/escrow.py`, `guard/delivery_verifier.py`, `merchants/escrow_merchant.py` |
| Hot wallet cap / top-ups | `guard/hot_wallet.py`, `scripts/cap_hot_wallet.py` |
| MCP server / agent | `guard/mcp_server.py`, `agent/agent.py` |
| Independent sentinel (Quicknode WSS live monitor, separate process) | `watchdog/sentinel.py`, `guard/monitor.py` |
| Console | `frontend/` |

## Probing a resource

Before paying, the guard requests the resource once (no redirects followed):

- **2xx**: the resource is free; its content is returned to the agent.
- **402**: the quote is parsed and goes through policy evaluation.
- **3xx, 4xx, 5xx, connection failure, timeout**: a clear error with the status code and a short reason (`fetch_failed`).
  Nothing is paid, the response body is not passed to the agent, and the audit log records the request as failed.

## Hot wallet balance cap

The hot wallet's private key is on the server (it is needed for small AUTO payments), so its balance is the most the
server can spend directly.

- `hot_wallet_max_balance_xrp` (default 20 XRP): `scripts/cap_hot_wallet.py` sends anything above the cap back to the treasury, with the audit Memo `agentguard/hot-wallet`.
- Top-ups can only come from the treasury: started from the Treasury page in the console → an approval request is created → human approval + Ledger signature. The latest on-chain balance is checked both when the top-up is requested and before signing; the balance after the top-up may not exceed the cap.
- The treasury's Regular Key is the Ledger device and its master key is disabled, so every treasury payment needs a device signature (in this demo the device is Speculos running on the same machine; see "Security boundaries").

## Quicknode: RPC for the guard, WSS for an independent sentinel

All XRPL access goes through a Quicknode XRPL Testnet endpoint, configured in `.env`:

| Variable | Used by | For |
|---|---|---|
| `XRPL_RPC_URL` (https) | guard API, MCP server, scripts | quote validation (payee credentials, escrow lookups), autofill and transaction submission, settlement confirmation and reconciliation by hash, balances |
| `XRPL_WSS_URL` (wss, same endpoint) | `watchdog/sentinel.py` only | real-time subscription to the treasury and hot wallet for independent monitoring |

**Why a separate sentinel.** The guard can only check payments that go through its own code. If the server is
compromised and the hot wallet key is used directly, nothing reaches the guard — only the ledger sees it. The sentinel
runs as its own process (`start_all.sh` starts it, `stop_all.sh` stops it), subscribes to both accounts over WSS and
reconciles every validated transaction against the guard database:

- **Outgoing** (sent by the treasury or hot wallet) with an authorized record → `matched`: x402 payments, top-ups and
  escrow locks by the transaction hash the guard records before submitting; escrow release / refund by escrow
  owner + sequence (their hashes are written only after submission); hot wallet → treasury sweeps (`cap_hot_wallet.py`);
  Contain sweeps, by the hash registered before submission (see "Lockdown and Contain").
- **Outgoing without a record** → `UNAUTHORIZED`: an audit event is written (`audit_events`), an alert is raised (log,
  plus an optional `SENTINEL_ALERT_WEBHOOK_URL`), and the console shows a red banner on every page with the hash and an
  explorer link until someone clicks "Mark as handled". A short grace period (`SENTINEL_GRACE_SECONDS`, default 2 s)
  covers the window between a transaction validating and the guard writing its record.
- **Incoming** (refunds, top-ups seen from the receiving side, deposits) → recorded only.
- **Reconnects** with exponential backoff; it also reconnects when no new ledger arrives for 20 s. After reconnecting
  it subscribes first, then backfills with `account_tx` from the last processed ledger, de-duplicating by hash, so
  nothing validated while it was disconnected is missed.

Its status (connected / reconnecting / stale / not running) shows in the **Quicknode live monitor** card on the
Treasury & Audit page and in `GET /health`. The sentinel only reads the guard's tables and writes its own; it never
signs or changes a payment. Operator actions that bypass the guard on purpose (e.g. `lock_treasury.py`) will also be
flagged — that is intended; mark them as handled.

**Production.** Here the sentinel shares the server and database with the guard, so a full compromise could also
silence it. In production, use **Quicknode Webhooks** (Streams filtered on the treasury and hot wallet addresses) to push
transactions to an alerting service deployed separately from the guard, with its own credentials and a read-only copy of
the authorized-transaction records.

## Lockdown and Contain

When the sentinel raises an `UNAUTHORIZED` alert, the operator can stop everything with one button. Nothing here runs
automatically: an alert alone never locks the guard or moves funds.

![Unauthorized alert with the Contain button](docs/images/alert.png)

**Contain** (red banner, with a second confirmation; `POST /api/lockdown/contain` with `{"confirm": true}`):

1. The guard enters **lockdown** first.
2. It then sends the hot wallet balance back to the treasury, keeping the account reserve and the transaction fee. The
   transaction carries the audit Memo `agentguard/contain`.
3. The transaction hash is registered in the guard database (`contained_txs`) after signing and **before** submission,
   so the sentinel reconciles the sweep as `matched` (`contain`) instead of flagging it as another unauthorized transfer.
4. The banner changes to "Contained: payments are paused, X XRP returned to the treasury", with a link to the sweep.

![After Contain: lockdown bar and contained banner](docs/images/contained.png)

**Lockdown** is stored in the database (`lockdown` table), so it survives a restart. While it is on:

- every payment request is denied with rule `LOCKDOWN` ("Security incident in progress; payments are paused"), before
  the merchant is even asked for a quote; payments already in progress are denied when re-evaluated before payment;
- pending approvals cannot be approved (HTTP 423), device signatures are not accepted, and no hot wallet top-up can be requested;
- every console page shows a LOCKDOWN bar.

Lockdown can only be released by hand, with the **Release lockdown** button (second confirmation;
`POST /api/lockdown/release`). Locking, the sweep and the release are written to `audit_events` as `lockdown_engaged`,
`contain_sweep` and `lockdown_released`. After a release the hot wallet holds only its reserve, so automatic payments
fail on chain until it is topped up from the treasury (approval + Ledger signature, see "Hot wallet balance cap").

The two screenshots above use the data of a real run on testnet (alert `10E3D85F…`, sweep `D6A4D1A7…`, 18.779335 XRP
returned); they were captured afterwards with the console's monitor and lockdown API responses replaced by that run's
records, since the incident had already been handled.

## Verify before release: an escrow extension to x402 (not standard x402)

x402 is "pay first, then receive": after getting paid, a merchant may return garbage. For large purchases AgentGuard
uses XRPL's native conditional Escrow instead: the funds are locked first, released to the merchant only if the delivery
passes verification, and refunded to the treasury otherwise.

**This is an extension defined by AgentGuard, not part of the x402 standard.** Neither x402-xrpl 0.3.4 nor the testnet
facilitator (whose `/supported` only lists `exact` and `upto`) supports escrow, so standard x402 clients and merchants
cannot use this flow.

### When escrow is used

Purchases that are approved, exceed `escrow_threshold_xrp` (default 5 XRP), and whose merchant offers an `escrow`
option in the 402 quote. Merchants that only support `exact` (e.g. `/data/b`) are unaffected and are still paid directly after approval.

### Quote format

The 402 response keeps the x402 v2 `PaymentRequired` structure, but the `scheme` in `accepts` is the custom `"escrow"`:

```json
{
  "scheme": "escrow", "network": "xrpl:1", "asset": "XRP",
  "amount": "6000000", "payTo": "r...", "maxTimeoutSeconds": 600,
  "extra": {
    "invoiceId": "…",
    "description": "XRPL DEX weekly volume: the 7 days of the ISO week (Mon-Sun) declared in dataSchema.coverage, one volume value per day (in XRP), plus the 7-day total",
    "dataSchema": {"profile": "xrpl_dex_7day",
                   "required": ["dataset", "week", "unit", "daily", "total_volume_xrp"],
                   "series": {"field": "daily", "min_items": 7, "date_field": "date", "value_field": "volume_xrp"},
                   "dataset": "xrpl_weekly_dex_volume", "unit": "XRP", "total_field": "total_volume_xrp",
                   "coverage": {"week": "2026-W42", "start": "2026-10-12", "end": "2026-10-18", "days": 7}},
    "escrow": {"condition": "PREIMAGE-SHA-256", "minSecondsBeforeCancel": 60,
               "proofHeaders": ["X-ESCROW-OWNER", "X-ESCROW-SEQUENCE", "X-ESCROW-TX"]}
  }
}
```

`description` and `dataSchema` are the merchant's commitments about the delivery, and verification checks against them.

**Acceptance terms are bound into the quote hash.** `quote_hash` covers the payment terms (scheme, network, asset,
amount, payTo) and the acceptance terms: the merchant's description (`extra.description` and `resource.description`),
`dataSchema`, and the delivery terms (`mimeType`, `maxTimeoutSeconds`, `extra.escrow`). Before hashing, the data is
normalized (sorted keys, NFC strings with collapsed whitespace), which removes only formatting differences. The approval
stores a full snapshot of the quote the approver saw. Before paying or locking funds the guard fetches the quote again,
and if the recomputed hash differs from the approved one, the payment is denied under R8. Verification uses only the
description and schema from the approval snapshot, never a version the merchant sends at payment time.

**Any change to the acceptance terms causes a denial. This strictness is intentional**: even if the merchant only
changes one sentence of the description or relaxes one field, what the approver approved is no longer the same
commitment. The guard will not pay; the purchase has to be started and approved again.

### Flow

1. **Lock**: the treasury submits `EscrowCreate` (destination = merchant, amount = quote, `Condition` = PREIMAGE-SHA-256
   condition, `CancelAfter` = ledger time + `escrow_cancel_after_seconds`), signed by the Ledger. The preimage is stored
   only in the guard's database and never goes through any API.
2. **Proof of payment**: the guard requests the resource again with these headers (instead of x402's `PAYMENT-SIGNATURE`):
   - `X-ESCROW-OWNER`: the locking account
   - `X-ESCROW-SEQUENCE`: the Sequence of the EscrowCreate
   - `X-ESCROW-TX`: the transaction hash of the EscrowCreate
3. **Merchant checks, then delivers**: the merchant looks up the escrow on chain: it is the destination, the amount equals the quote, there is a condition, there is enough time left before `CancelAfter`, and the escrow has not been used before. Only then does it return the data.
4. **Verification** (`guard/delivery_verifier.py`):
   - Generic deterministic checks: JSON object, non-empty, required fields present, at least 7 `daily` entries, valid date and non-negative value in each
   - Checks specific to 7-day DEX data (`dataSchema.profile = "xrpl_dex_7day"`, used only for data like merchant E's):
     `dataset`, `week` and unit match the quote; every date falls within `coverage`, with no duplicates and 7 consecutive days;
     every value is a finite non-negative number; `total_volume_xrp` equals the sum of the daily values.
     The acceptance period comes only from the `coverage` frozen in the approval snapshot, never from the current date.
     Writing a different week into the delivery does not help the merchant, and changing the period in the quote changes
     `quote_hash` (R8). The period is "the last complete ISO week", so the quote is the same on every day of a week and
     runs that cross midnight are not misjudged (e.g. approved on Oct 24 and delivered on Oct 25 is still 2026-W42).
     Garbage mode (sample data from 2019) is stopped at this step, without relying on the LLM
   - LLM semantic check (does the topic match, is it placeholder data): an extra layer that can only reject more. The LLM is not called when the deterministic checks fail

   **When the LLM is unavailable** (error, timeout, refusal):
   - 7-day DEX data: if all deterministic checks pass, the funds are released and the verdict notes "semantic check not completed" (`semantic_check: "incomplete"`).
     All acceptance terms for this data (period, dates, unit, values, total) are checked deterministically; the LLM is a bonus
   - Other schemas without specific checks: the deterministic checks cannot cover the date range or content, so the verdict is still a conservative fail (no release, refund)
5. **Release**: if verification passes, the guard submits `EscrowFinish` (with the preimage) and the merchant gets paid.
6. **Refund**: if verification fails (or the merchant does not deliver), the guard submits `EscrowCancel` once ledger time
   passes `CancelAfter`, and the funds go back to the treasury. The ledger does not allow cancelling before `CancelAfter`,
   and the guard also blocks it early.

Any account can submit `EscrowFinish` / `EscrowCancel`; the hot wallet submits them (paying only the fee), so the
treasury keys are not needed. All three transactions carry audit Memos; the Finish / Cancel Memo contains the sha256 of
the verification verdict (`verification_hash`), so anyone can recompute it from the verdict shown in the console and compare.

### Known limitations

- The merchant only gets paid after `EscrowFinish`, so it has to trust the buyer to verify honestly; in return, the buyer's verdict and its hash are published on chain.
- Deterministic checks only prove that the data has the right shape and period, not that the values are real on-chain volume.
  The LLM semantic check covers part of that; when the LLM is unavailable, 7-day DEX data is released based on the deterministic checks alone (and the verdict says so).
- The demo merchant E switches its delivery with `POST /data/e/mode {"mode": "normal" | "garbage" | "malformed"}`.

## Known limitations

- **The merchant's on-chain fallback is not part of the x402 protocol.** In the standard x402 flow, the merchant hands
  the buyer's signed transaction to the facilitator for settlement and delivers only after the facilitator confirms.
  When the testnet facilitator is unstable, `/settle` times out and the x402 middleware returns 409
  `settlement_status_unknown` (the money may already be on chain, but nothing is delivered). The demo merchant adds a
  fallback for this (`merchants/settle_fallback.py`): only on that 409, it looks up the transaction by hash and delivers
  only if the transaction is validated and successful, the destination, delivered amount and InvoiceID match an invoice
  it issued, the invoice has not expired, and the transaction has not been used before. This is the demo merchant's
  fallback for the standard flow; it does not change the protocol and other x402 merchants may not have it. The guard
  does not depend on it (if delivery fails, the guard reconciles by transaction hash and never pays twice).
