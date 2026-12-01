# Phân tích S2

Ghi chú đối chiếu có AI hỗ trợ từ các kết quả chạy trên laptop. Học viên cần kiểm chứng và tự diễn giải các kết quả khi nộp.

## Matrix với 8 worker

[Dự đoán](predictions.yaml) được commit ở `584b76e` trước matrix. Lần chạy starter ở `bf4831e` có lỗi pickle ở ba ô processes và async W3 chưa được viết. [Matrix sau sửa](../../results/s2/matrix.json) có đủ 12/12 ô. Speedup bằng thời gian chạy tuần tự chia cho thời gian chế độ tương ứng, với cùng workload.

| Workload | Threads dự đoán → đo | Processes dự đoán → đo | Async dự đoán → đo |
| --- | ---: | ---: | ---: |
| W1 · Python thuần | 0,95× → 0,95× | 2,80× → 1,92× | 1,00× → 1,02× |
| W2 · SHA-256 | 2,50× → 7,45× | 1,50× → 1,35× | 1,00× → 0,99× |
| W3 · I/O socket | 6,50× → 8,23× | 3,00× → 4,50× | 7,00× → 8,86× |

- W1 chạy Python thuần. Threads và async nằm quanh mức tuần tự. Processes đạt 1,92×, thấp hơn giả thuyết 2,80×. Thời gian đo có cả khởi động pool và xử lý tác vụ, nên có thể đo pool được tái sử dụng để tách chi phí spawn.
- W2 dùng `hashlib` với khối dữ liệu lớn. Threads đạt 7,45×, cao hơn nhiều so với giả thuyết vì phép băm có thể chạy đồng thời trong C khi GIL được nhả. Async W2 vẫn chạy phép băm đồng bộ trong event loop.
- W3 chủ yếu chờ phản hồi socket. Threads và async chồng được thời gian chờ nên cả hai vượt giả thuyết. Processes cũng tăng tốc nhưng thấp hơn threads và async trong lần đo, phù hợp với chi phí khởi động pool lớn hơn. Các giá trị 8,23× và 8,86× lấy thời gian tuần tự đo riêng làm mẫu số, nên vẫn có thể dao động theo lần chạy.

## Scaling, chia dữ liệu và autoscaling

[Scaling W1](../../results/s2/scale_w1_processes.json) cho speedup 1,00×, 1,71×, 2,35× và 2,14× ở 1, 2, 4 và 8 process. Fit bình phương sai số trên speedup với `S(n) = 1/(s+(1-s)/n)` cho `s ≈ 0,334`. Đây là phần không song song hiệu dụng của phép đo, có thể gồm chi phí spawn và điều phối. Mô hình Amdahl đơn giản không mô tả mức giảm từ 4 lên 8 process; dữ liệu đo cho thấy thêm worker ở điểm đó không có lợi.

[Shard](../../results/s2/shard.json) xử lý 6.000/6.000 kiện đúng một lần, không mất hay trùng. Worker bận nhất xử lý 1.547 kiện so với trung bình 1.500, tương ứng imbalance 1,031×.

Hai lần mô phỏng dùng seed **1082** và cold start **0,202271 s** từ [S1](../../results/s1.json).

| Policy | p95 chờ | Worker-giây | Tỉ lệ chờ quá 2 s | Chi phí theo đề |
| --- | ---: | ---: | ---: | ---: |
| [CPU](../../results/s2/autoscale_cpu_sim.json) | 150 s | 234 | 95,34% | 28.134,6 |
| [Queue](../../results/s2/autoscale_queue_sim.json) | 2 s | 350 | 0% | 350,0 |

Queue dùng thêm 116 worker-giây nhưng giảm mạnh thời gian chờ. CPU ở khoảng 15% trong nhiều khoảng backlog cao vì worker chờ I/O. Queue dùng số yêu cầu đang chờ và tốc độ tăng hàng đợi nên phát hiện tải sớm hơn. Chi phí ở đây là đơn vị mô phỏng `worker-giây + 0,2 × task-giây chờ vượt SLO`, không phải USD. [Kết quả S2 đã export](../../results/s2.json)
