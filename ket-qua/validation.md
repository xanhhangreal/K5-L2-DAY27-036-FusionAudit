# Kiểm tra hồ sơ cuối

- labkit --checkpoint submit: chỉ còn lỗi3 MSSV so với yêu cầu4–5; ngoại lệ nhóm3 được khai báo, validator nguyên vẹn.
- Ngưỡng byte-for-byte không đổi so với lock-d27; SHA256 ở holdout_provenance.md.
- 25 tổ hợp sequence/frame/camera duy nhất; số lượt theo sequence6/3/8/3/5; mỗi track tối đa3.
- 15 dòng QC đầy đủ3 camera ×5 sequence;12 Rework,3 Hold, mọi dòng có điều kiện.
- 5 task CVAT có20 frame và3 camera/frame; mọi cuboid/outside khớp nguồn với sai số1e-6.
- PDF5 trang đã render và quan sát toàn bộ, không ảnh dữ liệu.
- Holdout chạy1 lần; không sửa mã luật hoặc validator. Không có nhãn chuẩn để tính recall.
- Báo cáo nhóm và3 báo cáo cá nhân có Exit ticket; giới hạn quan sát được ghi rõ. Chưa thực hiện trình bày/nộp LMS thay thành viên.
