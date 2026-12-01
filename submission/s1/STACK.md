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
