# Báo cáo cá nhân Day 22 OMS

- Họ tên: Đinh Quang Thắng
- MSSV: 2A202603152

## Phần việc phụ trách

Gán độc lập OMS wa08/wa11/wa13/wa15/wa17 và pose wa08/wa13/wa20. Kiểm chéo nhãn, hoàn thiện tám câu QC, review log và kiểm cấu trúc hồ sơ.

## Đóng góp và kiểm chéo

Đối chiếu theo tên ảnh, lớp và seat. Kiểm người S5 bị thiếu ở wa11, trẻ wa13/wa15/wa17/wa20, ghế trẻ rỗng S5 ở wa17, tư thế trẻ nằm ngược wa18 và túi xách S3 wa16. Giữ person/child_seat riêng khi cùng một ghế; cả tám trẻ đều age=child và can_review=true.

Kiểm pose wa08 với hai person cùng ảnh và các điểm ngoài khung; wa13/wa20 đủ 17 ID. Wa03 S3 có bảy điểm visible kèm ID4 visible. Wa05 S3 đã chốt sau review: giữ 12 điểm visible và ID1–5 outside theo bản cuối trên CVAT. Toàn bộ ảnh đã hoàn tất review; đề xuất Release.

Rà số lượng và tên ảnh của bốn XML theo manifest, hai CSV, metadata và liên kết skeleton–person cùng seat. Checker bản cuối trả 0 ERROR/8 REVIEW; tám REVIEW là R_PENDING của trẻ. Kết quả cấu trúc không thay thế độ chính xác đối chiếu gold.

## Bằng chứng

[Phiếu QC](../../qc/qc_form.csv) có đủ tám mục và [review log](../../qc/review_log.csv) ghi lỗi, quyết định sửa, cờ trẻ và scope. [Báo cáo nhóm](group_report.md) ghi lệnh tái lập và quyết định Release. Bốn XML [before OMS](../../exports/before/oms.xml), [before Pose](../../exports/before/pose.xml), [after OMS](../../exports/after/oms.xml), [after Pose](../../exports/after/pose.xml) đã lấy từ CVAT và bỏ metadata; before có 36 box/7 skeleton, after có 41 box/9 skeleton.
