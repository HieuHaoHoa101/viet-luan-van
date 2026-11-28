# Biên tập mục Thảo luận kết quả mô hình cấu trúc (Chương 4) và Danh mục Tài liệu tham khảo

## 1. Chẩn đoán nhanh các lỗi trong bản nháp cũ

Thầy hướng dẫn nhận xét đoạn thảo luận **"sặc mùi AI, hời hợt"** và **"xếp sai TLTK"** xuất phát từ 3 nhóm lỗi cụ thể sau:

1. **Sai sót nghiêm trọng khi đọc kết quả thống kê PLS-SEM (SmartPLS 4):**
   - **Kết luận sai ở biến *Ảnh hưởng xã hội* (β = 0.064, *p* = 0.218):** Tại mức ý nghĩa 5% (*p* > 0.05, thậm chí > 0.10), hệ số β = 0.064 **không có ý nghĩa thống kê** — nghĩa là chưa đủ bằng chứng thực nghiệm trong mẫu (*N* = 286) để khẳng định yếu tố này tác động lên *Ý định tiếp tục sử dụng*, và giả thuyết tương ứng **bị bác bỏ**. Việc diễn giải là `"có ảnh hưởng nhẹ"` rồi kết luận `"cả 3 yếu tố đều rất hiệu quả"` là lỗi phương pháp nặng trong khóa luận định lượng.
   - **Ghi `p = 0.000`:** SmartPLS 4 hiển thị `0.000` do làm tròn đến 3 chữ số thập phân từ thủ tục *bootstrapping*, nhưng xác suất *p*-value không bao giờ bằng 0 tuyệt đối. Chuẩn báo cáo học thuật phải ghi là **`p < 0.001`**.
   - **Dùng sai thuật ngữ đánh giá:** Các biến độc lập trong mô hình hành vi giải thích phương sai của biến phụ thuộc, không phải giải pháp quản trị để gọi là `"rất hiệu quả"` khi chưa gắn với tiêu chí đo lường can thiệp.

2. **Văn phong khuôn mẫu và lập luận hời hợt:**
   - Mở đoạn bằng câu dẫn sáo rỗng, lệch vị trí Chương 4 (*"Trong bối cảnh chuyển đổi số mạnh mẽ hiện nay, ngân hàng số đóng vai trò vô cùng quan trọng"*).
   - Lạm dụng sáo ngữ tán dương và cấu trúc lặp ý (*"minh chứng sống động"*, *"không chỉ tác động mạnh mà còn góp phần thúc đẩy"*), nối câu cơ học (*"Bên cạnh đó"*, *"Ngoài ra"*, *"Tóm lại, có thể thấy"*).
   - Chỉ đọc lại con số mà chưa giải thích: (i) ý nghĩa độ lớn hệ số chuẩn hóa, (ii) cơ chế hành vi đặc thù của **Gen Z tại Hà Nội** ở giai đoạn **tiếp tục sử dụng** (*post-adoption*, khác với giai đoạn chấp nhận lần đầu), (iii) sự tương thích hay khác biệt với các nghiên cứu trước trong danh mục TLTK, và (iv) giới hạn suy luận trên dữ liệu khảo sát cắt ngang.

3. **Xếp sai thứ tự Danh mục Tài liệu tham khảo:**
   - **Khối Tiếng Việt:** Theo quy ước tách khối ngôn ngữ phổ biến tại các trường đại học Việt Nam, tên tác giả Việt Nam viết đầy đủ `Họ Đệm Tên` nhưng bắt buộc **xếp thứ tự A–Z theo Tên gọi** (từ cuối của tên tác giả thứ nhất). Thứ tự đúng phải là **An → Bảo → Tâm** (bản cũ xếp *Tâm → An → Bảo*).
   - **Khối Tiếng Anh:** Xếp thứ tự A–Z theo **Họ (Surname)** của tác giả thứ nhất. Thứ tự đúng phải là **Bhattacherjee → Venkatesh** (bản cũ xếp *Venkatesh → Bhattacherjee*).
   - **Hình thức thư mục:** Chưa in nghiêng tên tạp chí, số tập (*volume*) và tên sách chuyên khảo; dấu gạch nối số trang cần chuẩn hóa sang gạch ngang ngắn (`–`).

---

## 2. Đoạn thảo luận kết quả kiểm định mô hình cấu trúc đã sửa (Bản sạch dùng cho Chương 4)

Kết quả ước lượng mô hình cấu trúc trên SmartPLS 4 với 286 quan sát hợp lệ của nhóm khách hàng Gen Z tại Hà Nội cho thấy hai trong ba tiền tố có tác động cùng chiều và đạt ý nghĩa thống kê ở mức 5% đối với *Ý định tiếp tục sử dụng* ngân hàng số, gồm *Nhận thức hữu ích* (β = 0.392, *p* < 0.001) và *Niềm tin* (β = 0.285, *p* = 0.002); ngược lại, *Ảnh hưởng xã hội* không có ý nghĩa thống kê (β = 0.064, *p* = 0.218). Xét theo độ lớn hệ số đường dẫn chuẩn hóa, *Nhận thức hữu ích* là yếu tố có mức tác động trực tiếp lớn nhất trong mô hình: khi các biến khác không đổi, *Nhận thức hữu ích* tăng 1 độ lệch chuẩn gắn với mức tăng 0.392 độ lệch chuẩn của *Ý định tiếp tục sử dụng*. Kết quả này phù hợp với mô hình xác nhận kỳ vọng (Expectation-Confirmation Model, ECM) của Bhattacherjee (2001), theo đó ở giai đoạn sau chấp nhận ban đầu, quyết định tiếp tục gắn bó với hệ thống thông tin phụ thuộc chặt chẽ vào lợi ích thực tế mà người dùng nhận được. Đối với nhóm Gen Z sinh sống, học tập và làm việc tại Hà Nội — nơi thanh toán mã QR, chuyển khoản nhanh 24/7 và thanh toán hóa đơn trực tuyến diễn ra hằng ngày — ngân hàng số được đánh giá trước hết như một công cụ giao dịch thiết yếu. Khi ứng dụng giúp rút ngắn thời gian thao tác, hạn chế lỗi giao dịch và tích hợp đa tiện ích tài chính cá nhân, người dùng có xu hướng duy trì sử dụng thay vì chuyển sang nền tảng khác.

*Niềm tin* ghi nhận tác động cùng chiều đứng thứ hai lên *Ý định tiếp tục sử dụng* (β = 0.285, *p* = 0.002), tương ứng mức tăng 0.285 độ lệch chuẩn ở ý định duy trì sử dụng khi mức độ tin cậy của người dùng tăng 1 độ lệch chuẩn trong điều kiện các biến khác giữ nguyên. Khác với các ứng dụng tiêu dùng thông thường, dịch vụ ngân hàng số liên quan trực tiếp đến tài sản tiền gửi, lịch sử giao dịch và dữ liệu sinh trắc học của cá nhân. Dù Gen Z tại Hà Nội quen thuộc với môi trường số và dễ tiếp cận nhiều ngân hàng số hoặc ví điện tử thay thế với chi phí chuyển đổi thấp, nhóm này đồng thời tiếp xúc thường xuyên với thông tin về các phương thức giả mạo lừa đảo và rủi ro lộ lọt dữ liệu tài chính. Do đó, sự tin tưởng vào năng lực bảo mật kỹ thuật, độ ổn định của hệ thống trong giờ cao điểm và quy trình xử lý sự cố minh bạch của ngân hàng là điều kiện củng cố quyết định duy trì giao dịch lâu dài.

Trái với kỳ vọng ban đầu, *Ảnh hưởng xã hội* có hệ số đường dẫn rất nhỏ và không đạt ý nghĩa thống kê ở mức 5% (β = 0.064, *p* = 0.218 > 0.05); vì vậy, dữ liệu khảo sát chưa cung cấp đủ bằng chứng thống kê để kết luận yếu tố này tác động trực tiếp đến *Ý định tiếp tục sử dụng*, và giả thuyết tương ứng bị bác bỏ. Trong mô hình UTAUT2 của Venkatesh và cộng sự (2012), vai trò của *Ảnh hưởng xã hội* trong hành vi sử dụng công nghệ tiêu dùng biến đổi theo mức độ kinh nghiệm của người dùng. Kết quả trong mẫu khảo sát tại Hà Nội có thể lý giải từ hai khía cạnh. Thứ nhất, đề tài đo lường hành vi ở giai đoạn *tiếp tục sử dụng* của những khách hàng đã có trải nghiệm thực tế, thay vì giai đoạn *chấp nhận ban đầu*. Khuyến nghị từ gia đình, bạn bè hoặc xu hướng mạng xã hội có thể thúc đẩy Gen Z tải ứng dụng và mở tài khoản lần đầu, nhưng sau thời gian tự thao tác, họ dựa vào đánh giá cá nhân về tiện ích và mức độ an toàn hơn là ý kiến xung quanh. Thứ hai, quản lý tài chính cá nhân mang tính riêng tư, đồng thời ngân hàng số đã trở thành phương thức thanh toán phổ thông trong giới trẻ đô thị tại Hà Nội, làm giảm mức biến thiên của áp lực chuẩn mực xã hội giữa các cá nhân. Ngoài ra, do dữ liệu được thu thập theo thiết kế cắt ngang tại một thời điểm trên mẫu *N* = 286, các ước lượng trên phản ánh mối liên hệ thống kê trong mẫu nghiên cứu; khả năng *Ảnh hưởng xã hội* tác động gián tiếp thông qua *Nhận thức hữu ích* hoặc *Niềm tin* cần được kiểm định thêm trong các nghiên cứu mở rộng.

---

## 3. Danh mục Tài liệu tham khảo đã sắp xếp lại

> **Lưu ý cấu hình trình bày:** Bản dưới đây áp dụng quy ước tách hai khối ngôn ngữ (Tiếng Việt xếp A–Z theo **Tên gọi**; Tiếng Anh xếp A–Z theo **Họ**; định dạng chi tiết theo chuẩn APA kết hợp quy định khóa luận khối Kinh tế tại Việt Nam) đúng như cấu trúc bản nháp của em. Hãy đối chiếu thêm với hướng dẫn trình bày của Khoa về việc **giữ hay bỏ số thứ tự `1–5`** (chuẩn APA 7th gốc không đánh số mà dùng thụt lề treo *hanging indent* 1.27 cm và lược bỏ địa danh nơi xuất bản `Hà Nội`).

**Tiếng Việt**

1. Lê Hoàng An (2022). Các nhân tố ảnh hưởng đến sự gắn bó của người dùng trẻ với ứng dụng tài chính. *Tạp chí Kinh tế & Phát triển*, số 301, tr. 45–54.
2. Trần Quốc Bảo (2024). *Niềm tin và rủi ro cảm nhận trong thanh toán điện tử*. NXB Tài chính, Hà Nội.
3. Nguyễn Minh Tâm (2023). Hành vi sử dụng dịch vụ ngân hàng số của khách hàng cá nhân tại Việt Nam. *Tạp chí Ngân hàng*, số 14, tr. 22–29.

**Tiếng Anh**

4. Bhattacherjee, A. (2001). Understanding information systems continuance: An expectation-confirmation model. *MIS Quarterly*, *25*(3), 351–370.
5. Venkatesh, V., Thong, J. Y. L., & Xu, X. (2012). Consumer acceptance and use of information technology: Extending the unified theory of acceptance and use of technology. *MIS Quarterly*, *36*(1), 157–178.

---

## 4. Ghi chú cần em đối chiếu thêm trước khi chốt nộp (Ngoài văn bản sạch)

1. **Đối chiếu và chèn 3 tài liệu tiếng Việt vào đoạn thảo luận Chương 4:**
   - Do em mới cung cấp thông tin thư mục mà chưa đính kèm nội dung kết quả của 3 tài liệu tiếng Việt ở Chương 2, bản sạch ở Mục 2 **không tự gán kết luận** cho các nguồn này để tránh rủi ro trích dẫn sai chiều tác động hoặc sai đối tượng khảo sát.
   - Em hãy mở lại phần Tổng quan nghiên cứu (Chương 2) và bài gốc để bổ sung đối chiếu vào đúng vị trí:
     - *Đoạn 1 (Nhận thức hữu ích / sự gắn bó của người dùng trẻ):* Đối chiếu với kết quả của **Lê Hoàng An (2022)** và **Nguyễn Minh Tâm (2023)**.
     - *Đoạn 2 (Niềm tin trong giao dịch số):* Đối chiếu với luận điểm/kết quả của **Trần Quốc Bảo (2024)** và **Nguyễn Minh Tâm (2023)**.
     - *Đoạn 3 (Ảnh hưởng xã hội):* Kiểm tra xem **Lê Hoàng An (2022)** hoặc **Nguyễn Minh Tâm (2023)** có kiểm định biến này không. Nếu nghiên cứu trước trên tệp khách hàng đại trà ghi nhận tác động có ý nghĩa còn mẫu Gen Z Hà Nội của em không có ý nghĩa, sự khác biệt về độ tuổi và mức độ tự chủ công nghệ chính là luận điểm đối chiếu rất thuyết phục.
   - **Kiểm khớp hai chiều toàn bài:** Mọi tài liệu trong Danh mục TLTK phải xuất hiện ít nhất một lần trong thân bài (từ Chương 1 đến Chương 5). Nếu các chương trước trích dẫn theo kiểu Tác giả – Năm `(Nguyễn Minh Tâm, 2023)` thì việc xếp lại thứ tự danh mục không ảnh hưởng liên kết; nhưng nếu em lỡ trích theo số `[1]–[5]` thì bắt buộc phải cập nhật lại toàn bộ số thứ tự trong thân bài.

2. **Các chỉ số SmartPLS 4 nên kiểm tra và dẫn kèm quanh đoạn thảo luận:**
   - **Mã giả thuyết (`H1`, `H2`, `H3`...):** Gắn đúng ký hiệu giả thuyết đã đặt ở Chương 2 vào từng kết luận *Chấp nhận* / *Bác bỏ* để khớp với bảng tổng hợp kiểm định giả thuyết.
   - **Quy mô tác động (*f*²) và hệ số xác định (*R*²):** Một giá trị *p*-value riêng lẻ chưa phản ánh đầy đủ tầm quan trọng thực tiễn. Em nên bổ sung chỉ số *f*² (theo ngưỡng 0.02, 0.15, 0.35) cho *Nhận thức hữu ích* và *Niềm tin*, cùng *R*² (hoặc *R*² hiệu chỉnh) của *Ý định tiếp tục sử dụng* và hệ số phóng đại phương sai **Inner VIF** để chứng minh kết quả không bị nhiễu bởi đa cộng tuyến.
   - **Khoảng tin cậy Bootstrap 95% và giá trị *t*-statistic:** Ghi rõ số mẫu lặp đã chạy trên SmartPLS 4 (ví dụ: *5,000 subsamples*) và kiểm tra khoảng tin cậy 95% của *Ảnh hưởng xã hội* có chứa giá trị 0 (nhất quán với *p* = 0.218).
   - **Quy ước dấu thập phân:** Bản sửa đang giữ dấu chấm thập phân (`0.392`, `0.285`, `0.064`) theo đúng bản nháp của em và bảng xuất gốc của SmartPLS 4/APA. Nếu quy định của Khoa yêu cầu dùng dấu phẩy thập phân tiếng Việt (`0,392`), em cần chuyển đồng bộ trên cả lời văn lẫn toàn bộ bảng biểu Chương 4.
