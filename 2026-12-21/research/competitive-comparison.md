# Lexora khác gì Notion, NotebookLM và các công cụ PDF?

Đối chiếu tài liệu chính thức ngày 20/12/2026 và mã Lexora main 503a129. Đây là phân tích phạm vi sản phẩm, chưa phải kết quả thử nghiệm đối chứng. Trang trợ giúp Google hiện dùng tên Gemini Notebook cho NotebookLM.

## Định vị bằng một câu

Lexora tập trung giúp người Việt đọc PDF tiếng Anh bằng cách đặt bản gốc cạnh bản dịch, hỏi theo tài liệu rồi mở lại đúng vùng nguồn để kiểm tra. Bài tập hỗ trợ ôn nội dung vừa đọc. Desktop bổ sung lựa chọn dịch tại máy.

## Các sản phẩm đã làm được gì?

|Sản phẩm|Công việc được mô tả chính thức|Trọng tâm Lexora đem ra kiểm chứng|
|---|---|---|
|Notion / Notion AI|Tổ chức trang, cơ sở dữ liệu và công việc. AI có dịch nội dung và tìm câu trả lời kèm nguồn. [Notion · trang và dữ liệu](https://www.notion.com/help/what-is-a-database) [Notion AI · dịch nội dung](https://www.notion.com/help/notion-ai-faqs) [Notion AI · tìm kiếm có trích dẫn](https://www.notion.com/help/enterprise-search)|Tập trung trình đọc PDF gốc và bản dịch cạnh nhau, hỏi rồi mở vùng nguồn.|
|NotebookLM / Gemini Notebook|Hỏi theo nguồn, mở trích dẫn và tạo học liệu như câu hỏi ôn tập. [Google · hỏi đáp theo nguồn](https://support.google.com/gemininotebook/answer/16179559?hl=en) [Google · học liệu và notebook](https://support.google.com/gemininotebook/answer/16206563?hl=en)|Ưu tiên đối chiếu Anh–Việt trong trình đọc. Desktop có dịch cục bộ và hiệu đính.|
|DeepL|Dịch tài liệu và giữ định dạng, có hỗ trợ PDF. [DeepL · dịch tài liệu](https://www.deepl.com/en/products/translator)|Nối bản dịch với hỏi đáp, mở nguồn và bài tập theo tài liệu.|
|ChatPDF|Hỏi PDF bằng nhiều ngôn ngữ, xem tài liệu cạnh hội thoại và mở trích dẫn. [ChatPDF · mô tả chính thức](https://www.chatpdf.com/)|Ưu tiên bố cục gốc, bản dịch và trợ lý trong cùng trình đọc.|

Notion cũng có dịch và trích dẫn. NotebookLM cũng có câu hỏi ôn tập. ChatPDF cũng mở được nguồn PDF. DeepL cũng dịch tài liệu giữ định dạng. Vì vậy, một tính năng đơn lẻ trong các nhóm này chưa chứng minh tính mới của Lexora. Chưa thấy một chức năng trong các trang đã đọc cũng chưa đủ kết luận sản phẩm đó không hỗ trợ.

## Lexora có gì trong mã hiện tại?

|Ưu tiên|Hành vi cụ thể|Trạng thái và giới hạn|
|---|---|---|
|Đọc song ngữ|Reader Web đặt PDF gốc cạnh bản dịch, có hỏi theo tài liệu.|Có mã và ảnh demo đã lưu.|
|Kiểm chứng nguồn|Trích dẫn gắn phiên bản, trang và vùng văn bản, có kiểm quyền.|Có mã và kiểm thử kỹ thuật, chưa đảm bảo mọi câu AI đều đúng.|
|Học từ PDF|Bài tập có lựa chọn đáp án, giải thích và nguồn.|Có mã tương tác, chất lượng nội dung phải chấm riêng.|
|Lựa chọn cục bộ|Desktop Windows dịch ngoại tuyến bằng VinAI, hiệu đính và xuất PDF.|Có trong Desktop. Hiệu đính trực tiếp trên Web còn thuộc P1.|

Các ranh giới quyền, hạn mức token, ánh xạ tên mô hình và chỉ số vận hành giúp kiểm soát dịch vụ. Đây là nền tảng thực hiện sản phẩm, chưa tự chứng minh trải nghiệm tốt hơn đối thủ. MCP tìm bài nghiên cứu và AI xử lý nhiều bước còn có phạm vi giới hạn. Không dùng các mục này để khẳng định Lexora có khả năng độc quyền.

## Kiểm chứng lợi ích theo P0 đến P3

|Giai đoạn|Việc nghiên cứu|Đầu ra và điều kiện đọc kết quả|
|---|---|---|
|P0|Dùng hai PDF mẫu, mỗi tệp hai câu hỏi, để diễn tập đọc song ngữ và mở nguồn.|Lưu tệp được phép dùng, phiên bản, câu hỏi, ảnh và số bước. Chỉ gọi là minh họa, chưa suy rộng ưu thế.|
|P1|Đề xuất thử sáu PDF gồm văn bản, bảng và bản quét, mỗi tệp ba câu hỏi.|Đo 18 tình huống trên quy trình phù hợp của mỗi công cụ. Hoán đổi thứ tự dùng. Ghi model, gói, cài đặt và công việc không áp dụng.|
|P2|Mở rộng nguồn và lĩnh vực, kiểm công cụ tìm bài và xử lý nhiều bước.|Có đáp án tham chiếu và người duyệt phù hợp. Tách chất lượng tìm nguồn, trả lời, dịch và thời gian thao tác.|
|P3|Lặp lại với nhóm người dùng và tải vận hành lớn hơn.|Ghi tỷ lệ hoàn thành, lỗi quyền, chi phí và độ trễ. Cần thiết kế cỡ mẫu trước khi kết luận thống kê.|

Đo thời gian mở đúng đoạn, độ đúng của câu trả lời, độ đúng của nguồn và lỗi thuật ngữ. Một câu trả lời đúng nhưng trỏ sai bảng vẫn không đạt tiêu chí nguồn. Giữ cùng PDF và câu hỏi, đồng thời công khai khác biệt model, gói và khả năng cấu hình giữa các dịch vụ. Chưa có số đo thì để trống, không điền kết quả ước đoán.

## Cách nói khi pitching

“Notion giúp tổ chức công việc và NotebookLM hỗ trợ nghiên cứu theo nguồn. Lexora chọn một luồng cụ thể cho người Việt là đọc PDF gốc cạnh bản dịch, hỏi và mở nguồn ngay trong trình đọc. Em đã có mã cho luồng này cùng bản Desktop dịch tại máy. Em cần thử cùng tài liệu và tiêu chí để biết luồng đó có giúp người đọc làm việc tốt hơn không.”

Source code [Lexora-notebook](https://github.com/ChuTungDuongg/Lexora-notebook). Đối chiếu chi tiết [main 503a129](https://github.com/ChuTungDuongg/Lexora-notebook/tree/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32). Mục này dùng chung cho proposal, mindmap, pitch và nhật ký nghiên cứu.
