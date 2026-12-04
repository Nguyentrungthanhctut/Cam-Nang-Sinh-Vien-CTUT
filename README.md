# 🎓 CẨM NANG SINH VIÊN CTUT (CTUT Student Handbook)

> Ứng dụng web tiện ích hỗ trợ tra cứu lịch học, tính điểm học phần & GPA theo tín chỉ, dự báo điểm thi cuối kỳ và kiểm tra điều kiện xét học bổng khuyến khích học tập dành cho sinh viên **Trường Đại học Kỹ thuật - Công nghệ Cần Thơ (CTUT)**.

![CTUT](https://img.shields.io/badge/University-CTUT-0056b3?style=for-the-badge)
![Author](https://img.shields.io/badge/Author-NGUYEN%20TRUNG%20THANH%20(Thanhdev%20Hub)-ff9900?style=for-the-badge)
![Regulation](https://img.shields.io/badge/Quy%20ch%E1%BA%BF-Q%C4%90%20591%2FQ%C4%90--%C4%90HKTCN-10b981?style=for-the-badge)

---

## ✨ Tính Năng Nổi Bật

### 1. ⏰ Tra Cứu Khung Giờ Tiết Học & Đồng Hồ Thời Gian Thực
* Hiển thị chi tiết khung giờ bắt đầu, kết thúc và thời gian nghỉ giải lao của **13 tiết học** (Sáng – Chiều – Tối) theo chuẩn CTUT.
* Tích hợp **đồng hồ thời gian thực (Realtime Clock)** tự động nhận diện tiết học hoặc giờ giải lao đang diễn ra.

### 2. 🧮 Tính Điểm Học Phần, GPA Tín Chỉ & Dự Báo Thông Minh
* **Tính điểm linh hoạt:** Tự do tùy chỉnh tỷ lệ trọng số **Giữa kỳ / Cuối kỳ** (tổng 100%) và nhập **số tín chỉ** bất kỳ cho từng học phần.
* **Quy đổi chuẩn CTUT:** Tự động quy đổi điểm hệ 10 sang **điểm chữ** (`A+`, `A`, `B+`, `B`, `C+`, `C`, `D+`, `D`, `F`), **điểm hệ 4** và xếp loại đạt/không đạt.
* **Dự báo điểm cuối kỳ cần đạt:** Chỉ cần nhập điểm Giữa kỳ và chọn mục tiêu (`A+`, `A`, `B+`, `B`, `C+`, `C`, `D`), hệ thống tự động tính số điểm thi Cuối kỳ tối thiểu cần đạt kèm lời khuyên.
* **Lưu trữ & Tính GPA học kỳ:** Lưu danh sách các môn học vào trình duyệt (`localStorage`), tự động tính **GPA Hệ 4 có trọng số tín chỉ** và đồng bộ trực tiếp sang công cụ xét học bổng.

### 3. 🏆 Kiểm Tra Điều Kiện Xét Học Bổng (QĐ 591/QĐ-ĐHKTCN)
* Đối chiếu tự động các tiêu chuẩn theo **Quyết định số 591/QĐ-ĐHKTCN**:
  * GPA học kỳ (hệ 4) & Điểm rèn luyện (ĐRL).
  * Tổng số tín chỉ đăng ký (tự do nhập số tín chỉ, kiểm tra ngưỡng tối thiểu 15 tín chỉ đối với học kỳ chính hoặc quy định học kỳ cuối khóa).
  * Điều kiện thi lần đầu (không có môn dưới `1.5` hệ 4 / `5.0` hệ 10), không vi phạm kỷ luật và đối tượng ưu tiên (GĐCS, hộ nghèo, cận nghèo, khó khăn đột xuất).
* Hiển thị rõ mức xếp loại học bổng (**Xuất sắc**, **Giỏi**, **Khá**) và định mức giá trị học bổng tương ứng.

### 4. 📊 Bảng Quy Đổi Thang Điểm Chuẩn CTUT
* Bảng tra cứu trực quan giữa thang điểm 10, điểm chữ, xếp loại học phần và điểm quy đổi hệ số 4.

---

## 🛠️ Công Nghệ Sử Dụng

* **HTML5** – Cấu trúc giao diện một trang (Single-Page Tab Navigation).
* **Tailwind CSS (CDN)** – Thiết kế giao diện hiện đại, chuẩn nhận diện màu sắc CTUT, tương thích mọi thiết bị (Responsive Desktop & Mobile).
* **JavaScript (Vanilla ES6+)** – Xử lý tính toán điểm số, dự báo mục tiêu, đối chiếu quy chế học bổng và lưu trữ dữ liệu cục bộ (`localStorage`).
* **Font Awesome 6 & Google Fonts (Inter)** – Hệ thống biểu tượng và phông chữ trực quan.

---

## 📂 Cấu Trúc Thư Mục

```text
cam-nang-sinh-vien-ctut/
├── index.html      # Mã nguồn chính của ứng dụng web
├── logoctut.png    # Logo Trường ĐH Kỹ thuật - Công nghệ Cần Thơ
├── logo.jpg        # Logo Thanhdev Hub
└── README.md       # Tài liệu giới thiệu dự án
