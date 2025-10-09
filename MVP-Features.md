# 🧩 MVP Features

## 1️⃣ Giải thích chi tiết các tính năng MVP

### **MVP-1. Xác thực & phân vai (Auth + Roles)**
**🎯 Giải quyết vấn đề:** Bảo đảm đúng người–đúng quyền; tách luồng sinh viên/giảng viên (SV/GV).  
**👥 Người dùng làm gì:** Đăng ký/đăng nhập bằng email + mật khẩu.  
**⚙️ Hành vi hệ thống:** Sau khi login, hệ thống gán quyền (role) và điều hướng tới giao diện phù hợp; chặn truy cập trái quyền.

---

### **MVP-2. Quản lý lớp tối thiểu (Class + tham gia bằng mã)**
**🎯 Giải quyết vấn đề:** Liên kết đơn xin nghỉ với đúng lớp để GV lọc/duyệt chính xác.  
**👥 Người dùng làm gì:** GV tạo lớp → hệ thống sinh mã lớp, SV nhập mã để tham gia.  
**⚙️ Hành vi hệ thống:** Kiểm tra mã hợp lệ, thêm SV vào lớp, GV xem danh sách SV trong lớp.

---

### **MVP-3. SV nộp đơn nghỉ (Form + 1 tệp minh chứng)**
**🎯 Giải quyết vấn đề:** Chuẩn hóa quy trình xin nghỉ, đính kèm minh chứng.  
**👥 Người dùng làm gì:** SV chọn lớp → chọn ngày/buổi → nhập lý do → upload (ảnh/PDF) minh chứng.  
**⚙️ Hành vi hệ thống:** Validate (lớp hợp lệ, ngày hợp lệ, dung lượng/định dạng file); lưu trạng thái *Pending*; ghi thời gian tạo.

---

### **MVP-4. Bảng duyệt của GV (Approve/Deny + lọc)**
**🎯 Giải quyết vấn đề:** GV xử lý tập trung, thay thế email/Zalo rời rạc.  
**👥 Người dùng làm gì:** GV mở tab “Pending”, lọc theo lớp/tuần, bấm *Approve* hoặc *Deny* (Deny yêu cầu nêu lý do).  
**⚙️ Hành vi hệ thống:** Cập nhật trạng thái ngay; ghi log người duyệt + timestamp; hiển thị kết quả cho SV.

---

### **MVP-5. Trạng thái & lịch sử (SV)**
**🎯 Giải quyết vấn đề:** Minh bạch; giảm hỏi đáp riêng.  
**👥 Người dùng làm gì:** SV xem danh sách đơn yêu cầu của mình, trạng thái màu/nhãn rõ ràng; bấm vào để xem chi tiết và lý do từ chối.  
**⚙️ Hành vi hệ thống:** Truy vấn theo *student_id*, sắp xếp theo thời gian; hỗ trợ lọc khung thời gian.

---

### **MVP-6. Báo cáo chuyên cần (Export CSV)**
**🎯 Giải quyết vấn đề:** Đầu ra cụ thể giúp GV tổng hợp điểm chuyên cần nhanh.  
**👥 Người dùng làm gì:** GV chọn lớp/khoảng thời gian → tải CSV gồm SV, số buổi xin nghỉ, số buổi được duyệt/không duyệt.  
**⚙️ Hành vi hệ thống:** Truy vấn tổng hợp theo *class_id*; kết xuất CSV mở được bằng Excel.

---

## 2️⃣ Impact–Effort Matrix
<img width="827" height="445" alt="image" src="https://github.com/user-attachments/assets/15f835fa-7374-499d-9f86-4860d7e310ff" />

### 2.1 Ma trận chấm điểm (1–5)

| Tính năng | Impact | Effort |
|------------|:------:|:------:|
| MVP-1 Auth + Roles | 5 | 2 |
| MVP-2 Lớp + mã lớp | 5 | 2 |
| MVP-3 Form xin nghỉ | 5 | 3 |
| MVP-4 Duyệt/Từ chối | 5 | 3 |
| MVP-5 Trạng thái & lịch sử | 4 | 2 |
| MVP-6 Báo cáo CSV | 4 | 3 |

---

### 2.2 Vì sao các tính năng này critical cho First Release

**MVP-1 — Auth & Roles.**  
Là điều kiện tiên quyết để vận hành trong môi trường thật, bảo đảm xác thực danh tính và kiểm soát truy cập theo vai trò. Thiếu cơ chế này sẽ làm giảm an toàn hệ thống, ảnh hưởng đến tính toàn vẹn dữ liệu và trách nhiệm người dùng.

**MVP-2 — Quản lý lớp bằng mã.**  
Tạo cấu trúc dữ liệu chuẩn hóa liên kết yêu cầu nghỉ với đơn vị lớp/học phần. Đây là cơ sở để lọc, đối chiếu và tổng hợp theo lớp; nếu không, quy trình duyệt không thể tập trung và khó kiểm toán.

**MVP-3 — Biểu mẫu nộp đơn nghỉ.**  
Xác lập điểm vào dữ liệu nghiệp vụ theo chuẩn (lớp, buổi, lý do, minh chứng), giúp tiêu chuẩn hóa đầu vào, giảm sai sót và tạo nền tảng cho các bước xử lý tiếp theo (duyệt, báo cáo).

**MVP-4 — Bảng duyệt (Approve/Deny).**  
Thay thế kênh xử lý phân tán (email/tin nhắn) bằng cơ chế tác nghiệp tập trung, có nhật ký thao tác (người duyệt, thời điểm, lý do). Tính năng này trực tiếp nâng hiệu quả xử lý và khả năng truy vết.

**MVP-5 — Trạng thái & lịch sử cho sinh viên.**  
Bảo đảm minh bạch quy trình, giảm nhu cầu trao đổi ngoài hệ thống, tăng độ tin cậy và mức chấp nhận của người dùng. Đây là thành phần bắt buộc để đóng vòng phản hồi ở phía sinh viên.

**MVP-6 — Báo cáo chuyên cần (CSV).**  
Tạo đầu ra định lượng cho giảng viên và nhà trường (tổng hợp theo lớp/sinh viên, xuất CSV), phục vụ đánh giá chuyên cần và là bằng chứng giá trị rõ ràng khi nghiệm thu/báo cáo.

---

[⬅ Quay lại Trang chủ (Home)](Home)