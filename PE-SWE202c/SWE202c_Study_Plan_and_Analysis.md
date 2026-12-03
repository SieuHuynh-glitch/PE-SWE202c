# Phân Tích Đề Thi & Lộ Trình Ôn Tập SWE202c (Mục tiêu 7–8 điểm PE & FE)

> **Ngày lập kế hoạch:** 01/12/2026  
> **Ngày thi:** Sáng 05/12/2026 (Thi PE trước, sau đó thi FE)  
> **Phạm vi đối chiếu:**
> - 4 đề PE: `SWE202c - SP26 - PE1/paper.pdf`, `SWE202c - SP26 - PE2/paper.pdf`, `SWE202c - SU26 - PE1 - Paper 1/SWE202c_SU26_PE1_Paper1.docx`, `SWE202c - SU26 - PE2 - Paper 1/SWE202c_SU26_PE2_Paper1.docx`
> - Thư mục kiến thức Obsidian: `MyVault/FPT UNIVERSITY/Semester 3/SWE202c/`
> - Thư mục đề FE (Google Drive): `FE-SWE202c` (`SWE202c - SP26 - Đề 1`, `SWE202c - SP26 - Đề 2`, `SWE202c - SU26 - Đề 1`, `SWE202c - SU26 - Đề 2`)

---

## Output 1: Nhóm kiến thức trong Obsidian `SWE202c` cho từng câu hỏi PE

| Câu hỏi | Điểm | Kiến thức cần dùng trong Obsidian (`SWE202c/`) | Yêu cầu cụ thể trong đề thi |
| :--- | :---: | :--- | :--- |
| **Question 1: Software Development Model** | **2.0** | `Implementation and Testing/Software Development Processes/`<br>`Software Design and Project Management/Managing Software Development/` | 1. Chọn & biện luận SDLC phù hợp (Agile/Scrum, Spiral, Waterfall...) theo 4 ý: độ ổn định yêu cầu, nhu cầu iterative/feedback, rủi ro đặc thù, quy mô team & thời gian.<br>2. So sánh với 1 SDLC khác (≥ 2 ưu điểm, ≥ 2 nhược điểm mỗi model). |
| **Question 2: UC Modeling** | **1.5** | `Modeling Software Systems using UML/Use Case Modeling/` | 1. Xác định 4–5 Actors (Primary/Secondary + goal).<br>2. Liệt kê ≥ 6 Use Cases (initiating actor + mô tả 1 câu).<br>3. Vẽ Use Case Diagram (System Boundary, ≥ 1 `<<include>>`, ≥ 1 `<<extend>>` kèm giải thích). |
| **Question 3: UC Specification** | **1.5** | `Modeling Software Systems using UML/Use Case Specification/` | Viết đặc tả đầy đủ cho 1 Use Case chính (`Place Order`, `Process Sale Transaction`, `Book Appointment`, `Reserve Parking Slot`) theo template: Name, ID, Actors, Pre/Postconditions, Main Flow (≥ 6 bước), Alternative Flows (≥ 2), Exception Flows (≥ 1), Business Rules. |
| **Question 4: Non-Functional Requirements** | **1.0** | `Modeling Software Systems using UML/Non-Functional Requirements/` | 1. Trích ≥ 4 NFRs từ Case Study, phân loại (Performance, Security, Availability, Usability, Scalability...) và viết Acceptance Criterion đo lường được.<br>2. Chọn 2 NFRs xung đột nhau, giải thích lý do và đề xuất chiến lược trade-off. |
| **Question 5: Class Diagram** | **1.5** | `Modeling Software Systems using UML/System Requirements Capture and Domain Modeling/`<br>`Types of Relationships in Class Diagram/`<br>`Modeling Software Systems Using UML/` | 1. Xác định ≥ 6 domain classes (≥ 3 attributes có kiểu dữ liệu, ≥ 2 methods).<br>2. Vẽ Class Diagram gồm: Inheritance (Generalization), ≥ 2 Associations (có multiplicity), ≥ 1 Aggregation/Composition, (SP26 có thêm ≥ 1 Dependency). |
| **Question 6: AI in Coding** | **1.0** | `Generative AI in Software Development/AI in Software Engineering/`<br>`Foundations of Generative AI in Software Development/` | Viết AI Prompt chuẩn 4 thành phần (Context, Goal, Code/Project info, Expected output format) cho các bài toán: tái cấu trúc MVC (SP26-PE1, SU26-PE1), tìm & sửa 3 bug logic (SP26-PE2), hoặc review & sửa lỗi bảo mật Servlet/JSP/JDBC (SQLi, XSS, PreparedStatement, đóng resource - SU26-PE2). |
| **Question 7: Testing Stage and Type** | **1.5** | `Implementation and Testing/Black Box Testing/`<br>`White Box Testing/`<br>`Acceptance Testing/`<br>`Software Design and Project Management/Software Quality Assurance/` | 1. Map 4 giai đoạn testing (Unit, Integration, System, Acceptance) vào dự án (test gì, ai làm, loại test nào).<br>2. Viết 3 Test Cases (Happy-path, Boundary/Edge-case, Negative/Error) theo bảng 6 cột. |

---

## Output 2: Phân tích tần suất, trọng tâm và câu dễ ăn điểm

### 1. Tần suất xuất hiện
- Cả **4/4 đề** (`SP26-PE1`, `SP26-PE2`, `SU26-PE1`, `SU26-PE2`) đều có **cấu trúc giống hệt nhau 100%**: 7 câu hỏi, tổng 10.0 điểm, thời gian làm bài 120 phút.

### 2. Câu hỏi trọng tâm (ăn nhiều điểm nhất)
- **Question 1 (SDLC) — 2.0 điểm (20%)**: Câu nhiều điểm nhất bài thi.
- **Nhóm 1.5 điểm (60% tổng điểm)**: **Q2 (UC Modeling)**, **Q3 (UC Specification)**, **Q5 (Class Diagram)**, **Q7 (Testing)** — mỗi câu 1.5 điểm.
- **Nhóm 1.0 điểm (20% tổng điểm)**: **Q4 (NFRs)** và **Q6 (AI in Coding)**.

### 3. Các câu dễ ăn điểm nhất (chiến lược chắc chắn 7–8 điểm)
1. **Q1 (2.0đ)**: Có khung trả lời cố định theo 4 gạch đầu dòng đề bài cho sẵn; chỉ cần áp vào bối cảnh Case Study.
2. **Q4 (1.0đ)**: Các NFRs đều đã viết rõ số liệu trong Case Study (ví dụ: `< 2 seconds`, `400/600 requests/min`, `99.9% availability`, `RBAC`, `TLS/encryption`). Cặp xung đột kinh điển: **Security vs Performance/Usability**.
3. **Q6 (1.0đ)**: Công thức viết Prompt 4 phần rất dễ đạt tối đa điểm nếu nêu đủ: Context + Goal + Code/Info + Output Format.
4. **Q7 (1.5đ)**: Bảng 4 giai đoạn test mang tính lý thuyết chuẩn, 3 test cases (Happy / Boundary / Negative) viết theo mẫu bảng có sẵn.
5. **Q2 (1.5đ) & Q3 (1.5đ)**: Bạn đã có nền tảng sơ bộ về Use Case; chỉ cần nắm chắc `<<include>>` vs `<<extend>>` và điền đủ các mục của UC Specification.

---

## Output 3: Lộ trình ôn tập từ tối 01/12 đến sáng 05/12 (8+ tiếng/ngày)

### Tối 01/12 (+ sáng sớm 02/12 nếu cần): Lý thuyết nền tảng
- Đọc nhanh các mục trọng tâm trong Obsidian `SWE202c`:
  - SDLC Models (Agile/Scrum, Spiral, Waterfall).
  - NFRs & Trade-offs.
  - 4 Testing Stages + Black-box Test Case (Happy/Boundary/Negative).
  - Cấu trúc AI Prompt 4 thành phần.

### Ngày 02/12: Thực hành PE — Nhóm câu dễ ăn điểm & Use Case
- **Sáng:** Làm trọn vẹn **Q1, Q4, Q6, Q7** trên 2 đề (`SP26-PE1` và `SU26-PE1`). Tổng 4 câu này chiếm **5.5 điểm**.
- **Chiều:** Ôn chuẩn Use Case (`<<include>>`, `<<extend>>`, System Boundary, Primary/Secondary Actor) và luyện vẽ **Q2** bằng **Draw.io**.
- **Tối:** Luyện viết **Q3 (UC Specification)** đầy đủ các trường trong MS Word.

### Ngày 03/12: Thực hành PE — Class Diagram & Thi thử 120 phút
- **Sáng:** Ôn **Q5 (Class Diagram)**: thuộc tính + kiểu dữ liệu, phương thức, Multiplicity, Inheritance, Aggregation vs Composition.
- **Chiều:** Làm **1 đề PE hoàn chỉnh trong 120 phút** (khuyên dùng `SU26-PE2` hoặc `SP26-PE2`) bằng MS Word + Draw.io.
- **Tối:** Tự chấm theo Scoring Rubric, kiểm tra kỹ quy cách nộp bài (nén `.zip` gồm file `.docx` + file nguồn `.drawio` của Use Case & Class Diagram).

### Ngày 04/12: Tập trung FE (`FE-SWE202c` trên Google Drive)
- **Sáng & Chiều:** Xem và giải toàn bộ 4 video đề thi cuối kỳ trong thư mục Drive `FE-SWE202c`:
  - `SWE202c - SP26 - Đề 1`
  - `SWE202c - SP26 - Đề 2`
  - `SWE202c - SU26 - Đề 1`
  - `SWE202c - SU26 - Đề 2`
- **21:00 – 22:30 (Tối 04/12):** Tổng ôn lại cả PE & FE:
  - Rà lại checklist PE (khung trả lời Q1, Q4, Q6, Q7; ký hiệu Draw.io cho Q2, Q5).
  - Ôn lại các câu lý thuyết trắc nghiệm hay nhầm của FE.

---

## Output 4: Đánh giá Playlist & 3 Video YouTube

- **Video `MaC95ZwAotk`**: Qua kiểm tra tìm kiếm, đây là video *"Tổng hợp toàn bộ kiến thức cơ bản SWE202c trong 7 phút || Tuấn và Quân FPT"*, **hiện không khả dụng / đã bị xóa**.
- **Playlist `PLQLFtWTRE_2o` và 2 video `ZvcHCc4GYQQ`, `aWqVAaZq8eQ`**: Không có thông tin mục lục công khai chi tiết để xác nhận nội dung. Do đó, **không có bằng chứng** cho thấy danh sách này bao quát đủ các phần thi thực hành mới của năm 2026 như **Question 6 (AI in Coding)** hay **NFRs Trade-off (Q4.2)**.
- **Kết luận:** Không nên phụ thuộc vào playlist/video này. Hãy dùng **Obsidian `SWE202c`** + **4 đề PE** + **4 video đề FE trên Google Drive** làm tài liệu chính.
