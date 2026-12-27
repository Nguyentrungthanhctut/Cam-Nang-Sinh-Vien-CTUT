# 🎓 CẨM NANG SINH VIÊN CTUT (CTUT Student Handbook)

> Ứng dụng web tiện ích toàn diện (PWA - Progressive Web App) hỗ trợ tra cứu hệ sinh thái cổng thông tin, thông tin tuyển sinh 22 ngành đào tạo, khung giờ tiết học mới nhất (QĐ 839/QĐ-ĐHKTCN), quản lý bảng điểm nhiều năm học & học kỳ, dự báo điểm thi cuối kỳ, ước tính học phí tín chỉ và kiểm tra điều kiện xét học bổng khuyến khích học tập dành cho sinh viên **Trường Đại học Kỹ thuật - Công nghệ Cần Thơ (CTUT)**.

![CTUT](https://img.shields.io/badge/University-CTUT-0056b3?style=for-the-badge)
![Author](https://img.shields.io/badge/Author-NGUYEN%20TRUNG%20THANH%20(Thanhdev%20Hub)-ff9900?style=for-the-badge)
![Schedule](https://img.shields.io/badge/L%E1%BB%8Bch%20h%E1%BB%8Dc-Q%C4%90%20839%2FQ%C4%90--%C4%90HKTCN-0284c7?style=for-the-badge)
![Regulation](https://img.shields.io/badge/Quy%20ch%E1%BA%BF-Q%C4%90%20591%2FQ%C4%90--%C4%90HKTCN-10b981?style=for-the-badge)
![PWA](https://img.shields.io/badge/PWA-Offline%20Ready-6366f1?style=for-the-badge)

---

## ✨ Tính Năng Nổi Bật

### 1. 🧭 Cổng Truy Cập Nhanh Hệ Sinh Thái CTUT
- Tập hợp liên kết trực tiếp tới 6 hệ thống quan trọng của nhà trường ngay tại trang chủ:
  - **Trang chủ CTUT** (`ctuet.edu.vn`) – Thông báo & tin tức chung.
  - **Cổng Tuyển sinh** (`tuyensinh.ctuet.edu.vn`) – Thông tin tuyển sinh & xét tuyển.
  - **Cổng QLSinhVien** (`sinhvien.ctuet.edu.vn`) – Đăng ký học phần & xem điểm.
  - **E-Learning CTUT** (`elearning.ctuet.edu.vn`) – Hệ thống học trực tuyến LMS.
  - **Thư viện số** (`thuvienso.ctuet.edu.vn`) – Giáo trình & tài liệu tham khảo.
  - **Fanpage CTUT** (`facebook.com/share/1NnMmkyiqx/`) – Cập nhật hoạt động Đoàn – Hội & Phòng CTSV.

### 2. 🎓 Thông Tin Tuyển Sinh & Tra Cứu 22 Ngành Đào Tạo
- Tổng hợp đầy đủ **22 ngành đào tạo** với tổng chỉ tiêu **1.760 sinh viên**, bao gồm: **Mã ngành**, **Khối ngành** (`III`, `IV`, `V`, `VII`), **Tên ngành / Chuyên ngành**, **Chỉ tiêu** và **Tổ hợp xét tuyển**.
- Tích hợp thanh **tìm kiếm tức thì** theo tên ngành, mã ngành hoặc tổ hợp môn (`A00`, `A01`, `D01`...) và **bộ lọc theo khối ngành** mượt mà trên cả máy tính lẫn điện thoại.

### 3. ⏰ Tra Cứu Khung Giờ Tiết Học (HK2 Năm Học 2026 - 2027)
- Cập nhật chính xác phân bố thời gian dạy học trong ngày theo **Quyết định số 839/QĐ-ĐHKTCN ngày 30/7/2026**, áp dụng từ **Học kỳ 2 năm học 2026 - 2027**:
  - **Buổi Sáng:** Tiết 1 - 2 (`7h00 - 8h40`), Tiết 1 - 3 (`7h00 - 9h30`), Tiết 2 - 3 (`7h50 - 9h30`), Tiết 3 - 4 (`8h55 - 10h35`), Tiết 3 - 5 (`8h55 - 11h25`), Tiết 4 - 5 (`9h45 - 11h25`).
  - **Buổi Chiều:** Tiết 6 - 7 (`13h20 - 15h00`), Tiết 6 - 8 (`13h20 - 15h50`), Tiết 7 - 8 (`14h10 - 15h50`), Tiết 8 - 9 (`15h15 - 16h55`), Tiết 8 - 10 (`15h15 - 17h45`), Tiết 9 - 10 (`16h05 - 17h45`).
  - **Buổi Tối:** Tiết 11 - 13 (`18h20 - 20h50`).
  - *Lưu ý:* Những buổi thực hành, thực tập được dạy học liên tục, giải lao tại chỗ.

### 4. 🧮 Quản Lý Bảng Điểm, Tính GPA & Xuất Excel
- Tự do thêm, sửa, xóa môn học, tín chỉ và điểm số; dữ liệu được lưu trữ cục bộ an toàn bằng `localStorage`.
- Tự động tính **GPA hệ 4**, **GPA hệ 10**, **tổng tín chỉ** và **xếp loại học lực**.
- Tự động quy đổi điểm hệ 10 sang **điểm chữ** (`A`, `B+`, `B`, `C+`, `C`, `D+`, `D`, `F`) và **điểm hệ 4** chuẩn CTUT.
- Hỗ trợ **Xuất Excel (`.xlsx`)** nhanh chóng bằng thư viện SheetJS.

### 5. 💰 Ước Tính Học Phí Dự Kiến CTUT
- Tính toán học phí dự kiến linh hoạt theo **số tín chỉ đăng ký** và **đơn giá / 1 tín chỉ (VNĐ)**.

### 6. 🏆 Kiểm Tra Điều Kiện Xét Học Bổng (QĐ 591/QĐ-ĐHKTCN)
- Đối chiếu nhanh điều kiện xét học bổng khuyến khích học tập dựa trên **GPA học kỳ (hệ 4)** và **Điểm rèn luyện (ĐRL)**.
- Hiển thị trực quan kết quả đủ điều kiện loại **Xuất sắc**, **Giỏi**, **Khá** hoặc chưa đạt điều kiện.

### 7. 📊 Bảng Quy Đổi Thang Điểm Chuẩn CTUT & Trải Nghiệm Mượt Mà
- Bảng tra cứu trực quan giữa thang điểm 10, điểm chữ, điểm quy đổi hệ 4 và xếp loại học phần.
- **Màn hình chờ (Loading Screen)** có thanh tiến trình chạy mượt mà khi mới truy cập web.
- Tối ưu hiệu năng cho cả máy tính và điện thoại (Responsive), chuyển tab mượt mà và hỗ trợ chế độ **Sáng / Tối (Dark Mode)**.

---

## 🏫 Thông Tin Liên Hệ Nhà Trường

- **Trường Đại học Kỹ thuật - Công nghệ Cần Thơ**
- **Địa chỉ:** 256 Nguyễn Văn Cừ - P. Cái Khế - TP Cần Thơ
- **Email:** `pdt@ctuet.edu.vn`
- **Phòng Đào tạo:** `02923. 898 167`
- **Trung tâm Ngoại Ngữ:** `02923. 890 698`
- **TT Đào tạo, Bồi dưỡng & CGCN:** `02923. 890 060`

---

## 🛠️ Công Nghệ Sử Dụng

- **HTML5** – Cấu trúc giao diện một trang (Single-Page Tab Navigation).
- **Tailwind CSS (CDN)** – Thiết kế giao diện hiện đại, hỗ trợ Dark Mode, chuẩn nhận diện màu sắc CTUT, tương thích mọi thiết bị (Responsive Desktop & Mobile).
- **JavaScript (Vanilla ES6+)** – Xử lý tìm kiếm/lọc ngành tuyển sinh, tính toán điểm số/GPA, ước tính học phí, đối chiếu học bổng và lưu trữ dữ liệu cục bộ (`localStorage`).
- **SheetJS (`xlsx`)** – Hỗ trợ xuất bảng điểm ra file Excel (`.xlsx`).
- **Font Awesome 6 & Google Fonts (Inter)** – Hệ thống biểu tượng và phông chữ trực quan.

---

## 📂 Cấu Trúc Thư Mục

```text
cam-nang-sinh-vien-ctut/
├── index.html      # Mã nguồn chính của ứng dụng web (HTML, CSS, JS)
├── logoctut.png    # Logo Trường ĐH Kỹ thuật - Công nghệ Cần Thơ
├── logo.jpg        # Logo Thanhdev Hub
└── README.md       # Tài liệu giới thiệu dự án
