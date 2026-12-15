# Báo cáo cá nhân · Day 28

- MSSV - 2A202603151
- Họ và tên - Trần Đức Hải
- Mã nhóm và vai trò - N009, Trưởng đánh giá

## Việc đã thực hiện

- T2 - Chạy `evalkit` cho v1 và v2 theo từng sequence và gộp năm sequence. Đối chiếu recall, precision, IDSW và Frag với báo cáo công bố. - [metrics_repro.md](../../ket-qua/metrics_repro.md).
- T3 - Tính recall theo class, khoảng cách, số điểm LiDAR, vị trí trong sequence và vùng gần khoảng đứt. - [slices.md](../../ket-qua/slices.md).
- T4 - Tham gia phân loại các episode và rà soát chéo theo phân công của [TEAM.md](../../TEAM.md), phân loại 12 episode và phản biện 5 - [triage.json](../../ket-qua/triage.json). 

## Kiểm chứng và điều đã học

Cộng TP và số hộp nhãn của năm sequence để kiểm tra recall. V1 đạt 5683/6816 = 83.38%, v2 đạt 5438/6816 = 79.78%. Hai số khớp báo cáo công bố sau khi làm tròn đến một chữ số thập phân.

Khi lọc riêng class 5 với cùng giao thức ghép, recall giảm từ 441/522 (84.5%) xuống 231/522 (44.3%). Lát này giảm mạnh hơn mức giảm chung khoảng 3.60 điểm phần trăm. Cần kiểm tra bằng chứng từng episode trước khi quy nguyên nhân cho nhãn hoặc mô hình.
