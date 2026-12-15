# Báo cáo gửi đội mô hình — Nhóm <tên>

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

…

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = … (TP / số hộp nhãn), v2 = … (TP / số hộp nhãn). Chênh lệch = … điểm phần trăm.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | | |
| LBL | | |
| SNS | | |
| PRC | | |

Nếu ước lượng phần chênh lệch recall theo nguyên nhân, ghi cách so cùng hộp và frame giữa hai bản, cách xử lý mẫu ưu tiên loại lỗi và giả định còn lại. Ghi “chưa đủ chứng cứ để quy phần chênh lệch” khi dữ liệu chỉ hỗ trợ mô tả mẫu v2.

## Căn cứ sửa nhãn

Toàn bộ 30 thao tác trong `ket-qua/fixes.csv` được chọn thuần từ tính nhất quán vật lý của nhãn, số điểm LiDAR (`support.csv`) và phép bù chuyển động ego (`ego.json`), không sử dụng dự đoán `v1`/`v2` và đã kiểm tuần tự không lỗi định dạng:

- **Dòng 1–7 (`merge`, 7 thao tác):** Gộp các cặp track cùng class, cùng kích thước bị tách ID sau khoảng trống 1–2 frame; sau bù ego, khoảng cách tâm chỉ `0,012–0,133 m` và lệch góc hướng `< 9°`.
- **Dòng 8–15 (`set_class`, 8 thao tác):** Đồng nhất class cho 8 track bị gán lẫn 2 class trên cùng một vật thể vật lý theo class đa số và kích thước trung vị đám điểm LiDAR (dòng 12 áp sau dòng 1 để đồng nhất trọn track đã gộp).
- **Dòng 16–22 (`set_size`, 7 thao tác):** Chuẩn hóa `(l, w, h)` về trung vị ổn định của track cho 7 xe lớn (`pts_med = 174–714`) bị co/nhảy chiều dài đột ngột với biên độ `2,71–4,30 m` ở 1–3 frame.
- **Dòng 23–30 (`set_yaw`, 8 thao tác):** Sửa 8 frame cô lập bị lật hướng `150°–180°` so với hai frame liền kề trên các hộp có `26–137` điểm LiDAR.
- **Lỗi không xóa vội và khuyến nghị ngoài 30 thao tác:** Không dùng `delete_label` cho các đoạn `0` điểm LiDAR kéo dài xảy ra đồng loạt trên nhiều track ở `sequence_03` (frame `38–50`) và `sequence_04` (frame `10–24`) vì phù hợp với che khuất cảm biến (`SNS`) hơn là nhãn ma (`LBL`). Khuyến nghị đội dữ liệu bổ sung kiểm tra tự động (bất biến class theo track, nhảy kích thước, lật yaw `> 90°`, đứt track bù ego) để xử lý phần lỗi còn lại ngoài ngân sách 30 thao tác.
- **Chất lượng nhãn khôi phục (từ coach):** *(cập nhật khi coach trả điểm tổng hợp sau mốc `fixes-d28`)*.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

## Recall có trọng số theo class

Ghi trọng số dương của từng class nhãn và lý do chọn. Dùng cùng bộ trọng số cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | | | |
| v2 | | | |

So với recall thường, mức chênh lệch v1 → v2 thay đổi thế nào? Báo IDSW riêng theo số lần đổi ID.

## Quyết định: Release / Hold / Rework — điều kiện: …

Chi tiết trong `ket-qua/decision.md`.
