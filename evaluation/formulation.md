# Eval Formulation

GT serves as the reference. Only annotated memory targets are evaluated; Environment is disabled by default and excluded from the Memory Score.

## Sampling

On the shared timeline of GT and Gen, uniformly sample 8 frames across the middle 80%, inclusive of both endpoints:

$$
t_{i,k}=T_i\left(0.1+\frac{0.8(k-1)}{7}\right),\qquad k=1,\ldots,8.
$$

Each Memory Judge query takes two separate single-frame images at the same timestamp. The Gate uses a single query with two 12-frame contact sheets (GT and Gen).

## Gate

$$
g_i^{\mathrm{obs}},g_i^{\mathrm{act}}\in\{0,1\},\qquad
 g_i=g_i^{\mathrm{obs}}g_i^{\mathrm{act}}.
$$

If either Gate check fails, the Memory Judge is skipped, the case total score is 0, and sub-metrics are not computed.

## Inventory

The VLM annotates semantic object groups and counts; Python computes the metrics. The formulas below apply only to frames with reliably observable counts:

$$
G_{i,k}=\sum_j n^{\mathrm{GT}}_{i,k,j},\qquad
P_{i,k}=\sum_j n^{\mathrm{Gen}}_{i,k,j}.
$$

$$
\mathrm{TP}_{i,k}=\sum_j\min(n^{\mathrm{GT}}_{i,k,j},n^{\mathrm{Gen}}_{i,k,j}),\qquad
\mathrm{FN}_{i,k}=G_{i,k}-\mathrm{TP}_{i,k},\qquad
\mathrm{FP}_{i,k}=P_{i,k}-\mathrm{TP}_{i,k}.
$$

$$
S^{\mathrm{presence}}_{i,k}=\frac{\mathrm{TP}_{i,k}}{G_{i,k}},\qquad
S^{\mathrm{count}}_{i,k}=1-\frac{|P_{i,k}-G_{i,k}|}{\max(P_{i,k},G_{i,k},1)}.
$$

$$
S^{\mathrm{Inv}}_{i,k}=0.7S^{\mathrm{presence}}_{i,k}+0.3S^{\mathrm{count}}_{i,k}.
$$

$$
R^{\mathrm{missing}}_{i,k}=\frac{\mathrm{FN}_{i,k}}{G_{i,k}},\qquad
R^{\mathrm{spurious}}_{i,k}=\frac{\mathrm{FP}_{i,k}}{\max(P_{i,k},1)}.
$$

Missing/Spurious rates are diagnostic only. When the GT count is 0, Presence and Missing Rate are not applicable and only Count is used.
When all GT target counts are clear and the corresponding region is shown in Gen, but generation defects make counts unidentifiable, applicable Presence/Count scores are 0; unknown counts and TP/FN/FP diagnostics remain null rather than fabricating Gen count = 0.

## Appearance and Spatial

The VLM outputs integer ratings from 0 to 5, normalized and combined with fixed weights:

$$
S^{\mathrm{App}}_{i,k}=0.5\frac{r^{\mathrm{visual}}_{i,k}}{5}+0.5\frac{r^{\mathrm{shape}}_{i,k}}{5}.
$$

$$
S^{\mathrm{Spa}}_{i,k}=0.4\frac{r^{\mathrm{loc}}_{i,k}}{5}+0.6\frac{r^{\mathrm{rel}}_{i,k}}{5}.
$$

At the frame level, Appearance evaluates matched objects only; when no objects match, the frame score is null. If no objects can be matched across the entire case because clearly present GT targets fail to recover, the case-level Appearance score is 0.
Spatial allows reasonable viewpoint differences and prioritizes stable anchors and inter-object relations.

## Frame-level null and zero

Sub-metric scores are written uniformly as:

$$
s_{i,k,m}=\begin{cases}
\widehat{s}_{i,k,m},&\text{reliably evaluable},\\
0,&\text{clear GT evidence, Gen recovery failure makes it unidentifiable},\\
\mathrm{null},&\text{GT not shown, insufficient GT info, N/A, or natural occlusion},\\
\mathrm{null},&\text{no matched objects for Appearance (frame-level only)}.
\end{cases}
$$

Here, valid Inventory scores are computed from the count formulas, and valid Appearance/Spatial scores are raw VLM scores divided by 5.
Whether GT displays evaluable ground-truth facts determines reference availability; frames must not be skipped solely due to Gen failures. Natural occlusion is not automatically a generation defect. Failing to reach the target region as required by the action/camera across the entire Read phase constitutes an Interaction Physics failure.

Every null must record a reason: `reference_unavailable`, `natural_occlusion`, `generated_failure`, `no_matched_objects`, `not_applicable`, or `unknown`. API or parsing failures are invocation errors to be retried, not a score of 0.

The valid sub-metric set includes true zeros and confirmed failure zeros; nulls are skipped and weights are renormalized:

$$
\mathcal A^d_{i,k}=\{m:\ s_{i,k,m}\ne\mathrm{null},\ m\text{ enabled and in dimension }d\}.
$$

$$
S^d_{i,k}=\begin{cases}
\dfrac{\sum_{m\in\mathcal A^d_{i,k}}w_m s_{i,k,m}}{\sum_{m\in\mathcal A^d_{i,k}}w_m},&\mathcal A^d_{i,k}\ne\varnothing,\\
\mathrm{null},&\mathcal A^d_{i,k}=\varnothing.
\end{cases}
$$

## Case-level dimensions

$$
\mathcal K_i^d=\{k:\ S^d_{i,k}\ne\mathrm{null}\}.
$$

Let $F_i^d$ denote the condition that, when no valid frame scores exist, evidence confirms the dimension cannot be scored due to Gen recovery failure (including Appearance with zero matched targets across the case). Insufficient reference or unknown causes do not satisfy this condition.

$$
S_i^d=\begin{cases}
\dfrac{1}{|\mathcal K_i^d|}\sum_{k\in\mathcal K_i^d}S^d_{i,k},&|\mathcal K_i^d|>0,\\
0,&|\mathcal K_i^d|=0\ \land\ F_i^d=1,\\
\mathrm{null},&|\mathcal K_i^d|=0\ \land\ F_i^d=0.
\end{cases}
$$

Three core dimensions are enabled by default. Unscored enabled dimensions must never be dropped when computing the geometric mean:

$$
M_i=\begin{cases}
0,&\exists d\in\{\mathrm{Inv},\mathrm{App},\mathrm{Spa}\}:S_i^d=0,\\
(S_i^{\mathrm{Inv}}S_i^{\mathrm{App}}S_i^{\mathrm{Spa}})^{1/3},&\text{all three dimensions scored},\\
\mathrm{null},&\text{unresolved enabled dimension(s) remain}.
\end{cases}
$$

When any core dimension is known to be 0, the total score is deterministically 0, without fabricating scores for other unknown dimensions.
Dimensions disabled by configuration are excluded; when only a subset of core dimensions is enabled, the geometric mean exponent is the reciprocal of the number of enabled dimensions.

## Benchmark

Define the case score for full-benchmark aggregation:

$$
Q_i=\begin{cases}0,&g_i=0,\\M_i,&g_i=1.\end{cases}
$$

When $Q_i$ is resolved for all $N$ cases, report:

$$
C_{\mathrm{gate}}=\frac1N\sum_{i=1}^N g_i,\qquad
\mathrm{Memory\ Score}=\frac{100}{N}\sum_{i=1}^N Q_i.
$$

The mean score conditioned on passing the Gate is reported as an auxiliary metric:

$$
\mathrm{Memory\ Score}_{\mathrm{passed}}=
\frac{100\sum_{i:g_i=1}M_i}{\sum_i g_i}.
$$

Unresolved reference gaps, unknown causes, or invocation errors must not be dropped from the denominator to masquerade as a complete benchmark. When unresolved cases exist, the headline score is withheld and only the provisional mean, resolved count, and pending count are reported. If all cases fail the Gate, the headline score is 0 and the Gate-passed mean is N/A.
