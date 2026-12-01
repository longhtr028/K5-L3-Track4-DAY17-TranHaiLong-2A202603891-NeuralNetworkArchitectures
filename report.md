# Báo cáo Day 17 · Kiến trúc mạng nơ-ron

Phân loại dùng 55.000 ảnh MNIST, hai epoch, PyTorch 2.15.0 và CPU Apple Silicon. Bảng ghi độ chính xác theo phần trăm, với trung bình ± độ lệch chuẩn mẫu qua ba seed khi áp dụng.

## 1. MLP và CNN

| Mô hình | Tham số | val_acc qua ba seed (%) |
|---|---:|---:|
| Raw MLP | 50,890 | 95.23 ± 0.41 |
| CNN gốc | 9,098 | 98.17 ± 0.20 |

CNN dùng chung kernel để phát hiện cùng một nét ở nhiều vị trí. MLP học trọng số riêng cho mỗi cặp pixel và nút ẩn. CNN đạt thêm 2.94 điểm với khoảng một phần sáu số tham số. Kết quả phản ánh cả kiến trúc lẫn bộ tối ưu của mỗi mô hình.

## 2. Xáo pixel ở seed 0

| Mô hình | val_acc ảnh gốc (%) | val_acc ảnh xáo (%) | Chênh lệch (điểm %) |
|---|---:|---:|---:|
| raw_mlp | 94.82 | 95.28 | +0.46 |
| cnn | 98.38 | 94.60 | -3.78 |

Train, val và test dùng cùng hoán vị. MLP có thể đổi thứ tự các hàng của ma trận trọng số đầu để biểu diễn cùng hàm. Mức tăng 0.46 điểm chỉ là kết quả một seed. Với CNN, hoán vị tách các pixel từng tạo nét liền nhau, làm cửa sổ 3×3 kém hữu ích.

## 3. Thử nghiệm ở seed 0

| Mô hình / cấu hình | val_acc (%) | val_shift4 (%) | Tham số | p95 (ms) | Train (s) | Ngưỡng |
|---|---:|---:|---:|---:|---:|---|
| cnn / w8-flatten | 98.38 | 61.38 | 9,098 | 0.316 | 13.3 | Mốc |
| cnn / w8-flatten-aug2 | 98.04 | 90.94 | 9,098 | 0.176 | 11.8 | Đạt |
| cnn / w8-flatten-aug4 | 96.52 | 95.34 | 9,098 | 0.188 | 11.4 | Không đạt |
| cnn / w8-flatten-bn | 98.14 | 63.80 | 9,146 | 0.218 | 12.7 | Đạt |
| cnn / w8-gap | 66.26 | 64.78 | 1,418 | 0.266 | 12.6 | Không đạt |
| lstm / default | 97.08 | 49.88 | 24,714 | 0.350 | 7.1 | Không đạt |
| cnn_attn / default | 97.94 | 85.00 | 15,306 | 0.417 | 20.7 | Đạt |

CNN gốc giảm 37.00 điểm khi dịch phải 4 pixel. CNN + attention cải thiện 23.62 điểm trên ảnh dịch với thêm 6.208 tham số và p95 cao hơn. LSTM đọc từng hàng, huấn luyện nhanh hơn CNN gốc trong lượt đo nhưng kém chính xác hơn ở cả hai cột. Thời gian phụ thuộc tải máy.

## 4. Cấu hình đề xuất

Chọn CNN `w8-flatten-aug2`. Nó vượt ngưỡng val_acc 97.88% ở seed 0 và có val_shift4 cao nhất trong số các lượt đạt ngưỡng. Aug4 đạt 95.34% trên ảnh dịch nhưng val_acc 96.52% dưới ngưỡng. Việc chọn chỉ dựa trên validation.

| Cấu hình | val_acc | val_shift4 | test_acc | shift4_acc trên test |
|---|---:|---:|---:|---:|
| CNN gốc | 98.17 ± 0.20 | 60.53 ± 1.44 | 98.48 ± 0.08 | 62.95 ± 1.46 |
| CNN + aug2 | 97.95 ± 0.09 | 90.10 ± 0.74 | 98.52 ± 0.04 | 91.08 ± 0.58 |

Aug2 tăng val_shift4 từ 28.48 đến 30.68 điểm trên từng seed. Khi triển khai, chữ số có thể bị cắt hoặc lệch theo chiều khác. Phép thử dịch phải chưa đo độ tin cậy trong các tình huống đó.

## Bonus · Diffusion

U-Net học dự đoán nhiễu qua ba epoch trên 20.000 ảnh bằng MPS. DDIM với η = 1 và cùng seed sinh 64 ảnh trong 4.50, 0.52 và 0.13 giây ở 200, 20 và 5 lượt gọi. Trong các lưới mẫu, 20 lượt nhanh hơn khoảng 8.7 lần so với 200 và vẫn cho nhiều chữ số dễ nhận ra. Ảnh ở 5 lượt thường nhòe hoặc còn nét thừa.

[200 lượt](samples_200.png) · [20 lượt](samples_20.png) · [5 lượt](samples_5.png) · [số đo](diffusion.csv)
