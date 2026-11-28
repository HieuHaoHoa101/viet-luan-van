## 3.4. Đánh giá hiệu năng xử lý đặt vé đồng thời

Mục này đánh giá khả năng ngăn đặt trùng chỗ và biến thiên độ trễ phản hồi của chức năng giữ chỗ tạm thời (`POST /api/v1/bookings/hold`) khi nhiều yêu cầu cùng nhắm vào một ghế duy nhất. Phép thử tập trung vào hai câu hỏi thực nghiệm: hệ thống có phát sinh phiếu đặt trùng khi tăng mức tranh chấp trên ghế trống cuối cùng hay không, và giới hạn thời gian chờ khóa phân tán tác động thế nào đến độ trễ đuôi cũng như tỷ lệ từ chối phục vụ tạm thời.

### 3.4.1. Môi trường thử nghiệm và kịch bản tạo tải

Thử nghiệm được thực hiện trên một máy vật lý trang bị vi xử lý Intel Core i5-12400F, bộ nhớ RAM 16 GB, chạy hệ điều hành Ubuntu 22.04. Hệ quản trị cơ sở dữ liệu PostgreSQL 16, Redis 7.2, dịch vụ ứng dụng xử lý đặt vé và công cụ tạo tải `k6` cùng vận hành trên máy thử nghiệm này. Việc đặt toàn bộ thành phần trên cùng một máy loại trừ biến động độ trễ mạng bên ngoài để quan sát trực tiếp hành vi tranh chấp tại tầng ứng dụng và cơ sở dữ liệu, song cũng đồng nghĩa bộ tạo tải `k6` chia sẻ tài nguyên CPU và bộ nhớ với chính các dịch vụ đang được đo.

Để kiểm soát truy cập đồng thời vào từng ghế của chuyến xe, endpoint `POST /api/v1/bookings/hold` sử dụng cơ chế khóa trên một thực thể Redis bằng lệnh nguyên tử `SET` kèm tùy chọn `NX` (chỉ tạo khóa khi khóa chưa tồn tại) và `PX` (đặt thời gian hiệu lực tính bằng mili-giây để khóa tự hủy nếu tiến trình giữ khóa gặp sự cố) theo tài liệu kỹ thuật của Redis [2]. Khi khóa của ghế đang bận, yêu cầu đến sau chỉ chờ tối đa 150 ms; quá ngưỡng chờ này mà chưa giành được khóa, dịch vụ trả ngay mã `503 Service Unavailable` để tránh tích tụ luồng chờ.

Kịch bản `k6` mô phỏng tình huống tranh chấp gay gắt nhất của nghiệp vụ giữ chỗ: toàn bộ người dùng ảo (Virtual User, VU) đồng loạt gửi yêu cầu giữ cùng 1 ghế trống cuối cùng của một chuyến xe ở hai mức tải là 50 VU và 200 VU. Kết quả đúng đắn về mặt nghiệp vụ đòi hỏi tối đa 1 yêu cầu nhận mã `201 Created`, số phiếu đặt trùng bằng 0, và các yêu cầu hợp lệ tiếp cận sau khi ghế đã chuyển sang trạng thái giữ chỗ nhận mã `409 Conflict`.

### 3.4.2. Kết quả đo thực nghiệm

Bảng 3.4 tổng hợp các chỉ số ghi nhận từ nhật ký chạy `k6` ở hai mức đồng thời 50 VU và 200 VU.

**Bảng 3.4.** Kết quả kiểm thử giữ chỗ đồng thời trên ghế trống cuối cùng tại `POST /api/v1/bookings/hold`

| Chỉ tiêu ghi nhận | Kịch bản 50 VU | Kịch bản 200 VU |
|---|---:|---:|
| Số phản hồi `201 Created` (giữ chỗ thành công) | 1 | 1 |
| Số phản hồi `409 Conflict` (ghế đã được giữ) | 49 | 199 |
| Số phản hồi `503 Service Unavailable` (hết ngưỡng chờ khóa 150 ms) | 0 | 6 |
| Số phiếu đặt trùng ghi nhận | 0 | 0 |
| Độ trễ phản hồi trung vị (`p50`) | 18,4 ms | — |
| Độ trễ phản hồi phân vị thứ 95 (`p95`) | 41,2 ms | 164,7 ms |

*Ghi chú: Số liệu do tác giả tổng hợp từ nhật ký chạy `k6` trên cùng cấu hình máy thử nghiệm. Độ trễ tính trên tập phản hồi HTTP của từng đợt đo; dấu “—” biểu thị độ trễ trung vị ở mức 200 VU chưa được trích xuất trong bản tổng hợp.*

Ở cả hai mức tải 50 VU và 200 VU, hệ thống đều ghi nhận đúng 1 phản hồi `201 Created` và không xuất hiện phiếu đặt trùng nào. Tại mức 50 VU, 49 yêu cầu còn lại nhận mã `409 Conflict` và không phát sinh trường hợp quá hạn chờ khóa Redis; một nửa số yêu cầu hoàn tất trong vòng 18,4 ms và 95% yêu cầu hoàn tất trong 41,2 ms, thấp hơn nhiều so với ngưỡng cắt chờ 150 ms.

Khi nâng mức đồng thời lên 200 VU trên cùng một ghế đích, điều kiện không đặt trùng vẫn được bảo toàn (1 mã `201`, 0 phiếu đặt trùng), nhưng chi phí xếp hàng tranh chấp lộ rõ ở phần đuôi phân phối thời gian đáp ứng. Độ trễ `p95` tăng từ 41,2 ms lên 164,7 ms (tăng thêm 123,5 ms, gấp khoảng 4,0 lần so với mức 50 VU), đồng thời xuất hiện 6 yêu cầu trả mã `503 Service Unavailable` do vượt ngưỡng chờ khóa 150 ms bên cạnh 199 phản hồi `409 Conflict` được ghi nhận. Giá trị `p95` (164,7 ms) cao hơn ngưỡng chờ khóa 150 ms do thời gian phản hồi toàn trình mà `k6` đo bao gồm cả thời gian tiếp nhận kết nối HTTP, xử lý tại tầng ứng dụng trước và sau bước kiểm tra khóa, chứ không chỉ riêng khoảng thời gian chờ khóa trên Redis.

### 3.4.3. Thảo luận cơ chế khóa phân tán và giới hạn thực nghiệm

Kết quả ở mức 200 VU phản ánh sự đánh đổi trực tiếp khi áp ngưỡng chờ khóa 150 ms cho một khóa chịu tranh chấp cao (hot key). Việc giới hạn thời gian chờ ở 150 ms giúp giải phóng sớm luồng xử lý của dịch vụ và ngăn thời gian đáp ứng kéo dài dây chuyền, nhưng đổi lại 6 yêu cầu nhận mã lỗi hạ tầng tạm thời (`503 Service Unavailable`) thay vì nhận kết luận nghiệp vụ tường minh rằng ghế đã có người giữ (`409 Conflict`). Về mặt thiết kế giao diện người dùng, hai mã trả về này cần được xử lý tách biệt: mã `409` cho phép kết luận ngay ghế không còn trống để gợi ý chọn ghế khác, còn mã `503` mới phản ánh tình trạng nghẽn khóa tạm thời tại thời điểm yêu cầu hết hạn chờ.

Bên cạnh đó, việc ghi nhận 0 phiếu đặt trùng trong hai đợt thử trên cần được diễn giải đúng trong phạm vi bảo đảm của mẫu khóa `SET ... NX PX` [2]. Theo phân tích của Kleppmann (2017) [1], khóa phân tán dựa trên thời gian hiệu lực (Time To Live, TTL) thích hợp để điều phối hiệu năng và hạn chế công việc trùng lặp, nhưng tự thân khóa trên Redis không đủ bảo đảm loại trừ tương hỗ tuyệt đối cho tính đúng đắn dữ liệu trong mọi kịch bản lỗi phân tán. Nếu tiến trình vừa giành được khóa bị chững lại lâu hơn tham số `PX` (chẳng hạn do tạm dừng thu gom rác bộ nhớ hoặc trễ lập lịch hệ điều hành), khóa trên Redis sẽ tự hết hạn và có thể được cấp cho một yêu cầu khác trước khi tiến trình đầu tiên kịp hoàn tất giao dịch ghi xuống cơ sở dữ liệu [1]; ngoài ra, mô hình một nút Redis chưa bao gồm rủi ro mất trạng thái khóa khi chuyển đổi dự phòng bất đồng bộ [1], [2]. Vì vậy, trong kiến trúc của đề tài, khóa Redis đóng vai trò lớp điều tiết tranh chấp sớm trên bộ nhớ đệm để giảm tải va chạm trực tiếp vào cơ sở dữ liệu, còn chốt chặn cuối cùng chống ghi trùng vẫn phải đặt ở kiểm tra trạng thái ghế và ràng buộc giao dịch trong PostgreSQL 16.

Về phạm vi khái quát hóa, các số đo độ trễ trong Bảng 3.4 chịu ảnh hưởng của môi trường giao tiếp nội bộ (`localhost`), nơi `k6`, dịch vụ đặt vé, PostgreSQL 16 và Redis 7.2 cùng chia sẻ một máy chủ Intel Core i5-12400F. Ở mức tải 50 VU, độ trễ trung vị 18,4 ms chưa bao gồm thời gian truyền dẫn mạng ngoài, cân bằng tải hay bắt tay TLS khi triển khai thực tế. Ngược lại, ở mức 200 VU, mức tăng `p95` lên 164,7 ms là kết quả cộng gộp của cả thời gian chờ tuần tự hóa trên một mã ghế duy nhất lẫn sự cạnh tranh CPU và lập lịch luồng giữa công cụ bắn tải `k6` với các tiến trình đích trên cùng máy; nhật ký hiện tại chưa tách riêng thời gian chờ Redis, thời gian truy vấn PostgreSQL và mức tải CPU nên chưa thể định lượng phần đóng góp riêng của từng nguyên nhân. Ngoài ra, kịch bản mới khảo sát trường hợp cực đoan khi toàn bộ yêu cầu dồn vào 1 ghế cuối cùng, chưa đo thông lượng tổng thể khi lưu lượng đặt vé phân bổ trên nhiều chuyến xe và nhiều ghế khác nhau.

---

### Ghi chú rà soát trước khi đưa vào bản nộp (ngoài phạm vi văn bản nộp)

1. **Đối chiếu tổng số phản hồi ở mức 200 VU (`1 + 199 + 6 = 206` phản hồi so với `200 VU`)**: Trong `k6`, `200 VU` là mức đồng thời, còn các mã `201`/`409`/`503` là số phản hồi HTTP (`http_reqs`). Bản nháp giữ nguyên đúng các con số bạn cung cấp và tránh tự suy ra tỷ lệ phần trăm lỗi khi chưa xác nhận mẫu số. Bạn nên mở lại đầu ra `k6` để kiểm tra `http_reqs`:
   - Nếu kịch bản chạy theo thời lượng hoặc có cơ chế gửi lại khi gặp `503` khiến tổng phản hồi thực sự là `206`, giữ nguyên số liệu trong Bảng 3.4 và nêu thêm tên executor của `k6` ở Mục 3.4.1.
   - Nếu mỗi VU chỉ gửi đúng 1 yêu cầu (`http_reqs = 200`) và con số `199` là do lấy `200 - 1` nhưng chưa trừ `6` yêu cầu `503`, hãy cập nhật lại số phản hồi `409` theo đúng log gốc (ví dụ `193`) trước khi chốt.
2. **Bổ sung các chỉ số còn khuyết từ log `k6`**: Điền thêm độ trễ trung vị (`med`/`p50`) của kịch bản `200 VU` vào Bảng 3.4; ghi rõ số lần lặp lại phép đo (1 lần chạy hay trung bình nhiều lần chạy) và kiểm tra xem `p95 = 164,7 ms` được `k6` tính trên toàn bộ `http_req_duration` hay đã tách theo mã trạng thái.
3. **Làm rõ hai tham số thời gian của khóa và ràng buộc ở PostgreSQL 16**: Trong mã nguồn `POST /api/v1/bookings/hold`, nên ghi cụ thể giá trị `PX` (thời gian sống của khóa trên Redis, ví dụ tính bằng giây/mili-giây) tách biệt với ngưỡng chờ lấy khóa `150 ms` ở tầng ứng dụng, đồng thời nêu rõ cơ chế khóa dòng hoặc ràng buộc duy nhất/câu lệnh `UPDATE` có điều kiện tại PostgreSQL 16 để khớp chặt với lập luận dẫn từ Kleppmann (2017) [1].
4. **Quy ước trình bày tạm thời**: Do khoa chưa có mẫu riêng, bản nháp dùng tiểu mục ba cấp (`3.4.1`–`3.4.3`), nhãn `Bảng 3.4`, dấu phẩy thập phân tiếng Việt (`18,4 ms`) và trích dẫn đánh số vuông `[1]`, `[2]` khớp với danh mục Tài liệu tham khảo hiện có của đồ án. Khi áp vào toàn quyển, bạn nhớ đồng bộ lại số thứ tự bảng theo các bảng trước đó trong Chương 3.
