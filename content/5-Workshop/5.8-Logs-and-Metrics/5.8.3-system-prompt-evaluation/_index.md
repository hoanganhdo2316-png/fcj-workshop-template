---
title: "System Prompt Evaluation"
weight: 3
chapter: false
pre: " <b> 5.8.3. </b> "
---

Macket tried eight system prompt versions. The evaluation approach is to sample posts at random and retain posts with a reference label of either `seller` or `individual`. In this binary evaluation, `seller` is the positive class.

The versions were tested on different sets of posts, so the team uses F1 as a rough indicator across revisions. A direct comparison requires running the versions on the same labeled set of posts.

### Illustrative results

**Simulated data.** The table below illustrates how the metrics are calculated for **716 evaluations** across eight versions.

| System Prompt | Posts | TP | TN | FP | FN | Recall | Precision | Accuracy | F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v1 | 113 | 30 | 38 | 25 | 20 | 60.00% | 54.55% | 60.18% | 57.14% |
| v2 | 79 | 26 | 32 | 11 | 10 | 72.22% | 70.27% | 73.42% | 71.23% |
| v3 | 71 | 22 | 29 | 11 | 9 | 70.97% | 66.67% | 71.83% | 68.75% |
| v4 | 86 | 32 | 34 | 10 | 10 | 76.19% | 76.19% | 76.74% | 76.19% |
| v5 | 97 | 40 | 40 | 8 | 9 | 81.63% | 83.33% | 82.47% | 82.47% |
| v6 | 88 | 38 | 36 | 7 | 7 | 84.44% | 84.44% | 84.09% | 84.44% |
| v7 | 92 | 38 | 36 | 9 | 9 | 80.85% | 80.85% | 80.43% | 80.85% |
| v8 | 90 | 40 | 36 | 7 | 7 | 85.11% | 85.11% | 84.44% | 85.11% |

![Line chart of simulated F1 scores from v1 through v8](/images/5-Workshop/5.8-Logs-and-Metrics/macket-system-prompt-f1.png)
