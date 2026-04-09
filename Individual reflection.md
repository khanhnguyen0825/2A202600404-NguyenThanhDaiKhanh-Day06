# Báo Cáo Cá Nhân — Nguyễn Thành Đại Khánh - 2A202600404
**Dự án:** V-Triage AI — Trợ lý phân tuyến chuyên khoa Vinmec
**Nhóm:** 11 | **Ngày:** 09/04/2026

---

## 1. Role cụ thể trong nhóm

**Project Manager & UI/UX Lead**

Tôi đóng vai trò quản lý toàn bộ tiến độ nhóm, là người ra quyết định cuối cùng về kiến trúc hệ thống và chất lượng giao diện. Ngoài quản lý, tôi trực tiếp tham gia vào việc tinh chỉnh System Prompt và xây dựng AI Product Canvas — phần định hướng chiến lược sản phẩm của nhóm.

---

## 2. Phần phụ trách cụ thể (output rõ ràng)

**a) Thiết kế kiến trúc & phân công task:**
Xác định cấu trúc thư mục tách biệt `src/ai_engine.py`, `src/app.py`, `src/ui_components.py`. Đây là nền tảng giúp các thành viên code song song mà không conflict nhau.

**b) Thiết kế sơ đồ bản đồ (Map) chỉ dẫn:**
Trực tiếp thiết kế 5 ảnh sơ đồ hướng dẫn đường đi tương ứng với 5 chuyên khoa (`co-xuong-khop.png`, `da-lieu.png`, `noi-tieu-hoa.png`, `rang-ham-mat.png`, `san.png`) để tích hợp động vào UI.

**c) AI Product Canvas & Failure Modes:**
Xây dựng toàn bộ phần `spec-draft.md` mục 1 (AI Product Canvas) và mục 4 (Top 3 Failure Modes). Định nghĩa rõ Automation vs Augmentation và thiết kế Learning Signal để sản phẩm có thể cải tiến theo thời gian. Đồng thời ra quyết định chỉnh sửa spec-draft.md bản cuối cùng.

---

## 3. SPEC phần nào mạnh nhất, yếu nhất?

**Mạnh nhất — Failure Modes (Mục 4):**
Đây là phần được đầu tư kỹ nhất. 3 kịch bản thất bại được chọn lọc từ thực tế y tế: AI ảo giác kê đơn thuốc, bỏ sót ca cấp cứu, và lạc đề ra ngoài phạm vi. Mỗi Failure Mode đều có Trigger rõ ràng, mô tả hậu quả và biện pháp khắc phục kỹ thuật cụ thể (không viết chung chung).

**Yếu nhất — ROI (Mục 5):**
Các con số ROI (x1.5, x5) là ước tính tay, không dựa trên dữ liệu thực tế nào của Vinmec. Kịch bản "Lạc quan" đặc biệt dễ bị GV phản biện vì thiếu cơ sở benchmark. Nếu làm lại, sẽ tham chiếu báo cáo chi phí vận hành của các hệ thống triage số tương tự ở Châu Á để có con số thuyết phục hơn.

---

## 4. Đóng góp cụ thể khác (test, debug, support)

- **Góp ý tinh chỉnh System Prompt:** Phát hiện lỗi logic "gãy xương/chấn thương mất khả năng vận động" trong Rule 3 khiến AI phân nhầm các ca chấn thương nhẹ (đau tay do va đập) thành EMERGENCY. Đề xuất thu hẹp điều kiện trigger để chỉ bắt đúng các ca nguy kịch thực sự.
- **Debug flow tích hợp:** Phát hiện và xử lý xung đột Streamlit giữa form Checkbox và thanh chat chính — người dùng gõ vào thanh chat khi AI đang ở Uncertain Path → AI hiểu nhầm là yêu cầu mới. Phối hợp sửa bằng cách thêm prefix ngữ cảnh tự động vào `submit_prompt_from_input()`.
- **Review & merge code:** Rà soát code của 4 thành viên trước buổi demo để đảm bảo không có lỗi runtime, đặc biệt phần rendering bản đồ chuyên khoa và xử lý JSON từ AI.

---

## 5. Một điều học được trong hackathon mà trước đó chưa biết

**Prompt Engineering là kỹ năng kỹ thuật, không phải nghệ thuật.**

Trước khi làm project này, tôi nghĩ viết prompt chỉ là diễn đạt tốt bằng ngôn ngữ thông thường. Thực tế, System Prompt của V-Triage phải dùng cấu trúc XML Tags (`<rules>`, `<constraints>`), định nghĩa JSON schema chính xác, và viết quy tắc theo kiểu logic boolean (IF-THEN-ELSE) thì AI mới thực sự tuân thủ. Viết prompt không kỷ luật là nguyên nhân chính gây hallucination — đây là insight kỹ thuật quan trọng nhất tôi rút ra được.

---

## 6. Nếu làm lại, đổi gì?

**Tách buổi thiết kế System Prompt thành một buổi riêng 2 tiếng với cả nhóm**, thay vì để một mình Phước làm rồi các thành viên khác không hiểu sâu. Lý do: khi GV hỏi "AI sai thì sao?" trong Q&A, chỉ 1-2 người trả lời được vì không hiểu rõ logic bên trong Prompt — điều này làm yếu đi phần Q&A tổng thể của nhóm.

Cụ thể hơn: sẽ tổ chức 1 buổi "Prompt walkthrough" — Phước đọc to từng quy tắc trong `system_prompt.txt`, cả nhóm cùng test và propose edge case để improve. Buổi đó cũng là nơi để phát hiện lỗi confidence score sớm hơn.

---

## 7. AI giúp gì và AI sai/mislead ở đâu?

**AI giúp:**
- GPT-4o-mini xử lý phân tích ngôn ngữ tự nhiên nhanh và chính xác hơn nhiều so với rule-based system truyền thống. Không cần từ điển triệu chứng cứng — AI tự suy luận được ngữ nghĩa.
- AI giúp sinh UI code (CSS Glassmorphism, layout sidebar) nhanh, tiết kiệm thời gian.

**AI sai/mislead:**
- GPT-4o-mini ban đầu không tuân thủ rule "confidence < 0.7 khi triệu chứng đơn lẻ" — nó tự tin phân khoa với chỉ 1 câu mô tả ngắn, dẫn đến Uncertain Path không được kích hoạt đúng lúc. Phải thêm từ "BẮT BUỘC" và ví dụ cụ thể vào Prompt mới khắc phục được.
- AI mislead nhóm về chi phí API: ban đầu ước tính ~$0.005/request cho GPT-4o-mini, nhưng với lịch sử chat dài (nhiều lượt hỏi), số token thực tế tăng 3-4x so với tính toán ban đầu vì toàn bộ lịch sử được gửi lại mỗi lần gọi API.
