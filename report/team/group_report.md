# Báo cáo gửi đội mô hình — Nhóm N009

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Recall gộp giảm 3.6 điểm % (83.4% → 79.8%) vì v2 bỏ sót 245 hộp nhãn mà v1 đã khớp và không khớp thêm hộp nào; 210/245 hộp đó thuộc class 5 và 243/245 có ≥ 8 điểm LiDAR, trong khi nhãn, điểm LiDAR và ego là cùng một bộ cho hai bản, nên số liệu không ủng hộ kết luận "nguyên nhân là nhãn dữ liệu". Nhóm quyết định **Release** v2 có điều kiện: theo dõi riêng recall class 5 và IDSW, áp 30 thao tác sửa nhãn đã nộp, và đo thêm phần cảm biến và xử lý khoảng đứt.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83.4% (5683 / 6816 hộp nhãn), v2 = 79.8% (5438 / 6816 hộp nhãn). Chênh lệch = −3.6 điểm phần trăm (−245 hộp). Precision 96.8% (5683/5869) → 95.9% (5438/5673).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số | Trong đó chỉ xuất hiện ở v2 |
| --- | --- | --- | --- |
| MDL | 15 | 40 | 11/15 |
| LBL | 10 | 40 | 8/10 |
| SNS | 7 | 40 | 0/7 |
| PRC | 8 | 40 | 4/8 |

**So cùng hộp và frame giữa hai bản.** Hai lần chạy dùng chung `labels.csv`, `support.csv`, `ego.json`; chỉ tệp dự đoán khác nhau. Mỗi hộp nhãn được xét khớp ở v1 và ở v2 (BEV IoU ≥ 0.3, tham lam, không xét class):

| Nhóm hộp nhãn | Khớp ở v1, mất ở v2 | Khớp ở v2, không khớp ở v1 |
| --- | ---: | ---: |
| class 5 | 210 | 0 |
| class 1 | 21 | 0 |
| class 4 | 14 | 0 |
| class 2, class 3 | 0 | 0 |
| **Tổng** | **245** (= 5683 − 5438) | **0** |

Trong 245 hộp mất: 243 có ≥ 8 điểm LiDAR trong hộp (trung vị 50 điểm); 29 nằm trong lát "gần khoảng đứt dữ liệu" và cả 29 là class 5.

**Giới hạn suy luận.** (1) Mẫu 40 episode gồm 24 episode loại id/cls/yaw/size (đúng trần ưu tiên của công cụ) và 16 episode miss/fp, lấy từ 1009 episode; tỷ lệ nguyên nhân trong mẫu không đại diện cho toàn bộ episode và không được ngoại suy. (2) Phép so cùng hộp cho phân bố phần mất theo class và theo lát, không cho mã nguyên nhân của từng hộp; LBL, SNS hoặc PRC chỉ có thể góp vào chênh lệch qua tương tác với đầu ra mới của v2 (ví dụ hộp nhãn sai kích thước làm IoU của v2 dưới 0.3), phần này chưa đo. Vì vậy: **chưa đủ chứng cứ để quy phần chênh lệch 3.6 điểm % cho từng mã LBL/MDL/SNS/PRC**; điều đo được là toàn bộ 245 hộp mất đi kèm thay đổi đầu ra của v2 và 85.7% (210/245) thuộc class 5.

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
| 1 | MDL — bỏ sót theo class | Recall class 5: 84.5% (441/522) → 44.3% (231/522); 210/245 hộp mất thuộc class 5, 208/210 có ≥ 8 điểm LiDAR (trung vị 48.5); giảm ở cả 5 sequence. Trong mẫu, 3/5 episode miss class 5 được gán MDL. | Rà thay đổi huấn luyện / hậu xử lý của v2 ảnh hưởng class 5; thêm kiểm hồi quy recall theo từng class vào quy trình phát hành. | 1 |
| 2 | MDL — đổi ID | IDSW 49 → 94 (+45), Frag 207 → 225. IDSW theo class nhãn v1→v2: class 1 39→66, class 4 2→11, class 5 0→7, class 2 8→10, class 3 0→0. Trong mẫu, 8/15 episode id gán MDL, cả 8 không sát khoảng đứt. | Rà bộ gán ID của v2; báo IDSW theo class trong báo cáo phát hành. | 2 |
| 3 | LBL — nhãn không nhất quán | 10/40 episode (size 5, id 2, miss 2, yaw 1); 30 thao tác sửa (7 merge, 8 set_class, 7 set_size, 8 set_yaw), 13/30 ở sequence_01. Nhãn dùng chung cho v1 và v2 nên không tự giải thích 245 hộp mất. | Áp `fixes.csv`, chạy lại evalkit cho v1 và v2; thêm kiểm tự động bất biến class, nhảy kích thước, lật yaw > 90°, đứt track sau bù ego. | 3 |
| 4 | PRC — quanh khoảng đứt | 8/40 episode sát khoảng đứt; lát gần khoảng đứt 93.2% (544/584) → 88.2% (515/584), nhưng 29/29 hộp mất trong lát là class 5, trùng phát hiện 1. | Đo lại recall gần khoảng đứt riêng cho class 1–4 và so v1/v2 cùng frame trước khi kết luận PRC. | 4 |
| 5 | SNS — điểm LiDAR thưa/mất | 7/40 episode, cả 7 cũng có ở v1; lát < 8 điểm: 8.2% (73/888) → 8.0% (71/888); đoạn 0 điểm đồng loạt trên nhiều track ở sequence_03 (frame 38–50) và sequence_04 (frame 10–24). | Kiểm cảm biến/che khuất ở hai đoạn trên; không xóa nhãn khi chưa kiểm; báo recall riêng cho hộp ≥ 8 điểm. | 5 |

Về tuyên bố trong `model_report.json` rằng v2 "ổn định hơn ở xe lớn": class 3 (kích thước trung vị 12.0 × 2.9 × 3.2 m) có recall 80.6% (125/155) ở cả hai bản và IDSW 0 ở cả hai bản; class 2 (6.0 × 2.4 × 2.4 m) recall 91.0% (202/222) ở cả hai bản, IDSW 8 → 10.

## Recall có trọng số theo class

Trọng số: class 1 = 1, class 2 = 1, class 3 = 1, class 4 = 2, class 5 = 2. Lý do: theo kích thước trung vị hộp nhãn, class 4 (2.3 × 0.8 × 1.4 m) và class 5 (0.8 × 0.8 × 1.7 m) là hai class vật nhỏ, có hình dạng của xe hai bánh và người đi bộ, nhóm mà bỏ sót gây hậu quả nặng hơn; hai class này chiếm 27.0% hộp nhãn (1842/6816), nên recall thường bị class 1 (67.4%, 4597/6816) chi phối. Cùng bộ trọng số và cùng cách khớp cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 7231 | 8658 | 83.52% |
| v2 | 6762 | 8658 | 78.10% |

Chênh lệch v1 → v2: recall có trọng số −5.42 điểm % so với recall thường −3.59 điểm % (83.38% → 79.78%), tức lớn hơn khoảng 1.5 lần, vì phần mất dồn vào class 5. Kiểm độ nhạy với trọng số bằng nhau cho mỗi class (trung bình recall 5 class): 84.56% → 76.21% (−8.35 điểm %).

IDSW báo riêng theo số lần đổi ID: v1 = 49, v2 = 94 (+45). IDSW tăng ở cả 5 sequence (theo sequence: xem `metrics_repro.md`).

## Quyết định: Release v2 — điều kiện: theo dõi riêng recall class 5 và IDSW sau phát hành, mục tiêu bản kế tiếp recall class 5 ≥ 84.5% (441/522) và IDSW ≤ 49 trên cùng 5 sequence, cùng giao thức; nhãn: áp 30 thao tác sửa rồi đo lại; đo thêm phần SNS/PRC.

Chi tiết trong `ket-qua/decision.md`.
