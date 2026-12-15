# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603071
- **Họ và tên:** Đào Vũ Ngọc Anh
- **Mã nhóm và vai trò:** Nhóm N009 — P3 · Trưởng sửa nhãn

## Việc đã thực hiện

- **Chặng T4 (Phân loại nguyên nhân gốc):** Tham gia phân loại 11 episode và phản biện chéo 5 episode trong mẫu 40 episode theo phân công tại [TEAM.md](../../TEAM.md), đóng góp vào [ket-qua/triage.json](../../ket-qua/triage.json).
- **Chặng T5 (Sửa nhãn có bằng chứng — chủ trì):** Rà soát lỗi nhãn thuần theo dữ liệu nhãn, điểm LiDAR và phép bù ego trên cả 5 sequence (không sử dụng dự đoán `v1`/`v2`), lựa chọn và kiểm chứng 30 thao tác sửa nhãn có căn cứ rõ ràng nhất tại [ket-qua/fixes.csv](../../ket-qua/fixes.csv):
  - **7 thao tác `merge`:** Gộp các cặp track cùng class, lệch vị trí bù ego `< 0,15 m` và lệch góc hướng `< 9°` sau khoảng trống 1–2 frame.
  - **8 thao tác `set_class`:** Đồng nhất class cho các track bị gán lẫn 2 class trên cùng một vật thể vật lý theo class đa số và kích thước trung vị đám điểm LiDAR.
  - **7 thao tác `set_size`:** Chuẩn hóa kích thước `(l, w, h)` về trung vị ổn định của track cho các xe lớn bị co/nhảy chiều dài biên độ `2,71–4,30 m`.
  - **8 thao tác `set_yaw`:** Sửa 8 frame cô lập bị lật hướng `150°–180°` so với hai frame liền kề trên các hộp có `26–137` điểm LiDAR.
- **Chặng T6 (Báo cáo nhóm):** Cung cấp nội dung mục *Căn cứ sửa nhãn* và khuyến nghị kiểm tra chất lượng nhãn tự động cho [report/team/group_report.md](group_report.md).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm và cách kiểm:** Trước khi chọn thao tác xóa nhãn (`delete_label`), tôi kiểm tra các đoạn dài có `0` điểm LiDAR theo thời gian trên toàn bộ 5 sequence và đối chiếu với kết quả cắt lát của nhóm (lát `< 8` điểm LiDAR có recall thấp ở cả `v1` `8,2%` và `v2` `8,0%` trên `888` hộp nhãn). Cách kiểm cho thấy nhiều đoạn `0` điểm dài xảy ra đồng loạt trên nhiều track cùng một khoảng frame, phù hợp với hiện tượng che khuất cảm biến (`SNS`) hơn là nhãn ma (`LBL`), nên không vội xóa để tránh xóa nhầm nhãn thật. Đồng thời, toàn bộ 30 thao tác trong `ket-qua/fixes.csv` được kiểm tuần tự từ trên xuống để đảm bảo không trùng frame khi `merge`, không sai mã track sau thao tác trước và hợp lệ 100% về định dạng.
- **Điều đã học:** Sửa nhãn có giá trị nhất khi dựa hoàn toàn vào tính nhất quán vật lý và bằng chứng LiDAR (tính liên tục vị trí sau bù ego, bất biến class trên cùng một vật thể, ổn định kích thước và hướng giữa các frame liền kề), thay vì sửa để làm nhãn khớp với dự đoán của mô hình.
