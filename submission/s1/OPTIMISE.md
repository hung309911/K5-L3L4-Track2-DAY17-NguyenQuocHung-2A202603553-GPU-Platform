# Phân tích S1

Ghi chú đối chiếu có AI hỗ trợ. Các số dưới đây do benchmark của đề ghi trên Tesla T4. Học viên cần kiểm chứng và tự trình bày diễn giải khi nộp.

[Profile baseline](../../results/s1/profile_baseline_summary.json) ghi trung vị chờ dữ liệu **6,59 ms/bước** và chuyển dữ liệu cộng tính toán **18,09 ms/bước**. Hai phần lần lượt chiếm khoảng 27% và 73% tổng hai khoảng thời gian này. Profile gộp truyền dữ liệu và tính toán, nên cần trace chi tiết để tách riêng chúng.

Mỗi cấu hình bên dưới thay một hằng số so với pipeline baseline.

| Tag | Thay đổi | Train (ảnh/s) | Inference (ảnh/s) | p95 inference (ms/batch) | Loss cuối | Khớp tham chiếu |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| [baseline](../../results/s1/bench_baseline.json) | Train 16, inference 16, workers 0 | 692,6 | 1.425,8 | 6,20 | 1,8555 | 100% |
| [train-batch32](../../results/s1/bench_train-batch32.json) | Batch train 16 → 32 | 1.136,7 | 1.842,2 | 3,77 | 1,7125 | 100% |
| [workers2](../../results/s1/bench_workers2.json) | DataLoader workers 0 → 2 | 769,2 | 1.074,1 | 13,51 | 1,8726 | 100% |
| [infer-batch32](../../results/s1/bench_infer-batch32.json) | Batch inference 16 → 32 | 815,3 | 2.346,6 | 4,29 | 1,8619 | 100% |
| [infer-batch8](../../results/s1/bench_infer-batch8.json) | Batch inference 16 → 8 | 814,9 | 1.331,0 | 3,78 | 1,8757 | 100% |

- **train-batch32.** Phần truyền dữ liệu và tính toán chiếm phần lớn thời gian profile. Thử gộp nhiều ảnh hơn mỗi bước để giảm số lần cập nhật optimizer và giảm chi phí cố định trên mỗi ảnh. Throughput train tăng khoảng 64%. Kết quả train vẫn nằm trong ngưỡng loss của rubric.
- **workers2.** Thử cho hai process chuẩn bị ảnh vì phần chờ dữ liệu có thể được chồng với quá trình tính toán. Throughput inference giảm khoảng 25% và p95 tăng. Chi phí khởi động và trao đổi batch giữa các process là giả thuyết cần đo thêm để xác nhận.
- **infer-batch32.** Thử gộp nhiều ảnh trong một lần gọi model để phân bổ chi phí cố định trên nhiều ảnh. Lượt này có throughput inference cao nhất, tăng khoảng 65% so với baseline, và nằm dưới p95 baseline. Đây là cấu hình được giữ trong pipeline và [kết quả S1](../../results/s1.json).
- **infer-batch8.** Thử batch nhỏ để giảm p95 mỗi batch. p95 giảm còn 3,78 ms, nhưng throughput giảm khoảng 7% so với baseline. Đây là đánh đổi khi ưu tiên độ trễ từng batch.

[change-me](../../results/s1/bench_change-me.json) là lần chạy lặp cùng mã băm với baseline. Throughput inference dao động từ 1.425,8 đến 1.799,6 ảnh/s giữa hai lần này. Vì vậy, các chênh lệch nhỏ giữa các lượt cần đo lặp trước khi quy hoàn toàn cho một thay đổi. Profile và benchmark dùng số đo batch cục bộ, nên cần thêm đo end-to-end để kiểm SLO dịch vụ.
