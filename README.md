# 🎓 CẨM NANG SINH VIÊN CTUT (CTUT Student Handbook)

> Ứng dụng web tiện ích toàn diện (PWA - Progressive Web App) hỗ trợ tra cứu hệ sinh thái cổng thông tin, khung giờ tiết học, quản lý bảng điểm nhiều năm học & học kỳ, dự báo điểm thi cuối kỳ, ước tính học phí tín chỉ và kiểm tra điều kiện xét học bổng khuyến khích học tập dành cho sinh viên **Trường Đại học Kỹ thuật - Công nghệ Cần Thơ (CTUT)**.

![CTUT](https://img.shields.io/badge/University-CTUT-0056b3?style=for-the-badge)
![Author](https://img.shields.io/badge/Author-NGUYEN%20TRUNG%20THANH%20(Thanhdev%20Hub)-ff9900?style=for-the-badge)
![Regulation](https://img.shields.io/badge/Quy%20ch%E1%BA%BF-Q%C4%90%20591%2FQ%C4%90--%C4%90HKTCN-10b981?style=for-the-badge)
![PWA](https://img.shields.io/badge/PWA-Offline%20Ready-0284c7?style=for-the-badge)

---

## ✨ Tính Năng Nổi Bật

### 1. 🧭 Cổng Truy Cập Nhanh Hệ Sinh Thái CTUT
- Tập hợp liên kết trực tiếp tới các hệ thống quan trọng của nhà trường ngay tại trang chủ:
  - **Cổng QLSinhVien** (`sinhvien.ctuet.edu.vn`) – Đăng ký học phần & xem điểm.
  - **E-Learning CTUT** (`elearning.ctuet.edu.vn`) – Hệ thống học trực tuyến LMS.
  - **Trang chủ CTUT** (`ctuet.edu.vn`) – Thông báo & tin tức chung.
  - **Thư viện số** (`thuvienso.ctuet.edu.vn`) – Giáo trình & tài liệu tham khảo.
  - **Phòng Đào tạo** (`daotao.ctuet.edu.vn`) – Kế hoạch & quy chế đào tạo.
  - **Fanpage CTUT** – Cập nhật hoạt động Đoàn – Hội & Phòng CTSV.

### 2. ⏰ Tra Cứu Khung Giờ Tiết Học & Đồng Hồ Thời Gian Thực
- Hiển thị chi tiết khung giờ bắt đầu, kết thúc và thời gian nghỉ giải lao của **13 tiết học** (Sáng – Chiều – Tối) theo chuẩn CTUT (nghỉ giữa giờ 15 phút sau Tiết 3 và Tiết 8).
- Tích hợp **đồng hồ thời gian thực (Realtime Clock)** tự động nhận diện tiết học hoặc giờ giải lao đang diễn ra.

### 3. 🧮 Quản Lý Bảng Điểm Đa Kỳ/Năm Học, GPA & Dự Báo Thông Minh
- **Quản lý đa năm học & học kỳ:** Tự do tạo mới, đổi tên, xóa năm học và học kỳ; tự động tính toán **GPA Học kỳ**, **GPA Cả năm học** và **GPA Tích lũy toàn khóa** (hệ 4).
- **Tính điểm & chỉnh sửa trực tiếp:** Tự do tùy chỉnh tỷ lệ trọng số **Giữa kỳ / Cuối kỳ** (tổng 100%), nhập **số tín chỉ** bất kỳ, lưu trữ cục bộ (`localStorage`) và chỉnh sửa trực tiếp điểm số các môn đã lưu.
- **Quy đổi chuẩn CTUT:** Tự động quy đổi điểm hệ 10 sang **điểm chữ** (`A+`, `A`, `B+`, `B`, `C+`, `C`, `D+`, `D`, `F`), **điểm hệ 4** và xếp loại đạt/không đạt.
- **Dự báo điểm cuối kỳ cần đạt:** Chỉ cần nhập điểm Giữa kỳ và chọn mục tiêu (`A+`, `A`, `B+`, `B`, `C+`, `C`, `D`), hệ thống tự động tính số điểm thi Cuối kỳ tối thiểu cần đạt kèm lời khuyên.
- **Xuất / Nhập & Đồng bộ đa thiết bị:**
  - **Xuất Excel (`.xlsx`)** bằng thư viện SheetJS.
  - **Xuất / Nhập JSON (`.json`)** để sao lưu và khôi phục dữ liệu.
  - **Đồng bộ qua Mã QR / Đường dẫn:** Mã hóa dữ liệu bảng điểm trực tiếp vào URL & tạo mã QR giúp chuyển dữ liệu sang thiết bị khác mà không cần tạo tài khoản.

### 4. 💰 Ước Tính Học Phí Dự Kiến CTUT
- Tính toán học phí dự kiến dựa trên số tín chỉ **Lý thuyết**, **Thực hành / Thí nghiệm** và **Học lại / Cải thiện**.
- Hỗ trợ đơn giá tham chiếu theo khối ngành (**Kỹ thuật - Công nghệ**, **Kinh tế - Quản lý**) hoặc cho phép tự tùy chỉnh đơn giá mới nhất (tự động lưu trên thiết bị).
- Tích hợp tính toán các mức **miễn giảm học phí** đối tượng chính sách (`0%`, `50%`, `70%`, `100%`).

### 5. 🏆 Kiểm Tra Điều Kiện Xét Học Bổng (QĐ 591/QĐ-ĐHKTCN)
- Đối chiếu tự động các tiêu chuẩn theo **Quyết định số 591/QĐ-ĐHKTCN**:
  - GPA học kỳ (hệ 4) & Điểm rèn luyện (ĐRL).
  - Số tín chỉ đăng ký hợp lệ (khung `0 – 20` tín chỉ), loại học kỳ (học kỳ chính, học kỳ cuối khóa, học kỳ phụ).
  - Điều kiện thi lần đầu (không có môn dưới `1.5` hệ 4 / `5.0` hệ 10), không vi phạm kỷ luật và diện ưu tiên (GĐCS, hộ nghèo, cận nghèo, khó khăn đột xuất).
- Hỗ trợ **đồng bộ nhanh GPA** từ bảng điểm học kỳ sang công cụ xét học bổng chỉ với 1 lần nhấn; hiển thị rõ mức xếp loại (**Xuất sắc**, **Giỏi**, **Khá**) và định mức giá trị học bổng tương ứng.

### 6. 📊 Bảng Quy Đổi Thang Điểm Chuẩn CTUT & Giao Diện Hiện Đại
- Bảng tra cứu trực quan giữa thang điểm 10, điểm chữ, xếp loại học phần và điểm quy đổi hệ số 4.
- Hỗ trợ chuyển đổi chế độ **Sáng / Tối (Dark Mode)**, giao diện tương thích mọi thiết bị (Responsive) và hỗ trợ cài đặt như ứng dụng độc lập (**PWA Offline Ready**).

---

## 🛠️ Công Nghệ Sử Dụng

- **HTML5** – Cấu trúc giao diện một trang (Single-Page Tab Navigation).
- **Tailwind CSS (CDN)** – Thiết kế giao diện hiện đại, hỗ trợ Dark Mode, chuẩn nhận diện màu sắc CTUT, tương thích mọi thiết bị (Responsive Desktop & Mobile).
- **JavaScript (Vanilla ES6+)** – Xử lý tính toán điểm số, quản lý đa học kỳ/năm học, dự báo mục tiêu, ước tính học phí, đối chiếu quy chế học bổng và lưu trữ dữ liệu cục bộ (`localStorage`).
- **SheetJS (`xlsx`) & QRCode.js** – Hỗ trợ xuất bảng điểm ra file Excel (`.xlsx`) và tạo mã QR đồng bộ dữ liệu.
- **PWA (Dynamic Web Manifest & Inline Service Worker)** – Cho phép cài đặt ứng dụng lên thiết bị và sử dụng ngoại tuyến (Offline).
- **Font Awesome 6 & Google Fonts (Inter)** – Hệ thống biểu tượng và phông chữ trực quan.

---

## 📂 Cấu Trúc Thư Mục

```text
cam-nang-sinh-vien-ctut/
├── index.html      # Mã nguồn chính của ứng dụng web (HTML, CSS, JS, PWA)
├── logoctut.png    # Logo Trường ĐH Kỹ thuật - Công nghệ Cần Thơ
├── logo.jpg        # Logo Thanhdev Hub
└── README.md       # Tài liệu giới thiệu dự án
