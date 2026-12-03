---
name: swe202c-template-analyzer
description: Phân tích, đánh giá và chuẩn hóa template trả lời cho từng câu hỏi (Question 1, 2, 3, 4, 5, 6, 7) trong đề thi SWE202c dựa trên bộ đề thi và kho kiến thức Obsidian. Hãy sử dụng skill này bất cứ khi nào người dùng muốn xử lý câu 1..7 bằng template, kiểm tra xem template `.docx` có dùng được cho mọi dạng đề trong `De-thi` không, đề xuất bổ sung/tách template theo dạng, hoặc chuẩn bị template trước khi điền bài thi PE/FE SWE202c. Template là khung có sẵn phần nhiệm vụ; người dùng chỉ điền nội dung theo đề.
---

# SWE202c Template Analyzer

Skill này đóng gói quy trình đánh giá template trả lời cho Question 1 đến Question 7 trong kỳ thi PE/FE môn SWE202c.

Template là **khung điền**: phần nhiệm vụ và cấu trúc chấm điểm đã có sẵn. Khi vào phòng thi, người dùng chỉ điền nội dung lấy từ đề (tên hệ thống, tác nhân, yêu cầu, tình huống). Đánh giá độ phủ theo cách dùng đó. Một template không cần chứa lời giải của từng đề; nó cần đủ ô và mục để điền được mọi dạng câu đó trong `De-thi/`.

Suy nghĩ xong các dạng đề và chỗ khớp/thiếu trước khi kết luận, trước khi hỏi người dùng, và trước khi ghi file.

## Quy trình thực hiện

### 1. Đọc ngữ cảnh và chuẩn bị công cụ
- Đọc `README.md` ở thư mục gốc workspace để nắm mục tiêu và nguyên tắc.
- Cây thư mục trên đĩa là nguồn đúng cho đường dẫn. Đề PE nằm trong `De-thi/`, template nằm trong `Src-temp/`.
- Khi đối chiếu lý thuyết SWE202c, đọc và tuân thủ `.agents/skills/swe202c-obsidian-qa/SKILL.md`. Chỉ dùng kiến thức đã đọc trong Obsidian `MyVault/FPT UNIVERSITY/Semester 3/SWE202c/`.
- Khi đọc hoặc sửa `.docx`, dùng `.agents/skills/docx/SKILL.md`.

### 2. Đọc template và toàn bộ đề của câu X
- Đọc template câu `X`. Nếu người dùng không đưa đường dẫn, tìm `Src-temp/QX-temp/Question X.docx`. Chưa có file thì nói rõ và hỏi đường dẫn; không tự tạo file ở bước này.
- Liệt kê mọi đề trong `De-thi/` rồi đọc **câu X của từng đề**. Bỏ sót một đề thì không được kết luận “mọi dạng”.
- Định dạng trong `De-thi/`: PDF (`paper.pdf` của SP26), `.docx` (SU26), và ảnh đề (`.webp` trong `pic-de/` hoặc `de-bai/`). Đọc đúng định dạng của từng đề. Nếu `.docx` không chứa đủ câu hỏi, đọc ảnh đề của thư mục đó.
- Đề FE (video trên Google Drive) chỉ đưa vào khi người dùng chỉ định.
- Ghi lại từng dạng câu `X` và đề nào thuộc dạng nào.

### 3. Phân tích độ phủ
Đối chiếu khung template với từng dạng vừa phân loại và với kiến thức đã đọc trong Obsidian:
- Template có đủ ô để điền mọi dạng câu `X` hay không.
- Mục nào đã khớp nhiệm vụ và cách chấm.
- Mục nào thiếu, thừa, hoặc dễ mất điểm khi gặp dạng khác. Thiếu ở đây nghĩa là thiếu chỗ để điền nội dung đề, không phải thiếu một bài giải viết sẵn.

### 4. Đề xuất gộp hay tách
- Nếu khung chưa đủ: nêu mục cần thêm và placeholder cần điền từ đề.
- Chọn một phương án và nói vì sao: **một template** có mục tùy chọn, hoặc **nhiều template**, mỗi template cho một dạng câu `X`.

### 5. Viết bản nháp có nguồn
Bản trả lời dùng đúng cấu trúc sau:

```markdown
## Các dạng câu X
## Đề đã đọc và dạng tương ứng
## Chỗ template đã phủ
## Chỗ còn thiếu hoặc chưa khớp
## Nên gộp hay tách
## References
```

Mục `References` gồm ba nhóm đường dẫn thật đã mở:
- file template
- từng file đề đã đọc (PDF, docx, hoặc ảnh)
- note Obsidian đã dùng

Đề có trong `De-thi/` nhưng chưa đọc được thì ghi thành mục riêng “Chưa đọc”, không gộp vào danh sách đã đọc.

### 6. Kiểm tra chéo trước khi trả lời và trước khi hỏi ghi file
Dùng công cụ `Task` để chạy **hai** subagent song song: `explore` và `generalPurpose`. Không dùng `invoke_subagent` hay subagent tên `research`.

Mỗi subagent tự đọc lại file đề và note Obsidian được trích trong bản nháp. Đưa cho họ bản nháp kèm đường dẫn nguồn, và yêu cầu tìm chỗ lệch với nguồn. Không giao kết luận của agent chính như một việc đã đúng.

Họ kiểm tra:
- tên file, trích đề, và dạng câu có thật trong file đã đọc hay không
- kiến thức SWE202c có khớp note Obsidian đã mở hay không
- kết luận “mọi dạng” có bỏ sót đề trong `De-thi/` hay không
- bản nháp có đủ mục `References` và có đúng cấu trúc ở bước 5 hay không

Sửa bản nháp theo lỗi hai bên cùng chỉ ra trước khi gửi câu trả lời cuối. Nếu hai bên trái nhau, mở lại nguồn và quyết định theo nội dung file, không theo bản nháp.

### 7. Hỏi trước khi ghi xuống đĩa
Chỉ hỏi sau khi bước 6 đã xong. Dùng `AskQuestion` (trong README gọi là `ask_question` / `AskUserQuestion`) để người dùng chọn những điểm còn mở, ví dụ gộp hay tách, giữ hay đổi cấu trúc mục, tên file và thư mục lưu.

Chưa có câu trả lời thì không tạo file mới và không ghi đè template. Sau khi người dùng đồng ý, sửa `.docx` đúng nội dung đã thống nhất, bằng skill `docx`.
