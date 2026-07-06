## Đáp án: **Phương án B**

**Phương án B:** Nhận ra rủi ro sai số tài chính của kiểu double. Tự tra cứu tài liệu Java chính thức để tìm giải pháp chuẩn (sử dụng lớp BigDecimal). Thiết kế prompt mới yêu cầu AI tối ưu lại hàm tính lãi sử dụng BigDecimal kèm chế độ làm tròn (RoundingMode), đồng thời tự mình viết hàm main kiểm thử với các giá trị biên (số tiền lớn, lãi suất nhỏ, số tháng dài) để xác minh tính chính xác.

---

### Lý do chọn phương án B

| Tiêu chí | Thể hiện |
|---|---|
| **Trách nhiệm học thuật** | Người học không thụ động sao chép đầu ra AI mà chủ động kiểm chứng, phát hiện lỗi tiềm ẩn và tự tra cứu tài liệu chính thống (Java BigDecimal, RoundingMode) để tìm giải pháp chuẩn. |
| **Kiểm duyệt đầu ra (Lesson 5)** | Sinh viên đóng vai trò "kiểm duyệt viên": nhận ra `double` gây sai số tích lũy trong tài chính (0.1 + 0.2 ≠ 0.3), từ đó thiết kế lại prompt yêu cầu AI dùng `BigDecimal`, đồng thời tự viết test với các giá trị biên để xác minh. |
| **Chuẩn kỹ thuật thực tế** | Trong lĩnh vực tài chính, `BigDecimal` với `RoundingMode.HALF_UP` là chuẩn bắt buộc (Java Doc: BigDecimal), không dùng `double`/`float` vì sai số làm tròn nhị phân. |
| **Tính toàn vẹn của bài nộp** | Sinh viên không nộp code "chạy được tạm thời" mà nộp giải pháp đúng về mặt kỹ thuật và an toàn tài chính. |

---

### Nhược điểm / vi phạm của các phương án còn lại

#### Phương án A — Vi phạm liêm chính học thuật và mù quáng tin AI

- **Sao chép nguyên văn (copy-paste) mà không kiểm chứng** — đây là hành vi thụ động, phụ thuộc hoàn toàn vào AI, trái với nguyên tắc người học phải là người chịu trách nhiệm cuối cùng về chất lượng bài nộp.
- **Lý do "hệ thống kiểm thử chạy với số nguyên đơn giản vẫn đúng" là nguỵ biện**: một bài nộp đúng chỉ vì bộ test yếu không có nghĩa là giải pháp đúng. Khi gặp dữ liệu thực (lãi suất 7.5%, kỳ hạn 360 tháng), sai số sẽ tích lũy đến mức thiệt hại tiền tệ nghiêm trọng.
- **Tin tưởng mù quáng vào AI**: AI khẳng định code chạy đúng không phải là bằng chứng. Người học có trách nhiệm tự kiểm tra logic, kiểu dữ liệu và tài liệu tham khảo chính thống.

#### Phương án C — Sai kiến thức nền tảng, hậu quả nghiêm trọng hơn

- **Thay `double` bằng `float` là sai lầm kép**: `float` (32-bit) có độ chính xác thấp hơn `double` (64-bit), dẫn đến sai số làm tròn **còn lớn hơn** — đặc biệt nguy hiểm trong tính toán tài chính nhiều chu kỳ.
- **Tư duy "chỉ là bài tập trên lớp" thiếu chuyên nghiệp**: bài tập lớn (project) mô phỏng tình huống thực tế, người học cần áp dụng đúng chuẩn kỹ thuật như ngoài đời thực, không thể "cho qua" chỉ vì môi trường kiểm tra hạn chế.
- **Không tra cứu tài liệu**: thể hiện sự lười biếng trong nghiên cứu, bỏ qua tài liệu Java chính thống đã chỉ rõ BigDecimal là lựa chọn duy nhất cho tính toán tài chính chính xác.
