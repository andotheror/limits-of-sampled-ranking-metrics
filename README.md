# A Hundred Negatives Cannot See the Top Ten: Sharp Limits of Sampled Ranking Metrics

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/hundred-negatives-cannot-see-top-ten-sampled-ranking-metrics.html) | [DOI](https://doi.org/10.5281/zenodo.25753338)

Can ranking metrics of a recommender system be recovered from ranks among 100 random negatives?

Recommender systems are often evaluated by ranking the relevant item among m random negatives instead of all N items. The paper proves how accurate any correction can be. For n users and rank-biased precision with mean depth k, the best worst-case error is n^(−min(mk/N, 1/2)) for small m/N, up to a factor of log n. For Recall@k with a fixed cutoff the error stays above a constant unless m is of order N/log n or N log(n)/k.

Keywords: recommender systems evaluation, sampled metrics, negative sampling, ranking metrics, Recall@k, mean reciprocal rank, NDCG, minimax lower bounds, unseen species, unbiased estimation
