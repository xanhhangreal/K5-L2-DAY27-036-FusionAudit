# Báo cáo cá nhân — Hồ Xuân Hùng — 2A202603062

Vai trò được phân công: P3.

## Phần việc phụ trách và bằng chứng
- Ngưỡng tham chiếu: no_support_frames=3; track90 thiếu điểm8 frame, các track practice khác luôn>=336 điểm.
- Cờ trong phần phụ trách: seq04/cam01 frame4,11 track90: hộp không có cụm điểm/vật thể màu tương ứng; cờ đúng. Nguồn và phương thức quan sát ghi trong audit_log.
- Hồ sơ liên quan: audit_log dòng dữ liệu18-20; qc6.csv; decision.md; present.pdf.
- Điều chỉnh nhận định từ bằng chứng: không coi việc không có cờ ở seq02 là đủ Release; chuyển sang Hold vì chỉ có mẫu frame10.
- Dấu hiệu phân biệt nguyên nhân: so residual xe đỗ/chạy trên cùng camera và frame; hai nhóm cùng tăng hỗ trợ calibration, chỉ nhóm chạy tăng hỗ trợ đồng bộ. Cần kiểm extrinsic/timestamp để chốt cơ chế.

## Exit ticket
1. Xe đỗ khớp nhưng xe chạy lệch10px: ưu tiên nghi đồng bộ camera–LiDAR (SNS hoặc PRC). Kiểm timestamp/offset và so nhiều frame, tránh kết luận từ một detection ghép gần nhất.
2. Khóa ngưỡng trước sequence05 giúp giữ đánh giá holdout độc lập, tránh điều chỉnh theo kết quả kiểm tra. Tag đã push trước lần chạy; không đổi ngưỡng sau đó.
3. Tốc độ80m/s có thể do đổi ID hoặc tâm cuboid nhảy/sai timestamp. Chọn bước trước/sau cờ, đối chiếu hai cụm điểm và track tương ứng; nếu hai ID đổi chỗ thì hỗ trợ ID swap. Một ảnh đơn không đủ chứng minh liên tục thời gian, cần cặp trước/sau và số đo.

## Kết quả chung và giới hạn
Practice7/7 cờ đã kết luận đúng, holdout3/3; yaw còn chưa kết luận. Quỹ25/30. QC12 Rework,3 Hold. Chưa có cờ sai được xác nhận trong mẫu đã kiểm.
