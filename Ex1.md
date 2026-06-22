# BÀI 1: PHÂN TÍCH & LỰA CHỌN (THỰC HÀNH THIẾT KẾ PROMPT TỐI ƯU HÓA MÃ NGUỒN)
## Họ và tên: Vũ Đình Kiên
## Môn học: AI Application | Lesson 4

---

### 1. Đáp án lựa chọn
**Phương án B:** "Hãy đóng vai trò là một Java Senior Developer. Nhiệm vụ của bạn là tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm). Ràng buộc: Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11. Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

---

### 2. Phân tích chi tiết tính tối ưu của phương án B (5 thành phần cốt lõi)

Phương án B là prompt tối ưu nhất vì cấu trúc áp dụng chuẩn chỉnh **5 thành phần cốt lõi**, giúp định hướng AI giải quyết bài toán kỹ thuật một cách chính xác mà không làm sai lệch nghiệp vụ:

* **Role (Vai trò):** *"Hãy đóng vai trò là một Java Senior Developer."*
  * *Tác dụng:* Kích hoạt vùng tri thức cao cấp của AI về tư duy thiết kế phần mềm, Clean Code và các mẫu tối ưu hóa mã nguồn tốt nhất (như việc triệt tiêu hiện tượng Arrow Anti-pattern - code thụt lề dạng mũi tên).
* **Goal (Mục tiêu):** *"Nhiệm vụ của bạn là tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)."*
  * *Tác dụng:* Xác định rõ mục tiêu cần đạt được và chỉ định chính xác giải pháp kỹ thuật mong muốn là sử dụng **Guard Clauses (Return sớm)** để làm phẳng code, thay vì áp dụng các kỹ thuật mơ hồ khác.
* **Context (Ngữ cảnh):** Cung cấp mã nguồn thô của `DiscountService` bị lồng `if-else` sâu (3 tầng lồng nhau) cùng bối cảnh xử lý chiết khấu hóa đơn dựa trên loại khách hàng, số tiền và ngày lễ.
* **Constraint (Ràng buộc):** *"Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11."*
  * *Tác dụng:* Tạo "hành lang an toàn" ngăn AI tự ý sửa đổi tham số, kiểu dữ liệu hoặc làm thay đổi kết quả tính toán chiết khấu thực tế, đảm bảo code mới tương thích hoàn toàn với hệ thống cũ.
* **Format (Định dạng):** *"Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."*
  * *Tác dụng:* Ép AI xuất ra mã nguồn sạch sẽ, có cấu trúc trong block markdown giúp lập trình viên dễ dàng sao chép và đọc hiểu.

---

### 3. Phân tích lý do loại trừ các phương án còn lại

* **Phương án A (Chưa tốt - Quá mơ hồ và thiếu thông tin):**
  * *Nhược điểm:* Câu lệnh *"để nó đẹp hơn"* mang tính định tính và chủ quan. AI không thể hiểu tiêu chuẩn "đẹp" của lập trình viên là gì (Có người thích viết ngắn, có người thích dùng toán tử ba ngôi, có người thích tách hàm). Do thiếu Role, Constraint và chỉ định kỹ thuật cụ thể, AI có xu hướng viết lại một cách tùy tiện, dễ làm mất các điều kiện logic hoặc làm hỏng mã nguồn ban đầu.
* **Phương án C (Chưa tốt - Áp dụng sai công cụ kỹ thuật):**
  * *Nhược điểm:* Yêu cầu *"sử dụng cấu trúc Java Stream API"* cho bài toán này là hoàn toàn sai lệch về mặt tư duy kỹ thuật. Java Stream API được sinh ra để xử lý duyệt, lọc và thao tác trên một tập hợp dữ liệu (Collection/Array/List). Trong khi đó, hàm `calculateAverage` chỉ nhận vào các biến đơn lẻ (`String`, `double`, `boolean`) để rẽ nhánh. Việc cố tình "mớm mồi" ép AI dùng Stream API sẽ khiến AI bị ảo giác, cố tình bọc các biến này vào một List giả lập để chạy Stream, làm code trở nên cực kỳ rườm rà, tối nghĩa, suy giảm hiệu năng và vi phạm nghiêm trọng nguyên lý Clean Code.
