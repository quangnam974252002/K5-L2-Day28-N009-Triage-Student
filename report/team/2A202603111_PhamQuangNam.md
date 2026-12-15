# Báo cáo cá nhân · Day 28

- MSSV: 2A202603111
- Họ và tên: Phạm Quang Nam
- Mã nhóm và vai trò: N009 — P4 · Trưởng báo cáo, P5 · Điều phối

## Việc đã thực hiện

- **T1 (Điều phối):** Điền tên nhóm, mã nhóm và phân vai trong [TEAM.md](../../TEAM.md); điền cột phần việc theo báo cáo cá nhân của từng thành viên.
- **Cả buổi (Điều phối):** Theo dõi mốc nộp: `metrics_repro.md`, `slices.md` (T2–T3), `triage.json`, `sample40.json` (T4), `fixes.csv` và tag `fixes-d28` (T5); kiểm `fixes.csv` tại tag `fixes-d28` trùng bản cuối trên nhánh nộp. Phút 135: commit hồ sơ cuối và tag `nop-d28`.
- **T6 (Trưởng báo cáo):**
  - [report/team/group_report.md](group_report.md): kết luận, suy giảm recall và bảng nguyên nhân trong mẫu, phép so cùng hộp giữa v1 và v2, giới hạn suy luận, 5 phát hiện có ưu tiên, recall có trọng số theo class và IDSW. Mục *Căn cứ sửa nhãn* do Trưởng sửa nhãn viết, giữ nguyên.
  - [ket-qua/decision.md](../../ket-qua/decision.md): Release v2 có điều kiện (quyết định chung của nhóm), Release bộ nhãn sau khi áp `fixes.csv`, kèm điều kiện và phép đo tiếp theo.
  - [ket-qua/present.pdf](../../ket-qua/present.pdf): 5 slide theo mục 10 của hướng dẫn.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Phép so cùng hộp nhãn giữa v1 và v2 (cùng `labels.csv`, chỉ khác tệp dự đoán) cho 245 hộp khớp ở v1 nhưng mất ở v2 và 0 hộp theo chiều ngược lại.
- **Cách kiểm:** Dùng `load_seq` và `match_all` của `evalkit` trên 5 sequence; tổng 245 trùng với 5683 − 5438 trong `metrics_repro.md`. Recall có trọng số được tính lại cùng cách: v1 7231/8658, v2 6762/8658.
- **Điều đã học:** Lát "gần khoảng đứt dữ liệu" giảm 4.97 điểm % (544/584 → 515/584), lớn hơn mức giảm chung, nhưng cả 29 hộp mất trong lát đều là class 5. Các lát chồng lên nhau, nên trước khi quy một mức giảm cho một nguyên nhân (ở đây PRC) cần cắt chéo lát đó theo class.
- **Công cụ AI:** Dùng trợ lý AI (Claude) để chạy lệnh `evalkit` trên máy nhóm.
