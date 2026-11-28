## 3.4. Đánh giá hiệu năng xử lý đặt vé đồng thời

Bài toán đặt vé trực tuyến phát sinh rủi ro sai lệch dữ liệu cao nhất khi nhiều hành khách gửi yêu cầu giữ chỗ vào cùng thời điểm cho ghế trống cuối cùng của một chuyến xe. Thực nghiệm trong mục này kiểm chứng đồng thời hai chỉ tiêu của cơ chế khóa phân tán trên Redis 7.2 kết hợp giao dịch cơ sở dữ liệu (CSDL) PostgreSQL 16: khả năng loại trừ hiện tượng đặt trùng vé và mức biến thiên độ trễ phản hồi khi mật độ tranh chấp tăng từ 50 lên 200 luồng đồng thời.

### 3.4.1. Thiết lập môi trường và kịch bản kiểm thử tranh chấp

Toàn bộ phép đo được thực thi trên một máy chủ vật lý trang bị vi xử lý Intel Core i5-12400F, bộ nhớ RAM 16 GB, vận hành hệ điều hành Ubuntu 22.04. Trên máy thử nghiệm này, dịch vụ ứng dụng đặt vé, hệ quản trị CSDL PostgreSQL 16, kho lưu trữ khóa-giá trị trong bộ nhớ Redis 7.2 và công cụ phát tải k6 cùng hoạt động trên một môi trường phần cứng duy nhất. Cách bố trí đồng vị trí này loại bỏ sai số đường truyền mạng ngoài để tập trung đo lường chi phí đồng bộ hóa khóa và giao dịch nội bộ. Đổi lại, tiến trình tạo tải của k6 phải chia sẻ trực tiếp tài nguyên CPU và bộ nhớ với các dịch vụ đích trong suốt thời gian chạy kịch bản.

Kịch bản kiểm thử của k6 gửi đồng loạt yêu cầu HTTP tới điểm cuối `POST /api/v1/bookings/hold` trong trạng thái chuyến xe trên CSDL chỉ còn duy nhất một ghế trống. Để điều phối quyền truy cập trước khi mở giao dịch ghi xuống đĩa, tầng ứng dụng yêu cầu cấp khóa độc quyền theo mã định danh ghế trên Redis 7.2 bằng câu lệnh nguyên tử `SET ... NX PX` theo đặc tả khóa phân tán thực thể đơn của Redis [2]. Tham số `NX` bảo đảm khóa chỉ được khởi tạo khi chưa có tiến trình nào nắm giữ, còn tham số `PX` gắn thời gian sống (Time To Live, TTL) tính bằng mili-giây để khóa tự động giải phóng nếu tiến trình giữ khóa gặp sự cố bất thường. Đối với các yêu cầu đến khi khóa đang bận, hệ thống áp ngưỡng thời gian chờ lấy khóa tối đa là 150 ms; nếu quá mốc 150 ms mà chưa giành được khóa, yêu cầu bị ngắt sớm và nhận mã trạng thái 503 Service Unavailable. Phép đo được tiến hành lần lượt ở hai mức tải là 50 người dùng ảo (Virtual Users, VU) và 200 VU cùng tranh chấp trực diện trên chiếc ghế cuối cùng này.

### 3.4.2. Kết quả đo kiểm và phân tích cơ chế xử lý đồng thời

Các chỉ số ghi nhận từ nhật ký chạy k6 và đối chiếu trạng thái bản ghi sau kiểm thử ở hai mức tải 50 VU và 200 VU được tổng hợp tại Bảng 3.4. Hai nhóm đại lượng được theo dõi song song gồm kết quả phân loại mã phản hồi nghiệp vụ (201 Created, 409 Conflict, 503 Service Unavailable kèm số phiếu đặt trùng trong CSDL) và phân phối độ trễ phản hồi theo trung vị (p50) cùng phân vị thứ 95 (p95).

Bảng 3.4. Kết quả kiểm thử giữ chỗ đồng thời cho ghế trống cuối cùng tại điểm cuối `POST /api/v1/bookings/hold`

| Chỉ tiêu ghi nhận | Mức tải 50 VU | Mức tải 200 VU |
| --- | --- | --- |
| Số yêu cầu giữ chỗ thành công (201 Created) | 1 | 1 |
| Số yêu cầu từ chối do xung đột trạng thái ghế (409 Conflict) | 49 | 199 |
| Số yêu cầu hết thời gian chờ khóa Redis (503 Service Unavailable) | 0 | 6 |
| Số phiếu đặt trùng ghi nhận trong CSDL | 0 | 0 |
| Độ trễ phản hồi trung vị p50 (ms) | 18,4 | – |
| Độ trễ phản hồi phân vị thứ 95 p95 (ms) | 41,2 | 164,7 |

Về tính đúng đắn nghiệp vụ, cả hai kịch bản 50 VU và 200 VU đều ghi nhận duy nhất 1 phản hồi 201 Created và 0 phiếu đặt trùng trong PostgreSQL 16. Khi các luồng yêu cầu chạm tới `POST /api/v1/bookings/hold` cùng lúc, thao tác nguyên tử `SET ... NX PX` trên Redis 7.2 [2] chặn ngay ở tầng bộ nhớ, chỉ cho phép một tiến trình duy nhất bước vào vùng găng để cập nhật trạng thái giữ chỗ; các yêu cầu tiếp cận sau khi ghế đã đổi trạng thái đều nhận phản hồi 409 Conflict. Tuy nhiên, theo phân tích của Kleppmann (2017) [1], khóa phân tán có thời hạn tự hủy trên Redis chủ yếu giải quyết bài toán hiệu suất (ngăn hàng trăm luồng mở giao dịch CSDL dư thừa) chứ không tự mình bảo đảm an toàn tuyệt đối trong mọi kịch bản trễ tiến trình. Nếu tiến trình giữ khóa bị tạm dừng đột ngột vượt quá thời hạn `PX`, khóa trên Redis có thể hết hạn sớm và cấp tiếp cho tiến trình khác trước khi giao dịch đầu tiên kết thúc [1]. Do đó, kết quả 0 phiếu đặt trùng đạt được nhờ cơ chế bảo vệ hai lớp: khóa Redis tuần tự hóa yêu cầu ở vòng ngoài và giao dịch PostgreSQL 16 kiểm tra điều kiện trạng thái ghế ở bước ghi cuối cùng.

Về phân phối độ trễ, ở mức tải 50 VU, một nửa số yêu cầu hoàn tất trong 18,4 ms (p50) và 95% số yêu cầu kết thúc trong vòng 41,2 ms (p95). Toàn bộ quá trình tranh chấp và trả mã từ chối diễn ra thấp hơn nhiều so với ngưỡng cắt chờ 150 ms nên không phát sinh yêu cầu nào bị quá hạn khóa (0 mã 503). Khi nâng tải lên 200 VU trên cùng một khóa ghế duy nhất, độ trễ p95 tăng lên 164,7 ms (tăng thêm 123,5 ms, gấp khoảng 4,0 lần so với mức 50 VU) và xuất hiện 6 yêu cầu nhận mã 503 Service Unavailable sau khi chạm ngưỡng chờ khóa 150 ms. Việc giá trị p95 (164,7 ms) vượt cao hơn mốc chờ khóa 150 ms xuất phát từ cách đo thời gian phản hồi toàn trình HTTP của k6: tổng thời gian này cộng dồn cả khâu thiết lập và xếp hàng kết nối, phân tích yêu cầu tại tầng ứng dụng, thời gian chờ khóa Redis tối đa 150 ms và khâu đóng gói phản hồi (hoặc cộng thêm thời gian thực thi câu lệnh trên PostgreSQL 16 đối với luồng giành được khóa sát hạn chờ). Song song đó, việc chạy chung công cụ k6 với ứng dụng, PostgreSQL 16 và Redis 7.2 trên cùng vi xử lý Intel Core i5-12400F có thể làm gia tăng tranh chấp lập lịch CPU và chi phí chuyển ngữ cảnh ở mốc 200 VU, góp phần kéo giãn phần đuôi của phân phối độ trễ.

Sự xuất hiện của 6 phản hồi 503 Service Unavailable ở mức 200 VU bộc lộ rõ đánh đổi thiết kế khi đặt ngưỡng chờ khóa ngắn 150 ms. Cơ chế ngắt chờ chủ động này chấp nhận từ chối tạm thời một số ít yêu cầu trong khoảnh khắc xung đột đỉnh điểm để giải phóng sớm luồng xử lý ứng dụng, ngăn nguy cơ nghẽn vùng kết nối CSDL và bảo vệ các tác vụ tra cứu chuyến xe khác trên cùng hệ thống. Dù vậy, xét riêng kịch bản tranh chấp ghế cuối cùng, một khi yêu cầu đầu tiên đã chuyển trạng thái ghế sang giữ chỗ thành công (201 Created), mọi yêu cầu còn lại về mặt nghiệp vụ đều không còn cơ hội đặt được ghế đó. Việc vẫn có 6 yêu cầu phải chờ hết 150 ms mới bị ngắt sang mã 503 thay vì nhận ngay mã 409 Conflict cho thấy chu kỳ kiểm tra lại trạng thái ghế giữa các lần thử lấy khóa vẫn còn độ trễ dư thừa.

### 3.4.3. Giới hạn thực nghiệm và hướng tối ưu hóa

Kết quả đo hiện tại tồn tại hai giới hạn phương pháp cần lưu ý khi diễn giải sang môi trường vận hành thực tế. Cấu hình đặt k6 cùng máy vật lý với PostgreSQL 16 và Redis 7.2 trên Ubuntu 22.04 chưa tách bạch được mức tiêu thụ CPU của bộ phát tải khỏi dịch vụ đặt vé, đồng thời chưa tính đến độ trễ truyền dẫn mạng giữa máy chủ ứng dụng, máy chủ Redis và máy chủ CSDL. Phép đo hiện tại cũng mới tập trung vào kịch bản tranh chấp cực đoan trên một ghế đơn lẻ với một thực thể Redis duy nhất, chưa khảo sát tải đặt vé phân tán trên nhiều ghế đồng thời hoặc kịch bản sự cố nút Redis trong kiến trúc phân cụm [1], [2].

Từ các điểm nghẽn đã phân tích ở mức tải 200 VU, ba hướng cải tiến kỹ thuật trực tiếp có thể triển khai và đo kiểm định lượng trong bước tiếp theo:
- Bổ sung bước kiểm tra nhanh trạng thái ghế đã giữ trong bộ nhớ đệm trước và giữa các nhịp chờ khóa tại điểm cuối `POST /api/v1/bookings/hold`, giúp trả ngay mã 409 Conflict khi ghế vừa có người giữ thành công thay vì để luồng chờ chạm trần 150 ms rồi sinh mã 503 Service Unavailable.
- Điều chỉnh thuật toán thử lấy lại khóa theo hướng tăng dần khoảng nghỉ kèm độ lệch ngẫu nhiên để giảm va chạm đồng pha trên Redis 7.2, đồng thời gắn mã tuần tự rào chắn (fencing token) hoặc ràng buộc kiểm tra phiên bản trạng thái trực tiếp trong câu lệnh cập nhật của PostgreSQL 16 theo khuyến nghị của Kleppmann (2017) [1] và thực thi mở khóa an toàn bằng kịch bản Lua kiểm khớp định danh chủ sở hữu khóa [2].
- Tách riêng công cụ k6 sang máy phát tải độc lập qua mạng nội bộ, ghi nhận bổ sung chỉ số p50 ở mức 200 VU, mức chiếm dụng CPU/RAM và tách riêng phân phối độ trễ theo từng nhóm mã phản hồi (201, 409, 503) để xác định chính xác ngưỡng chịu tải thực của dịch vụ.

---

## Ghi chú kiểm định cho tác giả (dùng để đối chiếu tệp gốc, không dán vào quyển)

### 1. Cấu hình trình bày tạm thời đang áp dụng

Do Khoa chưa có quy định trình bày riêng, bản thảo Mục 3.4 ở trên đang áp dụng Chuẩn mặc định các trường đại học Việt Nam cho khối ngành Kỹ thuật và CNTT: khổ giấy A4 dọc, phông chữ Times New Roman cỡ 13 pt, giãn dòng 1,5 lines, lề trái 3,0 cm và lề phải/trên/dưới 2,0 cm, văn phong khách quan vô nhân xưng, trích dẫn trong bài theo chuẩn IEEE đánh số ngoặc vuông `[1]`, `[2]`. Vì chỉ soạn một mục lẻ thuộc Chương 3 nên văn bản không chèn lặp lại mục danh mục nguồn tham khảo ở cuối đoạn. Trước khi đóng quyển, tác giả cần đối chiếu lại quy định chính thức của Khoa về cách đánh số Bảng 3.4, phân cấp tiêu đề và danh mục chữ viết tắt (`CSDL`, `TTL`, `VU`).

### 2. Điểm bất thường cần kiểm tra ngay trong tệp nhật ký k6 gốc (206 phản hồi so với 200 VU)

Ở kịch bản 50 VU, tổng số mã phản hồi khớp đúng với số người dùng ảo (`1 + 49 + 0 = 50`). Tuy nhiên, ở kịch bản 200 VU, tổng các mã phản hồi được thống kê là `1 + 199 + 6 = 206` lượt, dư đúng `6` lượt yêu cầu HTTP so với con số `200 VU`. Do chưa mở trực tiếp tệp xuất kết quả của k6 và mã kịch bản kiểm thử, phần chính văn Mục 3.4 chỉ ghi nhận trung thực số đếm thô của từng mã phản hồi (`1`, `199`, `6`), tuyệt đối không tự chia tỷ lệ phần trăm trên mẫu số `200` hay `206` và không khẳng định nguyên nhân sinh thêm `6` lượt gọi như dữ kiện đã đo.

Tác giả cần mở tệp nhật ký gốc của k6 kiểm tra hai chỉ số `http_reqs` và `iterations` để xác minh một trong ba khả năng sau:
- Khả năng 1 (Cơ chế tự động thử lại): Kịch bản k6 hoặc thư viện gọi HTTP có cấu hình thử lại khi gặp lỗi `503 Service Unavailable`. Khi đó, 6 luồng bị cắt chờ ở mốc 150 ms gửi lại thêm 1 yêu cầu và nhận mã `409 Conflict` (do ghế đã được giữ thành công), làm tổng `http_reqs` tăng lên `206` (gồm `1` mã 201, `193 + 6 = 199` mã 409 và `6` mã 503).
- Khả năng 2 (Chế độ điều phối vòng lặp của k6): Kịch bản dùng bộ điều phối theo thời lượng như `constant-vus` hoặc `ramping-vus` thay vì cố định đúng 1 lượt mỗi người dùng ảo (`per-vu-iterations`), khiến 6 VU hoàn tất sớm kịp phát thêm lượt gọi thứ hai trong cửa sổ đo.
- Khả năng 3 (Nhầm lẫn khi đọc tóm tắt thủ công): Tổng số yêu cầu thực tế trong log đúng bằng `200` (gồm `1` mã 201, `193` mã 409 và `6` mã 503), nhưng khi tổng hợp nhanh đã lấy `200 - 1 = 199` gán cho mã 409 rồi cộng tiếp 6 mã 503.

Sau khi xác nhận từ tệp log gốc, tác giả cập nhật con số chuẩn xác vào Bảng 3.4 và bổ sung một câu mô tả rõ chế độ `executor` của k6 tại Mục 3.4.1.

### 3. Bổ sung số đo còn khuyết và phân biệt hai thông số thời gian của khóa

- Bổ sung độ trễ trung vị `p50` của mức tải 200 VU: Hiện tại Bảng 3.4 đang điền dấu gạch ngang `–` tại ô `p50` của mức 200 VU do số liệu đầu vào chưa cung cấp. Tác giả nên lấy giá trị `med` (`p50`) của trường `http_req_duration` từ nhật ký k6 điền vào bảng để phép so sánh đối xứng hoàn toàn với mức 50 VU. Nếu log k6 có tách nhóm theo thẻ trạng thái HTTP, nên ghi chú thêm độ trễ riêng của yêu cầu `201 Created` và nhóm `409 Conflict` vì chỉ số gộp đang trộn lẫn cả các luồng bị ngắt ở mốc 150 ms.
- Phân biệt ngưỡng chờ lấy khóa và thời hạn sống của khóa trên Redis: Trong phần mô tả đầu vào, cụm từ TTL chờ 150 ms đã được chuẩn hóa lại thành ngưỡng thời gian chờ lấy khóa tối đa 150 ms của yêu cầu. Trong mã nguồn thực tế, tác giả cần kiểm tra và nêu rõ thêm giá trị tham số `PX` trong câu lệnh `SET ... NX PX` (thời hạn tự hủy của khóa trên Redis, thường đặt lớn hơn thời gian thực thi giao dịch PostgreSQL 16, chẳng hạn vài trăm mili-giây đến vài giây) để Hội đồng không hiểu nhầm bản thân khóa trên Redis tự hủy sau 150 ms.

### 4. Đối chiếu mã nguồn thực tế với các nguồn dẫn chiếu `[1]` và `[2]`

- Đối chiếu với tài liệu Redis `[2]`: Kiểm tra thao tác mở khóa trong mã nguồn đã thực thi bằng kịch bản Lua kiểm khớp giá trị ngẫu nhiên định danh chủ sở hữu khóa trước khi gọi lệnh `DEL` hay chưa. Nếu mới xóa khóa trực tiếp bằng `DEL` theo tên khóa, cần cập nhật mã nguồn hoặc nêu trung thực tại Mục 3.4.3 để tránh bị phản biện bắt lỗi xóa nhầm khóa của tiến trình khác khi khóa cũ hết hạn.
- Đối chiếu với bài phân tích của Kleppmann (2017) `[1]`: Kiểm tra chính xác cơ chế khóa hoặc ràng buộc tại tầng PostgreSQL 16 trong dự án (ví dụ ràng buộc `UNIQUE` trên cặp mã chuyến xe và mã ghế, câu lệnh `UPDATE ... WHERE` kiểm tra trạng thái ghế trống nguyên tử, hoặc khóa dòng `SELECT ... FOR UPDATE`) để ghi đích danh tên bảng và ràng buộc thật của đồ án vào đoạn phân tích thứ nhất dưới Bảng 3.4.
