---
title: "System Prompt Evaluation"
weight: 3
chapter: false
pre: " <b> 5.8.3. </b> "
---

Macket đã thử tám phiên bản system prompt. Cách đánh giá là lấy mẫu bài đăng ngẫu nhiên và chỉ giữ các bài có nhãn đối chiếu là `seller` hoặc `individual`. Trong phép đánh giá nhị phân này, `seller` là lớp dương.

Các phiên bản được thử trên những tập bài đăng khác nhau, nên nhóm dùng F1 như một chỉ số tham khảo để theo dõi các lần chỉnh sửa. Muốn so sánh trực tiếp các phiên bản, cần chạy lại chúng trên cùng một tập bài đã gán nhãn.

### Bảng kết quả minh họa

**Số liệu giả lập.** Bảng dưới đây minh họa cách tính các chỉ số trên **716 lượt đánh giá** cộng dồn qua tám phiên bản.

| System Prompt | Số bài | TP | TN | FP | FN | Recall | Precision | Accuracy | F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| v1 | 113 | 30 | 38 | 25 | 20 | 60,00% | 54,55% | 60,18% | 57,14% |
| v2 | 79 | 26 | 32 | 11 | 10 | 72,22% | 70,27% | 73,42% | 71,23% |
| v3 | 71 | 22 | 29 | 11 | 9 | 70,97% | 66,67% | 71,83% | 68,75% |
| v4 | 86 | 32 | 34 | 10 | 10 | 76,19% | 76,19% | 76,74% | 76,19% |
| v5 | 97 | 40 | 40 | 8 | 9 | 81,63% | 83,33% | 82,47% | 82,47% |
| v6 | 88 | 38 | 36 | 7 | 7 | 84,44% | 84,44% | 84,09% | 84,44% |
| v7 | 92 | 38 | 36 | 9 | 9 | 80,85% | 80,85% | 80,43% | 80,85% |
| v8 | 90 | 40 | 36 | 7 | 7 | 85,11% | 85,11% | 84,44% | 85,11% |

![Biểu đồ đường F1 từ v1 đến v8 trên số liệu giả lập](/images/5-Workshop/5.8-Logs-and-Metrics/macket-system-prompt-f1.png)
