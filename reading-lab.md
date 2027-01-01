# Three small tests for AI systems

Try each example before opening its answer. The numbers and passages below are invented for teaching. Follow the paper links for the authors’ experiments.

[Peer review](#peer-review) · [Search](#search) · [Coding agents](#coding-agents)

## Peer review

**Paper excerpt**  
“We compared our model with two baselines on the English test set. Table 4 reports the same comparison on Spanish data.”

**Reviewer comment**  
“The authors test only on English and omit confidence intervals, so I cannot judge how stable the gains are.”

Which parts can you check from the excerpt alone?

<details>
<summary>Check the claims</summary>

- English only — contradicted. The second sentence explicitly mentions Spanish.
- No confidence intervals anywhere in the paper — unresolved. You would need the tables, captions and relevant text.
- The reviewer cannot assess stability — a judgment. Ask what evidence would resolve it.

A useful revision would ask where uncertainty estimates are reported and drop the objection about language coverage.

</details>

[PremiseCheck](https://arxiv.org/abs/2610.21046) breaks a comment into premises for verification. Explore the [project examples](https://openlair.github.io/premisecheck/) and the [ReviewFact dataset](https://huggingface.co/datasets/songdj/ReviewFact).

## Search

Two queries retrieve overlapping candidates. The first returns documents A, B and C. The second returns C, B and D. Assume a document encoder whose output is independent of both the query and the document’s position. The cache starts empty.

How many document encodings do you need across both queries? Can you reuse the final ranking?

<details>
<summary>Count the computations</summary>

Four encodings cover the six document appearances. B and C each produce one cache hit. Their scores can change with the query, so you still need to score them again. If document B changes between queries, its old encoding becomes stale and the count rises to five.

The two saved encodings tell you little about total latency until you also measure scoring, cache access and other overhead.

</details>

[CompRank](https://arxiv.org/abs/2606.11700) separates reusable document representations from query interactions. Compare its caching and compression choices when designing a reranking benchmark.

## Coding agents

A monitor estimates the risk of failure. Stop a run if its score reaches the threshold. Here are four completed runs with scores from one checkpoint.

| Run | Score | Outcome if continued | Remaining steps |
| --- | ---: | --- | ---: |
| A | 0.95 | Failure | 40 |
| B | 0.83 | Success | 12 |
| C | 0.74 | Failure | 30 |
| D | 0.22 | Success | 18 |

Compare thresholds of 0.80 and 0.90. Count steps avoided on failures and successful runs interrupted separately.

<details>
<summary>Compare the thresholds</summary>

At 0.80 the monitor stops A and B. It avoids 40 steps on a failure and loses one success. At 0.90 it stops only A, avoiding the same 40 steps on failures and preserving both successes. Both thresholds miss C.

Try changing B’s score to 0.93. Neither threshold now protects that success. Use separate calibration and evaluation runs before choosing a threshold for a real system.

</details>

[StopLoss](https://arxiv.org/abs/2610.25525) uses recent tool steps to estimate failure risk and calibrates a threshold on successful runs. [Implementation](https://github.com/TIGER-AI-Lab/StopLoss)

---

I coauthored these papers. [Yuxuan Zhang](https://yuxuan.world/) · [Publications](https://yuxuan.world/publications/)
