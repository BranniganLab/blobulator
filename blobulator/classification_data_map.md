# Classification data map (current implementation)

This is a read-only trace of `compute_blobs.py`, focused on hydropathy smoothing,
blob classification, and naming. It describes observed code paths, not a claim
that every path matches the intended scientific rule. No code was changed.

| Function | Reads | Writes or returns | Dependencies and effects |
| --- | --- | --- | --- |
| `calculate_smoothed_hydropathy(series, window)` | Hydropathy Series; window length | New rolling-mean Series | Pandas `rolling(window, min_periods=0, center=True).mean()`; partial windows occur at sequence ends. |
| `smooth_and_digitize(df, H*, window)` | `residue_hydropathy` | Adds `residue_smoothed_hydropathy`, `hydropathy_digitized` to the same DataFrame | Calls `calculate_smoothed_hydropathy`; uses NumPy for NaN detection. |
| `assign_blob_types(df, Lmin)` | `hydropathy_digitized` | Adds `residue_blob_type_pre`, `residue_blob_type`, `assign_residue_track_bar_height`, `residue_blob_groups` to the same DataFrame | Calls `assign_residue_track_bar_height()` and `name_blobs()`; fills missing group names with `s`. |
| `name_blobs(types)` | Ordered list of `h`, `p`, `s` (or `t`) labels | New list of one name per residue | Calls `to_base26()` for suffix letters; uses local counters and two passes. |

## Exact flow through the two classification passes

1. Smoothing compares each smoothed value with H*. Above H* becomes `1`, at
   or below H* becomes `-1`, and NaN becomes `0`.
2. The first run length counts consecutive identical digitized values in
   `residue_blob_type_pre`.
3. The first label is `h` only for a `1` run of length at least Lmin. A `0`
   becomes temporary `t`. Every other residue becomes provisional `p`,
   including residues in a short **above-H*** run.
4. The second run length counts consecutive provisional labels and overwrites
   `residue_blob_type_pre`. Adjacent provisional `p` runs can therefore merge
   across a short above-H* run.
5. The second label keeps `t`; a non-`t` run of at least Lmin keeps its `h` or
   `p` label; a shorter run becomes `s`. Track height is assigned from the
   final label: `h` 0.6, `p` 0.2, and everything else 0.4.
6. `name_blobs()` names the final labels. The resulting name is stored in
   `residue_blob_groups` and later used as the group key for blob metrics.

```mermaid
flowchart LR
    A[residue_hydropathy] --> B[Centered rolling mean]
    B --> C[Digitize using H*]
    C --> D[Count digitized runs]
    D --> E[Provisional h / p / t]
    E --> F[Count provisional runs]
    F --> G[Final h / p / s / t]
    G --> H[Track height]
    G --> I[Two-pass blob naming]
    I --> J[residue_blob_groups]
```

## Naming state to review with examples

`name_blobs()` first builds preliminary names using separate `h`, `p`, and `s`
counters. A new `p` run increments both the `p` counter and an `h` counter;
an `s` run records the current `h` counter. A second pass may append a base-26
letter to an `h` name when its number appears among the recorded `s` group
numbers. The letter counter advances at new `s` runs and resets at `p` names.
The exact visible names at transitions should be captured from small inputs
before simplifying this state machine.

## Known discrepancies and unverified paths

- The agreed h/p/s description says s-blobs are short below-H* groups. The
  current code can also label a short above-H* group `s` (or merge it into a
  longer provisional `p` run). This is a code observation, not an approved
  change to scientific behavior.
- The docstrings describe the smoothing window as `Lmin`, although the
  `compute()` signature has separate window and minimum-blob arguments.
- `t` is possible in the code for NaN hydropathy. We have not run an example
  that produces it or traced its downstream grouping and naming behavior.
- `assign_blob_types()` assigns `pd.Series(names)` by index; behavior with a
  non-default DataFrame index has not been checked.
- This map comes from reading source on the current branch. Next, use small
  inputs in the `blobulator` environment to capture actual outputs before
  writing characterization tests.
