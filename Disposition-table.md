# The harmonization disposition table

**Status:** complete. This table follows the writer on `main`. **Last edited:** 2026-11-03.

This table assigns one disposition to each transformation of the Census 1 builder. The 39 steps and the
validation suite come from `tools/cellxgene_census_builder` in the
[cellxgene-census](https://github.com/chanzuckerberg/cellxgene-census) repository. Design section numbers refer to
the [design record](Design-record).

The dispositions are:

- writer: the census dataset writer performs the step for one dataset at ingestion.
- caller: the curation pipeline step or the reconciliation job performs the step before it calls the writer
  ([design 3.7](Design-record#37-writer-inputs)).
- catalog builder: the catalog builder performs the step when it updates the live catalog
  ([design 3.3](Design-record#33-release-contents)).
- release builder: the release builder performs the step when it assembles a release
  ([design 3.3](Design-record#33-release-contents)).
- replaced: another mechanism covers the step. The note names the mechanism.
- dropped: no consumer remains. The note names what breaks if that is wrong.

The Status column gives the state of each step. "Done" marks a step that the code on `main` performs.
"Planned" marks a step that planned work takes. "Later" marks a step that waits on an open design decision.
"Not planned" marks a step that no planned work takes yet. A dropped step has the status "none".

Two rules that this table sets:

- The writer keeps the Census 1 cell filters (step 11). These are `tissue_type` in tissue or organoid, the assays
  that the experiment permits, and `is_primary_data == True` for spatial data. Admission is per dataset. The writer admits
  or refuses a dataset whole, and it filters cells inside an admitted dataset exactly as the Census 1 builder
  does. The differential harness then compares equal cell sets. The writer on `main` applies these filters.
- The writer keeps only the `uns` keys that the curation schema defines, such as `citation`, `title`, and the
  organism fields. It drops contributor analysis artifacts. The writer on `main` keeps the keys that its
  `uns_keys` configuration lists. The default is the two keys that the Census 1 builder reads, `schema_version`
  and `organism_ontology_term_id`. No planned work takes the change to the curation schema keys.

## Admission

| # | Builder behavior | Disposition | Status | Notes |
| --- | --- | --- | --- | --- |
| 1 | Discover manifest + schema-version gate | writer + reconciliation job | done (manifest); planned (reconciliation); not planned (schema-version gate) | New datasets arrive through the curation pipeline step. The reconciliation job compares published dataset versions with catalog rows and writes the missing stores ([design 3.6](Design-record#36-writer-operation)). Today `tools/cxg-manifest.py` builds a manifest from the curation API, and the reconciliation job writes a store for each entry. Planned work adds the comparison with catalog rows. No planned work takes the schema-version gate yet. Schema conformance is writer admission, recorded as `curation_schema_version` and `census_eligible` ([design 2.1](Design-record#21-catalog-fields)). The gate follows the curation schema version that the corpus declares ([design 3.7](Design-record#37-writer-inputs)). The writer records drift and does not ingest it. |
| 2 | Blocklist; duplicate `dataset_id` collapse | writer + catalog builder | not planned | The writer applies the reconciliation blocklist from the policy configuration ([design 1.3](Design-record#13-store-contents), [3.7](Design-record#37-writer-inputs)) and records the refusal as `census_eligible: false` with a reason. Duplicates cannot arise under `dataset_version_id` identity. The catalog builder asserts `dataset_id` uniqueness, and the SDK reports an error when a `dataset_id` occurs in more than one source ([design 4.4](Design-record#44-query-execution)). The SDK check is done. |
| 3 | Filesize ordering of datasets | dropped | none | This step fixed the total order of `soma_joinid`. No corpus order exists and identity is intrinsic ([design 1.6](Design-record#16-cell-and-gene-identity)), so no consumer remains. |
| 4 | Zero-cell dataset exclusion | writer | done | The writer refuses a dataset with zero cells after the filters and records the reason. It writes no store. |
| 5 | Dataset `soma_joinid` assignment | dropped | none | The old mapping is published once (decision 7). A wrong mapping breaks re-joins of old work. A test must prove the mapping before it is published. |
| 6 | `census_info/datasets` table | catalog builder | planned | The catalog's description fields carry it ([design 2.1](Design-record#21-catalog-fields)). The prototype catalog builder writes no description fields yet. |

## Reading and filtering

| # | Builder behavior | Disposition | Status | Notes |
| --- | --- | --- | --- | --- |
| 7 | Staging with size check | caller | done | The caller stages the dataset and checks its size against the manifest ([design 3.7](Design-record#37-writer-inputs)). The writer fetches nothing. |
| 8 | `raw/X` selection when a raw group exists | writer | done | The writer keeps this step. The corpus carries raw counts. |
| 9 | Per-file `uns/schema_version` and encoding assertion | writer | not planned | This step has three checks. The writer refuses the dataset when the file's `uns/schema_version` differs from the version that Discover declares for that dataset version. It also refuses an AnnData encoding version that it cannot parse. The third check records `curation_schema_version` ([design 2.1](Design-record#21-catalog-fields)) and compares it with the schema version that the corpus declares in the policy configuration ([design 3.7](Design-record#37-writer-inputs)). The writer holds a dataset on a newer version and records the reason until the corpus declares that version. The live datasets are on schema 7.1.0. The Census 1 builder pins 7.0.0. |
| 10 | Duplicate-coordinate `sum_duplicates()` | writer | done | The writer keeps this step. The gene remap calls `sum_duplicates()`. |
| 11 | Cell filter (tissue_type, assays, spatial primary) | writer | done | The writer applies the same criteria as the Census 1 builder, from the same allowlists ([design 1.3](Design-record#13-store-contents), [3.7](Design-record#37-writer-inputs)). For the 1,258 datasets of Census 1 LTS `2025-11-08`, the stores hold the same 202,636,280 cells as Census 1. |
| 12 | Gene filter (`feature_biotype == "gene"`, organism match) | writer | done | Projection onto the pinned reference covers this step. The projection keeps a feature when `feature_biotype` is `gene` and `feature_reference` is the organism of the dataset. |
| 13 | `obs` projection, dtype normalization, `dataset_id` stamp | writer | done (Census 1 columns and `dataset_id`); planned (schema 7.1.0 columns) | The target is the column set of the curation schema version that the corpus declares. Schema 7.1.0 adds perturbation columns, which a frozen list omits. The writer on `main` projects `obs` onto the Census 1 columns, each with a fixed type, and drops every other source column. It adds `dataset_id` as the first column. The SDK refuses a store whose `dataset_id` differs from its catalog row. |
| 14 | `var` projection to the 4-column form | writer | done | The pinned reference supplies the feature metadata. The store `var` is the pinned reference with its five columns, plus the `measured` column of row 33. Census 1 drops `feature_version`, so the SDK run of the harness records that column as an expected difference. |

## The corpus axes

| # | Builder behavior | Disposition | Status | Notes |
| --- | --- | --- | --- | --- |
| 15 | `obs` concatenation in dataset order | dropped | none | The SDK concatenates stores by position at read time ([design 4.3](Design-record#43-additive-source-composition), [4.4](Design-record#44-query-execution)). No corpus frame exists. |
| 16 | `var` first-seen union | replaced | done | The pinned full reference replaces the union ([design 1.5](Design-record#15-gene-reference)). Positions do not change when a dataset enters the corpus. |
| 17 | Cell and gene `soma_joinid` assignment | dropped | none | Identity is `(dataset_id, observation_joinid)` and `feature_id` ([design 1.6](Design-record#16-cell-and-gene-identity)). Decision 7 publishes the old mapping. |
| 18 | `tissue_general` derivation | writer | done | Per cell through the pinned `cellxgene_ontology_guide` 1.9.0, the version that Census 1 pins, and a catalog column ([design 2.1](Design-record#21-catalog-fields)). The package reads no network, so the roll-up is not staged reference data ([design 3.7](Design-record#37-writer-inputs)). The receipt records the package version. |
| 19 | Sentinel placeholders for missing columns | dropped | none | This step served the concatenation of a heterogeneous corpus. The writer computes statistics before the write and projects nullable dtypes, so a store has no sentinel values. |
| 20 | Joinid bookkeeping and the feature_id→joinid map | replaced | done | Reference positions are the gene coordinates. No per-build map exists. |
| 21 | Contiguity assertion | dropped | none | No corpus axis exists. |
| 22 | Categorical casting and dtype assertion on write | writer | done (`obs` types) | This step becomes the store's dtype and encoding policy. The differential harness set two constraints: a stable representation for nullable integers and Zarr v3 stable dtypes only. The writer on `main` gives each `obs` column one of five types: categorical with sorted string categories, bool, string, int64, or float64. No `obs` value is null. |
| 23 | Dataframe write with explicit TileDB domain | dropped | none | This step is TileDB-specific. The Zarr counterpart is the layout in [design 1.4](Design-record#14-store-layout): chunked and sharded `obs` and `obs_index`. |

## Expression and derived values

| # | Builder behavior | Disposition | Status | Notes |
| --- | --- | --- | --- | --- |
| 24 | Gene remap into corpus space; unmappable gene fails the build | writer | done | The remap targets the pinned reference. A gene outside the pinned reference stops the write with an error. The error names the pinned version and the first absent `feature_id` values. The task fails, and the run starts no new task. The choice between this error and the refusal of one dataset is open (PR #7, review item 2). |
| 25 | Single-modality assertion | writer | not planned | This check is admission. |
| 26 | X coercion (CSR, float32, non-negative-integer assertion) | writer | planned | The writer keeps this step. The writer on `main` writes CSR and keeps the source dtype. It does not convert to float32, and it does not check for non-negative integer values. |
| 27 | Per-cell statistics (`raw_sum`, `nnz`, `raw_mean_nnz`, `raw_variance_nnz`) | writer | done (statistics); planned (ranges in the summary record) | The statistics are per dataset. Their ranges go in the summary record ([design 1.4](Design-record#14-store-layout), [2.3](Design-record#23-discover-metadata)). The writer keeps the exact `raw_sum`. Census 1 sums float32 counts in float32, so its value differs when a row sum is above 2^24. This occurs in 385 of the 202,636,280 cells of Census 1 LTS `2025-11-08`, by at most 7 counts. |
| 28 | `n_measured_vars` | writer | done | `n_measured_vars` is the count of the dataset's assayed genes, from its filtered source `var`, and not the reference length. The meaning survives the longer `var`. |
| 29 | Per-gene `nnz` and `n_measured_obs` | writer + release builder | planned | The writer writes the per-gene `nnz` for each dataset as a file next to the store, in the asset bucket ([design 3.4](Design-record#34-derived-per-dataset-files)). A new aggregate definition rewrites these files and not the store. The release builder sums them at release. `n_measured_obs` is not in the per-dataset file. The release builder derives it from the assayed gene set and `n_obs`, and it writes the two totals into `var` of the organism store ([design 3.3](Design-record#33-release-contents)). |
| 30 | Stats merge into the corpus frame | dropped | none | The writer writes statistics into its own `obs`. No corpus frame and no sentinel exist. |
| 31 | `X["raw"]` write at corpus coordinates | writer | done | The writer writes plain CSR at the reference gene coordinates, and plain CSR is the `X` encoding of each store (design 6.10). The store's rows are the dataset's rows, so no row shift occurs. |
| 32 | `X["normalized"]` derivation | writer + SDK | planned | The SDK calculates the normalized values on read, and the writer adds one `obs` column of row sums with the gene-length correction ([design 1.3](Design-record#13-store-contents)). The Census 2 team chose this on 2026-11-02. The store on `main` has no normalized layer and no row-sum column yet. The normalization applies the Census 1 algorithm: gene-length correction for the 21 full-gene assay terms ([design 3.7](Design-record#37-writer-inputs)), division by the row sum, 15-mantissa-bit round-half-to-even, and a subnormal value for zero. The target is a bit-identical result. The differential harness compares the result with Census 1 under its tolerance. |
| 33 | Presence matrix assembly | writer + release builder | done (writer); planned (release builder) | The writer marks the dataset's assayed genes in the `var` column `measured`. `X` cannot recover the set, because a stored zero does not say whether the gene was measured ([design 1.3](Design-record#13-store-contents)). The release builder builds the presence matrix for each organism from the recorded sets ([design 3.3](Design-record#33-release-contents)). |
| 34 | Spatial extraction (scene, point cloud, image) | writer | later | The writer extracts spatial data after the design defines the representation ([design 6.3](Design-record#63-spatial-representation)). Until then, the default assay allowlist admits Visium V1 and Slide-seqV2 datasets, and the writer stores them without scenes, point clouds, or images. |

## Corpus tables and metadata

| # | Builder behavior | Disposition | Status | Notes |
| --- | --- | --- | --- | --- |
| 35 | Per-category summary counts | catalog builder | done | The catalog builder counts the cells of each store by category value and writes the counts into the catalog column `cell_counts` ([design 2.1](Design-record#21-catalog-fields)). The SDK answers a count from this column. The catalog snapshot in a release is the citable copy. |
| 36 | `census_info/summary` | release builder | planned | This table becomes release metadata in the manifest ([design 3.3](Design-record#33-release-contents)). |
| 37 | `census_info/organisms` | release builder | planned | This table becomes release metadata in the manifest ([design 3.3](Design-record#33-release-contents)). |
| 38 | Provenance (`created_on`, `git_commit_sha`) | writer + catalog builder | planned | The summary record and the inventory carry the store's provenance ([design 1.4](Design-record#14-store-layout)). Today the receipt of the reconciliation job holds it: the recipe, the versions of the writer, anndata, and zarr, and the configuration. The release manifest carries its own provenance and digests ([design 3.3](Design-record#33-release-contents)). |
| 39 | Bounding-box metadata scrub | dropped | none | This step was a TileDB-SOMA workaround. Nothing remains to scrub. |

## The validation suite

| Check | Disposition | Notes |
| --- | --- | --- |
| Per-dataset passes: obs equals filtered source, `X["raw"]` equals source on assayed genes, stats recomputed, assayed set correct | writer | Self-checks at ingestion. A failed check fails the write. The differential harness runs the corpus-scale form. Today the reconciliation job runs a round-trip check when the run sets `--check`. A failed check keeps the store, and the report step fails the run. The check compares the `obs` columns, the `tissue_general` pair, the statistics, and the assayed gene set with values that it calculates from the source. It also fails when the store holds a slot group that it does not compare and that its exception list does not name. |
| Joinids unique and exactly `[0, n)` | replaced (done) | On every write, the writer refuses a null or repeated `observation_joinid`. A store holds one `dataset_id`, so `(dataset_id, observation_joinid)` is unique. |
| `var` union check | replaced | Projection against the pinned reference is the check. |
| No duplicate coordinates in either X layer | writer | The writer removes duplicate coordinates with `sum_duplicates()` and does not check for them. |
| Normalization recomputed, row sums near 1, no stored zero | replaced | The store holds no normalized layer, so no per-dataset check of the layer applies. The harness compares the normalized values of the SDK with Census 1. The round-trip check compares the row-sum column with the source when the writer adds the column. |
| `dataset_id`/`dataset_version_id` unique in the manifest | release builder | The release builder asserts uniqueness. The SDK reports an error when a `dataset_id` occurs in more than one source ([design 4.4](Design-record#44-query-execution)). |

## New: contributor `uns`

| Input | Disposition | Status | Notes |
| --- | --- | --- | --- |
| Contributor `uns` (not among the 39 steps; the Census 1 corpus does not carry it) | writer: allowlist | done (default keys); not planned (curation schema keys) | The writer keeps the `uns` keys that its `uns_keys` configuration lists and drops contributor analysis artifacts ([design 1.3](Design-record#13-store-contents)). The default holds `schema_version` and `organism_ontology_term_id`. The allowlist is policy configuration ([design 3.7](Design-record#37-writer-inputs)). This removes the unstable-dtype exposure (one dataset in a 25-dataset sample carried scanpy record arrays). The Census 1 corpus carries no contributor `uns`, so nothing regresses. |

## New: `obs` column names with a slash

| # | Input | Disposition | Status | Notes |
| --- | --- | --- | --- | --- |
| 40 | An `obs` column whose name holds a `/` (clinical units, compound cell type labels, cell2location factors; 6 of 100 sampled human datasets, 1 or 2 columns each) | writer: drop, prototype only | done (drop); planned (rename) | Zarr gives `/` its path meaning, so the write fails on the column. The prototype writer (PR #2) drops the column and records the name in the receipt. The option when this moves past the prototype is a rename to a Zarr-safe name with the mapping recorded ([design 1.4](Design-record#14-store-layout)). |

## Status, by row

| Status | Rows |
| --- | --- |
| done | 1 (manifest), 4, 7, 8, 10, 11, 12, 13 (Census 1 columns and `dataset_id`), 14, 16, 18, 20, 22 (`obs` types), 24, 27 (statistics), 28, 31, 33 (writer half), 35, 40 (the drop), and the default keys of the contributor `uns` allowlist |
| planned | 1 (comparison with catalog rows), 6, 13 (schema 7.1.0 columns), 26, 27 (ranges in the summary record), 29, 32, 33 (release builder half), 36, 37, 38, 40 (rename) |
| later | 34 |
| not planned | 1 (schema-version gate), 2, 9, 25, and the curation schema keys of the contributor `uns` allowlist |
| none | 3, 5, 15, 17, 19, 21, 23, 30, 39 (dropped) |
