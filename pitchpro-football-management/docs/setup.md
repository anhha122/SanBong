# Hướng dẫn cài đặt và chạy PitchPro

## 1. Cài đặt mới trên Windows

Yêu cầu Python 3.10 trở lên, pip và Internet để cài thư viện lần đầu. Mở PowerShell tại thư mục gốc `pitchpro-football-management`.

**Cách nhanh:** nhấp đúp `start-windows.bat`. Script tạo môi trường ảo tại `backend/.venv`, cài thư viện, chạy migration, tạo dữ liệu demo và mở trình duyệt. Chỉ dùng cho môi trường demo.

**Cách thủ công** (môi trường ảo tại thư mục gốc):

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
cd backend
..\.venv\Scripts\python.exe manage.py migrate
..\.venv\Scripts\python.exe manage.py seed_demo
..\.venv\Scripts\python.exe manage.py check
..\.venv\Scripts\python.exe manage.py runserver
```

Truy cập http://127.0.0.1:8000/. Nếu dùng Linux/macOS, tạo môi trường bằng `python3 -m venv .venv`, kích hoạt `source .venv/bin/activate`, cài `pip install -r requirements.txt`, chuyển sang `backend` và chạy các lệnh `python manage.py ...` tương ứng.

## 2. Tài khoản demo

| Vai trò | Username | Mật khẩu |
| --- | --- | --- |
| Khách hàng | khachhang | PitchPro@2026 |
| Nhân viên | nhanvien | PitchPro@2026 |
| Quản lý | quanly | PitchPro@2026 |

Tất cả đăng nhập tại `/`. Tài khoản quản lý là superuser demo; không dùng các tài khoản này trên website công khai.

## 3. Cấu hình AI (tùy chọn)

Cài đặt biến môi trường trong cùng cửa sổ PowerShell trước khi chạy `manage.py runserver`. Chọn một provider:

**Gemini**

```powershell
$env:QT02_AI_PROVIDER = 'gemini'
$env:GEMINI_API_KEY = Read-Host 'Nhap Gemini API key'
$env:GEMINI_MODEL = 'gemini-3.1-flash-lite'
```

**OpenAI**

```powershell
$env:QT02_AI_PROVIDER = 'openai'
$env:OPENAI_API_KEY = Read-Host 'Nhap OpenAI API key'
$env:OPENAI_MODEL = 'gpt-4.1-mini'
```

**Ollama** (cần cài đặt, chạy Ollama và tải mô hình tương ứng trước):

```powershell
$env:QT02_AI_PROVIDER = 'ollama'
$env:OLLAMA_BASE_URL = 'http://127.0.0.1:11434'
$env:OLLAMA_MODEL = 'qwen3:1.7b'
```

Mã nguồn đọc trực tiếp biến môi trường; không tự nạp `.env`. Không lưu key vào Git. Các tên model là cấu hình mặc định có trong source gốc, không phải cam kết về khả năng truy cập từ tài khoản của bạn. Kiểm tra kết nối Gemini bằng `python manage.py check_qt02_gemini --smoke` nếu muốn gọi API thật (có thể phát sinh phí).

Đăng nhập nhân viên, mở đối soát cuối ngày, nhập quỹ và sao kê, phát hiện ngoại lệ; chức năng AI xuất hiện ở hồ sơ ngoại lệ. Chỉ dùng chứng từ giả lập hoặc đã loại bỏ thông tin nhạy cảm.

## 4. Dữ liệu và kiểm thử

Bản GitHub không chứa `backend/db.sqlite3` gốc. Migration tạo schema và `seed_demo` tạo dữ liệu mẫu theo ngày hiện tại. Không chạy `makemigrations` nếu không thay đổi model.

Nếu cần dùng lại các hóa đơn và kỳ đối soát cũ, lấy file `PitchPro/backend/db.sqlite3` từ ZIP ban đầu và lưu ở `backend/db.sqlite3` trong bản chạy local. Sao lưu database đang dùng trước khi thay thế. Không chạy `seed_demo` khi chỉ muốn giữ nguyên dữ liệu cũ. Không commit database, chứng từ hoặc khóa riêng.

Từ `backend/`, với môi trường ảo đã kích hoạt:

```bash
python manage.py check
python manage.py test
```

Xem thêm [kịch bản kiểm thử](reconciliation-test-scenarios.md) và [ghi chú dọn repository](repository-cleanup.md).
