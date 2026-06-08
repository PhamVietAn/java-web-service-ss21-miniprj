### **TÀI LIỆU YÊU CẦU DỰ ÁN (MINI PROJECT SRS)** 

### **Tên dự án:** Nền tảng Y tế Số "MediCore API" 

### **Lĩnh vực:** Chăm sóc sức khỏe & Y tế 

### **Khách hàng:** Chuỗi phòng khám đa khoa Eco-Health 

#### **I. Tổng quan về dự án**

Khách hàng Eco-Health hiện đang lưu trữ hồ sơ bệnh nhân và lịch khám bệnh trên sổ sách và Excel. Họ cần một hệ thống Backend (Web Service) nguyên khối (Monolithic) tập trung để số hóa toàn bộ quy trình. Hệ thống này sẽ làm nền tảng (API) để đội ngũ Mobile App và Web App của họ tích hợp vào sau này.

Yêu cầu tối thượng của khách hàng là: Dữ liệu y tế phải bảo mật tuyệt đối, trải nghiệm người dùng liền mạch (không bắt đăng nhập liên tục), hệ thống chạy ổn định, có lưu vết lịch sử lỗi để bảo trì, và mã nguồn phải đạt tiêu chuẩn chất lượng cao

#### **II. Yêu cầu nghiệp vụ từ khách hàng (Business Requirements)**

Lưu ý cho đội ngũ phát triển (Sinh viên): Khách hàng chỉ đưa ra "mong muốn". Các bạn tự phân tích để thiết kế các cấu trúc dữ liệu sử dụng Stream API thay vì sử dụng mảng truyền thống, các trường thông tin (fields) và các API endpoints cho phù hợp

1. ##### **Quản lý Hồ sơ & Danh mục (Catalog Management)**

   * Hệ thống cần quản lý thông tin của các đối tượng cốt lõi: Bác sĩ, Bệnh nhân, và Danh mục Thuốc (Medicine)  
   * Đội ngũ quản trị phải có khả năng Thêm, Sửa, Xóa và Xem danh sách các đối tượng này một cách dễ dàng

   

2. ##### **Nghiệp vụ Đặt lịch & Khám bệnh (Core Business)**

   * Bệnh nhân cần có khả năng "Đặt lịch khám" với một Bác sĩ cụ thể vào một khung giờ nhất định  
   * Bác sĩ có thể xem danh sách bệnh nhân đã đặt lịch với mình trong ngày  
   * Sau khi khám, Bác sĩ có thể tạo ra một "Đơn thuốc" (Prescription) kê cho bệnh nhân, lấy từ danh mục thuốc có sẵn trong hệ thống

   

3. ##### **Phân quyền, Bảo mật & Trải nghiệm Đăng nhập (Security & Session Experience)** 

   * Khách hàng cực kỳ nhấn mạnh về quyền riêng tư và trải nghiệm liền mạch:   
     * **ADMIN (Quản trị viên):** Có toàn quyền quản lý hệ thống (Thêm/Sửa/Xóa tài khoản, Bác sĩ, Thuốc). Có thể ép buộc một tài khoản bất kỳ phải đăng xuất khỏi hệ thống ngay lập tức nếu phát hiện rủi ro bảo mật (Thu hồi quyền truy cập)  
     * **DOCTOR (Bác sĩ):** Chỉ được phép xem lịch khám của cá nhân mình và tạo Đơn thuốc cho bệnh nhân. Tuyệt đối không được can thiệp vào lịch khám của bác sĩ khác  
     * **PATIENT (Bệnh nhân):** Chỉ được phép xem hồ sơ y tế, lịch sử đơn thuốc của chính mình và thực hiện đặt lịch khám mới. Ứng dụng của bệnh nhân phải duy trì được trạng thái đăng nhập lâu dài để họ không phải nhập lại mật khẩu mỗi lần mở app để xem lịch khám  
     * **Khách vãng lai (Chưa đăng nhập)** không thể xem bất kỳ dữ liệu y tế nào

#### **III. Rằng buộc kỹ thuật & Tiêu chuẩn mã nguồn (Technical Constraints)**

Hệ thống Backend phải được xây dựng trên nền tảng Java Spring Boot nguyên khối và tuân thủ các tiêu chuẩn sau: 

* **Kiến trúc Giao tiếp (RESTful API):** Mọi giao tiếp với hệ thống phải tuân thủ nghiêm ngặt chuẩn RESTful. Định dạng trao đổi dữ liệu thống nhất là JSON. Bắt buộc sử dụng đúng các HTTP Methods và trả về chuẩn xác các HTTP Status Codes  
* **Cơ chế Xác thực Nâng cao (Advanced Token-Based Security):** Triển khai hệ thống bảo mật theo cơ chế JSON Web Token (JWT) đa tầng, đáp ứng đầy đủ các tiêu chí:  
  *  Phân tách Token (Access Token & Refresh Token):   
    * Cấu hình Access Token có vòng đời ngắn (ví dụ: 15 \- 30 phút) để bảo vệ các API nghiệp vụ cốt lõi, giảm thiểu rủi ro khi bị lộ token  
    * Cấu hình Refresh Token có vòng đời dài (ví dụ: 7 \- 30 ngày) lưu trữ tại client để tự động xin cấp lại Access Token mới khi Access Token cũ hết hạn, đảm bảo trải nghiệm không bị gián đoạn  
  * **Thu hồi Token (Revoke Token):** Cấu hình cơ chế vô hiệu hóa token (Revocation). Khi người dùng thực hiện "Đăng xuất" hoặc khi Admin khóa tài khoản, Refresh Token và Access Token tương ứng phải bị đưa vào danh sách đen (Blacklist) hoặc bị đánh dấu vô hiệu hóa trong cơ sở dữ liệu để chặn mọi truy cập trái phép tiếp theo  
  * **Phân quyền cấp độ hàm:** Áp dụng @PreAuthorize để kiểm soát chặt chẽ quyền truy cập dựa trên vai trò (Roles) trong Token  
    * Kiểm soát Luồng lỗi (Exception Handling): Sử dụng AOP để bắt ngoại lệ tập trung, trả về cấu trúc lỗi chuẩn. Đặc biệt lưu ý xử lý mượt mà các mã lỗi liên quan đến bảo mật (như TokenExpiredException trả về 401 Unauthorized để client biết đường dùng Refresh Token cấp lại)  
    * Giám sát Hệ thống (Logging): Yêu cầu lưu vết (Log) chi tiết bằng SLF4J (INFO cho các hoạt động cấp/thu hồi token thành công, ERROR cho các ngoại lệ hệ thống)  
    * Đảm bảo Chất lượng (Testing): Bắt buộc viết Unit Test cho các tầng Service/Controller và dùng Jacoco để xuất báo cáo độ bao phủ mã

#### **IV. Sản phẩm bàn giao (Deliverables)**

1. Source code hoàn chỉnh kiến trúc Monolithic đẩy lên hệ thống quản lý mã nguồn (Git)  
2. Bản xuất Collection của Postman chứa đầy đủ các API được sắp xếp theo thư mục, đặc biệt yêu cầu phải có kịch bản (Flow) kiểm thử bảo mật hoàn chỉnh:  
   * Login thành công (Trả về Access Token & Refresh Token)  
   * Gọi API lấy dữ liệu bằng Access Token  
   * Gửi Refresh Token để lấy Access Token mới  
   * Gọi API Revoke Token (Logout)  
   * Dùng token đã bị thu hồi để gọi API (Kỳ vọng trả về lỗi 401\)  
3. Báo cáo Jacoco minh chứng tỷ lệ Unit Test  
4. Buổi thuyết trình nhóm (Demo bảo vệ) mô phỏng lại luồng làm việc và trực tiếp trình diễn cơ chế cấp mới/thu hồi Token trên Postman