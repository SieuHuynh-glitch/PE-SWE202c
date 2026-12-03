# SWE202c – Exam Prep Workspace (PE & FE)

Tài liệu này giúp các AI Agents mới khi vào workspace nắm nhanh **ngữ cảnh, cấu trúc thư mục, kỹ năng (skills) và quy trình làm việc** với người dùng.

---

## 1. Ngữ cảnh & Mục tiêu
- **Môn học:** SWE202c – Introduction to Software Engineering (FPT University).
- **Lịch thi:** Sáng **05/12/2026** (thi **PE** trước, sau đó thi **FE**).
- **Mục tiêu điểm:** **7–8 điểm** chắc chắn cho cả PE và FE (ưu tiên câu dễ ăn điểm và câu trọng tâm).
- **Công cụ người dùng sử dụng:** **MS Word** (điền template `.docx`) và **Draw.io** (vẽ Use Case Diagram & Class Diagram).
- **Kế hoạch ôn tập chi tiết:** Xem [SWE202c_Study_Plan_and_Analysis.md](SWE202c_Study_Plan_and_Analysis.md).

---

## 2. Cấu trúc thư mục dự án

```text
PE-SWE202c/
├── .agents/skills/
│   ├── docx/                          # Skill tạo/chỉnh sửa file Word (.docx)
│   ├── skill-creator/                 # Skill tạo và tối ưu skill
│   ├── swe202c-obsidian-qa/           # Skill tra cứu kiến thức SWE202c từ Obsidian
│   └── swe202c-template-analyzer/     # Skill đánh giá template trả lời câu 1–7
├── De-thi/
│   ├── SWE202c - SP26 - PE1/
│   │   └── paper.pdf                  # Đề PE SP26 Paper 1 (Clothes Shopping Online System)
│   ├── SWE202c - SP26 - PE2/
│   │   └── paper.pdf                  # Đề PE SP26 Paper 2 (Supermarket Management System)
│   ├── SWE202c - SU26 - PE1 - Paper 1/
│   │   ├── pic-de/                    # Ảnh gốc đề thi
│   │   └── SWE202c_SU26_PE1_Paper1.docx  # Đề PE SU26 Paper 1 (Online Medical Appointment System)
│   └── SWE202c - SU26 - PE2 - Paper 1/
│       ├── de-bai/                    # Ảnh gốc đề thi
│       └── SWE202c_SU26_PE2_Paper1.docx  # Đề PE SU26 Paper 2 (Smart Parking Management System)
├── Src-temp/
│   └── Q1-temp/
│       └── Question 1.docx            # Template khung cho câu 1; câu 2–7 thêm theo dạng QX-temp/
├── SWE202c_Study_Plan_and_Analysis.md
└── README.md
```

- **Kho kiến thức lý thuyết (Obsidian):** `MyVault/FPT UNIVERSITY/Semester 3/SWE202c/` (truy cập qua Obsidian MCP).
- **Đề FE:** Thư mục Google Drive `FE-SWE202c` (4 video đề SP26 & SU26).

---

## 3. Quy trình & Nguyên tắc làm việc cho Agents

1. **Khi trả lời câu hỏi lý thuyết hoặc giải đề SWE202c:**
   - **Bắt buộc** đọc và tuân thủ skill `.agents/skills/swe202c-obsidian-qa/SKILL.md`.
   - Tìm và đọc nội dung trong Obsidian (`MyVault/FPT UNIVERSITY/Semester 3/SWE202c/`) trước khi trả lời.
   - **Kiểm tra lại output** (tính đầy đủ, chính xác, không ảo giác AI) trước khi gửi cho người dùng.
   - **Luôn kèm mục `References`** ghi rõ đường dẫn file/thư mục trong Obsidian đã sử dụng.
   - Nếu nội dung **không có** trong Obsidian: **không tự trả lời ngay**, hãy báo không có và dùng `AskQuestion` (còn gọi là `ask_question` / `AskUserQuestion`) để hỏi người dùng có muốn trả lời bằng hiểu biết hiện tại của Agent hay không.

2. **Khi làm việc với file Word (`.docx`):**
   - Sử dụng skill `.agents/skills/docx/SKILL.md`.

3. **Khi cần làm rõ yêu cầu hoặc lựa chọn chiến lược:**
   - Chủ động dùng `AskQuestion` (`ask_question` / `AskUserQuestion`) thay vì tự suy đoán.

4. **Khi đánh giá template trả lời câu 1–7** (template có phủ mọi dạng trong `De-thi/` không, nên bổ sung hay tách template):
   - **Bắt buộc** đọc và tuân thủ skill `.agents/skills/swe202c-template-analyzer/SKILL.md`.
   - Template là khung có sẵn phần nhiệm vụ; người dùng chỉ điền nội dung theo đề. Template câu `X` nằm ở `Src-temp/QX-temp/`.
   - Đọc câu `X` của **mọi** đề trong `De-thi/` (PDF SP26, `.docx` SU26, ảnh đề trong `pic-de/` hoặc `de-bai/` nếu file chữ chưa đủ).
   - Trả lời theo cấu trúc của skill, có mục `References` (template, từng file đề đã đọc, note Obsidian).
   - Trước khi trả lời cuối, kiểm tra chéo bằng hai subagent `explore` và `generalPurpose` qua công cụ `Task`. Mỗi subagent tự đọc lại nguồn, không nhận kết luận có sẵn.
   - Dùng `AskQuestion` để chốt gộp hay tách, tên file và thư mục **trước khi** tạo hoặc ghi đè bất kỳ file nào.
