# Báo cáo nhóm036 — Day27, nhánhA

Nhóm: Nguyễn Xuân Anh (2A202603117), Nguyễn Anh Thư (2A202603084), Hồ Xuân Hùng (2A202603062). Coach cho phép nhóm3 theo xác nhận của người dùng; giữ nguyên labkit, không thêm MSSV giả.

## Phương pháp và vai trò
P1 phụ trách vận hành/Git, P2 ngưỡng/nhật ký, P3 nguyên nhân/QC/trình bày. Cả 5 task tập trung tại CVAT 2.85 ở localhost:8087; reviewer phụ trách: Nguyễn Xuân Anh.

Ghi chú phương pháp: Nguồn quan sát và giới hạn bằng chứng được ghi trong audit_log và check_report.

## Kết quả và bằng chứng
41 track practice; giữ6 luật gốc và ngưỡng có lý do tại thresholds.yaml. Tag lock-d27 tại5c80f0d được push trước giải nén/chạy holdout. Holdout chạy đúng một lần, không đổi ngưỡng; provenance lưu tại ket-qua/holdout_provenance.md.

Practice8 cờ:7 đúng,1 yaw chưa kết luận. Holdout3 cờ:3 đúng. Precision trên mẫu đã kết luận10/10; chưa có cờ sai, không suy accuracy/recall. Yaw đổi180 độ trong nhãn nhưng hộp đối xứng chưa chỉ ra đầu–đuôi thật; giữ chưa kết luận.

Calibration: seq01/cam03 từ8 có xe đỗ18.779px và xe chạy20.410px; holdout cam01 từ12 có13.467/12.177px, so trước12 là2.205/2.165px. Đồng bộ: seq03/cam05 đoạn0-9 có xe đỗ2.061px và xe chạy12.619px. Đây là chữ ký hỗ trợ nguyên nhân, cần kiểm extrinsic/timestamp khi sửa. Detection gần nhất có thể ghép nhầm; không diễn giải góc quy đổi residual là góc xoay thật.

Các lỗi nhãn: seq01 track3 phình25%; seq03 ID4/6 đổi tại11-12; seq04 track5 dài9.50m quá cụm điểm, track90 thiếu support0 ở4-11; holdout ID3/8 đổi14-15. Chi tiết truy được từ flags, audit_log và track_checks_summary/holdout.

## Quyết định
12 dòng Rework,3 Hold,0 Release tại qc6.csv; decision.md ghi đơn vị nhỏ nhất và điều kiện mở lại. Lỗi nhãn3D chung lặp ở3 camera nên không cộng flags_confirmed trong QC thành tổng cờ. Sequence02 không cờ nhưng chỉ kiểm frame10 nên Hold cho toàn sequence. Không sửa dữ liệu trong lượt audit này.

## Quỹ và giới hạn
25/30 lượt duy nhất; theo sequence6/3/8/3/5; tối đa3 mỗi track. T1 seq01 frame0 miễn quỹ. Ảnh gốc có overlay và LiDAR cục bộ được tính đủ; chỉ một phần mẫu kiểm trực tiếp CVAT. Phạm vi kiểm trực tiếp CVAT còn hạn chế so với quy trình đề bài. Không commit dữ liệu, ảnh, task ZIP hay thông tin đăng nhập. PDF5 trang chỉ bảng/biểu đồ/chữ. Phần trình bày trực tiếp và từng người nộp URL lên LMS do thành viên thực hiện.
