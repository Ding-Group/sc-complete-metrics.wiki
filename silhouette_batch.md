# `silhouette_batch`

**Module:** `scib.metrics.silhouette`  
**Import:** `from scib.metrics import silhouette_batch`

## Signature

```python
silhouette_batch(
    adata,
    batch_key,
    label_key,
    embed,
    metric: str = 'euclidean',
    return_all: bool = False,
    scale: bool = True,
    verbose: bool = True,
) -> float
```

## Description

Batch ASW (BASW)

Modified average silhouette width (ASW) of batch

This metric measures the silhouette of a given batch.
It assumes that a silhouette width close to 0 represents perfect overlap of the batches, thus the absolute value of
the silhouette width is used to measure how well batches are mixed.
For all cells :math:`i` of a cell type :math:`C_j`, the batch ASW of that cell type is:

.. math::

    batch \, ASW_j = \frac{1}{|C_j|} \sum_{i \in C_j} |silhouette(i)|

The final score is the average of the absolute silhouette widths computed per cell type :math:`M`.

.. math::

    batch \, ASW = \frac{1}{|M|} \sum_{i \in M} batch \, ASW_j

For a scaled metric (which is the default), the absolute ASW per group is subtracted from 1 before averaging, so that
0 indicates suboptimal label representation and 1 indicates optimal label representation.

.. math::

    batch \, ASW_j = \frac{1}{|C_j|} \sum_{i \in C_j} 1 - |silhouette(i)|

## Metric description: Batch average silhouette width

**Abbreviation:** BASW &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to batch labels.

Batch average silhouette width (BASW) measures how well batches are mixed within each biological cell type in the integrated embedding space.

Within each cell type $t$, we compute silhouette values using batch labels. For a cell $c \in C_t$, let $b = f_B(c)$ denote its batch label and $C_{b,t} = C_t \cap C_b$ denote the subset of cells in type $t$ belonging to batch $b$.

Define the intra-batch distance within type $t$ as:

$$a(c) = \frac{1}{|C_{b,t}| - 1} \sum_{\substack{c' \in C_{b,t} \\ c' \neq c}} \lVert M_c - M_{c'} \rVert.$$

For any other batch $b' \neq b$, define

$$d(c, C_{b',t}) = \frac{1}{|C_{b',t}|} \sum_{c' \in C_{b',t}} \lVert M_c - M_{c'} \rVert.$$

Let

$$b(c) = \min_{b' \neq b} d(c, C_{b',t})$$

denote the minimum average distance to cells from another batch within the same cell type.

The silhouette width of cell $c$ with respect to batch labels is

$$\tilde{s}(c) = 1 - \frac{b(c) - a(c)}{\max\{a(c), b(c)\}}.$$

The batch ASW for cell type $t$ is obtained by averaging the silhouette widths over its cells:

$$S_t = \frac{1}{|C_t|} \sum_{c \in C_t} \tilde{s}(c).$$

Finally, the Batch Average Silhouette Width is defined as:

$$\mathrm{BASW} = \frac{1}{|T|} \sum_{t \in T} S_t.$$

Higher BASW values indicate better batch mixing within each biological cell type, whereas values close to 0 suggest strong batch separation.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `batch_key` |  | _required_ | batch labels to be compared against |
| `label_key` |  | _required_ | group labels to be subset by e.g. cell type |
| `embed` |  | _required_ | name of column in adata.obsm |
| `metric` | `str` | `'euclidean'` | see sklearn silhouette score |
| `return_all` | `bool` | `False` | if True, return all silhouette scores and label means default False: return average width silhouette (ASW) |
| `scale` | `bool` | `True` | if True, scale between 0 and 1 |
| `verbose` | `bool` | `True` | print silhouette score per group |

## Returns

 Batch ASW  (always) Mean silhouette per group in pd.DataFrame (additionally, if return_all=True) Absolute silhouette scores per group label (additionally, if return_all=True)

## Notes and examples

The function requires an embedding to be stored in `adata.obsm` and can only be applied to feature and embedding
integration outputs.
Please note, that the metric cannot be used to evaluate kNN graph outputs.
See `preprocessing` for more information on preprocessing.

### Examples

```python
# feature output
scib.pp.reduce_data(
    adata, n_top_genes=2000, batch_key="batch", pca=True, neighbors=False
)
scib.me.silhouette_batch(adata, batch_key="batch", label_key="celltype", embed="X_pca")

# embedding output
scib.me.silhouette_batch(adata, batch_key="batch", label_key="celltype", embed="X_emb")
```

---
[← Back to Home](Home)
