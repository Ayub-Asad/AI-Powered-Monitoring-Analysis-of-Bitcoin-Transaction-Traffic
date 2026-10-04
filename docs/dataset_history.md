# Dataset generator history (2026-09-25)

Three of the four issues from the milestone review were root-caused to specific
generator bugs and fixed with small, targeted edits to
`btc_synthetic_dataset_generator.py` (no schema change, no redesign):

1. **num_inputs/num_outputs vs address-list length** — was 206/8,764 rows
   mismatched. Root cause: `gen_high_value_single_hop` drew the input count
   twice independently (once for the address list, once for `num_inputs`);
   `gen_anomalous_port` hardcoded `num_inputs=1, num_outputs=1` regardless of
   how many addresses were actually sampled. Fixed by drawing the count once
   and reusing it for both the list and the field. **Verified: 0 mismatches
   across the regenerated dataset** (was blocking any graph-degree feature
   that trusted `num_inputs`/`num_outputs` over the address lists).

2. **Repeated output address in peeling_chain** — every peeling_chain
   transaction emitted the *same* address twice as `"addr|addr"` instead of a
   distinct peel-target and change address. Fixed to mint two distinct
   addresses; the chain now continues via the change address, as a real
   peeling chain does. **Verified: 0 duplicate-output rows in peeling_chain**
   (was going to create degenerate self-loop-like edges in the transaction
   graph for every single peeling_chain row, ~100+ rows).

3. **fee_rate_sat_vb vs fee_btc consistency** — in every anomaly generator
   except `fee_anomaly`, `fee_rate_sat_vb` was drawn independently of
   `fee_btc`, so implied transaction size (`fee_btc*1e8/fee_rate_sat_vb`)
   ranged from 11 to 36,000 vB — physically impossible, and a trivial
   shortcut a model could use to separate anomalous from normal rows for
   reasons that have nothing to do with genuine anomalous behaviour. Fixed by
   deriving `fee_rate_sat_vb` from `fee_btc` and an estimated vsize (same
   `140 + 40*n_in + 30*n_out` formula already used for normal traffic) in
   `rapid_fire_layering`, `dust_attack`, `high_value_single_hop`,
   `peeling_chain`, `anomalous_port_usage` and `geo_velocity`. The intended
   anomaly signal for each type is preserved (e.g. `high_value_single_hop`
   still pays a tiny absolute fee on a huge amount; only the sat/vB figure is
   now physically plausible, ~30-240 instead of an unrelated 1-4). **Verified:
   implied vsize is now 200-330 vB for every anomaly type** (was leaking a
   free "is this row internally consistent" feature).

**Not fixed:** `country`/`asn` not being geo-consistent with `src_ip` — that requires a real IP-allocation table, which is a
generator redesign, out of scope for a bug-fix pass.

**Consequence of the fixes:** the generator consumes a slightly different
number of random draws per anomaly row, so `--seed 42` no longer reproduces
the exact byte-for-byte v1 file from before 2026-09-25 (record count moved
from 8,764 to 8,726 at the default budgets). It is still fully deterministic
for a given seed post-fix. The schema and column set are unchanged. The tracked legacy dataset is retained unchanged; reproductions should use a separate output path.


See [Dataset v2](dataset_v2.md) for the current schema and [milestone validation](milestone_validation.md) for subsequent verification.
