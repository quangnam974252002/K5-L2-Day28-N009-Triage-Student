# Thành viên và phân công · Day 28

- Tên nhóm : N009
- Mã nhóm dùng cho evalkit và giao diện : N009

| Họ và tên | MSSV | Vai trò | Phần việc |
| --- | --- | --- | --- |
|Phạm Quang Nam | 2A202603111  | Trưởng báo cáo, Điều phối | T1: `TEAM.md`; điều phối giờ và mốc nộp; T6: `report/team/group_report.md`, `ket-qua/decision.md`, `ket-qua/present.pdf`; tag `nop-d28` |
|Trần Đức Hải | 2A202603151   | Trưởng đánh giá | T2: `ket-qua/metrics_repro.md`; T3: `ket-qua/slices.md`; T4: phân loại 12 episode, phản biện 5 |
|Đào Vũ Ngọc Anh | 2A202603071   | Trưởng sửa nhãn | T4: phân loại 11 episode, phản biện 5; T5: `ket-qua/fixes.csv` (30 thao tác); mục Căn cứ sửa nhãn trong báo cáo nhóm |
|Nguyễn Sơn Tùng | 2A202603053   | Trưởng phân loại | T4: `ket-qua/triage.json`, `ket-qua/sample40.json`; phân loại 19 episode, phản biện 5; hợp nhất 40/40 |

| Mã | Vai trò | Dẫn chặng | Việc chính |
| --- | --- | --- | --- |
| P1 | Trưởng đánh giá | T2–T3 (10–45′) | Chạy `evalkit`, giữ `metrics_repro.md` và `slices.md`; mọi số đều có tử số và mẫu số |
| P2 | Trưởng phân loại | T4 (45–90′) | Giữ `triage.json`; mỗi nguyên nhân gốc có bằng chứng bằng số |
| P3 | Trưởng sửa nhãn | T5 (90–110′) | Giữ `fixes.csv`; mỗi thao tác sửa có bằng chứng LiDAR ghi kèm |
| P4 | Trưởng báo cáo | T6 (110–135′) | Giữ `report/team/group_report.md`, `decision.md`, `present.pdf` |
| P5 | Điều phối | cả buổi | Giữ giờ, kiểm mốc nộp và tag, giữ quy tắc bảo mật dữ liệu |

Trưởng đánh giá dẫn cả T2 và T3. Nhóm 5 người có Điều phối riêng. Nhóm 4 người giao Trưởng sửa nhãn kiêm Điều phối. Ở T4, chia 40 episode cho cả nhóm và phản biện chéo ít nhất 5 episode của người khác mỗi người.

## Phân chia T4 đã xác nhận

| Thành viên | Episode tự phân loại | Episode phản biện chéo |
| --- | --- | --- |
| Nguyễn Sơn Tùng (P2) | `05-cls-L1447-33`, `01-size-L1182-8`, `02-id-L1118-3`, `04-id-L1361-39`, `04-size-L1416-58`, `05-id-P20280-27`, `03-id-L1377-57`, `03-id-L1334-48`, `03-id-L1170-18`, `05-id-L1447-33`, `01-id-P20318-58`, `04-id-L1337-32`, `05-size-L1305-23`, `04-yaw-L1282-21`, `02-id-P20092-22`, `04-size-L1348-29`, `01-cls-L1196-10`, `01-id-P20223-40`, `04-id-L1246-23` | `03-miss-L1259-22`, `03-miss-L1341-46`, `05-cls-L1447-33`, `01-size-L1182-8`, `02-id-L1118-3` |
| Trần Đức Hải (P1) | `05-id-P20280-27`, `03-id-L1377-57`, `03-id-L1334-48`, `03-id-L1170-18`, `05-id-L1447-33`, `02-id-P20092-22`, `04-size-L1348-29`, `01-cls-L1196-10`, `01-id-P20223-40`, `04-id-L1246-23`, `03-size-L1221-19`, `03-id-L1329-47` | `03-size-L1221-19`, `03-id-L1329-47`, `05-size-L1480-37`, `05-id-L1142-16`, `01-miss-L1237-21` |
| Đào Vũ Ngọc Anh (P3) | `03-size-L1221-19`, `03-id-L1329-47`, `05-size-L1480-37`, `05-id-L1142-16`, `01-miss-L1237-21`, `04-miss-L1201-8`, `02-miss-L1189-9`, `03-miss-L1307-34`, `04-miss-L1393-52`, `03-fp-P20159-22`, `03-miss-L1259-48` | `04-miss-L1201-8`, `02-miss-L1189-9`, `03-miss-L1307-34`, `04-miss-L1393-52`, `03-fp-P20159-22` |
| Phạm Quang Nam (P4) | `04-miss-L1201-8`, `02-miss-L1189-9`, `03-miss-L1307-34`, `04-miss-L1393-52`, `03-fp-P20159-22`, `03-miss-L1259-48`, `05-miss-L1206-9`, `03-fp-P20146-22`, `03-miss-L1259-22`, `03-miss-L1341-46`, `05-miss-L1503-43`, `05-miss-L1500-41` | `05-cls-L1447-33`, `01-size-L1182-8`, `02-id-L1118-3`, `04-id-L1361-39`, `04-size-L1416-58` |

- Tất cả 40 episode đều nằm trong phần phân loại hoặc đang được tiếp nhận vào bảng nhóm; không để episode ngoài mẫu.
- Mỗi thành viên đã ghi ít nhất 5 episode phản biện chéo do người khác phân loại.
- Trưởng phân loại hợp nhất kết quả, giữ định dạng `ep/root_cause/evidence`, và rà trùng trước xuất.
- Trước khi gửi, kiểm: `Đã gán 40/40` và `có số trong bằng chứng 40/40` trên giao diện `error_triage.html`.

Điền tệp này trước phút 10. Dùng mã nhóm 2–24 ký tự gồm chữ in hoa không dấu, số, dấu - hoặc _. Giữ nguyên mã đến lúc nộp. Từng thành viên ghi phần đóng góp và điều đã học vào [mẫu báo cáo cá nhân](templates/individual_report.md).
