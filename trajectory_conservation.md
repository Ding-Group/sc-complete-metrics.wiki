# `trajectory_conservation`

**Module:** `scib.metrics.trajectory`  
**Import:** `from scib.metrics import trajectory_conservation`

## Signature

```python
trajectory_conservation(
    adata_pre,
    adata_post,
    label_key,
    pseudotime_key: str = 'dpt_pseudotime',
    batch_key: str = None,
) -> float
```

## Description

Trajectory conservation score (TRAJ)

Trajectory conservation is measured by  spearman’s rank correlation coefficient :math:`s`, between the pseudotime
values before and after integration.
The final score was scaled to a value between 0 and 1 using the equation

 .. math::

    trajectory \, conservation = \frac {s + 1} {2}

## Metric description: Trajectory conservation

**Abbreviation:** TRAJ &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- Method used to infer pseudotime. Default: `scanpy.tl.dpt`.

Trajectory conservation assesses whether trajectories found within individual batches remain within the integrated data. Pseudotimes are computed for each batch separately, using the unintegrated data and the integrated embedding, for cells that belong to a trajectory (this is manually determined beforehand). This process yields pre-integration pseudotimes $\mathrm{PRE} = [pt_{pre_1}, \ldots, pt_{pre_n}]$.

The pre-integration pseudotimes are used to select a root cell for the post-integration pseudotime computation. All cells from the cell-type with the lowest average pre-integration pseudotime are candidate root cells. A 15-dimensional diffusion map (`scanpy.tl.diffmap`) is computed on the largest connected component in the integrated data. Next, the most extreme of the candidate cells along each of the first three components of the diffusion map are taken and the most common candidate is selected as the root cell. In case of a tie, the most extreme cell along the first dimension of the diffusion map is selected.

With the root cell in the integrated data selected, post-integration pseudotimes $\mathrm{POST} = [pt_{post_1}, \ldots, pt_{post_n}]$ are computed. The Spearman correlation $\rho$ is computed between PRE and POST, and the final TRAJ metric is

$$\mathrm{TRAJ} = (\rho + 1) / 2.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata_pre` |  | _required_ | unintegrated adata |
| `adata_post` |  | _required_ | integrated adata |
| `label_key` |  | _required_ | column in `adata_pre.obs` of the groups used to precompute the trajectory |
| `pseudotime_key` | `str` | `'dpt_pseudotime'` | column in `adata_pre.obs` in which the pseudotime is saved in. Column can contain empty entries, the dataset will be subset to the cells with scores. |
| `batch_key` | `str` | `None` | set to batch key if you want to compute the trajectory metric by batch. By default the batch information will be ignored (`batch_key=None`) |

## Returns

Trajectory conservation score

## Notes and examples

This function requires pseudotime values in `.obs` of the unintegrated object (`adata_pre`) computed per batch
and can be applied to all integration output types.
The input trajectories should be curated manually as the quality of the metric depends on the quality of the metric
depends on the quality of the annotation.
The integrated object (`adata_post`) needs to have a kNN graph based on the integration output.
See `preprocessing` for more information on preprocessing.

### Examples

```python
# feature output
scib.pp.reduce_data(
    adata, n_top_genes=2000, batch_key="batch", pca=True, neighbors=True
)
scib.me.trajectory_conservation(adata_unintegrated, adata, label_key="cell_type")

# embedding output
sc.pp.neighbors(adata, use_rep="X_emb")
scib.me.trajectory_conservation(adata_unintegrated, adata, label_key="celltype")

# knn output
scib.me.trajectory_conservation(adata_unintegrated, adata, label_key="celltype")
```

---
[← Back to Home](Home)
