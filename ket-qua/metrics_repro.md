# Tái lập số liệu — Nhóm N009

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --json
python -m evalkit --metrics all --v1 --json
```

## Gộp 5 sequence

Các số gộp dưới đây được tính bằng cách cộng tử số và mẫu số theo năm sequence rồi mới chia. Số công bố được làm tròn một chữ số thập phân; nhóm đo được làm tròn tương tự để so sánh.

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83.4% | 83.4% | 0 | 5.683 / 6.816 hộp nhãn | Khớp |
| Recall | v2 | 79.8% | 79.8% | 0 | 5.438 / 6.816 hộp nhãn | Khớp |
| Precision | v1 | 96.8% | 96.8% | 0 | 5.683 / 5.869 hộp dự đoán | Khớp |
| Precision | v2 | 95.9% | 95.9% | 0 | 5.438 / 5.673 hộp dự đoán | Khớp |
| IDSW | v1 | 49 | 49 | 0 | 49 lần đổi ID dự đoán | Khớp |
| IDSW | v2 | 94 | 94 | 0 | 94 lần đổi ID dự đoán | Khớp |
| Frag | v1 | 207 | 207 | 0 | 207 đoạn phân mảnh | Khớp |
| Frag | v2 | 225 | 225 | 0 | 225 đoạn phân mảnh | Khớp |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW đếm lần pred ID thay đổi giữa các lần khớp của cùng track nhãn; Frag cộng số đoạn khớp liên tiếp trừ một trên mỗi track có ít nhất một lần khớp. Các giá trị chưa làm tròn: recall v1 83.38%, v2 79.78%; precision v1 96.83%, v2 95.86%.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1.662 | 1.450 | 1.431 | 86.10% | 98.69% | 18 | 57 |
| sequence_02 | 1.079 | 987 | 987 | 91.47% | 100.00% | 0 | 26 |
| sequence_03 | 1.155 | 1.006 | 869 | 75.24% | 86.38% | 12 | 33 |
| sequence_04 | 1.422 | 1.125 | 1.110 | 78.06% | 98.67% | 10 | 50 |
| sequence_05 | 1.498 | 1.301 | 1.286 | 85.85% | 98.85% | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1.662 | 1.378 | 1.350 | 81.23% | 97.97% | 25 | 62 |
| sequence_02 | 1.079 | 941 | 931 | 86.28% | 98.94% | 11 | 32 |
| sequence_03 | 1.155 | 969 | 825 | 71.43% | 85.14% | 22 | 34 |
| sequence_04 | 1.422 | 1.099 | 1.071 | 75.32% | 97.45% | 20 | 54 |
| sequence_05 | 1.498 | 1.286 | 1.261 | 84.18% | 98.06% | 16 | 43 |

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0.3.
- Cách khớp: tham lam theo IoU, cặp IoU cao nhất được nhận trước.
- Có xét class không: Không (class-agnostic).
- Cách gộp sequence: cộng TP và tổng hộp nhãn/dự đoán trên 5 sequence rồi mới tính recall/precision; IDSW và Frag cộng theo sequence.
- - Nếu có số không khớp công bố: phép thử nào (đổi `--iou`, `--consecutive-idsw`, …) giải thích được chênh lệch? không có sau khi làm tròn theo độ chính xác công bố. Bảng trên là kết quả mặc định IoU 0.3; chưa ghi phép thử ngưỡng khác.

