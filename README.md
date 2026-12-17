# HRPayroll

Hệ thống quản lý nhân sự cho khối văn phòng và sản xuất, từ quản lý hợp đồng, phân ca và chấm công đến duyệt nghỉ phép, tính lương và phát hành phiếu lương.

## Mã nguồn và hồ sơ kiểm thử

[Tải HRPayroll.zip](https://github.com/Nawertyz/QA-Portfolio/releases/download/v2026.12.17/HRPayroll.zip) · [Bản lưu ngày 17/12/2026](https://github.com/Nawertyz/QA-Portfolio/releases/tag/v2026.12.17) · [SHA256SUMS.txt](https://github.com/Nawertyz/QA-Portfolio/blob/v2026.12.17/SHA256SUMS.txt)

Bộ mã nguồn gồm 279 tệp và được lưu trong ZIP riêng tư tại QA-Portfolio. Cần quyền đọc kho đó để tải. Sau khi giải nén, mở thư mục HRPayroll. Xem `README.md` để cài đặt và `QA_PORTFOLIO.md` để đối chiếu kết quả.

## Chạy demo cục bộ

Dùng Node.js 22 trở lên. Chạy các lệnh sau từ thư mục đã giải nén.

```sh
npm ci
npm ci --prefix 04_FRONTEND_WEB
npm start
```

Mở http://localhost:8888 để dùng dữ liệu mẫu. Giữ riêng cơ sở dữ liệu thử nghiệm.

## Kết quả trên bản lưu

| Hạng mục | Kết quả |
|---|---|
| PostgreSQL 17, API và kiểm thử trình duyệt | 54/54 nhóm đạt |
| Kiểm tra hồi quy được chọn | 15/15 bài đạt |
| Chấm công đồng thời | 10 yêu cầu tạo đúng một bản ghi |
| Duyệt nghỉ phép đồng thời | Ba yêu cầu duyệt cho mỗi đơn chỉ trừ phép một lần trong năm lần thử |

Các kết quả phản ánh môi trường thử với dữ liệu demo. Cần xác minh riêng chính sách và dữ liệu trước khi áp dụng cho kỳ lương thực tế.
