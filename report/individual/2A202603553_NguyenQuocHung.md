# Báo cáo cá nhân · Lab 17

> Mục lục bằng chứng đã chuẩn bị với hỗ trợ AI. Điền thông tin lớp, email, ngày học và tự bổ sung phần giải thích cá nhân trước khi nộp.

## 1. Thông tin học viên

- Họ và tên: Nguyễn Quốc Hưng
- MSSV: 2A202603553
- Lớp:
- Email:
- Link repo bài nộp: https://github.com/hung309911/K5-L3L4-Track2-DAY17-NguyenQuocHung-2A202603553-GPU-Platform
- Ngày học Day17 theo lịch lớp:
- Môi trường S1 và laptop S2: Colab Tesla T4 và laptop Windows/Python 3.15.
- Nguồn S1: kết quả benchmark chạy thật trên Tesla T4, có mã băm pipeline theo từng tag.

## 2. Tóm tắt cách làm

Trình bày ngắn đường đi từ profile GPU đến cách chạy song song, policy scale và thiết kế ứng dụng. Nêu checkpoint đã hoàn thành, checkpoint chưa hoàn thành và giới hạn bằng chứng của mình.

## 3. Kết quả và bằng chứng

### S1 — GPU

[STACK.md](../../submission/s1/STACK.md) · [Đối chiếu các lượt tối ưu](../../submission/s1/OPTIMISE.md) · [Profile baseline](../../results/s1/profile_baseline_summary.json) · [Kết quả export](../../results/s1.json).

Baseline và bốn lượt thay đổi có raw benchmark riêng. Tag được chọn là `infer-batch32`, đạt 2.346,55 ảnh/s, p95 4,29 ms/batch, khớp dự đoán tham chiếu 100%. Các lượt `workers2` và `infer-batch8` cho throughput inference thấp hơn baseline.

### S2 — Cụm worker

[Dự đoán ban đầu](../../submission/s2/predictions.yaml) · [Đối chiếu S2](../../submission/s2/FINDINGS.md) · [Kết quả export](../../results/s2.json).

Dự đoán được lưu ở commit `584b76e` trước matrix. Matrix sau sửa chạy đủ 12/12 ô. Shard xử lý đúng 6.000 kiện. Hai chính sách mô phỏng cùng seed cho p95 chờ 150 s (CPU) và 2 s (queue).

### S3 — Thiết kế scale

[Thiết kế LogiX-VN](../../submission/s3/DESIGN.md) · [Sizing YAML](../../submission/s3/design.yaml) · [Deployment](../../submission/s3/manifests/inference-deployment.yaml) · [Service](../../submission/s3/manifests/inference-service.yaml) · [HPA](../../submission/s3/manifests/inference-autoscaler.yaml).

Thiết kế dùng hai tầng ingress CPU và inference GPU để phục vụ tải đỉnh giả định 2.000 request/s. Tài liệu thiết kế bao gồm tám mục và ba tình huống lỗi.

## 4. Quyết định kỹ thuật

Chọn các quyết định có tác động đến kết quả; dẫn số liệu và commit để giải thích vì sao chọn. Nêu một con số bạn có thể bảo vệ trong vấn đáp: nó được đo hoặc tính ở đâu, dùng đơn vị gì và thay đổi thế nào khi điều kiện đầu vào đổi.

## 5. Khó khăn và cách xử lý

Ghi lỗi thực tế, dấu hiệu quan sát, cách xử lý và kết quả kiểm tra lại. Nếu dùng fixture, mô tả giới hạn và những phần chưa được đo trên GPU thật.

## 6. Tự đánh giá

Lệnh `run.py status` hiện đủ 14/14 mục. `run.py s3 check` đạt 19/19 kiểm tra. Kết quả tự chấm là 61/67 điểm script. Mốc tăng tốc GPU chưa hiệu chuẩn và phần chấm TA chưa có kết quả.

Đã dùng Codex để chuẩn bị notebook, hỗ trợ thực hiện các lượt thử trên Colab, xây dựng mã S2 và gợi ý dự đoán trước matrix. Các kết quả do CLI gốc tạo trên GPU và laptop, còn phần đối chiếu và thiết kế có AI hỗ trợ. Học viên cần tự kiểm chứng và diễn giải phần sử dụng khi nộp.

## 7. Tài liệu tham khảo

- [Mã tải CIFAR-10 của Keras](https://github.com/keras-team/keras/blob/master/keras/src/datasets/cifar10.py) cung cấp bản tải và SHA-256 để kiểm tra tệp nguồn trước khi chạy bước chuẩn bị dữ liệu gốc của đề.
- Tài liệu chính thức của NVIDIA về driver và mã máy GPU được dẫn tại [STACK.md](../../submission/s1/STACK.md).
