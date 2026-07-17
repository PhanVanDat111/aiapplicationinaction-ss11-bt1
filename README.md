# BÀI 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

## 1. Đáp án lựa chọn
**Đáp án: Phương án B**

---

## 2. Phân tích lý do chọn Phương án B

Phương án B là tối ưu nhất vì tuân thủ đầy đủ cấu trúc **5 thành phần của Prompt** chuyên nghiệp:

- **Vai trò (Role):** `"Đóng vai Senior Java Developer"` → AI được định hướng viết code theo chuẩn mực của một lập trình viên kinh nghiệm, không viết code "học sinh" thiếu validation.
- **Mục tiêu (Task):** `"Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng"` → Nhiệm vụ được xác định rõ ràng, tập trung, không bị lạc đề.
- **Ngữ cảnh (Context):** `"Hệ thống E-commerce, cần validate trước khi gửi API thanh toán"` → Giúp AI hiểu đây là môi trường production, phải xử lý nghiêm túc các trường hợp ngoại lệ bảo mật.
- **Ràng buộc (Constraints):** Cụ thể và rõ ràng: `"Java 17, thuật toán Luhn, ném IllegalArgumentException nếu thẻ rỗng hoặc chứa chữ cái"` → AI không được phép tự ý chọn ngôn ngữ, framework hoặc bỏ qua validation.
- **Định dạng (Format):** `"Chỉ trả về mã nguồn Java trong một code block, không giải thích"` → Kết quả có thể dùng trực tiếp, tiết kiệm thời gian xử lý sau.

---

## 3. Phân tích lỗ hổng của 2 phương án bị loại trừ

### Phương án A — Rủi ro thiếu ràng buộc và hallucination
- Prompt `"Code ngắn gọn thôi nhé"` mâu thuẫn với yêu cầu thực tế: Code thanh toán cần kiểm tra kỹ lưỡng, bỏ qua phần kiểm tra để "ngắn gọn" là cực kỳ nguy hiểm.
- Không có ràng buộc phiên bản Java → AI có thể viết code Java 8 không dùng được các tính năng mới của Java 17 như Records, Text Blocks, switch expression.
- Không chỉ định hành vi khi đầu vào lỗi (null, chuỗi rỗng, chứa chữ cái) → AI tự phán đoán, có thể throw NPE thay vì `IllegalArgumentException`, gây lỗi khó debug về sau.
- Thiếu ngữ cảnh "E-commerce + API payment" → AI có thể viết code chỉ trả về `true/false` mà không throw exception, không phù hợp để integrate vào REST API.

### Phương án C — Rủi ro lệch ngữ cảnh (Scope Creep) và overload
- Prompt yêu cầu cùng lúc quá nhiều thứ không liên quan: validate thẻ + tạo database SQL + hướng dẫn cài JDBC. Đây là anti-pattern khi làm việc với AI vì sẽ khiến AI phân tán, không tập trung vào nhiệm vụ cốt lõi.
- Rủi ro **Hallucination**: Khi được yêu cầu "hướng dẫn cài đặt database", AI có thể bịa ra các câu lệnh SQL hoặc cấu hình JDBC sai không tồn tại.
- Kết quả sẽ là một đống code khổng lồ pha trộn nhiều mối quan tâm (concerns) không liên quan, vi phạm nguyên tắc Single Responsibility, khó tích hợp vào dự án thực tế.
