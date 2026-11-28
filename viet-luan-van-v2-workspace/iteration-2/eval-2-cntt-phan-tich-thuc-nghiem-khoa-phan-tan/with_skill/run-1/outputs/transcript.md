# Execution Transcript — viet-luan-van-v2

## Eval Prompt

> Mình đang làm ĐATN ngành Kỹ thuật phần mềm (chưa có mẫu riêng của khoa), viết giúp mình Mục 3.4 'Đánh giá hiệu năng xử lý đặt vé đồng thời' từ log đo thật vừa chạy tối qua nhé:
> - Máy thử nghiệm: Intel Core i5-12400F, RAM 16 GB, Ubuntu 22.04, PostgreSQL 16 + Redis 7.2 chạy cùng máy với k6.
> - Kịch bản k6 giữ chỗ 1 ghế cuối cùng của chuyến xe (endpoint POST /api/v1/bookings/hold): chạy 50 người dùng ảo (VU) thì 1 yêu cầu thành công 201, 49 yêu cầu trả 409 Conflict, độ trễ trung vị 18,4 ms, p95 = 41,2 ms, 0 phiếu đặt trùng; nâng lên 200 VU thì vẫn 0 phiếu đặt trùng (1 mã 201, 199 mã 409) nhưng p95 tăng lên 164,7 ms và có 6 yêu cầu hết thời gian chờ khóa Redis (503 Service Unavailable sau TTL chờ 150 ms).
> - Mình dùng khóa phân tán SET NX PX theo tài liệu Redis [2] và bài của Kleppmann (2017) [1] trong danh mục TLTK đang có. Đừng viết kiểu văn mẫu AI nhé.

## Skill Files Read (`D:\DoAnTN\.claude\skills\viet-luan-van-v2`)

1. `SKILL.md` — Quy tắc tổng thể Rule 0 (tách văn bản luận văn và phần ghi chú kiểm định cuối bài, áp dụng Chuẩn mặc định ĐH Việt Nam khi chưa có mẫu khoa), Định tuyến theo điểm vào và 3 bước kiểm soát chất lượng.
2. `references/yeu-cau-va-khung-nganh.md` — Chuẩn mặc định ĐH Việt Nam (phân cấp tiêu đề tối đa 4 cấp, viết hoa chữ cái đầu, số thập phân dấu phẩy, chuẩn trích dẫn IEEE cho khối Kỹ thuật/CNTT) và quy tắc viết Chương Thực nghiệm/Đánh giá (đoạn dẫn trước bảng + phân tích 3 lớp sau bảng).
3. `references/tu-du-lieu-den-lap-luan.md` — Kiểm toán chuỗi mẫu số (`VU` đồng thời vs tổng phản hồi HTTP `http_reqs`), đối chiếu đồng thời số tuyệt đối và tỷ trọng / điểm phần trăm, hiệu chỉnh cấp độ chắc chắn của phát biểu (*Epistemic Calibration*).
4. `references/van-phong-va-chong-mui-ai.md` — Loại bỏ 8 nhóm sáo ngữ AI tiếng Việt, quy tắc bảng số liệu định lượng có cột biến động ($\Delta$), giải nghĩa từ viết tắt lần đầu và dấu câu học thuật.
5. `references/trich-dan-va-liem-chinh.md` — Quy chuẩn trích dẫn IEEE hai chiều và kiểm tra 7 lỗi ngụy tạo nghiên cứu AI (`FM1`–`FM7`, đặc biệt `FM2` chống gán sai quan điểm nguồn của Kleppmann `[1]` và `FM3` không tự bịa chỉ số khuyết `p50` ở 200 VU).
6. `references/kiem-dinh-phan-bien-va-bao-ve.md` — Khung tư duy 4 lớp nâng chiều sâu phân tích từ mức 7 lên 9 điểm (Cơ chế → Đánh đổi thiết kế → Ngưỡng suy giảm/bất thường số đo → Giới hạn & Hướng tối ưu nối thẳng) và góc nhìn *Devil's Advocate*.
7. `references/trinh-bay-word-latex-va-ban-giao.md` — Quy chuẩn đặt tên Bảng phía trên bảng, dấu gạch ngang `–` cho ô không có dữ liệu, không ghi `Nguồn: tác giả.` thừa dưới bảng thực nghiệm tự đo.
8. `scripts/check_academic_vn.py` & `scripts/check_citations_vn.py` — Đọc tham số CLI và quy tắc kiểm tra tự động.

## Scripts Executed

1. Kiểm tra văn phong học thuật tiếng Việt, từ viết tắt và quy chuẩn nghiêm ngặt:
   ```powershell
   python -X utf8 "D:\DoAnTN\.claude\skills\viet-luan-van-v2\scripts\check_academic_vn.py" "D:\DoAnTN\.claude\skills\viet-luan-van-v2-workspace\iteration-2\eval-2-cntt-phan-tich-thuc-nghiem-khoa-phan-tan\with_skill\run-1\outputs\ket_qua.md" --check-abbreviations --strict-house-style --json
   ```
   - Lượt chạy 1: `finding_count: 0`, `style_warning_count: 1` (cảnh báo cú pháp mở ngoặc giải nghĩa `TTL` ở dòng 5) → Đã chỉnh lại cú pháp giải nghĩa `(*Time-To-Live*, TTL)` và sửa lỗi gõ chữ ở dòng 7.
   - Lượt chạy 2 (sau khi sửa): `status: "PASS"`, `finding_count: 0`, `style_warning_count: 0`.

2. Kiểm khớp hai chiều trích dẫn IEEE và Danh mục Tài liệu tham khảo:
   ```powershell
   python -X utf8 "D:\DoAnTN\.claude\skills\viet-luan-van-v2\scripts\check_citations_vn.py" "D:\DoAnTN\.claude\skills\viet-luan-van-v2-workspace\iteration-2\eval-2-cntt-phan-tich-thuc-nghiem-khoa-phan-tan\with_skill\run-1\outputs\ket_qua.md" --style auto --json
   ```
   - Kết quả: `status: "PASS"`, `style: "ieee"`, `cited_count: 2`, `reference_count: 2`, `missing_in_reference_list: []`, `uncited_references: []`.

## Key Quality & Audit Highlights

- **Kiểm toán mẫu số (`Denominator Chain`):** Phát hiện ở mức `200 VU` tổng các mã phản hồi (`1 + 199 + 6 = 206`) lớn hơn `200 VU` là `6` lượt; giữ nguyên trung thực số liệu người dùng cung cấp, tách rõ dòng `VU` và dòng `Tổng số phản hồi HTTP ghi nhận (n)` trong Bảng 3.4, đồng thời hướng dẫn kiểm tra `http_reqs` (cơ chế `retry`/`executor` so với khả năng nhẩm `200 - 1 = 199` thay vì `193`) tại Phụ lục kiểm định.
- **Kiểm chứng nguồn 2 lớp (`FM2`):** Tránh gán nhầm Kleppmann `[1]` như nguồn ủng hộ dùng riêng `SET NX PX` để chống đặt trùng tuyệt đối; phân định rõ vai trò lọc tranh chấp sớm trên bộ nhớ của khóa TTL theo tài liệu Redis `[2]` với yêu cầu bảo toàn tính đúng đắn ở tầng CSDL theo phân tích của Kleppmann `[1]`, kèm lưu ý kiểm tra năm xuất bản sách DDIA (`2017`) so với bài viết trực tuyến *How to do distributed locking* (`2016`).
- **Không bịa số khuyết (`FM3`) & làm rõ tham số kỹ thuật:** Để `–` cho `p50` ở mức `200 VU` (chưa có trong tóm tắt của người dùng) và nhắc phân biệt `PX` (TTL tự hủy khóa trên Redis) với ngưỡng chờ lấy khóa `150 ms` ở phía ứng dụng.
