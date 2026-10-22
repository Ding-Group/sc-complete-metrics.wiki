# `morans_i`

**Module:** `scib.metrics.morans_i`  
**Import:** `from scib.metrics import morans_i`

## Signature

```python
morans_i(
    adata_pre,
    adata_post,
    label_key,
    batch_key,
    embed_pre,
    embed_post,
    min_cells=500,
    moran_cutoff=0.2,
    max_genes=150,
    use_gene_score=False,
)
```

## Description

Moran's I (MORANI)

Proposed by Hrovatin et al. 2025 "Integrating single-cell RNA-seq 
datasets with substantial batch effects". Moran's I measures whether
gene gradients in the unintegrated data are preserved in the integrated data.

doi:10.1186/s12864-025-12126-3

## Metric description: Moran's I

**Abbreviation:** MORANI &nbsp;·&nbsp; **Range:** [0, ∞)

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- Assignments of cells to batch labels.
- `num_cells`: Minimum number of cells required for a cell type and batch combination to be considered. Default: 500.
- `min_correlation`: Minimum spatial correlation for a gene to be selected. Default: 0.2.

Moran's I measures the conservation of sub-cell-type variation by assessing whether genes that show a spatial correlation across the unintegrated embeddings retain their spatial correlation in the integrated embeddings. Spatial correlations within cell types may arise due to gene gradients observed during a differentiation trajectory.

Following Hrovatin et al., for each combination of cell type and batch $(t, b) \in T \times B$ with at least `min_cells` cells, we first remove genes expressed in fewer than 10% of those cells. Then, we compute an unintegrated PCA embedding with 15 components and construct a nearest neighbor graph for the cells in the $(t, b)$ combination. Lastly, the spatial correlation for every gene is computed using `scanpy.metrics.morans_i` and genes whose spatial correlation is above `min_correlation` are selected.

Then, for each combination $(t, b)$ above, we compute a nearest neighbor graph using the cells' integrated embedding. The spatial correlation for each of the genes selected for the $(t, b)$ combination in the earlier step is computed. The ratio between the spatial correlation using integrated embeddings and unintegrated embeddings per gene is calculated. The final metric is the average of these ratios across all genes across all valid cell type × batch combinations.

Formally, let $N_{(t,b)} = |\{c \in C : f_T(c) = t \text{ and } f_B(c) = b\}|$ be the number of cells in the cell type and batch combination and $TB = \{(t, b) \in T \times B : N_{(t,b)} \geq \text{min\_cells}\}$ be the cell type and batch combinations meeting the minimum number of cells requirement. Let $G_{t,b}$ be the genes whose spatial correlation in the unintegrated embedding, $\mathrm{corr}^{pre}_{(t,b,g)}$, is at least `min_correlation`. Let $\mathrm{corr}^{post}_{(t,b,g)}$ be the spatial correlation in the integrated embedding. The final metric value is

$$\mathrm{MORANI} = \frac{1}{|TB|} \sum_{(t,b) \in TB} \frac{1}{|G_{t,b}|} \sum_{g \in G_{t,b}} \frac{\mathrm{corr}^{post}_{(t,b,g)}}{\mathrm{corr}^{pre}_{(t,b,g)}}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata_pre` |  | _required_ | AnnData object prior to integration. |
| `adata_post` |  | _required_ | AnnData object with integrated embedding and nearest neighbor graph. |
| `label_key` |  | _required_ | Key in `adata_pre.obs` for groundtruth cell type labels. |
| `batch_key` |  | _required_ | Key in `adata_pre.obs` for batch labels. |
| `embed_pre` |  | _required_ | Key in `adata_pre.obsm` with integrated embeddings. |
| `embed_post` |  | _required_ | Key in `adata_post.obsm` with integrated embeddings. |
| `min_cells` |  | `500` | Minimum cells for a label x batch pair to be considered. |
| `moran_cutoff` |  | `0.2` | Minimum Moran's I cutoff for gene to be included. |
| `max_genes` |  | `150` | Maximum number of genes per label x batch pair. |
| `use_gene_score` |  | `False` | Whether to use gene scores instead of average across genes. |

## Returns

Moran's I

---
[← Back to Home](Home)
