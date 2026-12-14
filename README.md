<div align="center">

# ⚽ PITCHPRO

### HỆ THỐNG QUẢN LÝ SÂN BÓNG VÀ ĐỐI SOÁT DOANH THU TÍCH HỢP AI

*Giải pháp số hóa quy trình đặt sân, vận hành, thanh toán và đối soát doanh thu cuối ngày.*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![AI](https://img.shields.io/badge/AI_Integration-7C3AED?style=for-the-badge)
![BPMN](https://img.shields.io/badge/BPMN-0F766E?style=for-the-badge)

[📂 Mã nguồn](pitchpro-football-management/) · [📖 English README](pitchpro-football-management/README.md) · [🚀 Hướng dẫn cài đặt](pitchpro-football-management/docs/setup.md)

</div>

---

## 📌 Giới thiệu dự án

**PitchPro** là ứng dụng web được phát triển trong khuôn khổ đồ án Quản trị quy trình nghiệp vụ (MIS3047), nhằm hỗ trợ quản lý hoạt động kinh doanh sân bóng từ đặt sân đến chốt doanh thu cuối ngày.

Dự án kết hợp **phân tích nghiệp vụ, thiết kế cơ sở dữ liệu, phát triển phần mềm, tích hợp trí tuệ nhân tạo và kiểm thử hệ thống**, chuyển đổi quy trình nghiệp vụ thành các chức năng thực tế.

| 02 quy trình nghiệp vụ | 03 vai trò người dùng | 03 tùy chọn nhà cung cấp AI |
| :---: | :---: | :---: |
| Vận hành & Đối soát | Khách hàng · Nhân viên · Quản lý | Gemini · OpenAI · Ollama |

## 🎯 Bài toán và giải pháp

| Bài toán thực tế | Giải pháp của PitchPro |
| --- | --- |
| Khó theo dõi lịch đặt sân | Quản lý tập trung lịch đặt và trạng thái sân |
| Quản lý thanh toán và dịch vụ rời rạc | Liên kết đơn đặt sân, hóa đơn, thanh toán và kho |
| Đối soát doanh thu thủ công | So sánh giao dịch, phát hiện chênh lệch |
| Tốn thời gian tìm nguyên nhân sai lệch | AI hỗ trợ phân tích chứng từ và đề xuất bước kiểm tra |
| Khó kiểm soát trách nhiệm | Phân quyền và quy trình phê duyệt rõ ràng |

## ✨ Chức năng nổi bật

| Phân hệ | Chức năng |
| --- | --- |
| 👤 Khách hàng | Đăng ký, đăng nhập, tìm sân trống, đặt sân và xem lịch sử |
| ⚽ QT01 – Vận hành sân bóng | Đặt sân, check-in/out, quản lý hủy sân, hóa đơn, tiền cọc, dịch vụ và thanh toán |
| 📊 QT02 – Đối soát doanh thu | Kiểm đếm tiền mặt, nhập sao kê, đối chiếu giao dịch, xử lý chênh lệch, phê duyệt và xuất CSV |
| 🤖 Trợ lý AI | Đọc nội dung chứng từ, gợi ý nguyên nhân sai lệch và hướng xác minh |
| 🔐 Phân quyền | Kiểm soát quyền truy cập của khách hàng, nhân viên và quản lý |

## 🔄 Quy trình nghiệp vụ

### QT01 – Quản lý và vận hành sân bóng

```mermaid
flowchart LR
    A[Đặt sân] --> B[Check-in]
    B --> C[Sử dụng dịch vụ]
    C --> D[Check-out và lập hóa đơn]
    D --> E[Thanh toán]
    E --> F[Ghi nhận giao dịch]
```

### QT02 – Đối soát doanh thu cuối ngày

```mermaid
flowchart TD
    A[Mở phiên đối soát] --> B[Kiểm đếm và đối chiếu giao dịch]
    B --> C{Có chênh lệch?}
    C -->|Có| D[Kiểm tra chứng từ]
    D -. Hỗ trợ .-> E[AI gợi ý nguyên nhân]
    E --> F[Nhân viên xem xét và giải trình]
    D --> F
    C -->|Không| G[Trình báo cáo]
    F --> G
    G --> H{Quản lý phê duyệt?}
    H -->|Có| I[Chốt phiên và xuất báo cáo]
    H -->|Trả lại| B
```

Các sơ đồ trên tóm lược luồng nghiệp vụ. Xem thêm [tài liệu BPMN và ánh xạ mã nguồn](pitchpro-football-management/docs/bpmn-to-code.md).

## 🤖 Điểm nổi bật: Tích hợp trí tuệ nhân tạo

AI được tích hợp vào quy trình QT02 để hỗ trợ nhân viên phân tích các trường hợp doanh thu chênh lệch.

```mermaid
flowchart LR
    A[Chứng từ PDF văn bản / TXT / CSV] --> B[Trích xuất nội dung]
    B --> C[AI phân tích ngữ cảnh]
    C --> D[Gợi ý nguyên nhân và bước xác minh]
    D --> E[Con người kiểm tra]
```

- Hỗ trợ cấu hình Gemini API, OpenAI API hoặc Ollama; sử dụng một nhà cung cấp tại một thời điểm.
- Phân tích nội dung chứng từ và ngữ cảnh giao dịch, trả về đề xuất có cấu trúc.
- AI chỉ hỗ trợ ra quyết định, không tự sửa dữ liệu tài chính hoặc phê duyệt báo cáo.

[Xem module AI](pitchpro-football-management/backend/process_2/ai_service.py) · [Tài liệu tích hợp AI](pitchpro-football-management/docs/ai-reconciliation.md)

## 🛠️ Công nghệ sử dụng

| Thành phần | Công nghệ |
| --- | --- |
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, Django, Django ORM, JSON API |
| Database | SQLite, Django Migrations |
| Artificial Intelligence | Gemini API, OpenAI API, Ollama |
| Phân tích nghiệp vụ | BPMN, Business Rules, mô hình dữ liệu |
| Kiểm thử | Django automated tests, kịch bản kiểm thử nghiệp vụ |
| Quản lý mã nguồn | Git, GitHub |

## 📂 Cấu trúc dự án

```text
SanBong/
├── README.md                       # Giới thiệu tiếng Việt
└── pitchpro-football-management/
    ├── assets/                     # CSS, JavaScript
    ├── backend/
    │   ├── config/                 # Cấu hình Django
    │   ├── operations/             # Mô hình dữ liệu và nghiệp vụ chung
    │   ├── process_1/              # Đặt sân và vận hành
    │   ├── process_2/              # Đối soát doanh thu và AI
    │   └── shared/                 # API helpers và serializers
    ├── docs/                       # Tài liệu nghiệp vụ và kỹ thuật
    ├── auth.html
    ├── customer.html
    ├── index.html
    ├── start-windows.bat
    └── README.md                   # Tài liệu tiếng Anh
```

## 💼 Năng lực chuyên môn thể hiện qua dự án

| Lĩnh vực | Kỹ năng |
| --- | --- |
| Business Analysis | Phân tích yêu cầu, mô hình hóa BPMN, quy tắc nghiệp vụ, phân quyền |
| Software Development | Phát triển backend Django, frontend JavaScript, xây dựng API và xử lý dữ liệu |
| Database Design | Thiết kế mô hình dữ liệu quan hệ, quản lý dữ liệu giao dịch |
| AI Application | Tích hợp AI API, xử lý chứng từ, phản hồi có cấu trúc |
| Software Testing | Kiểm thử chức năng, phân quyền, quy trình nghiệp vụ và giả lập phản hồi AI |

## 🚀 Hướng dẫn trải nghiệm

Yêu cầu: Python 3.10+ và kết nối Internet để cài đặt thư viện.

```powershell
git clone https://github.com/anhha122/SanBong.git
cd SanBong/pitchpro-football-management
.\start-windows.bat
```

Truy cập: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

| Vai trò | Tên đăng nhập | Mật khẩu demo |
| --- | --- | --- |
| Khách hàng | `khachhang` | `PitchPro@2026` |
| Nhân viên | `nhanvien` | `PitchPro@2026` |
| Quản lý | `quanly` | `PitchPro@2026` |

Tài khoản chỉ dùng để chạy demo trên máy cá nhân. AI yêu cầu cấu hình nhà cung cấp phù hợp. Xem [hướng dẫn cài đặt chi tiết](pitchpro-football-management/docs/setup.md).

## 📚 Tài liệu tham khảo dự án

- [Tổng quan hệ thống](pitchpro-football-management/docs/system-overview.md)
- [Xác thực và phân quyền](pitchpro-football-management/docs/authentication-and-roles.md)
- [Kịch bản kiểm thử đối soát](pitchpro-football-management/docs/reconciliation-test-scenarios.md)
- [Tài liệu tiếng Anh](pitchpro-football-management/README.md)

---

<div align="center">

### 👨‍💻 GitHub Portfolio | PitchPro

**Phân tích nghiệp vụ · Phát triển phần mềm · Ứng dụng AI · Kiểm thử**

[GitHub – anhha122](https://github.com/anhha122)

</div>
