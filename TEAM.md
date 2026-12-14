# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): 036
- Lớp / Level: L2
- Nhánh thực hiện: A
- Repo nhóm: https://github.com/xanhhangreal/K5-L2-DAY27-036-FusionAudit
- Ngoại lệ: coach đã cho phép nhóm 3 người, theo xác nhận của nhóm. Giữ nguyên labkit và ghi riêng lỗi yêu cầu tối thiểu 4 MSSV.

## Thành viên

Dùng bí danh P1/P2/P3 trong cột reviewer. Vai trò dưới đây là phân công, chưa phải xác nhận đóng góp đã hoàn thành.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
| 1 | Nguyễn Xuân Anh | 2A202603117 | anhhnguyenkaz@gmail.com | P1 | Chạy lệnh, tổng hợp health/flags, quản lý Git và khóa ngưỡng; sequence 01–02 |
| 2 | Nguyễn Anh Thư | 2A202603084 | 26ai.thuna@vinuni.edu.vn | P2 | Phân tích ngưỡng, xác nhận cờ, người duy nhất ghi audit_log; sequence 03 |
| 3 | Hồ Xuân Hùng | 2A202603062 | hohung16124@gmail.com | P3 | Nguyên nhân, QC, báo cáo nhóm, 5 slide; sequence 04 |

Sequence 05 do P1 chạy sau khóa ngưỡng; cả nhóm phản biện. Mỗi thành viên tự hoàn thiện báo cáo cá nhân và Exit ticket.

Cả sequence 01–04 đã tập trung trên máy P1 tại CVAT Day 27 (localhost:8087), theo yêu cầu của nhóm. P2/P3 vẫn phụ trách nội dung sequence 03/04 và cùng kiểm trên máy này. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

AI đã quan sát CVAT frame0 theo ủy quyền của Nguyễn Xuân Anh; lượt T1 miễn quỹ. Reviewer là người phụ trách, không phải tuyên bố người đó trực tiếp thực hiện từng quan sát.

- Xe đỗ track: 2 (median0.566m/s,368 điểm hỗ trợ)
- Xe chạy track: 7 (median13.055m/s,380 điểm hỗ trợ)
- Nhân chứng đang bất đồng (nếu có): ở mẫu frame0 chưa thấy bất đồng rõ; residual cam03 track2/7 là1.067/2.951px.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
