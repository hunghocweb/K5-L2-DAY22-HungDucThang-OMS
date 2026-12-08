# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm HungDucThang thực hiện gói ca sáng `class-a-student`, gồm 20 ảnh OMS `d22_wa01.jpg`–`d22_wa20.jpg`, kích thước 960 × 640. Pose thực hiện trên tám ảnh `wa01`, `wa03`, `wa04`, `wa05`, `wa08`, `wa09`, `wa13`, `wa20` theo trường `pose_required` trong [manifest gói](../../qc/pack_manifest.jsonl). Giữ nguyên tên, kích thước và manifest của gói; sáu ảnh demo và bốn ảnh calibration có sẵn được giữ ngoài tập XML nộp.

Nhóm dùng bốn ảnh `d22_c01.jpg`–`d22_c04.jpg` để thống nhất lớp nhãn, seat, belt và trường hợp cần review theo [guideline](../../docs/GUIDELINE.md). Camera nhìn hàng ghế sau Renault Zoe, áp dụng [seat map `zoe_rear_v1`](../../config/seat_maps/zoe_rear.json): S3 bên trái ảnh, S4 giữa băng sau, S5 bên phải ảnh; S1/S2 không quan sát được và không gán. Xác định seat theo chỗ hông đặt lên bệ ghế. S4 là ghế hợp lệ nhưng không có người ngồi giữa trong tập bài làm.

Nguồn ảnh là SVIRO/DFKI, ảnh cabin tổng hợp, giấy phép [CC BY-NC-SA 4.0](../../data/licenses/SVIRO.md). Ảnh bài làm giữ trên máy và không đưa vào phần nộp Git. Không dùng gold riêng của giảng viên; không tính kết quả trên hành khách hay trẻ thật từ bộ ảnh render này.

## Before/after và ca khó

| Bản | Ảnh OMS | Box OMS | Ảnh pose | Skeleton | ERROR | REVIEW |
|---|---:|---:|---:|---:|---:|---:|
| [Before OMS](../../exports/before/oms.xml), [before pose](../../exports/before/pose.xml) | 20 | 36 | 8 | 7 | 1 | 4 |
| [After OMS](../../exports/after/oms.xml), [after pose](../../exports/after/pose.xml) | 20 | 41 | 8 | 9 | 0 | 8 |

Các số ERROR/REVIEW là kết quả checker định dạng và quy tắc, không phải số lỗi so với gold. Tám REVIEW bản cuối đều là `R_PENDING` của tám trẻ đã bật `can_review`; giữ cờ để người phụ trách duyệt. Mỗi skeleton có đủ ID 1–17, ID chẵn 2–16 theo bên phải ảnh. Điểm không suy được hoặc ngoài khung mang `outside=1`; điểm khuất còn căn cứ mang `occluded=1`.

Nguồn bản before: OMS `wa01`–`wa10` là lượt gán ban đầu của Thạch Trung Đức; OMS `wa11`–`wa20` khởi đầu từ baseline `work_noisy.xml`. Nhóm nhập bản này vào CVAT rồi xuất before. CVAT tự bổ sung belt mặc định unknown cho w12/w19, nên số ERROR giảm từ 3 ở baseline cục bộ xuống 1 ở XML before xuất từ CVAT; lỗi S1 trên w11 vẫn giữ để đối chiếu. Pose before là bản gán ban đầu theo ảnh, đã nhập và xuất từ CVAT. Các tệp xuất dùng CVAT for images 1.1, không kèm ảnh, và được bỏ metadata trước khi nộp. Nguồn baseline w11–w20 được giữ rõ trong báo cáo; chưa coi đó là một lượt sửa nhãn thủ công đã hoàn tất.

Các ca đã xử lý sau review:

- `wa11`: sửa seat S1 thành S3 và bổ sung người lớn S5; belt S5 giữ `unknown` vì cúi và bị cắt ảnh.
- `wa12`, `wa19`: đổi đồ vật bị gán person thành item; hoàn thiện thuộc tính person. `wa14` bỏ box person trùng S3.
- `wa13`, `wa17`, `wa18`, `wa20`: bổ sung trẻ bị bỏ sót; `wa15` sửa tuổi person S5 thành child và bổ sung child_seat. Cả tám trẻ đều giữ `can_review=true`.
- `wa16`: vật tối S3 là túi xách, gán item; giữ child_seat rỗng S5. `wa17` giữ cả ghế trẻ có người S3 và ghế trẻ rỗng S5.
- Pose `wa03` S3 có bảy điểm visible và mốc đầu ID4 visible, đủ điều kiện scope. Bản cuối có hai skeleton trên ảnh này.
- Pose `wa05` S3 được chốt sau review: giữ 12 điểm visible và ID1–5 outside theo bản nhãn cuối trên CVAT.
- `wa09` giữ person OMS S5 và image pose rỗng theo quyết định scope; không loại ảnh khỏi XML.

Đinh Quang Thắng thực hiện lượt độc lập trên năm ảnh OMS `wa08`, `wa11`, `wa13`, `wa15`, `wa17` và ba ảnh pose `wa08`, `wa13`, `wa20`. Đối chiếu theo tên ảnh, lớp và seat; xử lý bất đồng theo ảnh gốc và ghi trong review log. Không dùng độ đồng thuận giữa hai lượt để thay cho chấm gold. Bản cuối có chín skeleton, mỗi skeleton đủ 17 ID; tọa độ và trạng thái điểm được giữ từ bản export cuối của task Pose.

## QC và quyết định bàn giao

[Phiếu QC](../../qc/qc_form.csv) trả lời đủ tám mục, kèm bằng chứng và người kiểm. [Review log](../../qc/review_log.csv) ghi lỗi baseline, bất đồng giữa hai lượt, kết quả chỉnh sửa, scope và tám cờ trẻ `R_PENDING`.

**Quyết định bàn giao: Release.** Đã hoàn tất review toàn bộ ảnh và chốt nhãn từ CVAT. Giữ nguyên quyết định mốc đầu outside trên `wa05` sau review. Bản cuối có 0 ERROR và 8 REVIEW của checker; tám REVIEW đều là `R_PENDING` được ghi nhận trong review log, không còn `R_CHILD_REVIEW_FLAG`. Chưa có kết quả so với gold nên không kết luận tỷ lệ lỗi hay điểm OMS.

Đã nhập, lưu và xuất đủ bốn XML ở định dạng CVAT for images 1.1, không kèm ảnh: [task OMS #2819574](https://app.cvat.ai/tasks/2819574) có bốn job × năm ảnh, [task Pose #2819602](https://app.cvat.ai/tasks/2819602) có hai job × bốn ảnh, overlap 0. Bản OMS cuối đã đồng bộ và xuất lại sau khi giữ ghế trẻ rỗng S5 trên `wa17` và cờ review của trẻ. Bốn tệp nộp đã bỏ metadata.

Kiểm tra công cụ: 33 test đạt; preflight `OFFLINE_READY`, ảnh hợp lệ và seat map `zoe_rear_v1`. Kiểm riêng bốn XML theo manifest, hai CSV, cấu trúc điểm và liên kết skeleton với person cùng ảnh/cùng seat. Các kiểm tra cấu trúc không thay thế duyệt chất lượng bằng ảnh.

## Phân công và lệnh chạy lại

Thông tin và phạm vi chi tiết ở [TEAM.md](../../TEAM.md):

| Thành viên | MSSV | Phần việc |
|---|---|---|
| Nguyễn Văn Hùng | 2A202603097 | Cài gói, calibration, OMS `wa11`–`wa20`, pose `wa13`/`wa20`, tích hợp, checker và kiểm CVAT. |
| Thạch Trung Đức | 2A202603141 | OMS `wa01`–`wa10`, pose `wa01`/`wa03`/`wa04`/`wa05`/`wa08`/`wa09` theo scope, ghi ca khó. |
| Đinh Quang Thắng | 2A202603152 | OMS độc lập năm ảnh, pose độc lập ba ảnh, review, phiếu QC, review log và kiểm hồ sơ. |

Báo cáo cá nhân: [Nguyễn Văn Hùng](2A202603097_NguyenVanHung.md), [Thạch Trung Đức](2A202603141_ThachTrungDuc.md), [Đinh Quang Thắng](2A202603152_DinhQuangThang.md).

Chạy từ gốc repository bằng Python đã cài dependency trong `requirements.txt`. Cài đúng gói ca sáng trước để có `work/images.jsonl`; thay đường dẫn gói bằng vị trí giải nén thực tế.

```text
python -m oms_lab install-pack --pack "../class-a-student"
python -m pytest -q
python -m oms_lab preflight --config config/lab.yaml
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```

Sau mỗi lần export lại từ CVAT, chạy `strip-metadata`, normalize/check/compare và `verify-submission`. `work/` và `reports/` chứa kết quả kiểm cục bộ. Bản nộp cục bộ có đủ bốn XML, hai CSV QC, manifest, báo cáo nhóm và ba báo cáo cá nhân. Fork public: [K5-L2-DAY22-HungDucThang-OMS](https://github.com/hunghocweb/K5-L2-DAY22-HungDucThang-OMS). Tag `day22-submission` chưa được tạo.
