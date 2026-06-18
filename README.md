# BÀI 4: Liêm chính học thuật và Kiểm chứng đầu ra

## 1. Đáp án lựa chọn

Phương án đúng nhất là: B.

## 2. Lập luận lý do chọn phương án B

Phương án B thể hiện đúng trách nhiệm học thuật của người học vì sinh viên không sao chép nguyên văn kết quả AI mà biết kiểm chứng, phản biện và cải thiện đầu ra. AI có thể sinh code chạy được trong một số test đơn giản, nhưng điều đó không đồng nghĩa với việc code đúng về mặt kỹ thuật trong bài toán tài chính.

Trong Java, `double` và `float` là kiểu số thực dấu phẩy động nhị phân. Chúng không biểu diễn chính xác nhiều giá trị thập phân như 0.1, 0.2 hoặc các tỷ lệ lãi suất nhỏ. Với bài toán tính tiền lãi tiết kiệm lũy tiến, sai số có thể bị tích lũy qua nhiều tháng. Trong môi trường tài chính, sai số tiền tệ là rủi ro nghiêm trọng, không thể bỏ qua chỉ vì bài tập test với số nguyên đơn giản vẫn qua.

Phương án B đúng hơn vì sinh viên nhận ra rủi ro, tự tra cứu tài liệu Java chính thức và chọn `BigDecimal`, một lớp phù hợp hơn cho phép tính thập phân cần độ chính xác và chế độ làm tròn rõ ràng. Theo tài liệu Java, `BigDecimal` cho phép kiểm soát hành vi làm tròn, còn `RoundingMode` quy định cách xử lý khi phép tính cần loại bỏ phần lẻ.

Tài liệu tham khảo chính thức:

- Oracle Java `BigDecimal`: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/math/BigDecimal.html
- Oracle Java `RoundingMode`: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/math/RoundingMode.html

Ngoài ra, phương án B còn yêu cầu viết hàm `main` để kiểm thử với giá trị biên như số tiền lớn, lãi suất nhỏ và số tháng dài. Đây là hành vi quan trọng của người học khi làm việc với AI: AI là công cụ hỗ trợ, còn con người vẫn phải đóng vai trò kiểm duyệt viên cuối cùng trước khi nộp bài.

## 3. Phân tích phương án A

Phương án A không đúng vì sao chép nguyên văn code AI mà không kiểm chứng. Việc hệ thống test tự động của trường chạy qua với dữ liệu đơn giản không có nghĩa là code đạt chuẩn kỹ thuật. Test có thể chưa bao phủ trường hợp lãi suất thập phân, số tháng dài, số tiền lớn hoặc yêu cầu làm tròn tiền tệ.

Hành vi này vi phạm tinh thần liêm chính học thuật vì người học không thực sự hiểu rủi ro của lời giải, không kiểm tra lại đầu ra của AI và đưa lên bài nộp một kết quả có thể sai trong thực tế. Nếu AI khẳng định code đúng nhưng người học không tự xác minh, trách nhiệm vẫn thuộc về người nộp bài.

## 4. Phân tích phương án C

Phương án C còn sai hơn về mặt kỹ thuật. Đổi `double` thành `float` không giải quyết vấn đề sai số thập phân mà còn làm mất độ chính xác nhiều hơn, vì `float` có độ chính xác thấp hơn `double`. Lý do "tiết kiệm bộ nhớ" không phù hợp với bài toán tài chính, nơi tính đúng đắn và khả năng làm tròn minh bạch quan trọng hơn vài byte bộ nhớ.

Phương án C cũng thể hiện thái độ học tập không nghiêm túc vì bỏ qua việc tra cứu và kiểm chứng. Khi bài toán liên quan đến tiền, sinh viên cần áp dụng tiêu chuẩn kỹ thuật thực tế, kể cả khi đây chỉ là bài tập trên lớp.

## 5. Kết luận

Cần chọn phương án B vì đây là cách làm đúng với vai trò của người học khi sử dụng AI: biết nghi ngờ, biết tra cứu, biết sửa prompt, biết chọn giải pháp kỹ thuật phù hợp và biết tự kiểm thử trước khi nộp.
