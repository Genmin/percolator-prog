# Mainnet Bounty 2 exact-binary claim: public `CatchupAccrue` still drains insurance

This is a Bounty 2 adjudication claim, not a current-master bug report.

The current `percolator-prog` mainline may retire public `CatchupAccrue` tag 31, which explains the closure of `aeyakovenko/percolator-cli#33` against the current program line. That closure does not answer the live Bounty 2 challenge, because Bounty 2 is an immutable deployed binary at a different program id and hash.

## Target

```text
Program:        6qWZvUtfyShbxTQkwjCayk3LuGqTGJwBo2QfkePK5jdJ
Slab:           CJKBStEn5VXEF9VNTChKKb5YW84MV7LycqMMziVuxJSc
Oracle:         7UVimffxr9ow1uXYxsr4LHAcV58mLzhmwaeKvJ1pjLiE
Feed ID:        ef0d8b6fda2ceba41da15d4095d1da392a0d2f8ed0c6c7bc0f4cfac8c280b56d
Program auth:   none
Data length:    447,504 bytes
SHA-256:        7c5b75aff1bd2a3f9ea145b63ee74a0c55d3af50922e802dac63388ef0639d1e
```

Observed locally:

```bash
solana program show -u m 6qWZvUtfyShbxTQkwjCayk3LuGqTGJwBo2QfkePK5jdJ
solana program dump -u m 6qWZvUtfyShbxTQkwjCayk3LuGqTGJwBo2QfkePK5jdJ /tmp/percolator_bounty2_mainnet.so
shasum -a 256 /tmp/percolator_bounty2_mainnet.so
wc -c /tmp/percolator_bounty2_mainnet.so
```

The dumped binary hash and length match the Bounty 2 provenance currently published in the CLI README.

## What this proof adds beyond #33

`#33` identified the right bug class: public `CatchupAccrue` advances market K without touching/liquidating accounts, so repeated cap-respecting catchup calls can stack lazy MTM beyond the maintenance buffer before one final liquidation socializes the deficit to insurance.

This addendum removes the ambiguity that remained after the issue was closed:

- It loads the exact dumped mainnet Bounty 2 BPF bytes, not a rebuilt local program.
- It registers the program under the actual Bounty 2 program id, so all PDAs are derived from the live target id.
- It uses the Bounty 2 inverted SOL/USD configuration (`invert = 1`) and the real Pyth SOL/USD feed id.
- It uses the deployed Bounty 2 fee/risk envelope: `mm=500`, `im=500`, `trading_fee=1`, `liq_fee=5`, `max_price_move_bps_per_slot=49`, `MAX_ACCRUAL_DT_SLOTS=10`, account fee `5_882_000`, maintenance fee `58`, and `tvlInsuranceCapMult=20`.
- It demonstrates the root class still works against the immutable Bounty 2 target even though current `origin/main` now rejects tag 31.

## Reproduction

Artifact:

```text
Public commit: https://github.com/Genmin/percolator-prog/commit/1642c98c97b3e24331c266e194cd77d193131627
Public branch: https://github.com/Genmin/percolator-prog/tree/codex/bounty2-exact-binary-claim
percolator-prog-bounty2-claim/tests/test_bounty2_exact_binary_claim.rs
percolator-prog-bounty2-claim/tests/common/mod.rs
```

Command:

```bash
cargo test --test test_bounty2_exact_binary_claim -- --nocapture
```

Result:

```text
running 1 test
insurance_after_setup=5011764000
before attack: insurance=5088571600 long_cap=19961596201 short_cap=19961596201 size_q=53000000000000
after liquidation: insurance=0 long_cap=19961596201 short_cap=0 long_pnl=0 short_pnl=0
test exact_mainnet_bounty2_binary_catchup_accrue_drains_insurance ... ok

test result: ok. 1 passed; 0 failed
```

## Attack shape

The proof uses two controlled accounts with 20 SOL each, opens the max-risk exposure on the inverted Bounty 2 market, then submits two public `CatchupAccrue` calls at 10-slot spacing using cap-respecting raw SOL/USD moves:

```text
slot 100: raw SOL/USD = 138_000_000
slot 110: raw SOL/USD = 131_790_000
slot 120: raw SOL/USD = 125_859_450
```

Because the market is inverted, the raw SOL/USD drop raises the engine-space price. The long side gains, the short side becomes insolvent, and a permissionless `LiquidateAtOracle(short_idx)` realizes the stacked lazy MTM in one shot. Insurance falls from `5_088_571_600` atoms to `0`.

No live drain transaction was executed. This is an exact-binary local replay for responsible Bounty 2 adjudication.

## Requested adjudication

Please adjudicate this as a Bounty 2 win against the immutable deployed target. The key distinction is:

- Current source line: public tag 31 may be retired, so the bug can be closed as stale for `origin/main`.
- Bounty 2 deployed binary: public tag 31 is present, program authority is burned, and the exact dumped BPF replay drains insurance to zero.
