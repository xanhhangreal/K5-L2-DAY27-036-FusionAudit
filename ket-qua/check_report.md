# Báo cáo kiểm tra Day27 — practice

Reviewer phụ trách: Nguyễn Xuân Anh. 20 lượt practice, giữ10 lượt holdout. Các ảnh cục bộ có overlay và LiDAR được tính đầy đủ trong audit_log; CVAT đã đối chiếu seq01 cam03 frame7/8/19 và cam01 frame9/19. Không đồng nhất toàn bộ20 lượt với lượt xem trực tiếp CVAT.

Có8 cờ;7 cờ đủ bằng chứng xác nhận đúng,0 cờ xác nhận sai. Precision trên mẫu đã kết luận7/7; yaw_flip còn chưa kết luận nên không đưa vào mẫu số. Các loại calib_step,moving_only,size_plausible,size_drift,no_support:1/1 mỗi loại; implied_speed:2/2. Yaw đổi180 độ là thật trong nhãn nhưng vật thể đối xứng chưa đủ chứng minh heading thật; giữ Hold và yêu cầu kiểm đầu–đuôi. Không tạo ví dụ cờ sai và không suy ra recall.

Sequence02 không có cờ; đã xem frame10 cả3 camera, hình chiếu gần khớp và có điểm hỗ trợ. Không suy ra toàn sequence sạch. Ngưỡng giữ giá trị mẫu sau đối chiếu phân bố thật; lý do ở thresholds.yaml.

## Calibration và đồng bộ: bằng chứng số

Phép đo: khoảng cách tâm hình chiếu cuboid đến detection 2D gần nhất trong gate 120 px; detection có thể ghép nhầm. Phân loại di chuyển dựa trên median tốc độ track >1 m/s. Mỗi ô px dưới đây là median theo thời gian của các median theo frame; không phải residual gộp tất cả vật thể. Mẫu chi tiết và số quan sát từng nhóm nằm trong residual_by_frame.csv.

| Sequence | Camera | Frame | Xe đỗ (px) | Xe chạy (px) | Median chênh từng frame (px) | Giả thuyết cần kiểm |
| --- | --- | --- | ---: | ---: | ---: | --- |
| 01 | cam03 | 0–7 | 1.622 | 3.092 | 0.961 | Mốc trước thay đổi |
| 01 | cam03 | 8–19 | 18.779 | 20.410 | 2.060 | Hai nhóm cùng lệch; nghi calibration từ frame 8 |
| 03 | cam05 | 0–9 | 2.061 | 12.619 | 9.665 | Xe chạy lệch nhiều hơn; nghi đồng bộ |
| 03 | cam05 | 10–19 | 2.294 | 4.685 | 2.416 | Cờ dừng ở 9 nhưng chưa chứng minh lỗi thật kết thúc ở 9 |

Median của hiệu không nhất thiết bằng hiệu của hai median. Không diễn giải giá trị `1.10 deg` do checker quy đổi residual thành góc như phép đo trực tiếp góc xoay thật của camera.

## Bằng chứng track

- Sequence 01 track3: size_cv=0.1111, kích thước đổi tối đa 25% so với median 3 frame đầu; cờ frame 10–19.
- Sequence 03 track2: max yaw jump=180 độ; cần kiểm hướng vật thể trước/trong/sau frame 6–9.
- Sequence 03 track4/6: bước 11→12 lần lượt 84.4583 và 84.4439 m/s; nghi đổi ID, chưa kết luận nguyên nhân.
- Sequence 04 track5: chiều dài 9.50 m; cần so hộp với LiDAR và lớp đối tượng.
- Sequence 04 track90: 0 điểm hỗ trợ liên tục frame 4–11, residual trống vì không có cặp ghép hợp lệ; không diễn giải ô trống là 0 px hoặc là sạch.


## Giới hạn và ngoại lệ
Nhóm3 được coach cho phép theo xác nhận người dùng; giữ nguyên validator. Hồ sơ công khai chỉ có số tổng hợp, không ảnh/pointcloud. yaw_flip vẫn cần xác nhận độc lập; phần practice được ghi trước khóa; kết quả holdout bổ sung dưới đây.

## Holdout sau lock-d27

3 cờ xác nhận đúng /3 đã kết luận: calib_step1/1, implied_speed2/2. cam01 frame0-11: xe đỗ 2.205px; xe chạy 2.165px. cam01 frame12-19: xe đỗ 13.467px; xe chạy 12.177px. Track3/8 đạt94.5924/90.8947m/s tại14→15; đối chiếu vị trí và cụm điểm xác nhận hoán đổi ID.

Tổng11 cờ:10 đã kết luận đúng,0 sai,1 yaw chưa kết luận. Precision có điều kiện10/10; không phải accuracy toàn dữ liệu. Ngân sách25/30 (seq01:6,02:3,03:8,04:3,05:5); tối đa3 mỗi track và8 mỗi sequence. Không tìm thấy cờ sai trong mẫu kết luận; không tạo ví dụ giả.
