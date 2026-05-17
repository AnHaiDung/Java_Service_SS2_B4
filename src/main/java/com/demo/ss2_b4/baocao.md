Phần 1 - Phân tích Ưu/Nhược điểm & Đề xuất Kiến trúc
1. Phân tích Ưu và Nhược điểm
   - Giao thức SOAP (Simple Object Access Protocol)
     + Ưu điểm: Bảo mật cực kỳ nghiêm ngặt nhờ tiêu chuẩn WS-Security tích hợp sâu ở cấp độ thông điệp. Hỗ trợ giao dịch phân tán tốt, bảo toàn tính nhất quán của dữ liệu tài chính qua cơ chế ACID. Có file WSDL định nghĩa dữ liệu chặt chẽ như một bản hợp đồng, tránh tối đa sai sót cấu trúc.
     + Nhược điểm: Hiệu suất thấp do định dạng dữ liệu XML cồng kềnh, tốn băng thông và ép CPU phải xử lý bóc tách thẻ dày đặc. Độ phức tạp cao, khó phát triển nhanh và khó tích hợp linh hoạt với các thiết bị di động hiện đại.
   - Kiến trúc REST (Representational State Transfer)
     + Ưu điểm: Hiệu suất rất cao nhờ định dạng JSON siêu gọn nhẹ, tiết kiệm tài nguyên mạng và pin cho thiết bị di động. Kiến trúc không lưu trạng thái (Stateless) giúp hệ thống cực kỳ dễ mở rộng. Dễ phát triển, bảo trì và triển khai nhanh tính năng mới.
     + Nhược điểm: Không hỗ trợ sẵn các tiêu chuẩn giao dịch phức tạp (ACID) như SOAP ở cấp độ giao thức. Bảo mật phụ thuộc lớn vào đường truyền (HTTPS) và tầng ứng dụng (Token-based) chứ không mã hóa trực tiếp vào gói tin như SOAP.

2. Đề xuất giải pháp
   - Hệ thống Legacy Core Banking: Sử dụng SOAP.
   - Hệ thống Microservices mới: Sử dụng REST.

3. Giải thích lý do lựa chọn
   - Về Hiệu suất: Microservices phục vụ ứng dụng di động/web cần phản hồi nhanh và chịu tải lớn, định dạng JSON của REST là lựa chọn tối ưu. Trong khi đó, hệ thống Legacy Core xử lý ngầm, không đòi hỏi tốc độ tức thì của giao diện mà cần sự chính xác, cấu trúc XML của SOAP dù chậm nhưng đáp ứng tốt. 
   - Về Bảo mật & Giao dịch: Các giao dịch cốt lõi của ngân hàng cần tính toàn vẹn tuyệt đối (chuyển tiền không được mất mát). SOAP có WS-Security và cơ chế kiểm soát giao dịch phân tán mạnh mẽ giúp đảm bảo an toàn tối đa. Với Microservices hướng người dùng, bảo mật dạng Token (JWT/OAuth2) của REST là vừa đủ, gọn nhẹ và linh hoạt. 
   - Về Khả năng phát triển & Tích hợp: Các ứng dụng Web/Mobile cần thay đổi tính năng liên tục để cạnh tranh, tính đơn giản của REST giúp lập trình viên viết code nhanh, dễ tích hợp. Hệ thống Legacy cần sự ổn định bền vững, sự chặt chẽ của file WSDL trong SOAP giúp ngăn chặn mọi thay đổi tùy tiện làm hỏng hệ thống lõi.

Phần 2 - Báo cáo thực thi kiến trúc
1. Giải thích lý do cụ thể cho từng quyết định
   - Quyết định chọn SOAP cho Legacy: Nhằm giữ vững tính an toàn tuyệt đối cho dòng tiền và dữ liệu tài chính gốc. Hệ thống lõi của công ty đòi hỏi cơ chế giao dịch phân tán và mã hóa thông điệp cấp cao để tuân thủ các quy định quốc tế, điều mà REST không hỗ trợ tốt bằng SOAP. 
   - Quyết định chọn REST cho Microservices: Nhằm giải quyết bài toán mở rộng quy mô (Scalability) khi lượng người dùng ứng dụng tăng đột biến. Tính chất Stateless của REST cho phép công ty nhân bản thêm hàng trăm máy chủ Microservices chạy song song một cách dễ dàng, đồng thời tiết kiệm tối đa băng thông mạng cho khách hàng dùng 3G/4G.

2. Khuyến nghị rõ ràng cho công ty
   - Không đập đi xây lại hệ thống Core: Giữ nguyên giao thức SOAP cho hệ thống cũ để tránh rủi ro bảo mật và chi phí chuyển đổi khổng lồ. Việc cố ép hệ thống ngân hàng cốt lõi chạy theo REST sẽ tạo ra lỗ hổng lớn về kiểm soát giao dịch. 
   - Chuẩn hóa REST JSON cho mọi service mới: Bắt buộc toàn bộ các đội ngũ phát triển ứng dụng di động, giao diện web chỉ được sử dụng REST API với định dạng dữ liệu duy nhất là JSON để tăng tốc độ bàn giao tính năng cho người dùng. 
   - Triển khai tầng trung gian (API Gateway): Xây dựng một Layer kết nối ở giữa làm nhiệm vụ chuyển đổi định dạng: nhận yêu cầu dạng REST JSON từ ứng dụng di động, dịch sang SOAP XML để giao tiếp với Core cũ, sau đó dịch ngược lại trả về cho khách hàng.

3. Tổng hợp khái niệm cốt lõi (Glossary - Lesson 02)
   - SOAP (Simple Object Access Protocol): Giao thức truyền tải thông điệp nghiêm ngặt, dựa hoàn toàn trên định dạng dữ liệu XML, có thể hoạt động trên nhiều giao thức mạng khác nhau (HTTP, SMTP, FTP...). 
   - WSDL (Web Services Description Language): File XML đóng vai trò như một văn bản hợp đồng kỹ thuật, định nghĩa rõ ràng cấu trúc dữ liệu, các hàm và cách thức kết nối của một SOAP Web Service. 
   - WS-Security: Tiêu chuẩn bảo mật nâng cao dành riêng cho SOAP, cho phép ký số và mã hóa trực tiếp thông tin bảo mật vào bên trong phần nội dung của thông điệp XML. 
   - REST (Representational State Transfer): Kiểu kiến trúc thiết kế hệ thống tận dụng trực tiếp các phương thức sẵn có của giao thức HTTP (GET, POST, PUT, DELETE) để thực hiện thao tác trên tài nguyên dữ liệu. 
   - JSON (JavaScript Object Notation): Định dạng trao đổi dữ liệu dạng văn bản siêu ngắn gọn, dễ đọc, cấu trúc tối giản dạng cặp Key: Value, là định dạng chính được sử dụng phổ biến trong kiến trúc REST. 
   - Stateless: Tính chất không lưu trạng thái của kiến trúc REST. Mỗi yêu cầu từ client gửi lên server phải độc lập và chứa đầy đủ mọi thông tin cần thiết để xử lý, server không lưu giữ bất kỳ dữ liệu ngữ cảnh nào của các yêu cầu trước đó.