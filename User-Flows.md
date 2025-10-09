# 🔄 User Flows

---

## 🧭 User Flow 1 — MVP-2: Quản lý lớp học (Tạo lớp và tham gia bằng mã)

### 🎯 Mục tiêu
Tính năng này cho phép **giảng viên** tạo lớp học và **sinh viên** tham gia lớp bằng mã, đồng thời hỗ trợ xem thông tin chi tiết của các lớp đã có.  
Mục tiêu chính là **liên kết sinh viên và giảng viên trong cùng lớp học**, đảm bảo quy trình nộp và duyệt đơn nghỉ hoạt động chính xác.

---

### 🗺️ Sơ đồ (Flow Diagram)
<img width="798" height="560" alt="image" src="https://github.com/user-attachments/assets/7063dec2-ee04-49f1-a6bd-e6fe10a41ece" />

---

### 👣 Các bước tương tác

#### 👨‍🏫 Giảng viên

1. **Đăng nhập và truy cập trang chủ:**  
   Giảng viên vào hệ thống → chọn **“Lớp của tôi”** để xem danh sách lớp hiện có.

2. **Kiểm tra lớp học:**  
   - Nếu đã có lớp mong muốn → chọn lớp cụ thể để xem chi tiết (danh sách sinh viên, thông tin lớp).  
   - Nếu chưa có lớp → chuyển sang bước 3.

3. **Tạo lớp học mới:**  
   - Chọn **“Tạo lớp học”**.  
   - Nhập thông tin: *tên lớp, mã môn học, học kỳ*.  
   - Nhấn **“Tạo”** để xác nhận.

4. **Xác nhận tạo lớp:**  
   - Hệ thống tạo lớp mới, sinh **mã lớp** và **mật khẩu lớp (nếu có)**.  
   - Hiển thị thông báo *“Tạo lớp thành công”* cùng mã lớp.

5. **Chuyển đến giao diện lớp mới:**  
   - Sau khi tạo thành công, hệ thống tự động điều hướng đến giao diện lớp vừa tạo.  
   - Giảng viên có thể xem chi tiết lớp hoặc thêm sinh viên.

---

#### 👩‍🎓 Sinh viên

1. **Đăng nhập và truy cập trang chủ:**  
   Sinh viên vào hệ thống → chọn **“Lớp của tôi”** để xem danh sách các lớp đã tham gia.

2. **Kiểm tra lớp học:**  
   - Nếu đã có lớp → nhấn vào lớp để xem chi tiết.  
   - Nếu muốn tham gia lớp mới → chuyển sang bước 3.

3. **Tham gia lớp học:**  
   - Chọn **“Tham gia lớp học”**.  
   - Nhập *mã lớp* và *mật khẩu lớp (nếu có)* → nhấn **“Tham gia”**.

4. **Xác thực mã lớp:**  
   - Nếu sai mật khẩu → hiển thị *“Sai mật khẩu.”*  
   - Nếu hợp lệ → thêm sinh viên vào lớp.

5. **Hiển thị kết quả:**  
   - Hiển thị thông báo *“Tham gia lớp học thành công.”*  
   - Tự động chuyển đến giao diện lớp vừa tham gia để xem chi tiết.

---

## 🧭 User Flow 2 — MVP-3: Sinh viên gửi đơn xin nghỉ (Leave Request Submission)

### 🎯 Mục tiêu
Tính năng này cho phép sinh viên **gửi đơn xin nghỉ học trực tuyến**, chọn lớp và ngày nghỉ, nhập lý do và đính kèm minh chứng (ảnh hoặc PDF).  
Mục tiêu là **chuẩn hóa quy trình xin nghỉ**, giúp hệ thống tự động ghi nhận dữ liệu và **giảng viên dễ dàng duyệt đơn**.

---

### 🗺️ Sơ đồ (Flow Diagram)
<img width="532" height="611" alt="image" src="https://github.com/user-attachments/assets/40775ead-338a-475a-98bd-9da9b737df2f" />

---

### 👣 Các bước tương tác

1. **Truy cập trang chủ sinh viên:**  
   Sau khi đăng nhập, sinh viên chọn menu **“Xin nghỉ học.”**

2. **Chọn lớp học cần xin nghỉ:**  
   - Hệ thống hiển thị danh sách lớp mà sinh viên đang tham gia.  
   - Sinh viên chọn đúng lớp cần gửi đơn.

3. **Chọn ngày hoặc buổi nghỉ:**  
   - Chọn ngày học cụ thể hoặc buổi học muốn xin nghỉ.

4. **Nhập lý do nghỉ:**  
   - Điền nội dung ngắn gọn, ví dụ: *“Bị ốm”*, *“Có việc gia đình”*, *“Tham gia hoạt động ngoại khóa”*.

5. **Tải lên file minh chứng (nếu có):**  
   - Chọn tệp hình ảnh hoặc file PDF (*giấy khám bệnh, thư mời, ...*).  
   - Nếu định dạng sai hoặc dung lượng vượt giới hạn → hiển thị lỗi và yêu cầu tải lại.

6. **Gửi đơn:**  
   - Sau khi hoàn tất thông tin, bấm **“Gửi đơn”**.

7. **Hệ thống xác minh:**  
   - Kiểm tra tính hợp lệ của lớp và ngày học.  
   - Nếu không tồn tại → hiển thị *“Lớp/ngày không tồn tại.”*  
   - Nếu hợp lệ → lưu đơn vào hệ thống với trạng thái ban đầu **Pending (Chờ duyệt).**

8. **Hiển thị kết quả:**  
   - Hiển thị thông báo *“Đơn đã gửi thành công.”*  
   - Hệ thống tự động chuyển sinh viên đến trang **“Lịch sử đơn nghỉ”** để theo dõi trạng thái.

---

[⬅ Quay lại Trang chủ (Home)](Home)