Dưới đây là bản nháp **Mục 3.4** được biên soạn sát theo số liệu log thực nghiệm của bạn. Do khoa chưa có quy định trình bày riêng, mình đề xuất chia thành ba tiểu mục (`3.4.1`–`3.4.3`), dùng định dạng bảng đánh số tạm là `Bảng 3.x`, dấu phẩy thập phân theo thông lệ tiếng Việt và giữ nguyên kiểu trích dẫn đánh số `[1]`, `[2]` theo danh mục tài liệu tham khảo hiện có. Các điểm cần đối chiếu lại với tệp log k6 hoặc mã nguồn được đánh dấu `[chưa xác nhận: ...]` ngay tại vị trí liên quan để bạn rà trước khi đưa vào bản chính.

---

## 3.4. Đánh giá hiệu năng xử lý đặt vé đồng thời

### 3.4.1. Môi trường và kịch bản thử nghiệm

Thử nghiệm được thực hiện nhằm kiểm tra khả năng loại trừ đặt trùng ghế và đo độ trễ phản hồi của chức năng giữ chỗ khi nhiều người dùng cùng gửi yêu cầu vào một thời điểm. Toàn bộ môi trường đo được khởi chạy trên một máy vật lý duy nhất với cấu hình phần cứng và phần mềm như sau:

- **Vi xử lý và bộ nhớ:** Intel Core i5-12400F, RAM 16 GB.
- **Hệ điều hành:** Ubuntu 22.04.
- **Dịch vụ dữ liệu và bộ nhớ đệm:** PostgreSQL 16 và Redis 7.2.
- **Dịch vụ ứng dụng:** `[chưa xác nhận: ngôn ngữ/framework backend, cấu hình worker/connection pool]`.
- **Công cụ tạo tải:** k6 chạy cục bộ trên cùng máy với dịch vụ đích, gửi yêu cầu qua giao tiếp mạng nội bộ (loopback).

Đối tượng kiểm thử là endpoint `POST /api/v1/bookings/hold` trong kịch bản tranh chấp giữ chỗ **01 ghế trống cuối cùng** của một chuyến xe. Để ngăn nhiều giao dịch cùng chuyển trạng thái một ghế, hệ thống cấp khóa phân tán trên một thực thể Redis cho từng định danh ghế bằng lệnh nguyên tử `SET <khóa_ghế> <giá_trị_định_danh> NX PX <thời_gian_sống>` theo tài liệu kỹ thuật của Redis [2] `[chưa xác nhận: giá trị PX cụ thể của khóa, đơn vị ms]`. Khi một yêu cầu chưa lấy được khóa ngay, tiến trình xử lý chờ và thử lại trong thời gian tối đa (TTL chờ khóa) là 150 ms `[chưa xác nhận: chu kỳ thử lại giữa các lần hỏi khóa]`:

1. Nếu lấy được khóa và ghế còn trống, hệ thống ghi nhận giữ chỗ và trả về mã `201 Created`.
2. Nếu lấy được khóa (hoặc kiểm tra trạng thái sau khi khóa trước đó được giải phóng) nhưng ghế đã chuyển sang trạng thái đang giữ chỗ, hệ thống từ chối yêu cầu với mã `409 Conflict`.
3. Nếu hết ngưỡng chờ 150 ms mà vẫn chưa giành được khóa trên Redis, hệ thống dừng chờ và trả về mã `503 Service Unavailable`.

Bài đo được thực thi ở hai mức tải đồng thời là **50 người dùng ảo (Virtual Users – VU)** và **200 VU** `[chưa xác nhận: chế độ thực thi k6 là mỗi VU gửi đúng 1 yêu cầu đồng thời (per-vu-iterations = 1) hay cấu hình khác; số lần lặp lại kịch bản]`.

### 3.4.2. Kết quả đo lường và phân tích

Kết quả thu thập từ nhật ký chạy k6 và đối chiếu trạng thái bản ghi giữ chỗ sau thử nghiệm được tổng hợp tại Bảng 3.x.

**Bảng 3.x.** Kết quả kiểm thử đặt đồng thời 01 ghế cuối cùng trên endpoint `POST /api/v1/bookings/hold` (đề xuất định dạng bảng)

| Chỉ số đo lường | Mức tải 50 VU | Mức tải 200 VU |
|---|---|---|
| Số yêu cầu giữ chỗ thành công (`201 Created`) | 1 | 1 |
| Số yêu cầu từ chối do ghế đã được giữ (`409 Conflict`) | 49 | 199 `[chưa xác nhận: xem ghi chú 1]` |
| Số yêu cầu hết thời gian chờ khóa Redis sau 150 ms (`503 Service Unavailable`) | 0 | 6 `[chưa xác nhận: xem ghi chú 1]` |
| Số phiếu đặt trùng ghi nhận trong hệ thống | 0 | 0 |
| Độ trễ trung vị (p50) | 18,4 ms | `[chưa xác nhận: bổ sung p50 từ log k6]` |
| Độ trễ phân vị thứ 95 (p95) | 41,2 ms | 164,7 ms |

Từ số liệu ở Bảng 3.x, có thể rút ra hai nhận xét chính gắn với điều kiện đo:

**Thứ nhất, về tính đúng đắn trong điều kiện tranh chấp đồng thời:** Ở cả hai mức tải 50 VU và 200 VU, hệ thống chỉ chấp nhận đúng 01 yêu cầu giữ chỗ thành công (`201 Created`) và không phát sinh phiếu đặt trùng nào. Tại mức 50 VU, toàn bộ 49 yêu cầu còn lại đều hoàn tất bước kiểm tra trạng thái trong phạm vi thời gian cho phép và nhận phản hồi nghiệp vụ `409 Conflict`, không có yêu cầu nào bị ngắt do quá hạn chờ khóa. Điều này cho thấy thao tác `SET ... NX PX` trên Redis [2] đã tuần tự hóa được các luồng truy cập vào cùng một mã ghế trong phạm vi thử nghiệm.

**Thứ hai, về sự gia tăng độ trễ đuôi và hiện tượng quá hạn chờ khóa ở mức tải cao:** Khi số lượng người dùng ảo đồng thời tăng gấp 4 lần (từ 50 VU lên 200 VU), độ trễ phân vị thứ 95 (p95) tăng từ 41,2 ms lên 164,7 ms (gấp khoảng 4,0 lần). Do thời gian chờ lấy khóa tối đa được cấu hình cố định ở mức 150 ms, phần đuôi của phân phối thời gian phản hồi tại mức 200 VU đã vượt quá ngưỡng chờ này (p95 đạt 164,7 ms > 150 ms). Hệ quả trực tiếp là có 6 yêu cầu không lấy được khóa trước hạn 150 ms và phải nhận mã `503 Service Unavailable` thay vì nhận kết quả kiểm tra nghiệp vụ `409 Conflict`. Đây là sự đánh đổi giữa việc giới hạn thời gian giữ kết nối chờ khóa (nhằm tránh nghẽn luồng xử lý của máy chủ ứng dụng) với tỷ lệ yêu cầu bị từ chối sớm khi xảy ra tranh chấp cục bộ cao trên cùng một tài nguyên.

### 3.4.3. Giới hạn của thiết lập thử nghiệm và cơ chế khóa

Khi diễn giải các kết quả trên, cần lưu ý hai giới hạn về môi trường đo và kiến trúc đồng bộ:

- **Ảnh hưởng của việc đặt chung môi trường tạo tải và dịch vụ trên một máy:** Trong đợt đo này, k6, dịch vụ ứng dụng, PostgreSQL 16 và Redis 7.2 cùng chia sẻ tài nguyên CPU Intel Core i5-12400F và 16 GB RAM. Một mặt, giao tiếp qua giao diện loopback loại bỏ độ trễ truyền dẫn mạng vật lý giữa các tầng, khiến độ trễ đo được ở mức tải thấp (trung vị 18,4 ms ở 50 VU) có thể thấp hơn so với môi trường triển khai tách rời các máy chủ. Mặt khác, ở mức 200 VU, bản thân tiến trình phát tải k6 cũng cạnh tranh chu kỳ CPU và lập lịch hệ điều hành với Redis và PostgreSQL, góp phần làm tăng độ trễ đuôi p95.
- **Phạm vi bảo đảm của khóa phân tán trên một nút Redis:** Theo phân tích của Kleppmann [1], khóa phân tán dựa trên thời gian thuê hữu hạn (`PX`) mà không đi kèm cơ chế kiểm chứng thứ tự ghi ở tầng lưu trữ (chẳng hạn fencing token) phù hợp cho mục đích điều phối hiệu năng (tránh việc hàng trăm giao dịch cùng lúc ghi xuống cơ sở dữ liệu), nhưng tự thân khóa Redis không đủ để bảo đảm tính loại trừ tuyệt đối trong mọi kịch bản lỗi. Cụ thể, nếu tiến trình giữ khóa bị tạm dừng quá thời hạn `PX` trước khi hoàn tất giao dịch ghi, hoặc khi thực thể Redis đơn lẻ gặp sự cố mất trạng thái khóa, hai luồng xử lý vẫn có nguy cơ chồng lấn. Do đó, khóa `SET NX PX` [2] trong hệ thống đóng vai trò chốt chặn giảm tranh chấp ở tầng ứng dụng, còn tính toàn vẹn dữ liệu cuối cùng cần được bảo vệ bổ sung bởi cơ chế giao dịch và ràng buộc dữ liệu tại PostgreSQL 16 `[chưa xác nhận: nêu cụ thể ràng buộc UNIQUE hoặc câu lệnh kiểm tra – cập nhật nguyên tử đang cài đặt trong PostgreSQL của đồ án]`.

---

## Ghi chú dành cho tác giả trước khi chốt bản nộp

1. **Kiểm tra lại tổng số mã phản hồi ở kịch bản 200 VU (`[chưa xác nhận: xem ghi chú 1]`):** Trong ghi chú đầu vào, mức 200 VU đang ghi nhận `1 mã 201`, `199 mã 409` (tổng đã đủ 200 phản hồi) nhưng đồng thời có thêm `6 yêu cầu trả 503 Service Unavailable`. Bạn cần mở lại log k6 tối qua để chốt đúng một trong hai trường hợp:
   - *Trường hợp A (tổng đúng 200 yêu cầu):* 1 yêu cầu `201`, **193** yêu cầu `409` và 6 yêu cầu `503`.
   - *Trường hợp B (tổng 206 yêu cầu):* kịch bản k6 chạy theo thời lượng (duration) hoặc client có cơ chế gửi thử lại (retry) sau khi gặp lỗi, dẫn đến tổng số lượt gọi HTTP lớn hơn 200. Nếu rơi vào trường hợp B, cần ghi rõ tổng số HTTP requests trong bảng.
2. **Bổ sung số đo còn khuyết trong bảng:** Điền thêm **độ trễ trung vị (p50)** ở mức 200 VU (và `p99` hoặc `avg` nếu log k6 có xuất và bạn muốn bảng cân đối hơn). Tại mức 50 VU, nếu log xác nhận 0 lỗi `503`, giữ nguyên giá trị `0`; nếu chưa tách riêng bộ đếm mã `503` ở kịch bản 50 VU, kiểm tra lại mục `http_req_failed` / bộ đếm status code của k6.
3. **Bổ sung tham số cấu hình để người chấm có thể tái lập phép đo:**
   - Ngôn ngữ/framework của dịch vụ API, số worker/thread và kích thước connection pool tới PostgreSQL/Redis.
   - Giá trị TTL của khóa `PX` (ví dụ `PX 3000` hay `PX 5000` ms), cơ chế giải phóng khóa (có dùng Lua script kiểm tra định danh chủ khóa khi xóa theo khuyến nghị trong tài liệu Redis [2] hay không) và khoảng nghỉ giữa các lần thử lấy lại khóa trong cửa sổ 150 ms.
   - Kiểu executor của k6 (`per-vu-iterations`, `shared-iterations`, hay `ramping-vus`) và số lần chạy lặp lại kịch bản.
4. **Rà soát khớp nối trích dẫn `[1]` và `[2]`:**
   - Kiểm tra danh mục Tài liệu tham khảo để chắc chắn `[1]` ứng với bài viết năm 2017 của Martin Kleppmann (*How to do distributed locking*) và `[2]` ứng với tài liệu chính thức của Redis về lệnh `SET` / *Distributed Locks with Redis*.
   - Xác nhận lại tầng PostgreSQL 16 trong mã nguồn của bạn đang dùng cơ chế nào để chặn đặt trùng nếu khóa Redis hết hạn (ví dụ `UNIQUE` index từng phần theo trạng thái vé, `SELECT ... FOR UPDATE`, hay cập nhật có điều kiện `WHERE status = 'AVAILABLE'`) để điền vào dấu `[chưa xác nhận]` cuối Mục 3.4.3.
