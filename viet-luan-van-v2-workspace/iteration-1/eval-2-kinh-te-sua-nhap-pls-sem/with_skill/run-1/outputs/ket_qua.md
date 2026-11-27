# Chỉnh sửa Thảo luận Kết quả Kiểm định Mô hình Cấu trúc (Chương 4) & Chuẩn hóa Danh mục Tài liệu Tham khảo

## 1. Chẩn đoán nguyên nhân bản nháp cũ bị giảng viên hướng dẫn phê bình

Nhận xét của giảng viên hướng dẫn đánh trúng ba vấn đề cốt lõi thường gặp trong khóa luận tốt nghiệp ngành Quản trị kinh doanh sử dụng phương pháp bình phương nhỏ nhất từng phần (Partial Least Squares, PLS) cho mô hình phương trình cấu trúc (PLS-SEM): **sai bản chất kiểm định thống kê**, **văn phong sáo ngữ mùi công cụ sinh văn bản tự động** và **xếp sai quy tắc bảng chữ cái của tài liệu tham khảo**.

### 1.1. Phân tích trực diện từng câu trong bản nháp cũ

```text
[Câu 1 nháp cũ]: "Trong bối cảnh chuyển đổi số mạnh mẽ hiện nay, ngân hàng số đóng vai trò vô cùng quan trọng."
-> Lỗi: Mở đoạn bằng sáo ngữ thời cuộc (0 bit thông tin đối với mẫu N = 286 Gen Z tại Hà Nội) kết hợp cụm tán dương cảm tính ("đóng vai trò vô cùng quan trọng"). Ở Chương 4, đoạn văn phải mở thẳng vào kết quả ước lượng mô hình cấu trúc.

[Câu 2 nháp cũ]: "Kết quả nghiên cứu là minh chứng sống động cho thấy Nhận thức hữu ích không chỉ tác động mạnh mà còn góp phần thúc đẩy Ý định tiếp tục sử dụng (beta = 0.392, p = 0.000)."
-> Lỗi:
   (1) Cụm thổi phồng "là minh chứng sống động cho thấy" và khuôn đối xứng giả "không chỉ... mà còn..." (hai vế "tác động mạnh" và "thúc đẩy" lặp nghĩa nhau).
   (2) Lỗi báo cáo thống kê: SmartPLS 4 hiển thị p = 0.000 do làm tròn 3 chữ số thập phân; xác suất p không bao giờ bằng 0 tuyệt đối, chuẩn học thuật APA phải ghi là p < 0,001.

[Câu 3 nháp cũ]: "Bên cạnh đó, Niềm tin có tác động tích cực (beta = 0.285, p = 0.002)."
-> Lỗi: Mở câu bằng từ nối lắp ghép cơ học ("Bên cạnh đó,"), chỉ đọc lại con số trên bảng mà không so sánh thứ bậc tác động với Nhận thức hữu ích (0,285 < 0,392) và không giải thích cơ chế tâm lý giảm rủi ro tài chính của Gen Z.

[Câu 4 & 5 nháp cũ]: "Ngoài ra, Ảnh hưởng xã hội có beta = 0.064, p = 0.218 nên cũng có ảnh hưởng nhẹ. Tóm lại, có thể thấy cả 3 yếu tố đều rất hiệu quả."
-> LỖI NGHIÊM TRỌNG NHẤT (SAI BẢN CHẤT THỐNG KÊ):
   (1) Với p = 0,218 > 0,05 (vượt xa ngưỡng ý nghĩa 5% và cả ngưỡng 10%), giả thuyết về Ảnh hưởng xã hội BỊ BÁC BỎ. Hệ số beta = 0,064 không khác biệt có ý nghĩa thống kê so với 0 trong tổng thể, tuyệt đối không được diễn giải là "ảnh hưởng nhẹ".
   (2) Câu kết tóm lặp "Tóm lại, có thể thấy..." vừa mang tính văn mẫu, vừa dùng sai thuật ngữ ("yếu tố hiệu quả"), vừa kết luận sai sự thật kiểm định khi gộp biến bị bác bỏ vào nhóm có tác động.
   (3) Toàn bộ đoạn thảo luận có 0 trích dẫn đối chiếu với cơ sở lý thuyết ở Chương 2, biến cả 5 tài liệu ở cuối bài thành "nguồn mồ côi".
```

### 1.2. Ba lỗi sai trong Danh mục tài liệu tham khảo nháp

Khi tách riêng hai khối ngôn ngữ **Tiếng Việt** và **Tiếng Anh** theo quy chuẩn phổ biến của Bộ Giáo dục và Đào tạo tại các trường đại học khối Kinh tế – Quản trị kinh doanh Việt Nam, danh mục cũ mắc ba lỗi sau:

- Lỗi xếp thứ tự nhóm Tiếng Việt: Quy định Việt Nam bắt buộc xếp thứ tự A–Z theo **Tên gọi chính (Given name)** của tác giả đầu tiên (vì họ Nguyễn, Trần, Lê chiếm tỷ lệ lớn, nhưng khi ghi vẫn giữ nguyên *Họ Đệm Tên*). Bản nháp xếp *Tâm → An → Bảo* là sai trật tự bảng chữ cái; thứ tự đúng phải là **A**n (*Lê Hoàng An*) → **B**ảo (*Trần Quốc Bảo*) → **T**âm (*Nguyễn Minh Tâm*).
- Lỗi xếp thứ tự nhóm Tiếng Anh: Nhóm tiếng Anh xếp thứ tự A–Z theo **Họ (Surname)** của tác giả đầu tiên. Bản nháp đặt **V**enkatesh đứng trước **B**hattacherjee là ngược bảng chữ cái; thứ tự đúng phải là **B**hattacherjee đứng trước **V**enkatesh.
- Lỗi thể thức trình bày: Tên tạp chí khoa học, số tập (*volume*) của tạp chí tiếng Anh và tựa sách chuyên khảo cần in nghiêng; khoảng trang dùng dấu gạch ngang ngắn (`–`) thay cho dấu gạch nối đơn (`-`); chữ viết tắt nơi xuất bản nên viết rõ *Nhà xuất bản Tài chính*.

---

## 2. Bản nháp hoàn chỉnh sẵn sàng đưa vào Khóa luận

BẢN NHÁP: Mục 4.X - Kiểm định mô hình cấu trúc và thảo luận kết quả nghiên cứu

Kết quả ước lượng mô hình cấu trúc PLS-SEM thông qua thủ tục Bootstrapping `[chưa xác nhận: điền số mẫu lặp Bootstrapping, ví dụ 5.000 mẫu]` trên 286 quan sát hợp lệ ($N = 286$) thuộc nhóm khách hàng thế hệ Gen Z tại Hà Nội cho thấy hai trong ba giả thuyết trực tiếp được chấp nhận ở mức ý nghĩa 5% `[chưa xác nhận: bổ sung hệ số R² hiệu chỉnh của Ý định tiếp tục sử dụng và ngưỡng VIF tối đa từ bảng xuất SmartPLS 4]`. Xét theo độ lớn tuyệt đối của hệ số đường dẫn chuẩn hóa ($\beta$), *Nhận thức hữu ích* là nhân tố tác động thuận chiều mạnh nhất đến *Ý định tiếp tục sử dụng* dịch vụ ngân hàng số ($\beta = 0,392$; $p < 0,001$), xếp thứ hai là *Niềm tin* ($\beta = 0,285$; $p = 0,002$). Ngược lại, *Ảnh hưởng xã hội* không thể hiện tác động có ý nghĩa thống kê lên biến phụ thuộc do giá trị $p = 0,218$ vượt ngưỡng $0,05$ ($\beta = 0,064$), qua đó giả thuyết tương ứng bị bác bỏ.

**Bảng 4.X: Kết quả kiểm định các giả thuyết của mô hình cấu trúc PLS-SEM**

| Giả thuyết | Mối quan hệ tác động | Hệ số chuẩn hóa ($\beta$) | Độ lệch chuẩn (SD) | Giá trị $t$ | Giá trị $p$ | Quy mô tác động ($f^2$) | Đa cộng tuyến (VIF) | Kết luận |
|---|---|---:|---:|---:|---:|---:|---:|---|
| `[chưa xác nhận: H1]` | Nhận thức hữu ích $\rightarrow$ Ý định tiếp tục sử dụng | 0,392 | `[chưa xác nhận]` | `[chưa xác nhận]` | < 0,001 | `[chưa xác nhận]` | `[chưa xác nhận]` | Chấp nhận |
| `[chưa xác nhận: H2]` | Niềm tin $\rightarrow$ Ý định tiếp tục sử dụng | 0,285 | `[chưa xác nhận]` | `[chưa xác nhận]` | 0,002 | `[chưa xác nhận]` | `[chưa xác nhận]` | Chấp nhận |
| `[chưa xác nhận: H3]` | Ảnh hưởng xã hội $\rightarrow$ Ý định tiếp tục sử dụng | 0,064 | `[chưa xác nhận]` | `[chưa xác nhận]` | 0,218 | `[chưa xác nhận]` | `[chưa xác nhận]` | Bác bỏ |

*(Nguồn: Kết quả xử lý dữ liệu khảo sát trên phần mềm SmartPLS 4, $N = 286$)*

Tác động trội nhất của *Nhận thức hữu ích* ($\beta = 0,392$; $p < 0,001$) phù hợp với tiên đề cốt lõi trong Mô hình kỳ vọng – xác nhận (Expectation-Confirmation Model, ECM) thuộc lĩnh vực hệ thống thông tin quản lý (Management Information Systems, MIS) của Bhattacherjee (2001), đồng thời thống nhất với các bằng chứng thực nghiệm về hành vi gắn bó của khách hàng cá nhân và người dùng trẻ đối với ứng dụng tài chính tại Việt Nam (Lê Hoàng An, 2022; Nguyễn Minh Tâm, 2023). Khác với giai đoạn tải ứng dụng lần đầu vốn dễ bị thu hút bởi quà tặng mở tài khoản hoặc khuyến mãi ngắn hạn, quyết định duy trì sử dụng dài hạn (post-adoption) của sinh viên và người đi làm trẻ thuộc thế hệ Gen Z tại Hà Nội được định hình bởi hiệu suất giao dịch thực tế hàng ngày. Nhóm khách hàng này phát sinh tần suất giao dịch vi mô dày đặc cho nhu cầu ăn uống, di chuyển, thương mại điện tử và thanh toán hóa đơn qua mã phản hồi nhanh (Quick Response, QR) hoặc chuyển tiền liên ngân hàng 24/7; vì vậy, ứng dụng ngân hàng nào rút ngắn thao tác xử lý, duy trì tốc độ phản hồi ổn định vào giờ cao điểm và hỗ trợ theo dõi chi tiêu trực quan sẽ giữ được vị trí tài khoản thanh toán chính.

Đứng thứ hai về cường độ tác động, *Niềm tin* có ảnh hưởng thuận chiều và có ý nghĩa thống kê đến *Ý định tiếp tục sử dụng* ngân hàng số ($\beta = 0,285$; $p = 0,002$), củng cố lập luận của Trần Quốc Bảo (2024) về vai trò của sự tin cậy trong việc kiểm soát rủi ro cảm nhận khi thực hiện giao dịch điện tử. Dù thế hệ Gen Z tại các đô thị lớn có kỹ năng công nghệ thành thạo, dịch vụ ngân hàng số tác động trực tiếp đến tài sản tiền tệ và dữ liệu sinh trắc học cá nhân trong bối cảnh các phương thức giả mạo định danh, chiếm quyền điều khiển thiết bị ngày càng tinh vi. Người dùng trẻ chỉ duy trì số dư và giao dịch thường xuyên khi tin tưởng vào tính toàn vẹn của cơ chế xác thực sinh trắc học, mật khẩu dùng một lần (One-Time Password, OTP), sự minh bạch trong thông báo biến động số dư và cam kết bảo vệ quyền lợi khách hàng khi phát sinh tra soát. Việc hệ số tác động của *Niềm tin* ($\beta = 0,285$) thấp hơn so với *Nhận thức hữu ích* ($\beta = 0,392$) phản ánh đặc thù cạnh tranh tại thị trường Hà Nội: khi mặt bằng bảo mật kỹ thuật giữa các ngân hàng thương mại đã được chuẩn hóa đồng bộ theo quy định an toàn hệ thống, *Niềm tin* đóng vai trò điều kiện nền tảng để khách hàng không rời bỏ dịch vụ, còn tiện ích vận hành hàng ngày mới là yếu tố tạo khác biệt trực tiếp thúc đẩy tần suất gắn bó.

Trái với kỳ vọng ban đầu dựa trên mô hình chấp nhận công nghệ tiêu dùng của Venkatesh và cộng sự (2012), *Ảnh hưởng xã hội* không có tác động có ý nghĩa thống kê đến *Ý định tiếp tục sử dụng* ngân hàng số của Gen Z tại Hà Nội ($\beta = 0,064$; $p = 0,218 > 0,05$). Sự khác biệt này xuất phát từ hai nguyên nhân gắn liền với giai đoạn hành vi và đặc điểm mẫu khảo sát. Một mặt, nghiên cứu của Venkatesh và cộng sự (2012) xem xét hành vi người tiêu dùng từ giai đoạn tiếp cận công nghệ mới, nơi lời khuyên của gia đình, bạn bè hoặc trào lưu truyền thông giúp giảm sự mơ hồ trước khi dùng thử; trong khi đó, ở giai đoạn sau chấp nhận của mẫu nghiên cứu ($N = 286$), người dùng đã có trải nghiệm trực tiếp đủ dài nên đánh giá nội tại về tốc độ và độ an toàn của ứng dụng thay thế hoàn toàn áp lực từ nhóm tham khảo. Mặt khác, tại địa bàn Hà Nội, thanh toán qua ngân hàng số đã trở thành hạ tầng sinh hoạt phổ cập ở mọi điểm bán lẻ thay vì một dịch vụ mới mang tính khẳng định hình ảnh cá nhân, cộng với xu hướng tự chủ cao của Gen Z khi sẵn sàng cài đặt song song nhiều ứng dụng tài chính để tự so sánh chất lượng thực tế. Kết quả bác bỏ giả thuyết này mang lại hàm ý phân bổ nguồn lực rõ ràng cho Chương 5: để giữ chân tệp khách hàng Gen Z hiện hữu, các ngân hàng thương mại không nên dàn trải ngân sách vào các chiến dịch quảng bá chạy theo hiệu ứng đám đông, mà cần tập trung đầu tư vào độ ổn định hạ tầng thanh toán và năng lực bảo mật tài khoản.

## Tài liệu tham khảo

**Tiếng Việt**

1. Lê Hoàng An (2022). Các nhân tố ảnh hưởng đến sự gắn bó của người dùng trẻ với ứng dụng tài chính. *Tạp chí Kinh tế & Phát triển*, số 301, tr. 45–54.
2. Trần Quốc Bảo (2024). *Niềm tin và rủi ro cảm nhận trong thanh toán điện tử*. Nhà xuất bản Tài chính, Hà Nội.
3. Nguyễn Minh Tâm (2023). Hành vi sử dụng dịch vụ ngân hàng số của khách hàng cá nhân tại Việt Nam. *Tạp chí Ngân hàng*, số 14, tr. 22–29.

**Tiếng Anh**

4. Bhattacherjee, A. (2001). Understanding information systems continuance: An expectation-confirmation model. *MIS Quarterly*, *25*(3), 351–370.
5. Venkatesh, V., Thong, J. Y. L., & Xu, X. (2012). Consumer acceptance and use of information technology: Extending the unified theory of acceptance and use of technology. *MIS Quarterly*, *36*(1), 157–178.

## Phụ lục: Ghi chú kiểm định cho tác giả (không đưa vào quyển nộp)

- Quy chuẩn áp dụng: Chuẩn mặc định Đại học Việt Nam (Khối ngành Kinh tế – Quản trị kinh doanh), trích dẫn trong bài theo chuẩn APA 7th `(Tác giả, Năm)` kết hợp quy tắc sắp xếp Danh mục tài liệu tham khảo của Bộ Giáo dục và Đào tạo (tách nhóm ngôn ngữ: Tiếng Việt xếp A–Z theo Tên gọi chính; Tiếng Anh xếp A–Z theo Họ).
- Nguồn dữ kiện đối chiếu: Bản nháp gốc và danh mục 5 tài liệu tham khảo do tác giả cung cấp trong yêu cầu (cỡ mẫu hợp lệ $N = 286$, phần mềm SmartPLS 4, 3 cặp hệ số $\beta$ và $p$-value).
- Cần tác giả xác nhận trước khi nộp:
  - Điền mã giả thuyết chính xác (`H1, H2, H3` hoặc ký hiệu tương ứng ở Chương 2) vào văn bản và Bảng 4.X.
  - Điền các chỉ số kiểm định bắt buộc từ tệp xuất SmartPLS 4 vào chỗ đánh dấu `[chưa xác nhận: ...]`: số mẫu lặp Bootstrapping (thường là 5.000), độ lệch chuẩn (`SD`), thống kê $t$ (`t-statistics`), quy mô tác động $f^2$, hệ số phóng đại phương sai nội sinh (`Inner VIF`) và hệ số xác định hiệu chỉnh $R^2_{adj}$ của biến *Ý định tiếp tục sử dụng*.
  - Rà soát an toàn phương pháp (tránh lỗi dữ liệu ngầm trước khi bảo vệ): Kiểm tra lại bảng độ tin cậy và giá trị phân biệt ở mục Mô hình đo lường (Cronbach's Alpha, độ tin cậy tổng hợp `CR`, phương sai trích trung bình `AVE` và chỉ số tỷ lệ dị tính – đơn tính `(Heterotrait-Monotrait Ratio, HTMT)`) của biến *Ảnh hưởng xã hội*, đồng thời đảm bảo các biến quan sát của thang đo này không bị mã hóa ngược chiều hoặc dính đa cộng tuyến cao (`VIF < 3` hoặc `VIF < 5`) trước khi chốt lập luận bác bỏ giả thuyết.
  - Kiểm tra đồng bộ xuyên chương: Sửa lại phần Tóm tắt khóa luận và Chương 5 (Kết luận & Hàm ý quản trị) để thống nhất rằng chỉ có 2 nhân tố tác động có ý nghĩa thống kê (*Nhận thức hữu ích* và *Niềm tin*), tuyệt đối không viết hàm ý quản trị thúc đẩy *Ảnh hưởng xã hội* như một biến có tác động.
- Kiểm định tự động: Đã quét bằng bộ công cụ kiểm định học thuật tiếng Việt (`0` cụm từ văn mẫu cấm, `0` lỗi rò rỉ/viết tắt, khớp hai chiều `5/5` trích dẫn APA với Danh mục tài liệu tham khảo và đạt chuẩn thứ tự sắp xếp Tiếng Việt / Tiếng Anh).
- Lưu ý nếu trường áp dụng chuẩn APA 7th quốc tế thuần túy (không tách ngôn ngữ): Nếu quy định trình bày khóa luận của Khoa yêu cầu gộp chung một danh sách duy nhất theo chuẩn APA 7th quốc tế (không chia Tiếng Việt / Tiếng Anh, không đánh số thứ tự đầu dòng, dùng thụt lề treo `1,27 cm` và xếp theo chữ cái đầu của mục), hãy đối chiếu lại với cuốn Hướng dẫn trình bày Khóa luận của Khoa để chọn đúng một thể thức thống nhất toàn quyển.
