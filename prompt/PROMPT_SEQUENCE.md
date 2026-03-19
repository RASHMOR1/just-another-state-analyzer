# Generic Project Audit Prompt Sequence (Issue-Oriented)

Use these prompts in order. Do not skip steps.

In every answer:
- Include exact code references: file path, function/method name, and relevant line numbers when available.
- Include at least one call chain from each externally reachable surface to the code being analyzed.
- Separate proven facts from assumptions.
- If the project does not have an exact analogue for a term below, explicitly map it to the closest concept in the target codebase before continuing.

Suggested mappings:
- `entrypoint` -> API handler, controller, RPC method, CLI command, contract entry, event consumer, scheduler job, webhook, callback, or public function.
- `object/state` -> record, database row, struct, class instance, storage slot, cache entry, document, queue item, position, order, account, or aggregate.
- `price/oracle` -> any trusted external signal, market data, reference value, config feed, off-chain payload, cache, or derived input.

## Prompt 1: Full Mutation Map (Include Reachable Internal/Public Flows)
Map every function that can mutate project-critical state, including:
- externally callable functions and any internal/helper/package-private/public functions reachable from them.
- state fields such as balances, reserves, inventory, supply, counters, indexes, accumulators, statuses, permissions, quotas, configuration, external-integration settings, and cached derived values.

Output table:
`file::module/class::function | mutates fields/state | direct caller(s) | externally reachable from which entrypoint(s) | auth gate / trust boundary`

## Prompt 2: Source-of-Truth Reconciliation Invariants
Define and prove invariants between aggregate/global state and per-record state, including:
- global counters/totals vs sum over live records.
- reserved/available/locked resources vs per-record allocations, collateral, debt, fees, or pending work.
- total supply/resources vs mint/burn/create/delete/issue/redeem accounting.
- cached or indexed state vs canonical source-of-truth state.

For each invariant:
`name | formula | write sites | must hold at (function exit / transaction exit / after async cleanup / eventual consistency boundary)`

## Prompt 3: Branch-Complete State Transition Audit
For each lifecycle function in the project's main state machine (`create`, `open`, `update`, `execute`, `settle`, `finalize`, `cancel`, `close`, `delete`, `cleanup`, or equivalent):
- enumerate all branches that move an object into a terminal or special state.
- show resulting values of primary quantitative fields, balances, counters, and status flags.
- prove no impossible combinations remain unless explicitly intended and reconciled.

Output:
`branch condition | writes | resulting state tuple | downstream consumer assumptions`

## Prompt 4: Must-Update-Together Sets (Cross-Module / Cross-Layer)
Identify all must-update-together sets and verify all branches update the full set.

Examples:
- `{record state, global counters}`
- `{record state, reserved/available resource totals}`
- `{status flag, side effects}`
- `{config value, derived cache/index}`
- `{execution marker, settlement/accounting side effects}`

For each set:
`set members | functions touching each member | divergence branch | impact`

## Prompt 5: Trusted Input vs Global Accounting Separation
Audit every flow with user-specified, externally supplied, cached, or derived inputs, such as:
- prices, thresholds, quotes, hints, deadlines, slippage bounds, signatures, proofs, IDs, cached values, external API payloads, or routing parameters.

For each use:
- classify it as `trigger/validation`, `execution/settlement`, or `global accounting/state mutation`.
- prove global accounting and canonical state transitions use only trusted/canonical inputs.
- flag any path where user-controlled, stale, cached, or derived input is reused for global accounting.

Output table:
`function | variable | source (canonical/user/external/cached/derived) | role | safe/unsafe reason`

## Prompt 6: Execution Path Deep Dive
For each major execution flow:
- direct execution
- deferred/queued execution
- batched execution
- callback/event/webhook/cron-driven execution

Trace:
1. Exact call graph from externally reachable entrypoint to core state mutation and model/math logic.
2. Dataflow graph for critical inputs and transformed arguments.
3. List of state/accounting fields affected by each critical input.

Highlight:
- substitutions from canonical live input to synthetic, cached, derived, or user-specified values.
- changes in trust level across layers.

## Prompt 7: Time-Amplification & Staleness Interaction
For accrual, decay, retry, timeout, expiry, backfill, reward, interest, funding, reservation, or rate-limit logic:
- map where elapsed time/block/height/version/epoch is read and applied.
- prove the signal multiplied or combined with `elapsed` is live and correct for the same interval.
- identify paths where stale, cached, or user-derived values can be amplified by long elapsed intervals or repeated processing.

Output:
`accrual/update function | signal input | elapsed source | amplification risk | reachable via`

## Prompt 8: Differential Path Equivalence
Compare pairs of execution paths that should be logically or economically equivalent, such as:
- direct execution vs queued/deferred execution
- one-step full completion vs partial completion + cleanup/finalization
- automatic recovery/settlement vs manual/admin recovery path
- sync path vs async/eventual-consistency path

For each pair:
`same pre-state test | expected equal post-state variables | actual divergence`

## Prompt 9: Reachability Proof with Attacker / User Constraints
For each suspected divergence:
- provide exact entrypoint sequence.
- list required objects, approvals, roles, capabilities, records, or environmental conditions, and whether the attacker/user can supply or influence each.
- list asserts, guards, quotas, caps, deadlines, and trust checks that are passed.
- state whether the sequence requires one transaction/request or multiple.

Label:
- `ALIVE` if practically reachable.
- `DEAD` if blocked by a real guard, unavailable capability, or impossible precondition.

Also provide a minimal reproducible sequence.

## Prompt 10: Minimal Numeric or State Counterexamples
Produce concrete counterexamples for each `ALIVE` issue using:
- tiny amounts or counts
- boundary values
- low/high reference values
- minimum viable privileges
- long elapsed times
- minimal async/concurrent interleavings where relevant

Show:
- before/after values for all affected state variables
- equation-level or state-machine walkthrough
- rounding, truncation, ordering, and cleanup behavior at each step

## Prompt 11: Property-Based Test Specs
Generate test specs, not fixes yet, for each invariant:
- one normal-case property
- one adversarial edge-case property
- one regression reproducer for each `ALIVE` issue

Each test spec must include:
`setup objects/state | calls/transactions/events | assertions on final state | assertions on emitted side effects/logs/errors if relevant`

## Prompt 12: Patch Guidance Prompt
For each `ALIVE` issue, propose minimal safe fix options:
- smallest localized patch
- stronger architectural fix
- migration, reconciliation, or backfill needs for already-corrupted state

For each option:
`files/functions touched | invariant restored | compatibility/performance/operational risk`

## Prompt 13: Re-Run Verification Prompt
Re-run the full invariant matrix after proposed fixes:
- confirm each prior `ALIVE` case becomes `DEAD`
- confirm no regression on direct, deferred, async, and administrative execution paths
- confirm canonical state and aggregate reconciliation still hold after cleanup/retries/replays

Output a final matrix:
`invariant | pre-fix status | post-fix status | proof artifact`
