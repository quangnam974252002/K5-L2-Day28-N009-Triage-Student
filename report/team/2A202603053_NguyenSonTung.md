# Báo cáo cá nhân · Day 28

- MSSV: 2A202603053
- Họ và tên: Nguyễn Sơn Tùng
- Mã nhóm: N009
- Vai trò: P2 - Trưởng phân loại
- Chặng phụ trách: T4 (45-90 phút)

## Việc đã thực hiện

- Chia và hợp nhất 40 episode của mẫu theo mã nhóm N009 theo yêu cầu phân vai trong [TEAM.md](../../TEAM.md).
- Tự phân loại 19 episode và thực hiện phản biện chéo ít nhất 5 episode của thành viên khác.
- Giữ và kiểm tra [ket-qua/triage.json](../../ket-qua/triage.json), bảo đảm mỗi mục có đúng khóa `ep`, `root_cause` và `evidence`.
- Tạo [ket-qua/sample40.json](../../ket-qua/sample40.json) bằng lệnh `python -m evalkit --sample N009`.
- Kiểm tra tập 40 episode trong `triage.json` khớp với 40 episode trong `sample40.json`.
- Nhập triage vào `error_triage.html` và xác nhận giao diện báo `Đã gán 40/40, có số trong bằng chứng 40/40`.
- Ghi rõ phép đo phân biệt cho hai episode có thể thuộc đồng thời `PRC/SNS` trong trường `evidence`.

### Episode tự phân loại

`05-cls-L1447-33`, `01-size-L1182-8`, `02-id-L1118-3`, `04-id-L1361-39`, `04-size-L1416-58`, `05-id-P20280-27`, `03-id-L1377-57`, `03-id-L1334-48`, `03-id-L1170-18`, `05-id-L1447-33`, `01-id-P20318-58`, `04-id-L1337-32`, `05-size-L1305-23`, `04-yaw-L1282-21`, `02-id-P20092-22`, `04-size-L1348-29`, `01-cls-L1196-10`, `01-id-P20223-40`, `04-id-L1246-23`.

### Episode đã phản biện chéo

Đã phản biện chéo ít nhất 5 episode của thành viên khác:

`03-miss-L1259-22`, `03-miss-L1341-46`, `05-cls-L1447-33`, `01-size-L1182-8`, `02-id-L1118-3`.

## Kiểm chứng và điều đã học

- Chạy `python -m evalkit --sample N009`: tạo được 40 episode trong [ket-qua/sample40.json](../../ket-qua/sample40.json), trên tổng 1009 episode.
- Kiểm tra triage: có 40 mục duy nhất, 40/40 episode khớp với sample, 40/40 `evidence` có ít nhất một chữ số và mỗi `root_cause` thuộc `LBL`, `MDL`, `SNS`, `PRC`.
- Phân bố kết quả hiện tại: MDL 15 episode, LBL 10 episode, SNS 7 episode và PRC 8 episode.
- Chạy `python -m pytest -q tests`: cả 9 test đều đạt.
- Điều đã học: không nên gán hàng loạt nguyên nhân theo tên lỗi episode; mỗi kết luận cần dựa trên bằng chứng riêng của episode. Khi nhiều giả thuyết đều khớp, cần nêu rõ phép đo tiếp theo để phân biệt chúng.
