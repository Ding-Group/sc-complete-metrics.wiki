# `cell_cycle`

**Module:** `scib.metrics.cell_cycle`  
**Import:** `from scib.metrics import cell_cycle`

## Signature

```python
cell_cycle(
    adata_pre,
    adata_post,
    batch_key,
    embed=None,
    agg_func=np.nanmean,
    organism='mouse',
    n_comps=50,
    recompute_cc=True,
    precompute_pcr_key=None,
    verbose=False,
    linreg_method='numpy',
    n_threads=1,
) -> float
```

## Description

Cell cycle conservation score (CCC)

Compare the variance contribution of S-phase and G2/M-phase cell cycle scores before and
after integration. Cell cycle scores are computed per batch on the unintegrated data set,
eliminating the batch effect confounded by the `batch_key` variable.

.. math::

    CC \, conservation = 1 - \frac { |Var_{after} - Var_{before}| } {Var_{before}}

Variance contribution is obtained through principal component regression using `~scib.metrics.pc_regression`.

## Metric description: Cell cycle conservation

**Abbreviation:** CCC &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- List of genes used to detect cell cycle effects. Default: The list of cell cycle genes from Tirosh et al.
- `n_comps`: Number of components for PCA in principal component regression. Default: $\min(50, \text{integrated embedding dimension})$.

Cell cycle conservation (CCC) measures whether cell cycle effects observed in the unintegrated data are also observed in the integrated data. For each batch $b$, CCC calculates the S score and G2M score from the list of cell cycle genes. Then, CCC computes a PCA embedding from the log-normalized count matrix for principal component regression. The principal component regression computes the total variance in S score and G2M score explained by all principal components, denoted $\mathrm{Pre\ Var}_b$. CCC computes another PCA embedding from the integrated embedding matrix for the batch and performs principal component regression to obtain the total variance explained within the integrated data, denoted $\mathrm{Post\ Var}_b$. The final CCC metric is computed as the average deviation from the pre-integration cell cycle effects across batches:

$$\mathrm{CCC} = \sum_{b \in B} \frac{1}{|C_b|} \max\left(0,\; 1 - \frac{|\mathrm{Post\ Var}_b - \mathrm{Pre\ Var}_b|}{\mathrm{Pre\ Var}_b}\right).$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata_pre` |  | _required_ | adata before integration |
| `adata_post` |  | _required_ | adata after integration |
| `batch_key` |  | _required_ | Batch key in `adata_post.obs` |
| `embed` |  | `None` | Name of embedding in `adata_post.obsm`. If `embed=None`, use the full expression matrix (`adata_post.X`), otherwise use the embedding provided in `adata_post.obsm[embed]` |
| `agg_func` |  | `np.nanmean` | any function that takes a list of numbers and aggregates them into a single value. If `agg_func=None`, all results will be returned |
| `organism` |  | `'mouse'` | 'mouse' or 'human' for choosing cell cycle genes |
| `n_comps` |  | `50` | number of principle components |
| `recompute_cc` |  | `True` | If True, force recompute cell cycle score, otherwise use precomputed scores if available as 'S_score' and 'G2M_score' in `adata_post.obs` |
| `precompute_pcr_key` |  | `None` | Key in adata_pre for precomputed PCR values for cell cycle scores. Ignores cell cycle scores in adata_pre if present. |
| `verbose` |  | `False` |  |
| `linreg_method` |  | `'numpy'` |  |
| `n_threads` |  | `1` | Number of threads for linear regressions per principle component |

## Returns

 A score between 1 and 0. The larger the score, the stronger the cell cycle variance is conserved.

## Notes and examples

The function can be computed on full corrected feature spaces and latent embeddings for both integrated and
unintegrated `anndata.Anndata` objects.
No preprocessing is needed, as the function will perform PCA directly on the feature or embedding space.

### Examples

```python
# full feature output
scib.me.cell_cycle(adata_unintegrated, adata, batch_key="batch")

# embedding output
scib.me.cell_cycle(adata_unintegrated, adata, batch_key="batch", embed="X_emb")
```

---
[← Back to Home](Home)
