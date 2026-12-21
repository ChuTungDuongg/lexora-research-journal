# Lexora · Research Journal

Nhật ký nghiên cứu và phát triển **Lexora**, ứng dụng giúp người Việt đọc PDF tiếng Anh, đối chiếu bản dịch, hỏi theo tài liệu và mở lại nguồn để kiểm tra.

**[Source code sản phẩm Lexora →](https://github.com/ChuTungDuongg/Lexora-notebook)**

**[Nhật ký mới nhất · 22/12/2026 →](2026-12-22/README.md)**

**[Bộ proposal, pitch và sprint · snapshot 21/12/2026 →](2026-12-21/README.md)**

**[Pitch 10 phút · HTML](2026-12-21/pitch/Lexora-Pitch-10-Minutes.html)** · **[Proposal PDF](2026-12-21/proposal/Lexora-VSF-Engineering-Report.pdf)** · **[Lịch sprint](2026-12-21/sprints/Lexora-Dev-Sprints.pdf)**

Repo này lưu câu hỏi nghiên cứu, quyết định, tài liệu và bằng chứng theo ngày. Code chạy sản phẩm nằm ở repo **Lexora-notebook** phía trên. Nhật ký 22/12 đối chiếu [main `1b6c8cdd`](https://github.com/ChuTungDuongg/Lexora-notebook/tree/1b6c8cdd8994ba424e209c8a37787ae55587028c07ffa9e445e86ea068f050cb), bản merge tối 21/12, với nhánh Agentic RAG local chưa push và chưa merge. Bộ proposal, pitch và sprint ngày 21/12 vẫn giữ nguyên mốc `503a129` của chính bộ tài liệu đó.

## Nghiên cứu mới nhất

**[Từ một AI trả lời đúng đến một trợ lý thực sự hữu ích cho người dùng](2026-12-22/README.md)** nhìn lại khoảng cách giữa điểm evaluation và hành trình học thực tế. Nhật ký đi từ yêu cầu dạy lại, sơ đồ, quiz và kế hoạch 10 phút đến cách phân chia quyền quyết định giữa mô hình và backend.

Case Market Days cho thấy truy xuất đúng chưa đảm bảo câu cuối đủ ý. Bản thử mới trả lại được so sánh doanh thu nhưng vẫn thiếu một phần giải thích. Hỏi lại tương tác đã có Luna thật, còn lỗi khôi phục và tiếp tục công việc. Các kết quả live, offline và phần chưa đạt được tách trong [phụ lục bằng chứng](2026-12-22/evidence/experiment-summary.md). Bài cũng ghi lại thiếu sót trong cách làm việc với AI Coding Agent và trách nhiệm tự đọc, kiểm chứng thay đổi.

| Đọc trong | Tài liệu ngày 22/12 |
|---|---|
| 3–5 phút | [Nhật ký chính và câu hỏi cho mentor](2026-12-22/README.md) |
| Theo chủ đề | [Evaluation và trải nghiệm](2026-12-22/research/evaluation-and-user-experience.md), [Agentic RAG và autonomy](2026-12-22/research/agentic-rag-and-autonomy.md) |
| Đọc sâu | [Kiểm chứng bảng và cách làm engineering](2026-12-22/research/ai-agent-engineering-lessons.md), [quyết định hạ tầng](2026-12-22/research/infrastructure-decisions.md) |
| Đối chiếu | [Số liệu, phiên bản và giới hạn](2026-12-22/evidence/experiment-summary.md), [danh mục nguồn](2026-12-22/evidence/source-index.json) |

![Lexora Web đặt PDF gốc, bản dịch và phần hỏi đáp cạnh nhau](2026-12-21/demo/lexora-web-reader-bilingual.jpg)

*Ảnh từ bản xem trước trong source code, sử dụng tài liệu mẫu và kết quả đã lưu. Đây là minh họa giao diện, không phải bằng chứng một lần gọi AI trực tiếp.*

## Mentor nên bắt đầu từ đâu?

|Thời gian đọc|Nội dung|Điều có thể kiểm tra|
|---|---|---|
|1 phút|[Nhật ký 22/12](2026-12-22/README.md) và [mốc GitHub, local](2026-12-22/evidence/experiment-summary.md)|Điều đã học, phần đã merge và phần mới thử local.|
|10 phút|[Pitch HTML](2026-12-21/pitch/Lexora-Pitch-10-Minutes.html) và [lời thuyết trình](2026-12-21/pitch/Lexora-Pitch-Speaker-Notes.md)|Ví dụ cụ thể, tính năng, so sánh sản phẩm, kiến trúc, SOLID, mẫu thiết kế và cách làm việc.|
|Đọc sâu|[Proposal 188 trang](2026-12-21/proposal/Lexora-VSF-Engineering-Report.pdf)|Phân rã sản phẩm, trạng thái code, thiết kế, chất lượng, rủi ro và lộ trình.|
|Xem toàn cảnh|[Mindmap PDF](2026-12-21/mindmap/Lexora-Mindmap.pdf), [XMind](2026-12-21/mindmap/Lexora-Top-Down.xmind), [bản chữ](2026-12-21/mindmap/ban-do.md)|63 nhánh, 30 ví dụ bậc thang và chú giải cách đọc.|
|Theo dõi kế hoạch|[Sprint dev 12 trang](2026-12-21/sprints/Lexora-Dev-Sprints.pdf)|Lịch đến 01/01/2027, làm cả cuối tuần, mỗi buổi 2–4 giờ và điều kiện hoàn thành.|

GitHub hiển thị mã của tệp HTML. Để trình chiếu, mở tệp pitch, chọn **Download raw**, rồi mở bằng Chrome hoặc Edge. Ảnh và phông chữ đã nhúng nên có thể trình bày ngoại tuyến. Dùng mũi tên để chuyển slide, **F** để toàn màn hình và **P** để mở ghi chú riêng. Bài có 16 slide chính với thời lượng gợi ý 600 giây, kèm năm slide phụ lục.

## Lexora giúp người đọc làm được gì?

Ví dụ một PDF tiếng Anh ghi doanh thu tháng 4 là 1.500 USD nhưng chưa ghi chi phí. Người dùng xem bản dịch, hỏi về lợi nhuận rồi mở lại câu gốc để kiểm tra. Kết quả cần nêu rằng tài liệu chưa đủ dữ liệu tính lợi nhuận. Câu trả lời có nguồn giúp người đọc kiểm tra căn cứ.

|Phân hệ|Đã có trong mã đối chiếu|Giới hạn cần đọc cùng|
|---|---|---|
|Đọc PDF song ngữ|PDF gốc, bản dịch và trợ lý trong Reader, có phạm vi cả tài liệu, trang hoặc đoạn chọn.|Ảnh demo dùng nội dung đã lưu. PDF phức tạp cần kiểm riêng.|
|Hỏi đáp theo tài liệu|Tìm đoạn bằng PostgreSQL toàn văn, dẫn nguồn, luồng sự kiện và mở lại hội thoại.|Chưa có bằng chứng chất lượng đại diện cho mọi ngành. Chưa dùng embedding hoặc pgvector trong đường chạy hiện tại.|
|Học từ tài liệu|Khối bài tập tương tác, đáp án, giải thích và nguồn.|Chất lượng nội dung AI phải chấm riêng với việc giao diện hoạt động.|
|Desktop và hiệu đính|Desktop dịch cục bộ bằng VinAI, hiệu đính, xuất PDF và sao lưu. Bản main tối 21/12 đã tích hợp thêm hiệu đính và xuất trong Reader Web.|Bộ proposal ngày 21/12 giữ mô tả theo mốc cũ. Cần đọc cùng commit và cờ cấu hình của bản chạy.|
|Quyền và tài khoản|Người dùng, admin hệ thống và nhân viên có quyền theo phạm vi.|Có màn hình không đồng nghĩa tất cả quy trình vận hành đã hoàn chỉnh.|
|Mô hình và chi phí|Ánh xạ ba nhãn mô hình, hạn mức token, giữ tạm và chốt sử dụng, xử lý gửi lặp.|Thanh toán thuê bao định kỳ chưa hoàn chỉnh. Tên gói và giá trong proposal là đề xuất.|
|Công cụ, MCP và nhiều tác nhân|Có bản giới hạn và cờ cấu hình.|MCP hiện có metadata như tiêu đề, DOI. Không đảm bảo toàn văn. Công cụ chỉ chạy tác vụ định trước có xác nhận.|
|Cập nhật Desktop|Tra phiên bản phát hành và mở trang tải HTTPS.|Chưa tự tải hoặc chạy bộ cài. Các bước tự cập nhật nằm ở lộ trình tiếp theo.|

### Ôn tập ngay từ tài liệu

![Bài tập Lexora có đáp án, giải thích và nguồn](2026-12-21/demo/lexora-web-quiz-correct.png)

*Ảnh giao diện bài tập từ bản xem trước, dùng nội dung thử đã lưu. Độ đúng của giải thích cần đánh giá bằng bộ câu hỏi riêng.*

<details>
<summary><strong>Xem thêm ảnh quản trị, Chat và Desktop</strong></summary>

#### Quản trị hệ thống

![Màn hình admin Lexora](2026-12-21/demo/lexora-web-admin.jpg)

Dashboard dùng dữ liệu mẫu. Các chỉ số trong ảnh không phải số người dùng hoặc doanh thu thực tế.

#### Chat AI

![Màn hình Chat AI Lexora](2026-12-21/demo/lexora-web-chat.png)

Ảnh từ source code. Phạm vi tính năng và điều kiện cấu hình được ghi trong tài liệu triển khai.

#### Desktop

![Trình đọc Desktop Lexora](2026-12-21/demo/lexora-reader.png)

Desktop giữ lựa chọn đọc, dịch và hiệu đính tại máy. Không xem ảnh Desktop là bằng chứng mọi chức năng Web đã có trên bản cài.

</details>

## Khác gì Notion, NotebookLM và công cụ tương tự?

Notion tổ chức trang và công việc, đồng thời có AI dịch và tìm kiếm kèm nguồn. NotebookLM hỗ trợ hỏi theo nguồn và tạo học liệu. Vì vậy, dịch, chat hoặc trích dẫn riêng lẻ chưa chứng minh sự mới của Lexora.

**Trọng tâm Lexora là luồng đọc PDF song ngữ cho người Việt:** đối chiếu gốc và dịch, hỏi rồi mở vùng nguồn trong trình đọc, kèm bài tập và lựa chọn Desktop cục bộ. Đây là định vị cần kiểm chứng, chưa phải kết luận Lexora chính xác hơn, nhanh hơn hoặc rẻ hơn.

Đọc [bảng so sánh có nguồn chính thức](2026-12-21/research/competitive-comparison.md) với **Notion, NotebookLM, DeepL và ChatPDF**. Bảng phân biệt khả năng được mô tả, phần đã có của Lexora và kế hoạch đối chứng P0 đến P3. Proposal trình bày tại trang 19–20, mindmap tại nhánh **F02**, pitch tại slide **6** và phụ lục **E**.

## Bằng chứng của bộ tài liệu ngày 21/12

Các mốc dưới đây thuộc snapshot đã lưu. Đọc [đối chiếu ngày 22/12](2026-12-22/evidence/experiment-summary.md) để xem các vòng Reader, kết quả DEV giữa vòng và nhánh local. Các số liệu không được cộng hoặc dùng thay cho nhau.

|Bằng chứng|Kết quả ghi nhận|Cách hiểu|
|---|---|---|
|[Lần đối chiếu backend](2026-12-21/evidence/backend-run.json) và [log](2026-12-21/evidence/pytest-main.log)|721 đạt, 2 bỏ qua, 0 lỗi trên 36 tệp kiểm thử, PostgreSQL 17 riêng, provider mô phỏng.|Kiểm kỹ thuật, quyền và luồng xử lý. Không đo chất lượng AI thật.|
|[Báo cáo AI DEV v6](2026-12-21/evidence/chat-ai-evaluation.md)|280/300 ca đạt đủ hành vi, tương đương 93,3%. 283/300 đạt ngữ nghĩa.|Kết quả trên bộ phát triển, có dùng AI chấm mù. Chưa chứng minh cho mọi PDF.|
|[Kiểm bộ PDF](2026-12-21/evidence/pdfs-validation.json)|188 trang proposal, 65 trang mindmap, 12 trang sprint và 15 ô đánh dấu.|Không có lỗi vùng chữ, liên kết nội bộ hoặc cảnh báo biên dịch trong lần kiểm. Cả ba PDF dùng pdfLaTeX.|
|[Kiểm pitch](2026-12-21/evidence/pitch-validation.json)|16 slide chính, 600 giây và 5 phụ lục, chạy ngoại tuyến.|Đã kiểm điều hướng, ghi chú, sửa chữ, xuất HTML và tỷ lệ 16:9 ở nhiều kích thước.|

Báo cáo DEV v6 của ứng viên đã chấm đủ vẫn giữ **DEV_FAIL** và **HELDOUT_LOCKED**. Ứng viên sau mới chấm 120/300 ca với 112 ca đạt đầy đủ, nên chưa có điểm toàn bộ mới. Các hồ sơ Reader có kết quả riêng và human evaluation còn chờ. Repo không đánh dấu P0 hoàn tất hoặc suy ra mức độ hoàn thành từ số dòng code.

## Thiết kế phần mềm được phân tích thế nào?

Proposal và pitch giải thích **Strategy** bằng việc chọn bộ dịch, **Adapter** bằng chuyển phản hồi về dạng chung và **Command** bằng công việc được lưu kèm mã, tham số, trạng thái. Các mẫu còn lại có mức áp dụng và bằng chứng riêng.

Phân tích **SOLID** gồm cả điểm đã làm và điểm cần sửa: tách kiểm quyền, mở rộng bộ dịch, kiểm hành vi thay thế, giao diện nhỏ và truyền bộ xử lý từ bên ngoài. Chat còn phụ thuộc sâu vào kho dữ liệu. Đọc [đánh giá thiết kế, Clean Code và Quality](2026-12-21/research/engineering-main.md) để xem đường mã và giới hạn của từng nhận xét.

## Lộ trình P0 đến P3

|Giai đoạn|Trọng tâm|Điều kiện để nói đã tiến thêm|
|---|---|---|
|P0|Bản dùng thử trước buổi gặp mentor.|Sửa ca AI chưa đạt, kiểm quyền, nguồn, phục hồi và diễn tập đúng bản dựng.|
|P1|Vận hành và thuê bao.|Thanh toán, đối soát, hỗ trợ và cập nhật có kiểm chứng.|
|P2|Nghiên cứu nhiều nguồn.|Mở rộng MCP và xử lý nhiều bước, có giới hạn quyền, ngân sách và bộ đánh giá.|
|P3|Nhóm và tổ chức.|Cộng tác, thêm nhà cung cấp và vận hành theo quy mô được kiểm chứng.|

Lịch đến **01/01/2027** tập trung P0. Một phần ở các giai đoạn sau đã có bản giới hạn trong code, nhưng chưa đủ để coi cả giai đoạn hoàn tất.

## Autonomy at Work và cách ghi tiến độ mỗi ngày

Autonomy at Work ở đây là năng lực làm việc tự chủ của cá nhân: đặt câu hỏi, chia việc, cân nhắc phương án, thử nghiệm, kiểm kết quả và biết khi nào cần hỏi mentor. Repo là nơi lưu bằng chứng. Việc có nhiều commit hoặc dùng AI tự động chưa tự chứng minh năng lực này.

Mỗi ngày tạo thư mục **`YYYY-MM-DD/` ngay tại root**, dùng [mẫu nhật ký](JOURNAL-TEMPLATE.md) và dẫn tới đầu ra cụ thể. Một bản ghi nên có câu hỏi, nguồn đã đọc, quyết định, kết quả quan sát, giới hạn và việc tiếp theo. Ghi commit của code sản phẩm khi một thử nghiệm phụ thuộc mã. Không chỉ ghi “đã tìm hiểu”.

|Ngày|Đầu ra được lưu|Trạng thái|
|---|---|---|
|[18/12/2026](2026-12-18/README.md)|Các PDF, XMind và gói SongNgu ban đầu do chủ dự án cung cấp.|Tài liệu đầu vào, giữ nguyên để đối chiếu lịch sử.|
|[20/12/2026](2026-12-20/README.md)|Snapshot hồ sơ đồng bộ main và kết quả kiểm kỹ thuật.|Bản lưu trước bổ sung so sánh. Đọc bản 21/12 để dùng tài liệu mới nhất.|
|[21/12/2026](2026-12-21/README.md)|Pitch viết lại, so sánh sản phẩm, PDF và mindmap đồng bộ, ảnh demo và bằng chứng.|Snapshot tài liệu giữ nguyên.|
|[22/12/2026](2026-12-22/README.md)|Bài học evaluation, trải nghiệm, Agentic RAG, dữ liệu bảng, hạ tầng và cách làm với coding agent.|Nhật ký mới nhất. Phân biệt main đã merge và commit local chưa push.|

Ngày của tài liệu đầu vào và snapshot được ghi theo bản đã nhận hoặc bàn giao. Việc nhập chúng vào repo mới không có nghĩa repo đã được duy trì hằng ngày từ trước. Những ngày tiếp theo sẽ ghi tiến độ thực tế thay vì tạo sẵn kết quả.

```text
lexora-research-journal/
├── README.md
├── JOURNAL-TEMPLATE.md
├── 2026-12-18/               # Tài liệu SongNgu ban đầu
├── 2026-12-20/               # Snapshot trước bổ sung so sánh
├── 2026-12-22/               # Nhật ký nghiên cứu mới nhất
│   ├── README.md            # Bài đọc ngắn cho mentor
│   ├── research/            # Phân tích chuyên sâu và sơ đồ Mermaid
│   ├── evidence/            # Kết quả, nguồn và giới hạn đã biên tập
│   └── MANIFEST-SHA256.json
└── 2026-12-21/               # Snapshot bộ tài liệu trình bày
    ├── README.md            # Nhật ký và mục lục ngày
    ├── proposal/            # Hồ sơ PDF
    ├── mindmap/             # PDF, XMind, OPML và cây dữ liệu
    ├── sprints/             # Kế hoạch dev
    ├── pitch/               # HTML, lời nói và bộ nguồn
    ├── research/            # So sánh, trạng thái và phân tích
    ├── demo/                # Ảnh giao diện kèm chú thích
    ├── prototypes/          # Mô phỏng giá, vận hành, quy mô, Chat
    ├── evidence/            # Kết quả kiểm tra và nguồn đối chiếu
    └── sources/             # Nguồn TeX và công cụ dựng trong ZIP
```

## Tải và dựng lại tài liệu

- [Bộ nguồn hồ sơ](2026-12-21/sources/Lexora-VSF-Complete-Portfolio.zip) chứa nguồn TeX, cây sơ đồ, các chương Markdown, công cụ dựng và bằng chứng. Dựng bằng **pdfLaTeX**, theo README trong gói.
- [Bộ nguồn pitch](2026-12-21/pitch/Lexora-Pitch-Source.zip) chứa nội dung, CSS, JavaScript, ảnh và phông. HTML bàn giao chạy độc lập.
- [SHA-256 của bộ ngày 21/12](2026-12-21/MANIFEST-SHA256.json) dùng để đối chiếu các tệp đã lưu.
- [SHA-256 của nhật ký ngày 22/12](2026-12-22/MANIFEST-SHA256.json) đối chiếu bài viết và bằng chứng mới. Các snapshot ngày trước giữ nguyên.

Người phụ trách **[ChuTungDuongg](https://github.com/ChuTungDuongg)**. Nguồn triển khai chính **[Lexora-notebook](https://github.com/ChuTungDuongg/Lexora-notebook)**. Kết quả và giới hạn trong repo luôn cần đọc cùng phiên bản mã được ghi nhận.
