<p align="center">
  <a href="https://github.com/ntrang06/MMRA-Ung-Dung-Ho-Tro-Nhac-Nho-Uong-thuoc" rel="noopener">
    <img width="360" src="app/src/main/res/drawable/care_illustration.png" alt="MMRA Project Illustration">
  </a>
</p>

<h3 align="center">MMRA – Medication Management and Reminder Assistant</h3>

<div align="center">

  [![Status](https://img.shields.io/badge/status-active-success.svg)](https://github.com/ntrang06/MMRA-Ung-Dung-Ho-Tro-Nhac-Nho-Uong-thuoc)
  [![MMRA CI](https://github.com/ntrang06/MMRA-Ung-Dung-Ho-Tro-Nhac-Nho-Uong-thuoc/actions/workflows/ci.yml/badge.svg)](https://github.com/ntrang06/MMRA-Ung-Dung-Ho-Tro-Nhac-Nho-Uong-thuoc/actions/workflows/ci.yml)
  [![GitHub Issues](https://img.shields.io/github/issues/ntrang06/MMRA-Ung-Dung-Ho-Tro-Nhac-Nho-Uong-thuoc.svg)](https://github.com/ntrang06/MMRA-Ung-Dung-Ho-Tro-Nhac-Nho-Uong-thuoc/issues)
  [![GitHub Pull Requests](https://img.shields.io/github/issues-pr/ntrang06/MMRA-Ung-Dung-Ho-Tro-Nhac-Nho-Uong-thuoc.svg)](https://github.com/ntrang06/MMRA-Ung-Dung-Ho-Tro-Nhac-Nho-Uong-thuoc/pulls)
  [![Platform](https://img.shields.io/badge/platform-Android%20%7C%20FastAPI%20%7C%20React-0f5b51.svg)](#built_using)

</div>

---

<p align="center">
 ỨNG DỤNG HỖ TRỢ NHẮC NHỞ UỐNG THUỐC - MMRA 
 ĐỒ ÁN THỰC TẾ CÔNG NGHỆ PHẦN MỀM
  <strong>Đồ án môn học: Lập trình Thiết bị Di động – Nhóm J</strong>
</p>

---

## 1. Giới thiệu

**MMRA (Medication Management and Reminder Assistant)** là hệ thống hỗ trợ người dùng quản lý thuốc cá nhân, thiết lập lịch uống thuốc, nhận thông báo nhắc nhở và theo dõi lịch sử sử dụng thuốc.

Ứng dụng hướng đến người lớn tuổi, người có nhu cầu uống thuốc thường xuyên và người thân hỗ trợ chăm sóc.

Dự án được phát triển và hoàn thiện dựa trên mã nguồn ứng dụng MMRA, phục vụ môn **Đồ án thực tế Công nghệ phần mềm**.

Hệ thống gồm ứng dụng Android, Web Admin, Backend API và cơ sở dữ liệu.

## 2. Chức năng chính

### 2.1. Ứng dụng Android

- Đăng nhập bằng Email/Mật khẩu và Google.
- Quản lý thông tin tài khoản cá nhân.
- Thêm, xem, sửa và xóa thuốc.
- Tạo và quản lý lịch uống thuốc.
- Nhắc nhở uống thuốc bằng thông báo.
- Xác nhận đã uống, nhắc lại hoặc bỏ qua liều.
- Theo dõi lịch sử uống thuốc.
- Quét và tra cứu thuốc bằng hình ảnh (OCR).
- Liên kết người thân bằng mã lời mời.
- Điều chỉnh cỡ chữ và hỗ trợ hướng dẫn bằng giọng nói.

### 2.2. Web Admin

- Đăng nhập tài khoản quản trị.
- Quản lý danh mục thuốc dùng chung.
- Thêm, chỉnh sửa và ẩn thông tin thuốc.
- Kiểm tra quyền truy cập và nhật ký hoạt động quản trị.

### 2.3. Backend API

- Xử lý yêu cầu từ ứng dụng Android và Web Admin.
- Xác thực và phân quyền người dùng.
- Quản lý thông tin thuốc, lịch uống và liều thuốc.
- Tra cứu dữ liệu thuốc.
- Xử lý các chức năng liên kết gia đình.
- Kết nối cơ sở dữ liệu và lưu trữ thông tin.

## 3. Công nghệ sử dụng

| Thành phần         | Công nghệ                              |
| ------------------ | -------------------------------------- |
| Android            | Kotlin, Jetpack Compose, Material 3    |
| Web Admin          | React, TypeScript, Vite                |
| Backend            | Python, FastAPI                        |
| Cơ sở dữ liệu      | Cloud Firestore, PostgreSQL            |
| Xác thực           | Firebase Authentication                |
| Giao tiếp API      | REST API, Retrofit, OkHttp             |
| Nhận diện thuốc    | Google ML Kit OCR, CameraX             |
| Thông báo          | AlarmManager, Firebase Cloud Messaging |
| Công cụ            | Android Studio, VS Code, Git, Docker   |
| Triển khai Backend | Render                                 |

## 4. Cấu trúc dự án

```text
DO-AN-THUC-TE-CNPM/
├── app/                 # Ứng dụng Android
├── backend/             # Backend FastAPI
├── web_admin/           # Giao diện Web Admin
├── docs/                # Tài liệu và trang hỗ trợ
├── rules-tests/         # Kiểm thử Firestore Rules
├── .github/             # GitHub Actions
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## 5. Hướng dẫn cài đặt

### 5.1. Tải mã nguồn

```powershell
git clone https://github.com/ntrang06/DO-AN-THUC-TE-CNPM.git
cd DO-AN-THUC-TE-CNPM
```

### 5.2. Chạy Backend

Yêu cầu: Python 3.12+, Docker và cấu hình Firebase phù hợp.

```powershell
cd backend
Copy-Item .env.example .env
docker compose up -d
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Cập nhật cấu hình cần thiết trong `.env` trước khi chạy.

**Swagger API:** [http://localhost:8000/docs](http://localhost:8000/docs)

### 5.3. Chạy ứng dụng Android

Mở dự án bằng Android Studio và kết nối điện thoại Android.

Tại thư mục gốc của dự án, chạy:

```powershell
.\gradlew.bat :app:installDevDebug
```

Ứng dụng cần kết nối đến Backend và Firebase để thực hiện các chức năng có sử dụng dữ liệu trực tuyến.

### 5.4. Chạy Web Admin

Tại thư mục gốc của dự án:

```powershell
cd web_admin
Copy-Item .env.example .env
npm ci
npm run dev
```

Cấu hình các biến `VITE_FIREBASE_*` và `VITE_API_BASE_URL` trong file `.env` trước khi chạy.

## 6. Phân công công việc

| STT | Thành viên                       | Công việc phụ trách                                                                                                                                  | Tỷ lệ    |
| --- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- 
| 1   | **Bùi Ngọc Trang – Nhóm trưởng** | Phụ trách chính ứng dụng Android; tích hợp Backend, lịch uống, thông báo, Family; kiểm thử Mobile, sửa lỗi, triển khai hệ thống và tổng hợp báo cáo. 
| 2   | **Thái Thanh Trúc**              | Phụ trách Web Admin, Backend quản trị, xác thực và phân quyền; tích hợp Web với API, kiểm thử và xử lý lỗi các chức năng liên quan.                
| 3   | **Nguyễn Minh Thư**              | Frontend Android, luồng điều hướng và API CRUD thuốc; chạy thử một số chức năng, hỗ trợ tài liệu và chuẩn bị vấn đáp.               


Tỷ lệ trên là mức phân công và đánh giá đóng góp nội bộ của nhóm. Các thành viên phối hợp hoàn thiện tài liệu, báo cáo và chuẩn bị demo theo phạm vi công việc được giao.

## 7. Kiểm thử và kết quả

Ứng dụng Android đã được kiểm thử thủ công trên thiết bị thực tế với 32 trường hợp kiểm thử, bao gồm quản lý tài khoản, thuốc, lịch uống, thông báo, quét thuốc, trợ năng và độ ổn định.

**Kết quả chính:**

- Các chức năng quản lý thuốc, lịch uống và nhắc nhở hoạt động ổn định.
- Thông tin tài khoản và dữ liệu được duy trì sau khi đăng nhập lại.
- Chức năng quét thuốc hoạt động nhưng OCR đôi khi nhận diện chưa chính xác.
- Liên kết tài khoản gia đình bằng mã lời mời đã kiểm thử thành công.
- Ứng dụng xử lý mất kết nối Internet và thao tác liên tục mà không làm mất dữ liệu.

Các chức năng chưa hoàn thiện hoặc chưa kiểm thử đầy đủ được ghi nhận riêng trong báo cáo đồ án.

## 8. Hạn chế và hướng phát triển

- Cải thiện độ chính xác của OCR khi nhận diện thuốc.
- Hoàn thiện đăng nhập bằng OTP email và số điện thoại.
- Hoàn thiện theo dõi, phân quyền và gửi nhắc nhở trong Family.
- Kiểm thử đầy đủ chức năng Web Admin.
- Nâng cao khả năng sử dụng khi mất kết nối Internet.
- Mở rộng kiểm thử trên nhiều thiết bị Android.
- Hoàn tất quá trình phát hành ứng dụng lên Google Play.

## 9. Tài liệu tham khảo

- [Android Developers](https://developer.android.com/)
- [Kotlin](https://kotlinlang.org/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [Firebase](https://firebase.google.com/)
- [React](https://react.dev/)
- [Google ML Kit](https://developers.google.com/ml-kit)
- [openFDA](https://open.fda.gov/)

---

