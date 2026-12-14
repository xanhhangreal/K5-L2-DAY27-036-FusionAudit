# Bàn giao bài Day27 — nhóm036

Hồ sơ đã hoàn thiện: thresholds, health01-04, flags practice/holdout, audit_log, QC15 dòng, decision, báo cáo nhóm,3 báo cáo cá nhân và PDF5 trang. Tag lock-d27 tại5c80f0d; holdout chạy1 lần sau push tag. Không chạy lại holdout hoặc sửa ngưỡng cho bài này.

## Mở CVAT
CVAT2.85 tại http://localhost:8087; tài khoản xuananh, mật khẩu đã gửi trong chat. Day26 giữ cổng8080. Task/job1-5 tương ứng sequence01-05: http://localhost:8087/tasks/5/jobs/5 (đổi cả hai số theo sequence). Task01-03 và05 có10 track, task04 có11; mỗi task20 frame,3 camera/frame. Task ZIP nằm ngoài repo tại ../d27-cvat/.

Khởi động Docker Desktop rồi chạy từ repo:
```powershell
docker compose -f local/cvat-day27/compose.yml up -d
.\.venv\Scripts\python.exe -X utf8 -m labkit --checkpoint submit
git diff lock-d27 -- ket-qua/thresholds.yaml
```
Không dùng down -v vì xóa volume dữ liệu. Local và data bị Git bỏ qua.

## Kết quả cần trình bày
Practice7 đúng/7 cờ đã kết luận,1 yaw còn chưa kết luận; holdout3/3. Quỹ25/30. QC12 Rework và3 Hold, chưa Release. Các quyết định có điều kiện mở lại trong decision.md/qc6.csv. Nguồn quan sát và giới hạn kiểm trực tiếp CVAT đã ghi rõ. Không có cờ sai đã xác nhận, không tạo ví dụ giả.

## Nộp bài
Cả3 thành viên đọc lại báo cáo cá nhân và Exit ticket, trình bày phần phụ trách; tự nộp URL https://github.com/xanhhangreal/K5-L2-DAY27-036-FusionAudit lên LMS. Hồ sơ không tuyên bố đã trình bày hoặc nộp LMS. Labkit chỉ còn yêu cầu4 MSSV, ngoại lệ nhóm3 đã ghi theo xác nhận người dùng. Không chỉnh validator hoặc thêm thành viên giả.
