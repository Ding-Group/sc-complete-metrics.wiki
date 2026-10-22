Welcome to the sc-complete-metrics wiki!

## Core entry points

### `metrics_core`

_Documentation to be added._

### `metrics_all`

_Documentation to be added._

## Notation

Consider a single-cell dataset $X \in \mathbb{R}^{N_C \times N_G}$ with:

- $N_C$ cells: $C = \{c_1, \ldots, c_{N_C}\}$, where $c_i$ corresponds to the cell represented by the $i$-th row of $X$
- $N_G$ genes: $G = \{g_1, \ldots, g_{N_G}\}$
- $N_T$ cell types: $T = \{t_1, \ldots, t_{N_T}\}$
- $N_B$ batches: $B = \{b_1, \ldots, b_{N_B}\}$
- An integrated embedding $M \in \mathbb{R}^{N_C \times D}$, where each row of $M$ corresponds to a $D$-dimensional cell embedding vector. $M_c$ denotes the embedding vector for cell $c$.

Let $f_T : C \to T$ denote the mapping of cells to cell types and $f_B : C \to B$ denote the mapping of cells to batches. Let $C_t = \{c \in C : f_T(c) = t\}$ denote the cells of cell type $t$ and let $C_b = \{c \in C : f_B(c) = b\}$ denote the cells in batch $b$. Let $K$ be a clustering of the cells with $N_K$ clusters, $K = \{k_1, \ldots, k_{N_K}\}$, and $f_K : C \to K$ denote the mapping of cells to clusters. Let $C_k = \{c \in C : f_K(c) = k\}$, $k \in K$ denote the cells in cluster $k$.

Other notation and formulae:

- Let $S_c^k$ be the set of $k$ cells that are the $k$-nearest neighbors of cell $c$.
- Let $U = [f_K(c_1), \ldots, f_K(c_{N_C})]^T$ denote the vector of cluster labels, and let $V = [f_T(c_1), \ldots, f_T(c_{N_C})]^T$ denote the vector of ground truth cell-type labels.
- Let $A \in \mathbb{N}^{N_K \times N_T}$ denote the contingency table between clusters and cell-type labels, where $a_{ij}$ is the number of cells in cluster $k_i$ that belong to cell type $t_j$.

## Metrics

72 functions exported from `scib.metrics`.

| Metric | Module | Summary |
|---|---|---|
| [`adgbd`](adgbd) | `adgbd` | Average deviation from global batch distribution (ADGBD) |
| [`adjusted_wallace_score`](adjusted_wallace_score) | `adjusted_wallace_score` | Adjusted Wallace Score (AWC) |
| [`agreement`](agreement) | `agreement` | Agreement score (AGREE) |
| [`alignment`](alignment) | `alignment` | Alignment score (ALIGN) |
| [`ami`](ami) | `ami` | Adjusted Mutual Information (AMI) |
| [`ari`](ari) | `ari` | Adjusted Rand Index (ARI) |
| [`ari_fixed`](ari_fixed) | `ari` | ARI fixed (ARIF) |
| [`bAMI`](bAMI) | `bAMI` | Balanced Adjusted Mutual Information (BAMI) |
| [`bARI`](bARI) | `bARI` | Balanced Adjusted Rand Index (BARI) |
| [`batch_ari`](batch_ari) | `batch_ari` | Batch ARI (BATCHARI) |
| [`batch_probing_score`](batch_probing_score) | `batch_probing_score` | Batch probing score (PROBE, PROBERF, PROBELR) |
| [`batch_purity`](batch_purity) | `purity` | Batch purity |
| [`batch_shannon_entropy`](batch_shannon_entropy) | `shannon_entropy_cluster` | Batch Shannon entropy by cluster (BCENT) |
| [`bras`](bras) | `bras` | BRAS (BRAS) |
| [`bv_measure`](bv_measure) | `bv_measure` | Balanced V-measure (BVM) |
| [`calc_kBET`](calc_kBET) | `kbet` | kBET across all cells (KBETALL) |
| [`calc_kBET_across_labels`](calc_kBET_across_labels) | `kbet` | kBET per cell type (KBET) |
| [`calinski_harabasz`](calinski_harabasz) | `calinski_harabasz` | Calinski-Harabasz index (CLUSTCH and CCH) |
| [`cell_cycle`](cell_cycle) | `cell_cycle` | Cell cycle conservation score (CCC) |
| [`cell_specific_mixing_score`](cell_specific_mixing_score) | `cell_specific_mixing_score` | Cell-specific mixing score (CSMS) |
| [`celltype_shannon_entropy`](celltype_shannon_entropy) | `shannon_entropy_cluster` | Cell type Shannon entropy by cluster (CCENT) |
| [`cilisi`](cilisi) | `cilisi` | Average iLISI per cell type (CILISI) |
| [`clisi_graph`](clisi_graph) | `lisi` | Cell-type LISI score (CLISI) |
| [`cluster_batch_entropy`](cluster_batch_entropy) | `cluster_batch_entropy` | Cluster batch entropy (CRE) |
| [`compactness`](compactness) | `compactness` | Compactness (COMPACT) |
| [`completeness`](completeness) | `completeness` | Completeness (COMPLETE) |
| [`corr_mse`](corr_mse) | `corr_mse` | Corr-MSE (CORRMSE) |
| [`crossbatch_knn`](crossbatch_knn) | `crossbatch_knn` | Cross-batch KNN classifier (BKNN) |
| [`crossbatch_logistic`](crossbatch_logistic) | `crossbatch_logistic` | Cross-batch logistic regression (BLOGREG) |
| [`crossfold_knn`](crossfold_knn) | `crossfold_knn` | Cross-fold k-nearest neighbor classification (FKNN) |
| [`crossfold_logistic`](crossfold_logistic) | `crossfold_logistic` | Cross-batch logistic regression (FLOGREG) |
| [`davies_bouldin`](davies_bouldin) | `davies_bouldin` | Davies-Bouldin index (CLUSTDBI, CDBI) |
| [`embedding_divergence`](embedding_divergence) | `embedding_divergence` | Embedding Divergence (EMBDIV) |
| [`f1_score_macro`](f1_score_macro) | `f1_score` | Clustering F1 (F1) |
| [`fowlkes_mallows`](fowlkes_mallows) | `fowlkes_mallows` | Fowlkes-Mallows score (FMI) |
| [`graph_connectivity`](graph_connectivity) | `graph_connectivity` | Graph Connectivity (GC) |
| [`homogeneity`](homogeneity) | `homogeneity` | Homogeneity score (HOMO) |
| [`hvg_overlap`](hvg_overlap) | `highly_variable_genes` | Highly variable gene overlap metric. |
| [`ilisi_graph`](ilisi_graph) | `lisi` | Integration LISI score (ILISI) |
| [`isolated_labels_asw`](isolated_labels_asw) | `isolated_labels` | Isolated label score ASW (ISOASW) |
| [`isolated_labels_f1`](isolated_labels_f1) | `isolated_labels` | Isolated label score F1 (ISOF1) |
| [`isolated_labels_lisi`](isolated_labels_lisi) | `isolated_labels` | Isolated label score LISI (ISOLISI) |
| [`jaccard_index`](jaccard_index) | `jaccard` | Jaccard index (JACC) |
| [`kBET`](kBET) | `kbet` | kBET score |
| [`kl_divergence`](kl_divergence) | `kl_divergence` | Nearest neighbor KL divergence (KLDIV) |
| [`ksim`](ksim) | `ksim` | kSIM (KSIM) |
| [`ldf_diff`](ldf_diff) | `ldf_diff` | ldfDiff (LDFDIFF) |
| [`matthews_corrcoef`](matthews_corrcoef) | `matthews_corrcoef` | Matthews correlation coefficient (MCC) |
| [`mixing`](mixing) | `mixing` | Mixing (MIX) |
| [`modularity`](modularity) | `modularity` | Modularity (MODULARITY) |
| [`morans_i`](morans_i) | `morans_i` | Moran's I (MORANI) |
| [`nmi`](nmi) | `nmi` | Normalized mutual information (NMI) |
| [`nmi_fixed`](nmi_fixed) | `nmi` | NMI fixed (NMIF) |
| [`nnmap`](nnmap) | `nnmap` | Nearest-neighbor mean average precision (NNMAP) |
| [`over_correction`](over_correction) | `over_correction` | Over-correction score (OCS) |
| [`pcr_comparison`](pcr_comparison) | `pcr` | Principal component regression score (PCR) |
| [`per_label_batch_probing_score`](per_label_batch_probing_score) | `batch_probing_score` | Batch probing score per cell type (CPROBE, CPROBERF, CPROBELR) |
| [`per_label_pcr_comparison`](per_label_pcr_comparison) | `pcr` | Per-cell type PCR (CPCR) |
| [`pptpc`](pptpc) | `pptpc` | Proportion of Positive and True Positive Cells (PPTPC) |
| [`pstdb`](pstdb) | `pstdb` | Proportion of nearest neighbors of the same cell type but a different batch (PSTDB) |
| [`purity`](purity) | `purity` | Purity (PURITY) |
| [`retained_knn`](retained_knn) | `retained_knn` | Retained nearest neighbors (RKNN) |
| [`scaled_variance`](scaled_variance) | `scaled_variance` | Scaled variance (SV) |
| [`scgraph`](scgraph) | `sc_graph` | scGraph (SCGRAPH, SCGRAPHP, SCGRAPHM) |
| [`separation`](separation) | `separation` | Separation (SEPARATION) |
| [`shannon_entropy_nn`](shannon_entropy_nn) | `shannon_entropy_nn` | Shannon entropy by neighbourhood (CNENT, BNENT) |
| [`silhouette`](silhouette) | `silhouette` | Average silhouette width (CASW) |
| [`silhouette_batch`](silhouette_batch) | `silhouette` | Batch ASW (BASW) |
| [`silhouette_cluster`](silhouette_cluster) | `silhouette` | Cluster silhouette (CLUSTASW) |
| [`trajectory_conservation`](trajectory_conservation) | `trajectory` | Trajectory conservation score (TRAJ) |
| [`v_measure`](v_measure) | `v_measure` | V-measure (VM) |
| [`variation_of_information`](variation_of_information) | `variation_of_information` | Variation of information (VI) |
