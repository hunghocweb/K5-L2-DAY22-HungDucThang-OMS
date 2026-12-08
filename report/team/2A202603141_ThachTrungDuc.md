# Báo cáo cá nhân Day 22 OMS

- Họ tên: Thạch Trung Đức
- MSSV: 2A202603141

## Phần việc phụ trách

Gán OMS wa01–wa10 và pose wa01/wa03/wa04/wa05/wa08/wa09 của gói ca sáng class-a. Dùng schema oms_v1, pose17_v1 và seat map zoe_rear_v1: S3 trái ảnh, S4 giữa, S5 phải ảnh.

## Đóng góp và kiểm chéo

Bàn giao lần đầu 17 box trên mười ảnh: 9 person, 6 child_seat, 2 item. Giữ ghế trẻ trống wa06/wa07/wa09; trẻ wa04/wa05/wa08 có person và child_seat riêng. Hai vật rời wa10 là item, không gán thành người.

Bản pose ban đầu gồm năm skeleton trong sáu image được phân công. Sau review, bản cuối bổ sung S3 trên wa03 và wa05: wa03 có bảy điểm visible và ID4 visible, đủ scope; wa05 đã chốt sau review, giữ 12 điểm visible và ID1–5 outside. Wa08 có hai skeleton S3/S5. Wa09 giữ image pose rỗng theo quyết định scope.

Đối chiếu ca khó wa08 với reviewer; kiểm thứ tự 17 ID theo phía ảnh, trạng thái outside/occluded và person cùng seat. Phần before giữ nguyên để đối chiếu với bản after.

## Bằng chứng

[OMS before](../../exports/before/oms.xml) chứa phần wa01–wa10 được bàn giao. [Pose before](../../exports/before/pose.xml) và [Pose after](../../exports/after/pose.xml) cho thấy thay đổi số skeleton sau review. [Review log](../../qc/review_log.csv) ghi ca wa03, wa05, wa08 và wa09. [Báo cáo nhóm](group_report.md) tổng hợp bản cuối 20 ảnh OMS/41 box và 8 ảnh pose/9 skeleton.
