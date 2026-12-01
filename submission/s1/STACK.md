# Môi trường chạy S1

Colab, Linux 6.6.159+, Python 3.13.16. Nguồn số liệu môi trường là [results/env.json](../../results/env.json).

| Thành phần | Giá trị ghi nhận |
| --- | --- |
| GPU | Tesla T4, 15360 MiB, compute capability 7.5 |
| Driver NVIDIA | 580.82.07 |
| CUDA runtime của PyTorch | 13.0 |
| cuDNN | 92800 (giá trị API trả về) |
| PyTorch | 2.14.1+cu130 |

Luồng chạy bắt đầu từ PyTorch, qua CUDA và cuDNN, qua driver NVIDIA, rồi đến GPU Tesla T4.

## Hai câu hỏi về tương thích

- Wheel dùng CUDA có thể cài thành công nhưng không khởi tạo được CUDA nếu driver ở dưới mức hỗ trợ. Lỗi nằm ở giao diện giữa CUDA runtime và driver của host. Có thể thấy thông báo driver không đủ mới hoặc lỗi yêu cầu driver mới hơn, tùy trường hợp. [Tương thích CUDA của NVIDIA](https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html)
- Tesla T4 trong lần đo có compute capability 7.5. Image chỉ chứa mã máy `sm_90`, thiếu cubin hoặc PTX phù hợp với T4, sẽ không có kernel tương thích khi chạy. Cần build có đích `sm_75` hoặc có mã PTX phù hợp. [Hướng dẫn tương thích Turing của NVIDIA](https://docs.nvidia.com/cuda/turing-compatibility-guide/)
