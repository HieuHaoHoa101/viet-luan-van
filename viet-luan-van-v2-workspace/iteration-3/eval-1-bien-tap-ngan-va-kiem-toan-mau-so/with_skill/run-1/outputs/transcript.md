## Eval Prompt

Khoa Xã hội học của tôi cho phép dùng ngôi 'tôi'. Hãy làm hai việc sau:
Phần A: Giữ nguyên văn câu đầu tiên, sửa đoạn sau thành một đoạn văn sạch tối đa 75 từ để tôi dán thẳng vào bài (không kèm tiêu đề hay ghi chú ở Phần A): 'Tôi theo dõi quầy tra cứu tự động tại thư viện trong hai tuần. Hệ thống này là giải pháp tối ưu giúp sinh viên vô cùng yêu thích thư viện.' Nhật ký ghi tuần 1 có 24 trong 40 lượt mượn dùng quầy tự động, tuần 2 có 30 trong 60 lượt; tôi chưa khảo sát thái độ sinh viên.
Phần B (chỉ rà lỗi ngắn gọn, chưa viết lại): Bản nháp tóm tắt ghi 'n = 120, có 60 phiếu chọn phương án A (50%)' và kết luận ghi 'một nửa sinh viên được mời chọn A'; nhưng bảng khóa sổ Mục 4.1 ghi phát 150 phiếu, thu về 120 phiếu, loại 20 phiếu bỏ trống hoàn toàn, còn 100 phiếu hợp lệ gồm 54 phiếu chọn A; ngoài ra biến điểm hài lòng thời gian chờ mã hóa điểm càng cao nghĩa là cảm nhận chờ càng ngắn, hồi quy ra beta chưa chuẩn hóa = -0,35 theo số người xếp hàng, mà nháp đang viết 'mỗi người xếp hàng thêm làm thời gian chờ giảm 0,35 phút'.

## Files & Scripts Used

### Skill Files Read (`D:\DoAnTN\.claude\skills\viet-luan-van-v2`)
- `D:\DoAnTN\.claude\skills\viet-luan-van-v2\SKILL.md`
- `D:\DoAnTN\.claude\skills\viet-luan-van-v2\references\tu-du-lieu-den-lap-luan.md`
- `D:\DoAnTN\.claude\skills\viet-luan-van-v2\references\van-phong-va-chong-mui-ai.md`
- `D:\DoAnTN\.claude\skills\viet-luan-van-v2\references\yeu-cau-va-khung-nganh.md`
- `D:\DoAnTN\.claude\skills\viet-luan-van-v2\scripts\check_academic_vn.py`

### Scripts Executed
- `python -X utf8 D:\DoAnTN\.claude\skills\viet-luan-van-v2\scripts\check_academic_vn.py "...\ket_qua.md" --check-abbreviations --json` (PASS, 0 findings, 0 warnings)
- Kiểm đếm số từ Phần A: 70 từ theo khoảng trắng (72 token theo `\w+`, ≤ 75 từ), bảo toàn nguyên văn câu đầu và ngôi xưng `tôi`, không kèm tiêu đề hay ghi chú ở Phần A; Phần B rà lỗi theo bảng `Vị trí | Vấn đề | Căn cứ đối chiếu | Cách sửa tối thiểu` mà chưa viết lại bài.
