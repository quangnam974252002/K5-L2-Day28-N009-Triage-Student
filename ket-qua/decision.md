# Quyết định — Nhóm N009

Release = đủ tốt để dùng tiếp; Hold = chưa đủ bằng chứng, nêu phép đo cần làm; Rework = lỗi đã xác nhận, nêu phần phải làm lại và ai làm.

Số liệu đo bằng `evalkit` trên 5 sequence, BEV IoU ≥ 0.3, khớp tham lam, không xét class; nguyên nhân lấy từ mẫu 40 episode (`ket-qua/triage.json`). Quyết định dưới đây là quyết định chung của cả 4 thành viên.

| Đối tượng (bản mô hình / sequence) | Quyết định | Lý do (kèm số liệu) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2 | **Release** (có điều kiện) | Recall gộp 83.4% (5683/6816) → 79.8% (5438/6816); precision 96.8% → 95.9%; v2 mất 245 hộp v1 đã khớp, không khớp thêm hộp nào; class 5: 84.5% (441/522) → 44.3% (231/522), chiếm 210/245 hộp mất. IDSW 49 → 94, Frag 207 → 225. Recall có trọng số (class 4–5 = 2) 83.52% → 78.10%. MDL là nguyên nhân nhiều nhất trong mẫu: 15/40. | Đội mô hình theo dõi riêng recall class 5 và IDSW sau phát hành; mục tiêu cho bản kế tiếp: recall class 5 ≥ 84.5% (441/522), IDSW ≤ 49 trên cùng 5 sequence, cùng giao thức. |
| Bộ nhãn sequence_01–05 | **Release** sau khi áp `fixes.csv` | 30 thao tác sửa (sequence_01: 13, sequence_02: 7, sequence_03: 5, sequence_05: 4, sequence_04: 1); 10/40 episode trong mẫu gán LBL. Nhãn dùng chung cho v1 và v2. | Đội nhãn áp 30 thao tác trong `fixes.csv`; chạy lại evalkit cho v1 và v2 sau khi áp. |
| Đoạn 0 điểm LiDAR (sequence_03 frame 38–50, sequence_04 frame 10–24) | **Release** (giữ nguyên nhãn) | 7/40 episode gán SNS, cả 7 cũng có ở v1; lát < 8 điểm: 8.2% (73/888) → 8.0% (71/888). | Không xóa nhãn ở hai đoạn này; đội cảm biến kiểm che khuất / mất điểm. |
| Xử lý khoảng đứt dữ liệu (quy trình) | **Release** | 8/40 episode gán PRC, đều sát khoảng đứt; lát gần khoảng đứt 93.2% (544/584) → 88.2% (515/584), 29/29 hộp mất trong lát là class 5. | Đo recall gần khoảng đứt riêng cho class 1–4, so v1 / v2 cùng frame k−1, k. |

Quyết định tổng: **Release v2 có điều kiện.** Kết luận "nguyên nhân là nhãn dữ liệu" của đội mô hình không được số liệu ủng hộ: nhãn dùng chung cho hai bản, và 245/245 hộp mất đi kèm thay đổi đầu ra của v2.
