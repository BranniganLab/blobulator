# Current backend workflow

This diagram describes the current call path in `compute_blobs.py`. Each main
stage adds or changes columns in the same per-residue DataFrame. It describes
the implementation as it exists today; the proposed refactor is in
`plan_for_backend.log`.

```mermaid
flowchart TD
    CLI[Command line: __main__.py] --> INPUT
    WEB[Website: blobulation.py] --> INPUT
    PY[Python callers: blobulator.compute] --> INPUT

    INPUT[Sequence + H* cutoff + Lmin + optional scale, window, disorder, colors]
    INPUT --> BUILD[build_sequence_df: residue position, name, hydropathy, charge, disorder]
    AA[(amino_acids.py: residue property tables)] --> BUILD

    BUILD --> SMOOTH[smooth_and_digitize: centered rolling hydropathy; above H* = 1, at or below = -1, NaN = 0]
    SMOOTH --> TYPES[assign_blob_types: classify runs using Lmin]
    TYPES --> NAMES[name_blobs: assign h, p, s group names]
    NAMES --> METRICS[compute_blob_properties: group by blob name; length, hydropathy, charge, disorder]
    METRICS --> DERIVED[Das-Pappu class, dSNP enrichment, Uversky score]
    ENRICH[(Packaged enrichment CSV)] --> DERIVED

    DERIVED --> COLORQ{include_colors?}
    COLORQ -- Yes --> COLORS[assign_colors: selected blob type, NCPR, Das-Pappu, enrichment, Uversky, disorder tracks]
    MAPS[(Packaged color lookup CSVs)] --> COLORS
    COLORQ -- No --> PARAMS
    COLORS --> PARAMS[Add input parameter columns]
    PARAMS --> FULL[Full per-residue DataFrame]

    FULL --> WEBJSON[Website: JSON rows for plots and API]
    FULL --> PYRESULT[Python caller: full result]
    FULL --> CLEAN[clean_df: select and rename CSV columns]
    CLEAN --> CSV[CLI or website: downloadable CSV]
```

Notes for our review:
- `smooth_and_digitize()` treats a value exactly equal to H* as non-hydrophobic.
- The run classification has two passes. We still need to trace short
  hydrophobic runs and naming transitions with small concrete examples.
- `clean_df()` deletes internal columns from its input before returning the
  selected CSV view. Its current behavior matters when callers reuse a result.
- The website reads fields from the full result, including residue positions,
  smoothed hydropathy, track height, and six color tracks. The CSV uses renamed
  fields such as `Blob_Name` and `Blob_Type`.
