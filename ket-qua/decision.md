# Quyết định QC — nhóm036

12 dòng Rework,3 dòng Hold,0 Release. Quyết định lô: chưa phát hành.

- Sequence01: Rework nhãn track3 frame10-19 (LBL); riêng cam03 thêm calibration từ8 (SNS).
- Sequence02: Hold cả3 camera; mẫu frame10 đạt nhưng chưa đủ phủ thời gian để phát hành toàn sequence.
- Sequence03: Rework ID4/6 từ11-12 (LBL); cam05 nghi đồng bộ (SNS/PRC), kiểm0-19. Heading track2 frame6-9 còn Hold riêng, không tự gán đúng/sai.
- Sequence04: Rework track5 toàn0-19 và ghost track90 frame4-11 (LBL; nguồn ghost có thể MDL nhưng chưa xác định nguồn sinh).
- Sequence05: Rework ID3/8 từ14-15 (LBL); cam01 thêm calibration từ12 (SNS).

Điều kiện mở lại chi tiết tại qc6.csv. Cột flags_confirmed là số cờ liên quan từng camera: lỗi nhãn3D chung được lặp cho3 camera, không cộng các dòng QC thành tổng cờ. Tổng cờ duy nhất:11;10 đúng và1 chưa kết luận. Calibration/đồng bộ là chẩn đoán được bằng chứng hỗ trợ, chưa phải phép đo vật lý extrinsic hay timestamp đã sửa. Chưa thực hiện sửa dữ liệu.

Không có Release vì chưa đủ bằng chứng toàn đơn vị. sync_signature=chua_kiem nghĩa chưa xác nhận đầy đủ đồng bộ của camera đó, kể cả khi lỗi nhãn đã đủ cho Rework. Nhật ký25 lượt gồm ảnh gốc/overlay/LiDAR cục bộ và một số đối chiếu CVAT; không tuyên bố tất cả là kiểm trực tiếp CVAT.
