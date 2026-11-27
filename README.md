[README.md](https://github.com/user-attachments/files/35510383/README.md)
# viet-luan-van-v2

Skill hỗ trợ viết **Đồ án tốt nghiệp (ĐATN), Khóa luận tốt nghiệp (KLTN), Đề tài NCKH sinh viên và Luận văn Thạc sĩ** tại các trường đại học Việt Nam. Chạy được trên **Claude Code** và **Antigravity**.

Skill dùng được cho nhiều khối ngành: Kỹ thuật/CNTT, Kinh tế/Quản trị, Luật/KHXH, Định tính/Y sinh. Nó kết hợp hai nguồn:

- `viet-luan-van`: kỷ luật chống văn mẫu mùi AI tiếng Việt, bám dữ kiện thật, không bịa số liệu hay nguồn.
- [Academic Research Skills](https://github.com/imbad0202/academic-research-skills): quy trình nghiên cứu, phản biện đa chiều, kiểm định liêm chính.

> **Lưu ý:** Skill là công cụ hỗ trợ. Nó **không cam kết tỷ lệ trùng lặp hay điểm số** trên Turnitin, DoIT, KiemTraTaiLieu. Bạn phải tự đọc lại, kiểm tra từng nguồn trích dẫn và chịu trách nhiệm về bản nộp.

## Skill làm được gì

| Việc cần làm | Ví dụ câu lệnh |
|---|---|
| Chọn đề tài, đặt câu hỏi nghiên cứu, lập đề cương | "Mình muốn làm KLTN về năng lực số của giáo viên miền núi, nhưng chưa chốt được câu hỏi nghiên cứu" |
| Tổng quan tài liệu, tìm khoảng trống nghiên cứu | "Quét nhanh 15 bài báo này theo WHY-HOW-WHAT rồi lập ma trận tổng quan" |
| Viết hoặc sửa từng mục/chương theo dữ kiện thật | "Viết mục 3.4 từ log đo tải ở thư mục `logs/`" |
| Khử văn mẫu AI, giữ giọng của người viết | "Sửa đoạn này cho bớt mùi AI, giữ nguyên số liệu" |
| Xử lý đoạn bị báo trùng lặp | "Sửa các đoạn bị bôi đỏ trong báo cáo KiemTraTaiLieu" |
| Rà trích dẫn, xếp danh mục tài liệu tham khảo | "Kiểm tra TLTK có xếp đúng Việt/Anh chưa, có nguồn nào bị thiếu không" |
| Chấm phản biện, nâng chiều sâu phân tích | "Chấm bài của mình như Hội đồng và chỉ 5 điểm yếu nặng nhất" |
| Giải trình nhận xét của GVHD | "Lập bảng giải trình sửa bài theo nhận xét của thầy" |
| Căn chỉnh Word/LaTeX, Tóm tắt song ngữ, Lời cảm ơn | "Rà bố cục file `baocao.docx` theo khổ A4, lề trái 3 cm" |
| Luyện bảo vệ, soạn dàn ý slide | "Đóng vai Hội đồng 3 người hỏi xoáy để mình tập trả lời" |

## Skill sẽ hỏi lại bạn những gì

Skill tự đọc các tệp trong thư mục dự án trước, rồi chỉ hỏi những mục còn thiếu (tối đa 3–5 câu, gộp một lượt):

- Trường/khoa có file hướng dẫn trình bày và đề cương đã duyệt không?
- Bậc học, khối ngành, quyển dự kiến bao nhiêu trang, mục đang viết cần mấy trang?
- Chuẩn trích dẫn (IEEE, APA 7, Bộ GD&ĐT, Footnote Luật), yêu cầu riêng của GVHD?
- Dữ kiện thật (mã nguồn, log đo, file SPSS/SmartPLS, văn bản luật, bản ghi phỏng vấn) nằm ở đâu?
- Danh mục tài liệu tham khảo hiện có, đoạn văn mẫu của bạn?
- Xuất ra văn bản thuần để dán vào Word, tệp `.docx` hay LaTeX?

Chưa có mẫu của trường? Chỉ cần nhắn **"dùng chuẩn mặc định"**. Skill sẽ áp chuẩn mặc định của đại học Việt Nam (A4 dọc, Times New Roman 13 pt, lề trái 3 cm) và ghi rõ giả định trong phần Ghi chú.

## Cài đặt

Tải thư mục `viet-luan-van-v2` (clone repo hoặc tải file `.skill` ở mục **Releases**), rồi chép vào một trong các nơi sau:

| Công cụ | Phạm vi | Chép vào |
|---|---|---|
| Claude Code | Một dự án | `<dự-án>/.claude/skills/viet-luan-van-v2` |
| Claude Code | Toàn máy | `~/.claude/skills/viet-luan-van-v2` |
| Antigravity | Một dự án | `<dự-án>/.agents/skills/viet-luan-van-v2` |
| Antigravity | Toàn máy | `~/.gemini/config/skills/viet-luan-van-v2` |

Cài xong, mở phiên làm việc mới và nhờ viết hoặc sửa đồ án như bình thường. Skill tự kích hoạt khi bạn nói về đồ án, khóa luận, luận văn, trích dẫn, đạo văn, bảo vệ...

Cài từ file `.skill` bằng PowerShell (file `.skill` thực chất là file zip):

```powershell
Expand-Archive viet-luan-van-v2.skill -DestinationPath "$HOME\.claude\skills"
```

## Cấu trúc thư mục

```text
viet-luan-van-v2/
├── SKILL.md                         # Điều phối: định tuyến theo điểm vào, hỏi ngược, quy trình
├── references/
│   ├── yeu-cau-va-khung-nganh.md    # Chuẩn mặc định ĐH Việt Nam, cấu trúc chương theo 4 khối ngành
│   ├── nghien-cuu-va-tong-quan.md   # Socratic, FINER/PICO/SPIDER, WHY-HOW-WHAT, PRISMA
│   ├── van-phong-va-chong-mui-ai.md # 8 nhóm cụm cấm, ví dụ Trước/Sau, bảng số liệu
│   ├── trich-dan-va-liem-chinh.md   # IEEE/APA/Bộ GD&ĐT, diễn đạt lại, 7 lỗi ngụy tạo, Turnitin/DoIT
│   ├── kiem-dinh-phan-bien-va-bao-ve.md # Chấm 5 trục, Hội đồng 3 vai, giải trình nhận xét
│   └── trinh-bay-word-latex-va-ban-giao.md # Word/LaTeX, tóm tắt song ngữ, slide bảo vệ
├── templates/
│   ├── ho-so-de-tai.md              # Bộ câu hỏi đầu vào + hồ sơ đề tài
│   └── ma-tran-sua-phan-bien.md     # Bảng giải trình sửa bài
├── scripts/                         # Python 3, không cần cài thêm thư viện
│   ├── check_academic_vn.py         # Quét cụm văn mẫu AI, rò rỉ đường dẫn, ngôi xưng, viết tắt
│   ├── check_citations_vn.py        # Đối chiếu trích dẫn với danh mục TLTK, kiểm thứ tự Việt/Anh
│   └── inspect_docx_vn.py           # Kiểm tra .docx: khổ giấy, lề, bullet chấm tròn, ô bảng trống
└── evals/evals.json                 # Bộ kịch bản kiểm thử (không nằm trong gói .skill)
```

Chỉ `SKILL.md` được đọc mỗi lần. Các tệp trong `references/` chỉ được mở khi cần, nên skill nhẹ.

## Chạy các script kiểm tra riêng

Cần Python 3. Trên Windows, đặt `PYTHONUTF8=1` để hiển thị đúng tiếng Việt.

```powershell
$env:PYTHONUTF8 = "1"
python scripts/check_academic_vn.py  chuong3.md
python scripts/check_citations_vn.py chuong3.md --style auto
python scripts/inspect_docx_vn.py    baocao.docx
```

Mỗi script in trạng thái `PASS` hoặc `REVIEW_NEEDED` kèm danh sách chỗ cần sửa. Thêm `--json` nếu cần kết quả dạng máy đọc.

Các script chỉ là bộ lọc hỗ trợ. Một tệp báo `PASS` chưa có nghĩa là bài đã đúng. `check_citations_vn.py` đặc biệt có thể bỏ sót hoặc báo nhầm với các kiểu trích dẫn lạ, nên hãy tự rà lại.

## Kết quả đã kiểm thử

Skill được so sánh với bản `viet-luan-van-v2` cũ (trước khi nâng cấp) trên 3 ca thuộc 3 khối ngành: viết mục thực nghiệm từ log đo tải (CNTT), sửa kết quả PLS-SEM và xếp tài liệu tham khảo (Kinh tế), chấm phản biện và chuẩn bị câu hỏi Hội đồng (Luật). Mỗi ca chạy **một lần**.

| | Bản cũ | Bản mới |
|---|---|---|
| Tiêu chí đạt (15 tiêu chí) | 7/15 (46,7%) | 15/15 (100%) |

Đây là mẫu rất nhỏ, và các tiêu chí do chính tác giả skill viết, nên **đừng xem đây là bằng chứng chất lượng tuyệt đối**. Mục đích của repo này là nhờ nhiều người dùng thử trên đề tài thật để tìm lỗi.

Skill cũng chưa được kiểm thử lại sau khi thêm cơ chế hỏi ngược ở bước đầu vào.

## Hạn chế đã biết

- Nội dung pháp luật (số hiệu văn bản, điều khoản, mức phạt) do mô hình tạo ra khi chạy thử. **Hãy tự đối chiếu với văn bản gốc** trước khi đưa vào bài.
- Chuẩn mặc định (lề, font, cách xếp tài liệu tham khảo) lấy từ thông lệ phổ biến. Mỗi trường mỗi khác, **quy định của trường luôn đúng hơn** chuẩn mặc định.
- Skill không tự kiểm số trang thực tế của bản nháp so với số trang bạn khai.
- Khối Y sinh/Định tính mới được kiểm thử qua mô tả, chưa có ca chạy thử riêng.
- Skill không thay thế GVHD. Mọi nhận định về điểm số chỉ là ước lượng.

## Dùng thử và báo lỗi

Hãy mở một **Issue** khi gặp lỗi, và ghi rõ:

1. Khối ngành và bậc học (ĐATN, KLTN, LVThS...).
2. Câu lệnh bạn đã gõ (đã xóa thông tin cá nhân).
3. Kết quả mong muốn và kết quả thực tế.
4. Công cụ và mô hình bạn đang dùng.

**Không dán nội dung đồ án thật, dữ liệu khảo sát, tên người phỏng vấn hoặc thông tin cá nhân vào Issue.** Chỉ cần mô tả hoặc dùng ví dụ giả.

Bạn có thể chấm 1–5 cho bốn mục sau mỗi lần dùng: đúng ý, văn phong sạch mùi AI, số liệu không bịa, skill hỏi lại có hợp lý không.

## Đạo đức học thuật

Skill từ chối giúp qua mặt phần mềm kiểm tra: không dùng ký tự ẩn, chữ trắng, PDF dạng ảnh hay công cụ xào chữ. Nếu trường yêu cầu khai báo việc dùng AI, hãy khai báo trung thực.

## Giấy phép

[MIT](./LICENSE) *(thêm file LICENSE vào repo, hoặc đổi sang giấy phép bạn chọn)*.

## Ghi công

- Kỷ luật chống văn mẫu và kiểm định dựa trên skill `viet-luan-van` của tác giả.
- Quy trình nghiên cứu, phản biện và kiểm định liêm chính tham khảo từ [Academic Research Skills](https://github.com/imbad0202/academic-research-skills). Hãy kiểm tra giấy phép của dự án đó và ghi công đầy đủ trước khi phát hành.
- Quy trình tạo và đánh giá skill dựa trên `skill-creator` của Anthropic.
