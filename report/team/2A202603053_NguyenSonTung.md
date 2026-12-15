# Báo cáo cá nhân · Day 28

- MSSV: 2A202603053
- Họ và tên: Nguyễn Sơn Tùng
- Mã nhóm: N009
- Vai trò: P2 - Trưởng phân loại

## Việc đã thực hiện

- Lập bảng phân công episode T4 trong [TEAM.md](../../TEAM.md), chia và hợp nhất đủ 40 episode theo mã nhóm N009; kiểm tra không trùng episode và mỗi thành viên có ít nhất 5 episode phản biện chéo.
- Tự phân loại 19 episode và thực hiện phản biện chéo ít nhất 5 episode của thành viên khác.
- Giữ và kiểm tra [ket-qua/triage.json](../../ket-qua/triage.json), bảo đảm mỗi mục có đúng khóa `ep`, `root_cause` và `evidence`.
- Tạo [ket-qua/sample40.json](../../ket-qua/sample40.json) bằng lệnh `python -m evalkit --sample N009`.
- Kiểm tra tập 40 episode trong `triage.json` khớp với 40 episode trong `sample40.json`.
- Nhập triage vào `error_triage.html` và xác nhận giao diện báo `Đã gán 40/40, có số trong bằng chứng 40/40`.
- Ghi rõ phép đo phân biệt cho hai episode có thể thuộc đồng thời `PRC/SNS` trong trường `evidence`.

## Kiểm chứng và điều đã học

- Chạy `python -m evalkit --sample N009`: tạo được 40 episode trong [ket-qua/sample40.json](../../ket-qua/sample40.json), trên tổng 1009 episode.
- Kiểm tra triage: có 40 mục duy nhất, 40/40 episode khớp với sample, 40/40 `evidence` có ít nhất một chữ số và mỗi `root_cause` thuộc `LBL`, `MDL`, `SNS`, `PRC`.
- Phân bố kết quả hiện tại: MDL 15 episode, LBL 10 episode, SNS 7 episode và PRC 8 episode.
- Kết quả T4 được hợp nhất, sử dụng trong [báo cáo nhóm](group_report.md) và làm một phần căn cứ cho [quyết định chung](../../ket-qua/decision.md) Release v2 có điều kiện; MDL là nguyên nhân nhiều nhất trong mẫu (15/40). Mẫu 40 episode gồm 24 episode id/cls/yaw/size và 16 episode miss/fp, không đại diện cho toàn bộ 1009 episode.
- Chạy `python -m pytest -q tests`: cả 9 test đều đạt.
- Điều đã học: không nên gán hàng loạt nguyên nhân theo tên lỗi episode; mỗi kết luận cần dựa trên bằng chứng riêng của episode. Khi nhiều giả thuyết đều khớp, cần nêu rõ phép đo tiếp theo để phân biệt chúng.
