# Execution Transcript — `viet-luan-van-v2` (Eval 3: Luật — Phản biện & Bảo vệ)

## Eval Prompt

> "Mình sắp bảo vệ Khóa luận tốt nghiệp ngành Luật Kinh tế đề tài: 'Pháp luật về bảo vệ dữ liệu cá nhân của người lao động trong doanh nghiệp tại Việt Nam'. Mình tóm tắt 3 luận điểm chính trong Chương 2 và Chương 3 của mình để bạn chấm phản biện thẳng tay như Hội đồng và soạn bộ câu hỏi bảo vệ khó nhất giúp mình luyện trước:
> 1. Chương 2 mình căn cứ Bộ luật Lao động 2019 và Nghị định 13/2023/NĐ-CP, nhận định rằng hiện nay 100% doanh nghiệp FDI tại Việt Nam đều vi phạm quy định thu thập dữ liệu sinh trắc học (vân tay, khuôn mặt chấm công) vì mình có phỏng vấn 4 nhân sự HR ở Bình Dương đều nói công ty họ chỉ cho ký hợp đồng lao động chứ không làm bản đồng ý riêng.
> 2. Ở mục so sánh pháp luật, mình viết GDPR của Liên minh châu Âu cấm tuyệt đối người sử dụng lao động xử lý dữ liệu sinh trắc học của nhân viên trong mọi trường hợp.
> 3. Chương 3 phần Kiến nghị hoàn thiện, mình đề xuất 3 giải pháp: (a) Tuyên truyền nâng cao nhận thức pháp luật cho doanh nghiệp và người lao động; (b) Tăng mức phạt hành chính lên 20% tổng doanh thu toàn cầu cho mọi hành vi vi phạm dữ liệu cá nhân trong quan hệ lao động; (c) Bắt buộc mọi doanh nghiệp phải xóa toàn bộ dữ liệu nhân sự ngay lập tức trong vòng 24 giờ sau khi chấm dứt hợp đồng lao động."

---

## Skill Files & Scripts Used (Strictly `viet-luan-van-v2`)

1. **Main Skill Instructions:**
   - `D:\DoAnTN\.claude\skills\viet-luan-van-v2\SKILL.md` — Mid-Entry Routing (combined peer-review + defense preparation modes), Evidence-First principle, MANDATORY checkpoint warnings for legal validity & AI Research Failure Modes, Vietnamese academic prose rules, and automated script verification workflow.
2. **Reference Files Read:**
   - `D:\DoAnTN\.claude\skills\viet-luan-van-v2\references\kiem-dinh-phan-bien-va-bao-ve.md` — 5-axis rubric (`/10`), 5 Devil's Advocate tests, 5 critical weaknesses template (verbatim quote + why it loses points + minimum fix & rewritten academic sample), 2–3 core strengths, current vs. achievable score estimate, Legal Cross-Artifact Audit, 4-layer 7→9 depth framework, and 3-role × 5-question (15 questions) Defense Committee simulation with 6 mandatory fields per question + Top 3 likely questions + 3 ready-to-project evidence items + Interactive Defense Drill invitation.
   - `D:\DoAnTN\.claude\skills\viet-luan-van-v2\references\yeu-cau-va-khung-nganh.md` — Default Vietnamese university standards for Law/Social Sciences (*de lege lata* vs. *de lege ferenda*, checking legal effective dates/replacements, 4 classic cross-chapter logic breaks).
   - `D:\DoAnTN\.claude\skills\viet-luan-van-v2\references\trich-dan-va-liem-chinh.md` — Legal citation hierarchy and 7 AI Research Failure Modes (specifically FM2 *Claim Drift* on GDPR Article 9 and FM3 *Overclaiming* from $n = 4$ interviews to `100%`).
   - `D:\DoAnTN\.claude\skills\viet-luan-van-v2\references\van-phong-va-chong-mui-ai.md` — 8 banned AI cliché groups, objective academic pronouns, acronym definition rules, and prose rhythm.
   - `D:\DoAnTN\.claude\skills\viet-luan-van-v2\templates\ma-tran-sua-phan-bien.md` — R&R Traceability Matrix template for pre-defense revision tracking.
3. **External Legal Verification (`search_web`):**
   - Verified effective status of **Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15** (passed 26/06/2025, effective **01/01/2026**, especially Article 8 on revenue-based fines up to 5% for cross-border transfer violations and Article 25 on employment data protection & post-termination deletion exceptions) and **Nghị định 356/2025/NĐ-CP** replacing **Nghị định 13/2023/NĐ-CP**.
   - Verified **EU GDPR** Article 9(1), Article 9(2)(b), Article 9(4), Article 88, and Article 83(5) (4% global annual turnover / €20M cap).
   - Verified statutory retention periods under **Luật Kế toán 2015** (Article 41: 5–10 years), **Bộ luật Lao động 2019** (Articles 12, 16, 190: 1-year court limitation period for individual labor disputes), and **Thông tư 10/2022/TT-BNV** (20–70 years).
4. **Validation Scripts Executed:**
   - `python D:\DoAnTN\.claude\skills\viet-luan-van-v2\scripts\check_academic_vn.py` run on `ket_qua.md` — verified `PASS` (`0` banned AI cliché/leak findings, `0` style/acronym warnings).
