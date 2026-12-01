# LogiX-VN mở rộng dịch vụ phân loại ảnh kiện

Bản thiết kế tham khảo có AI hỗ trợ. Tải, ngân sách độ trễ, công suất ingress và giá GPU là giả định để tính sizing. Số đo được dẫn tới kết quả lab để học viên kiểm chứng trước khi nộp.

## 1. Tải và SLO

Camera ở các trạm gửi một ảnh cho mỗi kiện. Dịch vụ trả lớp kiện và độ tin cậy để gợi ý tuyến phân loại. Trạm thử nghiệm giả định 20 request/s, tải đỉnh khi mở rộng 100 lần là 2.000 request/s. Tải trung bình giả định 250 request/s, tỉ lệ đỉnh/trung bình bằng 8. Mục tiêu p95 end-to-end là 150 ms tính từ lúc API nhận ảnh tới lúc trả kết quả. Giả định hai giờ cao điểm mỗi ngày, cần đo lại với log thật.

## 2. Nút thắt và bằng chứng

Ingress kiểm tra, giải mã và điều phối ảnh nên dùng CPU và I/O. Tầng ResNet-18 chủ yếu cần GPU, với luồng dữ liệu từ queue vào GPU. S1 đo **2.346,55 ảnh/s** và **p95 4,29 ms/batch** trên Tesla T4 với batch 32. Mỗi yêu cầu có một ảnh nên lấy 2.346,55 request/s làm công suất tham chiếu của một replica GPU. Số đo batch chỉ bao gồm infer theo harness; tải ảnh, gom batch, mạng và chờ queue cần đo riêng. S2 mô phỏng cùng seed, cho p95 chờ **2 s** với policy queue và **150 s** với policy CPU. Đó là bằng chứng về tín hiệu scale của luồng I/O, không phải kết quả end-to-end của dịch vụ đề xuất. [S1](../../results/s1.json) · [S2](../../results/s2.json)

## 3. Sizing và cold start

Mỗi tầng nhận toàn bộ tải đỉnh. Tính replica bằng `ceil(λ × share / (X × ρ))` và số request đang ở tầng bằng `L = λ_tầng × W`.

| Tầng | X (req/s/replica) | ρ | W trung bình (giây) | Replica đỉnh | L |
| --- | ---: | ---: | ---: | ---: | ---: |
| Ingress CPU | 500, giả định | 0,70 | 0,015 | 6 | 30 |
| Inference T4 | 2.346,55, tham chiếu S1 | 0,65 | 0,025 | 2 | 50 |

Tối thiểu một replica ở mỗi tầng. GPU có khoảng `2.000 × 0,202271 ≈ 405` request mới đến trong khoảng cold start của model đã đo. Một pod mới còn phải được cấp GPU, kéo image và warm-up, nên giả định 15 s cho toàn đường khởi tạo. Nếu cả 2.000 req/s đều tiếp tục đến, 15 s tương đương 30.000 lượt đến, vượt xa ngân sách chờ 150 ms. Giữ một pod nóng ngoài giờ cao điểm, nâng sàn lên hai pod Ready trước cao điểm dự kiến. Khi burst bất ngờ, giới hạn tuổi yêu cầu trong queue và từ chối có kiểm soát trước khi vi phạm SLO. [Số đo cold start](../../results/s1.json) · [Sizing YAML](design.yaml)

## 4. Kiến trúc và tín hiệu scale

```text
Camera → API ingress CPU → queue ảnh có giới hạn → inference GPU → kết quả
                             │
                             └─ external metric queue depth → HPA của GPU
```

Ingress Deployment scale theo CPU vì công việc tại tầng này gồm giải mã và kiểm tra ảnh. Inference Deployment scale theo số yêu cầu chờ, kết hợp theo dõi tuổi yêu cầu cũ nhất để phát hiện tác động lên SLO. Cấu hình thử nghiệm gom tối đa 32 ảnh và giới hạn thời gian gom batch ở 10 ms. HPA đề xuất mục tiêu 20 yêu cầu chờ trên một replica GPU, tăng tối đa hai pod mỗi 15 s và giữ cửa sổ ổn định khi giảm tải 30 s. Điều chỉnh các ngưỡng sau khi đo tải end-to-end. Service chỉ định tuyến tới pod Ready.

## 5. GPU và quota

Chọn một Tesla T4 dành riêng cho mỗi replica inference để bám sát kiểu phần cứng đã đo và dễ cô lập VRAM. Cần một GPU ngoài cao điểm, hai GPU cho tải đỉnh đã tính và chừa quota tới sáu GPU cho HPA. Job huấn luyện không được lấy các GPU đang dành cho inference; nếu dùng chung cluster, tách namespace/quota và hàng đợi ưu tiên cho batch jobs. Hệ thống này không dùng LLM nên không có KV cache.

## 6. Manifest

Ba manifest mô tả [Deployment](manifests/inference-deployment.yaml), [Service](manifests/inference-service.yaml) và [HPA](manifests/inference-autoscaler.yaml). Mỗi pod xin đúng một GPU. Endpoint `/readyz` chỉ trả 200 sau khi load trọng số và warm-up thành công. Các manifest là thiết kế YAML để kiểm tra, cần thay image minh họa bằng image phục vụ thật, và cần GPU device plugin cùng adapter external metrics trước khi triển khai.

## 7. Các tình huống lỗi

| Tình huống | Phát hiện | Xử lý |
| --- | --- | --- |
| Camera đổi chất lượng ảnh | Tỉ lệ ảnh lỗi hoặc confidence thấp tăng theo trạm | Cách ly luồng lỗi, chuyển kiện sang kiểm thủ công, kiểm tra cấu hình camera bằng mẫu đã lưu |
| Đợt kiện đến sớm làm queue tăng | Queue depth và tuổi yêu cầu cũ nhất tăng, p95 tiệm cận SLO | Scale GPU, ưu tiên kiện đang chờ hợp lệ, trả 429 khi vượt ngân sách chờ |
| Checkpoint lỗi hoặc warm-up CUDA OOM | Startup/readiness probe thất bại và log runtime | Giữ pod khỏi Service, rollback image và phân phối sang các pod Ready |

## 8. Chi phí và đánh đổi

Giả định 0,50 USD/GPU-giờ, chỉ tính năng lực GPU. Nếu giữ mức tối thiểu hoặc mức đỉnh cả ngày, nhu cầu lần lượt là 24 hoặc 48 GPU-giờ/ngày. Kịch bản hai giờ đỉnh cần `22 × 1 + 2 × 2 = 26` GPU-giờ, tức 13 USD/ngày. Với 250 req/s trung bình có 21.600.000 request/ngày; chi phí khoảng **0,000602 USD/1.000 request**. Cách rẻ hơn là giữ một T4 cả ngày và cho phần vượt tải đi qua hàng chờ xử lý sau, giảm còn 24 GPU-giờ. Tại đỉnh, công suất mục tiêu của một T4 chỉ khoảng 1.525 req/s, nên khoảng 475 req/s phải chờ hoặc bị từ chối; phương án đó chỉ phù hợp nếu các yêu cầu vượt tải không đòi trả kết quả ngay.
