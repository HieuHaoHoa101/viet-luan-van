# Biên Tập Thảo Luận Mô Hình Cấu Trúc (Chương 4) & Chuẩn Hóa Danh Mục Tài Liệu Tham Khảo

> **Cấu hình quy chuẩn áp dụng:** Do chưa đính kèm sổ tay trình bày riêng của Trường/Khoa, phần biên tập dưới đây áp dụng **Chuẩn mặc định ĐH Việt Nam** cho khối ngành Kinh tế – Quản trị kinh doanh (trích dẫn trong bài theo chuẩn APA 7th; Danh mục Tài liệu tham khảo tách nhóm Tiếng Việt trước – Tiếng Anh sau theo quy tắc Bộ Giáo dục và Đào tạo).

---

## 1. Chẩn đoán các lỗi trong bản nháp cũ và danh mục tham khảo

| Vị trí trong nháp cũ | Nhóm lỗi | Phân tích nguyên nhân mất điểm & Hướng xử lý |
|---|---|---|
| `“Trong bối cảnh chuyển đổi số mạnh mẽ hiện nay, ngân hàng số đóng vai trò vô cùng quan trọng.”` | Sáo ngữ AI (Nhóm 1 & 2) | Mở đoạn bằng khái quát thời cuộc sáo rỗng và tính từ tán dương không mang thông tin về đề tài. Cần đi thẳng vào kết quả ước lượng mô hình cấu trúc trên mẫu hợp lệ $N = 286$ khách hàng thế hệ Z tại Hà Nội. |
| `“là minh chứng sống động cho thấy... không chỉ tác động mạnh mà còn góp phần thúc đẩy...”` | Sáo ngữ AI (Nhóm 2 & 3) | Dùng cụm từ thổi phồng và khuôn câu đối xứng giả (hai vế thực chất lặp lại cùng một ý tác động thuận chiều). Thay bằng thuật ngữ định lượng chính xác và xếp thứ tự thảo luận giảm dần theo độ lớn $\|\beta\|$. |
| `“(beta = 0.392, p = 0.000)”` | Quy ước thống kê | Phần mềm SmartPLS 4 hiển thị `0.000` do làm tròn 3 chữ số thập phân, nhưng xác suất $p$ không bao giờ bằng $0$ tuyệt đối. Phải ghi chuẩn học thuật là `$p < 0,001$` và thống nhất dấu thập phân toàn bài. |
| `“Ảnh hưởng xã hội có beta = 0.064, p = 0.218 nên cũng có ảnh hưởng nhẹ. Tóm lại, có thể thấy cả 3 yếu tố đều rất hiệu quả.”` | Sai lầm thống kê nghiêm trọng & Câu tóm rỗng (Nhóm 5, 7) | Ở mức ý nghĩa $5\%$ ($\alpha = 0,05$), giá trị $p = 0,218 > 0,05$ cho thấy mối tác động **chưa có ý nghĩa thống kê** trên mẫu khảo sát. Bắt buộc kết luận **bác bỏ giả thuyết**, tuyệt đối không diễn giải là `“có ảnh hưởng nhẹ”` hay gộp `“cả 3 yếu tố đều rất hiệu quả”`. |
| Chuỗi `“Bên cạnh đó... Ngoài ra...”` và chỉ đọc lại con số | Chuyển ý máy móc (Nhóm 4) & Phân tích hời hợt | Chỉ liệt kê lại số liệu trên bảng mà thiếu cơ chế hành vi đặc thù của thế hệ Z ở giai đoạn *tiếp tục sử dụng* (*post-adoption*), thiếu đối chiếu với lý thuyết nền/nghiên cứu trước và thiếu lý giải vì sao giả thuyết bị bác bỏ. |
| Không có trích dẫn nào trong đoạn thảo luận | Đứt khớp trích dẫn hai chiều | Toàn bộ 5 công trình trong danh mục trở thành tài liệu mồ côi nếu không được đối chiếu trong thân bài. Chương 4 bắt buộc phải so sánh kết quả thực nghiệm với cơ sở lý thuyết và các nghiên cứu trước ở Chương 2. |
| Thứ tự `Tâm -> An -> Bảo` (Tiếng Việt) và `Venkatesh -> Bhattacherjee` (Tiếng Anh) | Sai quy tắc xếp Tài liệu tham khảo | Nhóm Tiếng Việt phải xếp A–Z theo **Tên gọi chính** (`An` $\to$ `Bảo` $\to$ `Tâm`, giữ nguyên cách ghi Họ – Tên). Nhóm Tiếng Anh phải xếp A–Z theo **Họ** tác giả đầu (`Bhattacherjee` $\to$ `Venkatesh`), đồng thời in nghiêng tên tạp chí/quyển và tên sách. |

---

## 2. Văn bản hoàn chỉnh dùng cho Chương 4 (Thảo luận kết quả kiểm định mô hình cấu trúc)

Kết quả ước lượng Mô hình phương trình cấu trúc bình phương nhỏ nhất từng phần (Partial Least Squares Structural Equation Modeling, PLS-SEM) bằng kỹ thuật Bootstrapping trên phần mềm SmartPLS 4 với mẫu hợp lệ $N = 286$ người dùng thuộc thế hệ Z tại Hà Nội xác nhận hai trong ba nhân tố có tác động thuận chiều, có ý nghĩa thống kê ở mức $5\%$ lên Ý định tiếp tục sử dụng ngân hàng số. Xét theo độ lớn hệ số tác động chuẩn hóa, Nhận thức hữu ích là nhân tố có mức tác động mạnh nhất ($\beta = 0,392$; $p < 0,001$). Kết quả này phù hợp với Mô hình kỳ vọng – xác nhận (Expectation-Confirmation Model, ECM) của Bhattacherjee (2001), theo đó quyết định duy trì sử dụng hệ thống thông tin ở giai đoạn sau trải nghiệm ban đầu phụ thuộc trực tiếp vào lợi ích hiệu suất mà người dùng thu nhận được. Đối với nhóm khách hàng thế hệ Z tại Hà Nội có tần suất thanh toán không tiền mặt cao, khả năng chuyển khoản nhanh 24/7, quét mã thanh toán và theo dõi biến động chi tiêu ngay trên một ứng dụng giúp tiết kiệm đáng kể thời gian giao dịch hàng ngày. Phát hiện này cũng thống nhất với các nghiên cứu thực nghiệm về hành vi sử dụng ngân hàng số và sự gắn bó của người dùng trẻ với ứng dụng tài chính tại Việt Nam (Lê Hoàng An, 2022; Nguyễn Minh Tâm, 2023).

Đứng thứ hai về mức độ tác động là biến Niềm tin với hệ số đường dẫn chuẩn hóa $\beta = 0,285$ ($p = 0,002 < 0,05$), phản ánh vai trò của cảm nhận an toàn trong việc duy trì hành vi giao dịch tài chính số. Khác với các ứng dụng giải trí hoặc mạng xã hội, giao dịch ngân hàng số gắn trực tiếp với tài sản tiền tệ và dữ liệu định danh cá nhân của khách hàng. Khi các hình thức giả mạo sinh trắc học, đánh cắp mã xác thực hoặc gián đoạn đối soát liên ngân hàng vẫn tiềm ẩn rủi ro, sự tin tưởng vào hạ tầng bảo mật, tính minh bạch thông tin và cam kết xử lý khiếu nại của ngân hàng giúp giảm mức độ bất định cảm nhận của người dùng trẻ (Trần Quốc Bảo, 2024). Tuy hệ số tác động của Niềm tin thấp hơn Nhận thức hữu ích ($\beta = 0,285$ so với $\beta = 0,392$), hai nhân tố này bổ trợ trực tiếp cho nhau: tiện ích giao dịch tạo động lực sử dụng thường xuyên, còn niềm tin giữ vai trò điều kiện bảo vệ để người dùng không chuyển dịch sang nền tảng ngân hàng cạnh tranh.

Ngược lại, Ảnh hưởng xã hội có hệ số $\beta = 0,064$ với $p = 0,218 > 0,05$, cho thấy mối tác động trực tiếp của biến này lên Ý định tiếp tục sử dụng ngân hàng số chưa có ý nghĩa thống kê trên mẫu khảo sát; do đó, giả thuyết tương ứng bị bác bỏ. Trong mô hình chấp nhận và sử dụng công nghệ tiêu dùng của Venkatesh và cộng sự (2012), Ảnh hưởng xã hội thường thể hiện rõ ở giai đoạn người tiêu dùng mới tiếp cận dịch vụ và cần tham khảo ý kiến bạn bè, gia đình để giảm e ngại ban đầu. Tuy nhiên, tại địa bàn đô thị lớn như Hà Nội, thanh toán qua ngân hàng số đã trở thành thói quen phổ biến của thế hệ Z; đồng thời, do đối tượng khảo sát của đề tài ($N = 286$) là nhóm khách hàng đang sử dụng dịch vụ, các đáp viên đều đã có trải nghiệm thực tế trên ứng dụng. Khi người dùng trẻ đã tự kiểm chứng tốc độ xử lý và biểu phí của từng ngân hàng, quyết định tiếp tục gắn bó chuyển từ sự chi phối của chuẩn mực đám đông sang đánh giá độc lập về tính hữu ích và độ an toàn tài khoản. Trong phạm vi thiết kế khảo sát cắt ngang tại Hà Nội, kết quả này phản ánh đặc thù tự chủ công nghệ của nhóm khách hàng trẻ đô thị và đặt cơ sở trực tiếp để Chương 5 ưu tiên nguồn lực quản trị vào tối ưu tiện ích cốt lõi cùng cơ chế bảo mật thay vì dàn trải chi phí cho các chiến dịch lôi kéo theo trào lưu đối với tệp khách hàng hiện hữu.

---

## Danh mục tài liệu tham khảo

**Tiếng Việt**

1. Lê Hoàng An (2022). Các nhân tố ảnh hưởng đến sự gắn bó của người dùng trẻ với ứng dụng tài chính. *Tạp chí Kinh tế & Phát triển*, số 301, tr. 45–54.
2. Trần Quốc Bảo (2024). *Niềm tin và rủi ro cảm nhận trong thanh toán điện tử*. NXB Tài chính, Hà Nội.
3. Nguyễn Minh Tâm (2023). Hành vi sử dụng dịch vụ ngân hàng số của khách hàng cá nhân tại Việt Nam. *Tạp chí Ngân hàng*, số 14, tr. 22–29.

**Tiếng Anh**

4. Bhattacherjee, A. (2001). Understanding information systems continuance: An expectation-confirmation model. *MIS Quarterly*, *25*(3), 351–370.
5. Venkatesh, V., Thong, J. Y. L., & Xu, X. (2012). Consumer acceptance and use of information technology: Extending the unified theory of acceptance and use of technology. *MIS Quarterly*, *36*(1), 157–178.

## Phụ lục: Ghi chú kiểm định cho tác giả trước khi nộp

1. Kiểm tra tệp xuất gốc trên SmartPLS 4: Trước đoạn thảo luận trên, tác giả cần đặt bảng tổng hợp kết quả kiểm định mô hình cấu trúc trích xuất từ *Bootstrapping* (thường chạy `5.000` mẫu lặp), ghi đủ các cột `Giả thuyết`, `Mối quan hệ tác động`, `Hệ số chuẩn hóa (β)`, `Độ lệch chuẩn (SD)`, `Giá trị kiểm định t`, `Giá trị p`, `Hệ số phóng đại phương sai nội sinh (Inner VIF)`, `Độ lớn hiệu ứng (f²)` và `Kết luận` (*Chấp nhận* / *Bác bỏ*), đồng thời bổ sung chỉ số $R^2$ hiệu chỉnh của biến phụ thuộc. Cần khớp chính xác ký hiệu giả thuyết (`H1`, `H2`, `H3`) đã đặt ở Chương 2 vào từng đoạn văn tương ứng.
2. Kiểm tra chiều mã hóa thang đo: Mở lại tệp dữ liệu làm sạch để xác nhận các biến quan sát của thang đo *Ảnh hưởng xã hội* không có câu hỏi phát biểu ngược chiều (*reverse-coded*) bị quên đảo điểm trước khi đưa vào SmartPLS 4.
3. Khớp số liệu và logic xuyên chương: Đảm bảo cỡ mẫu hợp lệ $N = 286$ (cùng chuỗi mẫu số ở Chương 3: số phiếu phát ra, số phiếu thu về, số phiếu bị loại và tỷ lệ hợp lệ) thống nhất tuyệt đối giữa Tóm tắt, Chương 3, Chương 4 và Kết luận. Tại Chương 5 (Hàm ý quản trị), chỉ xây dựng hàm ý cho hai biến có ý nghĩa thống kê theo thứ tự ưu tiên *Nhận thức hữu ích* ($\beta = 0,392$) trước, *Niềm tin* ($\beta = 0,285$) sau; không đề xuất giải pháp quản trị dựa trên biến *Ảnh hưởng xã hội* đã bị bác bỏ.
4. Đối chiếu toàn văn nguồn trích dẫn và quy định trình bày của Khoa: Tác giả cần mở tệp gốc của ba công trình tiếng Việt để kiểm chứng chiều tác động cụ thể mà các tác giả đó đã công bố khớp hoàn toàn với câu đối chiếu. Nếu Khoa yêu cầu chuẩn APA 7th quốc tế thuần túy thay vì chuẩn tách ngôn ngữ, cần bỏ số thứ tự `1–5`, gộp chung danh sách xếp A–Z theo Họ tác giả, định dạng thụt lề treo (`1,27 cm`) và bổ sung đường dẫn `DOI` cho các bài báo.
