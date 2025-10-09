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

## 🧭 User Flow 3 — MVP-4: Giảng viên duyệt đơn (Approve/Deny Requests)

### 🎯 Mục tiêu
Tính năng này cho phép **giảng viên xem, duyệt hoặc từ chối** các đơn xin nghỉ của sinh viên trong lớp mình phụ trách.  
Mục tiêu là **tự động hóa quy trình phê duyệt đơn**, giúp việc quản lý chuyên cần nhanh, minh bạch và lưu trữ thống nhất trong hệ thống.

---

### 🗺️ Sơ đồ (Flow Diagram)
<img width="814" height="705" alt="image" src="https://github.com/user-attachments/assets/bb543802-6d82-401a-84bd-812768884c4e" />


---

### 👣 Các bước tương tác

1. **Truy cập trang chủ:**  
   Giảng viên đăng nhập và vào **Trang chủ giảng viên**.

2. **Mở danh sách đơn:**  
   Chọn **“Danh sách đơn xin nghỉ”** để xem tất cả yêu cầu nghỉ học từ sinh viên trong các lớp mình dạy.

3. **Lọc danh sách (tuỳ chọn):**  
   - Giảng viên có thể lọc theo *lớp*, *tuần*, hoặc *ngày học*.  
   - → Hệ thống lọc và hiển thị kết quả tương ứng.

4. **Chọn đơn cần duyệt:**  
   Giảng viên chọn một đơn cụ thể để xem chi tiết.

5. **Xem thông tin chi tiết:**  
   Hệ thống hiển thị:
   - Tên sinh viên, lớp học  
   - Lý do xin nghỉ  
   - File minh chứng *(ảnh hoặc PDF)*

6. **Đưa ra quyết định:**  
   Giảng viên chọn một trong hai tùy chọn:
   - ✅ **Chấp nhận (Approve):** nếu lý do hợp lý  
   - ❌ **Từ chối (Deny):** nếu lý do không thỏa đáng hoặc minh chứng không hợp lệ

7. **Nếu từ chối:**  
   - Giảng viên nhập **lý do từ chối** vào ô nhập liệu, sau đó xác nhận.

8. **Cập nhật trạng thái:**  
   - Hệ thống cập nhật trạng thái đơn thành:
     - **Approved**  
     - **Denied**

9. **Hiển thị thông báo:**  
   Hệ thống hiển thị:  
   > “Duyệt thành công.”

10. **Cập nhật danh sách:**  
    Danh sách đơn xin nghỉ được làm mới, ẩn các đơn đã duyệt, chỉ còn hiển thị các đơn **đang chờ xử lý**.

---
## 🧾 User Flow 4 — MVP-6: Báo cáo chuyên cần (Export CSV)

### 🎯 Mục tiêu
Tính năng này cho phép **giảng viên xuất báo cáo chuyên cần** của từng lớp theo khoảng thời gian mong muốn.  
Mục tiêu là giúp **tổng hợp số buổi nghỉ, số đơn được duyệt hoặc bị từ chối**, và xuất ra **file CSV** để phục vụ việc chấm điểm hoặc lưu trữ.

---

### 🗺️ Sơ đồ (Flow Diagram)
<img width="879" height="590" alt="image" src="https://github.com/user-attachments/assets/369ccc2b-4b42-4bc4-b4cc-69958b684dfe" />

---

### 👣 Các bước tương tác

1. **Truy cập trang chủ:**  
   Giảng viên đăng nhập thành công và vào **Trang chủ giảng viên**.

2. **Chọn “Báo cáo chuyên cần”:**  
   Từ menu chính, chọn chức năng này để mở giao diện tạo báo cáo.

3. **Chọn lớp học:**  
   Giảng viên chọn **lớp cần xuất báo cáo** trong danh sách các lớp mình phụ trách.

4. **Chọn khoảng thời gian:**  
   Chọn **thời gian bắt đầu và kết thúc** *(ví dụ: 01/09 – 30/10)*.

5. **Xác nhận xuất báo cáo:**  
   Nhấn nút **“Xuất báo cáo”** để hệ thống bắt đầu xử lý.

6. **Kiểm tra dữ liệu:**  
   Hệ thống xác minh tính hợp lệ:
   - Nếu lớp **không tồn tại** → hiển thị lỗi *“Lớp không tồn tại.”*  
   - Nếu thời gian **không hợp lệ** → hiển thị lỗi *“Thời gian không hợp lệ.”*

7. **Tổng hợp dữ liệu:**  
   Nếu hợp lệ, hệ thống truy vấn dữ liệu đơn nghỉ trong khoảng thời gian đã chọn.  
   Tổng hợp số buổi **xin nghỉ / được duyệt / bị từ chối** cho từng sinh viên.

8. **Tạo file CSV:**  
   Sau khi tổng hợp, hệ thống tạo file CSV với cấu trúc ví dụ:

   | Student ID | Tên sinh viên | Số buổi xin nghỉ | Được duyệt | Bị từ chối |
   |-------------|---------------|------------------|-------------|------------|
   | 210301 | Nguyễn Văn A | 3 | 2 | 1 |
   | 210305 | Trần Thị B | 1 | 1 | 0 |

9. **Hiển thị nút “Tải xuống”:**  
   Sau khi tạo file CSV, hệ thống hiển thị nút tải file.

10. **Giảng viên tải file:**  
    Nhấn **“Tải xuống”** → file được lưu về máy.

11. **Ghi log xuất báo cáo:**  
    Hệ thống ghi lại thông tin lần xuất gồm:
    - Người xuất  
    - Lớp  
    - Khoảng thời gian  
    - Ngày giờ thao tác

---

[⬅ Quay lại Trang chủ (Home)](Home)