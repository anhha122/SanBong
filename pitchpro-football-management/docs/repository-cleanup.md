# Repository cleanup / Ghi chú đóng gói

- Đổi tên thư mục gốc thành `pitchpro-football-management` và script khởi động thành `start-windows.bat`.
- Giữ nguyên các đường dẫn HTML, assets, module Django, API, migration, mã nguồn và file requirements.
- Tập trung tài liệu nghiệp vụ, thiết lập và kiểm thử trong `docs/`; giữ ghi chú các phiên bản cũ ở `docs/archive/`.
- Loại `backend/db.sqlite3` khỏi gói GitHub để không đăng dữ liệu, tài khoản và lịch sử giao dịch trong database gốc. File gốc vẫn nằm trong ZIP ban đầu của người dùng. Có thể tạo mới bằng migrate và seed_demo.
- Mở rộng `.gitignore` để ngăn commit cơ sở dữ liệu, môi trường ảo, file cấu hình bí mật, chứng từ và cache.
- Không thêm giấy phép hoặc thông tin tác giả chưa được xác nhận.

## Validation

Đã kiểm tra đối chiếu byte của các file Python, JavaScript, CSS, HTML, requirements và script Windows với source gốc; kiểm tra cú pháp Python bằng AST, cú pháp JS bằng Node.js, và tính toàn vẹn của ZIP. Không phát hiện lỗi cú pháp trong các kiểm tra này. Không chạy Django runtime/test suite do môi trường kiểm tra không có Django và không cài được dependency; không gọi API AI thật. Cần chạy `manage.py check` và `manage.py test` trên máy có đủ dependencies.

Mật khẩu demo và khóa Django fallback có sẵn trong source gốc vẫn được giữ để bảo toàn hành vi demo. Không sử dụng cấu hình này cho triển khai công khai. Việc rà soát chuỗi khóa phổ biến không thay thế kiểm toán bảo mật đầy đủ.
