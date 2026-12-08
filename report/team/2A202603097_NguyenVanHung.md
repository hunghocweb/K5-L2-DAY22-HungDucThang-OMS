# Báo cáo cá nhân Day 22 OMS

- Họ tên: Nguyễn Văn Hùng
- MSSV: 2A202603097

## Phần việc phụ trách

Trưởng nhóm HungDucThang, ca sáng class-a. Cài gói, kiểm manifest, thống nhất seat map, sửa OMS wa11–wa20, pose wa13/wa20, tích hợp XML và chạy checker.

## Đóng góp và kiểm chéo

Sửa seat S1 thành S3 ở wa11 và bổ sung người S5; bổ sung trẻ bị bỏ sót ở wa13/wa17/wa18/wa20; sửa tuổi trẻ wa15 và giữ các child_seat trống. Chuyển các đồ vật bị gán person ở wa12/wa16/wa19 thành item, bỏ person trùng wa14. Túi xách wa16 thuộc S3; trẻ wa18 nằm ngược vẫn phải có person box.

Tích hợp phần wa01–wa10 của Thạch Trung Đức và đối chiếu lượt độc lập của Đinh Quang Thắng. Đưa nhãn lên hai task CVAT, lấy đủ bốn export before/after và bỏ metadata. Đồng bộ bản cuối 41 box, 9 skeleton; cả tám trẻ bật can_review. Chốt pose wa05 sau review, giữ 12 điểm visible và ID1–5 outside theo bản cuối trên CVAT.

## Bằng chứng

[OMS before](../../exports/before/oms.xml), [OMS after](../../exports/after/oms.xml), [Pose before](../../exports/before/pose.xml), [Pose after](../../exports/after/pose.xml) giữ nguyên tên ảnh theo manifest. [Báo cáo nhóm](group_report.md) ghi kết quả before 36 box/7 skeleton/1 ERROR/4 REVIEW và after 41 box/9 skeleton/0 ERROR/8 REVIEW. Tám REVIEW là R_PENDING; chưa có điểm đối chiếu gold.

Task [OMS](https://app.cvat.ai/tasks/2819574) và [Pose](https://app.cvat.ai/tasks/2819602) đã hoàn tất vòng nhập/xuất nhãn. [Phiếu QC](../../qc/qc_form.csv) và [review log](../../qc/review_log.csv) chứa bằng chứng kiểm tra và quyết định sau review.
