# Cắt lát — Nhóm N009

Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số, ví dụ `71.2% (412/579)`. Lát có mẫu số dưới 30 thì ghi rõ là ít mẫu. Dùng cùng điều kiện lọc hộp nhãn cho v1 và v2. Một hộp được tính vào tử số khi `lab_match >= 0`. Xem ví dụ ở mục 5 của `docs/lab-day28.html`.

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Khoảng cách 0–10 m | khoảng cách BEV từ tâm hộp nhãn tới xe ego | 92.3% (492/533) | 91.2% (486/533) | v2 bị giảm 1.13% so với v1 |
| Class 5 | cls = 5 trong labels.csv | 84.5% (441/522) | 44.3% (231/522) | v2−v1: -40.23%. Slice suy giảm nhiều nhất |
| < 8 điểm LiDAR trong hộp | theo cột `n_points` với `src=label` của `support.csv`  | 8.2% (73/888) | 8.0% (71/888) | Recall thấp ở cả hai bản. Sang v2 bị suy giảm 0.23%|
| Gần khoảng đứt dữ liệu | trong vòng 1 frame quanh khoảng đứt: frame k−1 và k, ego tại k là null | 93.2% (544/584) | 88.2% (515/584) | v2 so với v1 giảm 4.97% |
| Khoảng cách 10–20 m | khoảng cách BEV từ tâm hộp nhãn tới xe ego | 89.2% (1044/1171) | 80.8% (946/1171) | v2-v1: giảm 8.37% |
| Đầu sequence | frame 0–19 trong mỗi sequence 60 frame | 88.0% (2427/2758) | 83.8% (2310/2758) | v2−v1: giảm 4.24 điểm % |
| Giữa sequence | frame 20–39 trong mỗi sequence 60 frame | 83.2% (1808/2174) | 79.2% (1722/2174) | v2−v1: giảm 3.96 điểm % |
| Cuối sequence | frame 40–59 trong mỗi sequence 60 frame | 76.9% (1448/1884) | 74.6% (1406/1884) | v2−v1: giảm 2.23 điểm % |

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

Class 5 giảm nhiều nhất trong các lát ở bảng: 84.5% xuống 44.3%, tương ứng 441/522 xuống 231/522.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

Lát dưới 8 điểm LiDAR có recall thấp ở cả hai bản: 8.2% (73/888) ở v1 và 8.0% (71/888) ở v2. Điểm thưa có thể góp phần gây khó cho cả hai bản; cần kiểm tra thêm khoảng cách và BEV trước khi kết luận nguyên nhân.
