# Lexora · Hiểu dự án trong 10 phút

Người trình bày ChuTungDuongg. Đối chiếu main 503a129 ngày 20/12/2026.

16 slide chính có tổng thời lượng gợi ý 600 giây. 5 slide phụ lục dùng khi trao đổi. Mỗi slide trình bày một ý và đi theo ví dụ PDF bán hàng giả định.

Phím mũi tên hoặc Space chuyển slide. F toàn màn hình. P mở ghi chú riêng. T chạy đồng hồ. R xem nguồn. M mở mục lục. A đến phụ lục. E sửa chữ, Ctrl+S xuất HTML.

Ảnh giao diện dùng dữ liệu demo đã lưu. Các khung báo cáo bán hàng và bài tập là minh họa. Bộ slide chạy ngoại tuyến và không gọi API.

Năng lực làm việc tự chủ thuộc cá nhân. Repo nhật ký lưu bằng chứng nghiên cứu và liên kết tới code sản phẩm, không tự chứng minh tác giả đã hiểu hay hoàn thành mọi việc.

Source code sản phẩm https://github.com/ChuTungDuongg/Lexora-notebook
Repo nhật ký https://github.com/ChuTungDuongg/lexora-research-journal

## 01. Đọc PDF tiếng Anh.
Hiểu bằng tiếng Việt.

00:00 đến 00:20 · 20 giây

Lexora là ứng dụng giúp người Việt đọc và học từ tài liệu PDF tiếng Anh. Người dùng xem bản gốc cạnh bản dịch, hỏi AI về nội dung và bấm vào nguồn để kiểm tra câu trả lời. Em sẽ dùng một báo cáo bán hàng giả định xuyên suốt bài, sau đó giải thích những lựa chọn thiết kế đã có trong mã. Mốc đối chiếu là main 503a129 ngày 20 tháng 12 năm 2026.

Nguồn tham chiếu

- [README và phạm vi bản hiện tại](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/README.md)

## 02. Dịch được câu chữ vẫn có thể hiểu sai

00:20 đến 00:55 · 35 giây

Giả sử em đọc báo cáo tiếng Anh này. Tháng 4 bán 150 giỏ, mỗi giỏ 10 đô la, nên doanh thu là 1.500 đô la. Em dễ nghĩ rằng đó cũng là lợi nhuận. Nhưng câu cuối nói người bán chưa ghi chi phí. Vì lợi nhuận phải trừ chi phí, tài liệu chưa cho phép kết luận. Em cần vừa hiểu nghĩa, vừa nhìn thấy bằng chứng cho câu trả lời. Đây là ví dụ minh họa do em dựng để giải thích bài toán, không phải báo cáo của khách hàng.

Nguồn tham chiếu

- [Quyền tài liệu, thử gửi lặp và chốt sử dụng](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/day09-qa-report.md)

## 03. Một PDF, ba việc ngay trong Lexora

00:55 đến 01:45 · 50 giây

Đầu tiên, người dùng tải PDF lên và đọc tiếng Anh cạnh tiếng Việt. Tiếp theo, người dùng hỏi liệu lợi nhuận tháng 4 có phải 1.500 đô la không. Trợ lý cần chỉ ra đây là doanh thu và tài liệu thiếu chi phí để tính lợi nhuận. Cuối cùng, người dùng bấm vào trích dẫn, tức đường dẫn về đoạn tài liệu mà AI vừa sử dụng. Trình đọc mở đúng trang và vùng văn bản. Nhờ vậy người đọc có thể tự kiểm tra kết luận. Ba khung này là minh họa luồng sử dụng, không phải ảnh một lần gọi mô hình trực tiếp.

Nguồn tham chiếu

- [README và phạm vi bản hiện tại](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/README.md)
- [Chat, bài tập và công cụ](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-implementation.md)
- [Quyền tài liệu, thử gửi lặp và chốt sử dụng](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/day09-qa-report.md)

## 04. Bản gốc, bản dịch và trợ lý ở cạnh nhau

01:45 đến 02:15 · 30 giây

Đây là giao diện thật trong bản xem trước của dự án. Ba vùng lần lượt là PDF tiếng Anh, bản dịch tiếng Việt và phần hỏi đáp. Ví dụ trong ảnh là tài liệu y khoa, khác với báo cáo giả định vừa giải thích. Người đọc có thể hỏi trên cả tài liệu, trang đang mở hoặc đoạn đang chọn. Nguồn cần đưa về đúng phiên bản và đúng vùng trên trang. Ảnh sử dụng bản dịch và cuộc trò chuyện đã lưu. Slide hoạt động ngoại tuyến nên đây là minh chứng giao diện, không phải demo AI chạy trực tiếp.

Nguồn tham chiếu

- [README và phạm vi bản hiện tại](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/README.md)
- [Quyền tài liệu, thử gửi lặp và chốt sử dụng](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/day09-qa-report.md)

## 05. Đọc xong có thể tự kiểm tra đã hiểu chưa

02:15 đến 02:45 · 30 giây

Lexora còn có thể tạo câu hỏi từ đoạn vừa đọc. Với ví dụ bán hàng, câu hỏi doanh thu tháng 4 có đáp án 1.500 đô la, vì 150 nhân 10 bằng 1.500. Sau khi chọn, người dùng xem giải thích và mở lại đoạn gốc. Luồng bài tập đã có mã và giao diện tương tác. Câu hỏi trên slide là minh họa cách sử dụng. Độ đúng của câu hỏi do AI tạo vẫn phải được chấm riêng, vì việc một nút bấm hoạt động chưa chứng minh lời giải đúng.

Nguồn tham chiếu

- [Chat, bài tập và công cụ](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-implementation.md)
- [Dữ liệu câu hỏi và bài tập](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/chat/lesson.py)

## 06. Lexora tập trung vào việc đọc PDF song ngữ

02:45 đến 03:30 · 45 giây

Notion tổ chức các trang, cơ sở dữ liệu và công việc. Notion AI cũng dịch nội dung và tìm câu trả lời có trích dẫn, nên em không xem dịch hay trích dẫn là điểm độc quyền. NotebookLM, hiện được trang trợ giúp gọi là Gemini Notebook, chuyên làm việc với nguồn và có học liệu như câu hỏi ôn tập. Lexora chọn một luồng hẹp hơn cho người Việt là đọc PDF gốc cạnh bản dịch, hỏi theo tài liệu và mở đúng vùng nguồn. Desktop bổ sung khả năng dịch tại máy. Đây là định vị và phạm vi đã có mã, chưa phải kết luận Lexora trả lời chính xác hơn hay nhanh hơn đối thủ. Muốn kết luận cần thử cùng PDF, câu hỏi và tiêu chí.

Nguồn tham chiếu

- [Notion · trang và cơ sở dữ liệu](https://www.notion.com/help/what-is-a-database)
- [Notion AI · tìm kiếm và trích dẫn](https://www.notion.com/help/enterprise-search)
- [Notion AI · dịch nội dung](https://www.notion.com/help/notion-ai-faqs)
- [NotebookLM / Gemini Notebook · hỏi đáp có nguồn](https://support.google.com/gemininotebook/answer/16179559?hl=en)
- [NotebookLM / Gemini Notebook · học liệu](https://support.google.com/gemininotebook/answer/16206563?hl=en)
- [README và phạm vi bản hiện tại](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/README.md)

## 07. Có bản Web, bản Desktop và ba vai trò

03:30 đến 04:00 · 30 giây

Trên Web, người dùng có thư viện PDF, đọc song ngữ, hỏi AI và làm bài tập. Desktop trên Windows hỗ trợ dịch ngoại tuyến bằng VinAI, hiệu đính và xuất PDF. Hai bản có phạm vi riêng, nên em không coi mọi chức năng Web đều có trên Desktop. Người dùng làm việc với thư viện của mình. Admin quản trị tài khoản, mô hình và chi phí. Nhân viên chỉ làm những việc được cấp quyền theo phạm vi và thời hạn. Hạn mức theo gói đã có mã, còn thanh toán thuê bao hoàn chỉnh vẫn đang nằm trong kế hoạch.

Nguồn tham chiếu

- [README và phạm vi bản hiện tại](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/README.md)
- [Chat, bài tập và công cụ](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-implementation.md)
- [Ánh xạ mô hình, gói và hạn mức](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/ai/policy.py)

## 08. Trước khi trả lời, hệ thống phải tìm nguồn

04:00 đến 04:40 · 40 giây

Khi nhận một câu hỏi, máy chủ kiểm người hỏi có quyền đọc tài liệu không. Tiếp theo, hệ thống tìm các đoạn liên quan trong tài liệu được phép đọc. Hệ thống kiểm hạn mức rồi mới gửi câu hỏi kèm các đoạn tìm được sang mô hình AI. Kết quả quay lại giao diện cùng nguồn để người dùng kiểm tra. Trong mã hiện tại, giao diện dùng Next.js, máy chủ dùng FastAPI, còn việc tìm đoạn dựa trên PostgreSQL toàn văn và cách gộp thứ hạng RRF. Đây là cách đưa tài liệu liên quan vào câu trả lời, thường gọi là RAG. Tìm bằng vector và hạ tầng lưu trữ mở rộng còn là hướng phát triển.

Nguồn tham chiếu

- [Cách hệ thống tìm đoạn trong tài liệu](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/day08-implementation.md)
- [Cơ sở dữ liệu PostgreSQL](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/day07-postgres.md)
- [Chat, bài tập và công cụ](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-implementation.md)
- [Vòng đời yêu cầu AI và số dư token](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/ai/service.py#L182)

## 09. Mất mạng rồi mở lại phải tránh trừ hai lần

04:40 đến 05:20 · 40 giây

Token là đơn vị văn bản mô hình xử lý, và trong hệ thống còn là đơn vị theo dõi hạn mức. Ở ví dụ đơn giản này, hệ thống giữ trước 30 token, sau đó ghi nhận thực dùng 18 và trả lại 12. Nếu mất phản hồi, hệ thống chưa được tự đoán rằng mô hình chưa chạy. Cùng một yêu cầu giữ cùng mã công việc khi người dùng mở lại trạng thái. Nếu chưa biết mức dùng thực tế, phần giữ tạm phải chờ đối soát và chỉ chốt một lần. Mã hiện tại có kiểm thử gửi lặp, khởi động lại và phản hồi đến muộn. Các con số là minh họa, không phải chi phí cho một PDF.

Nguồn tham chiếu

- [Vòng đời yêu cầu AI và số dư token](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/ai/service.py#L182)
- [Quyền tài liệu, thử gửi lặp và chốt sử dụng](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/day09-qa-report.md)

## 10. Ba cách tổ chức mã để dễ đổi và dễ kiểm

05:20 đến 06:10 · 50 giây

Design Patterns là những cách tổ chức mã có thể dùng lại cho các vấn đề thường gặp. Trong Lexora, Strategy giúp chọn bộ dịch qua một quy tắc gọi chung, hiện có bộ mô phỏng và Luna. Adapter chuyển kết quả khác nhau từ nhà cung cấp về một dạng thống nhất, gồm nội dung và lượng token dùng. Command thể hiện ở việc lưu yêu cầu thành công việc có mã, tham số và trạng thái để kiểm lại khi xử lý tiếp. Ba tên kỹ thuật gắn với ba nhu cầu cụ thể là thay bộ dịch, đọc kết quả nhất quán và theo dõi công việc. Em chỉ ghi nhận mức áp dụng có thể đối chiếu với mã.

Nguồn tham chiếu

- [BatchProvider, Mock và Luna](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/translation/provider.py#L39)
- [Chuyển kết quả mô hình về Outcome và Usage](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/ai/responses.py)
- [Vòng đời yêu cầu AI và số dư token](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/ai/service.py#L182)
- [Điều phối Chat và các phụ thuộc](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/chat/service.py#L80)

## 11. SOLID giúp sửa một chỗ ít ảnh hưởng chỗ khác

06:10 đến 07:00 · 50 giây

SOLID là năm nguyên tắc giúp chia trách nhiệm và giảm phụ thuộc trong mã. S là một phần mã có một trách nhiệm rõ. Ví dụ LibraryPolicy tập trung kiểm quyền đọc, nhưng phần điều phối dịch còn gom nhiều việc nên cần tách tiếp. O là thêm cách làm mới qua điểm mở rộng sẵn có. BatchProvider cho phép thêm bộ dịch mà vẫn giữ cách gọi chung. L là thay bộ xử lý mà giữ đúng quy tắc đã hứa, chẳng hạn dịch mười đoạn phải trả đủ mười đoạn đúng thứ tự. Bộ mô phỏng chạy qua chưa đủ chứng minh Luna luôn đúng, nên phải thử cả trả thiếu đoạn, sai định dạng và thiếu thông tin sử dụng.

Nguồn tham chiếu

- [LibraryPolicy kiểm quyền đọc](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/library/policy.py#L17)
- [BatchProvider, Mock và Luna](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/translation/provider.py#L39)
- [Chuyển kết quả mô hình về Outcome và Usage](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/ai/responses.py)
- [Tiến trình dịch và điểm tiếp tục](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/translation/worker.py#L233)

## 12. Mỗi bộ phận chỉ nên biết phần mình cần

07:00 đến 07:50 · 50 giây

I là chia giao diện theo nhu cầu. Bộ phận chỉ cần dịch văn bản nên nhận chức năng dịch, còn kiểm kết nối là giao diện riêng. Desktop đã có các Protocol nhỏ thể hiện cách chia này. D là phần điều phối dựa vào quy tắc giao tiếp chung, còn bộ xử lý cụ thể được truyền từ bên ngoài. PageWorkflow đã nhận bộ đọc PDF và bộ dịch theo cách đó, giúp thay bằng bộ mô phỏng khi thử. Chat hiện vẫn lấy nhiều thứ qua Gateway và gọi phương thức nội bộ của kho dữ liệu. Em cần tách các cổng công khai cho ghi nhận sử dụng, thời gian và tìm kiếm, đồng thời giữ nguyên kiểm thử quyền và chống trừ lặp.

Nguồn tham chiếu

- [Các giao diện nhỏ của bộ dịch Desktop](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/songngu/translation/contracts.py#L19)
- [PageWorkflow nhận các bộ xử lý từ bên ngoài](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/songngu/translation/workflow.py#L39)
- [Điều phối Chat và các phụ thuộc](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/chat/service.py#L80)

## 13. Chạy đúng phần mềm và trả lời đúng là hai việc

07:50 đến 08:30 · 40 giây

Em kiểm hai loại kết quả. Lần đối chiếu mã hiện tại có 721 ca backend đạt, hai ca bỏ qua và không có lỗi, với PostgreSQL riêng và nhà cung cấp mô phỏng. Các ca này kiểm luồng, quyền và ghi nhận sử dụng. Riêng báo cáo AI ghi nhận 280 trên 300 tình huống đạt đủ tiêu chí, tương đương 93,3 phần trăm. Kết quả ngữ nghĩa là 283 trên 300. Vẫn còn một ca thiếu căn cứ chưa đạt và hai ca cần duyệt. Vì vậy quy trình chưa cho phép mở bộ kiểm tra cuối độc lập. Các số này chưa đủ kết luận chất lượng cho mọi tài liệu hoặc mọi ngành.

Nguồn tham chiếu

- [Kiểm thử phần xử lý phía máy chủ](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-backend-test-report.md)
- [Kết quả đánh giá câu trả lời AI](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-ai-evaluation.md)
- [Điều kiện chấp nhận chất lượng AI](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/eval/chat/protocol-v6.json)

## 14. Tự nghiên cứu, kiểm thử và ghi lại kết quả

08:30 đến 09:05 · 35 giây

Autonomy at Work trong dự án này là chủ động quyết định công việc và kiểm chứng phần mình bàn giao. Em chọn làm trọn luồng đọc, hỏi và kiểm nguồn trước. Khi đổi nền dữ liệu Web sang PostgreSQL hoặc giữ tương thích Desktop, quyết định được ghi lại để giải thích lý do. Em kiểm cả trường hợp sai quyền và mở lại sau mất mạng, rồi lưu kết quả cùng phiên bản mã. Em có dùng AI hỗ trợ viết và đánh giá. Trách nhiệm của em là hiểu thay đổi, đọc lại kết quả và quyết định phần nào đủ điều kiện đưa vào bản demo. Repo lexora-research-journal sẽ lưu nhật ký theo ngày và liên kết đầu ra với phiên bản mã. Đây là cách tổ chức mới để mentor theo dõi tiến độ, không phải bằng chứng đã có nhật ký đầy đủ cho mọi ngày.

Nguồn tham chiếu

- [Quyết định giữ tương thích Desktop](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/engineering/adr/005-compatibility.md)
- [Cơ sở dữ liệu PostgreSQL](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/day07-postgres.md)
- [Cách hệ thống tìm đoạn trong tài liệu](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/day08-implementation.md)
- [Kiểm thử phần xử lý phía máy chủ](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-backend-test-report.md)

## 15. Hoàn thiện bản dùng thử trước khi mở rộng

09:05 đến 09:35 · 30 giây

P là ký hiệu cho các giai đoạn ưu tiên, từ P0 đến P3. P0 tập trung bản dùng thử đáng tin, đóng các lỗi đánh giá AI và kiểm đúng bộ dữ liệu demo. P1 hoàn thiện thuê bao, đối soát và vận hành. P2 mở rộng việc tìm bài nghiên cứu bằng MCP, tức cách nối công cụ và nguồn bên ngoài, rồi cho AI xử lý nhiều bước có giới hạn. P3 phục vụ nhóm, tổ chức và thêm nhà cung cấp mô hình. Một phần của các giai đoạn sau đã có bản giới hạn trong mã, nhưng chưa đủ để coi là hoàn tất.

Nguồn tham chiếu

- [Kết quả đánh giá câu trả lời AI](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-ai-evaluation.md)
- [Chat, bài tập và công cụ](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-implementation.md)
- [README và phạm vi bản hiện tại](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/README.md)

## 16. Em muốn chốt phạm vi demo cùng mentor

09:35 đến 10:00 · 25 giây

Điều em muốn chứng minh trong bản demo là một người có thể đọc PDF tiếng Anh, hỏi về nội dung và tự mở nguồn để kiểm câu trả lời. Em xin mentor góp ý hai quyết định. Luồng đó đã đủ tập trung và đủ giá trị để làm bản dùng thử chưa. Trước khi mời thêm người dùng, nên ưu tiên điều kiện chất lượng nào. Phụ lục có bảng phân tích SOLID, mẫu thiết kế và giới hạn tính năng để trao đổi sâu khi cần.

Nguồn tham chiếu

- [README và phạm vi bản hiện tại](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/README.md)
- [Kết quả đánh giá câu trả lời AI](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-ai-evaluation.md)
- [Điều kiện chấp nhận chất lượng AI](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/eval/chat/protocol-v6.json)

## Phụ lục A Năm nguyên tắc SOLID trong mã hiện tại

Ngoài thời lượng chính

S là Single Responsibility. O là Open/Closed. L là Liskov Substitution. I là Interface Segregation. D là Dependency Inversion. Bảng tách bằng chứng hiện có và điểm cần sửa, vì một ví dụ đúng không chứng minh toàn dự án đã tuân thủ nguyên tắc. Các hàm điều phối dài là dấu hiệu cần đọc kỹ trách nhiệm, không tự nó chứng minh vi phạm.

Nguồn tham chiếu

- [LibraryPolicy kiểm quyền đọc](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/library/policy.py#L17)
- [BatchProvider, Mock và Luna](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/translation/provider.py#L39)
- [Các giao diện nhỏ của bộ dịch Desktop](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/songngu/translation/contracts.py#L19)
- [PageWorkflow nhận các bộ xử lý từ bên ngoài](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/songngu/translation/workflow.py#L39)
- [Điều phối Chat và các phụ thuộc](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/chat/service.py#L80)

## Phụ lục B Mẫu thiết kế nào có đủ căn cứ trong mã?

Ngoài thời lượng chính

Strategy và Adapter có giao diện chung rõ. Command thể hiện ở công việc được lưu bền. State ở đây là máy trạng thái lưu trong dữ liệu, không phải khẳng định có đầy đủ lớp State theo GoF. Observer có hành vi tương ứng qua sự kiện và SSE. Application factory không tự động là Factory Method. Một chuỗi bước không tự động là Chain of Responsibility. Composition không phải bằng chứng Template Method. Chưa có wrapper đủ căn cứ để ghi nhận Decorator.

Nguồn tham chiếu

- [BatchProvider, Mock và Luna](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/translation/provider.py#L39)
- [Chuyển kết quả mô hình về Outcome và Usage](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/ai/responses.py)
- [PageWorkflow nhận các bộ xử lý từ bên ngoài](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/songngu/translation/workflow.py#L39)
- [Vòng đời yêu cầu AI và số dư token](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/ai/service.py#L182)
- [Điều phối Chat và các phụ thuộc](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/chat/service.py#L80)

## Phụ lục C Phần đã có, phần giới hạn và phần làm tiếp

Ngoài thời lượng chính

MCP hiện có kết quả tiêu đề và DOI qua fixture hoặc Crossref, không đảm bảo lấy toàn văn. Sandbox chỉ chạy tác vụ định trước sau xác nhận, không chạy tùy ý mã AI sinh. Luồng nhiều tác nhân cần cờ cấu hình và giới hạn. Ba nhãn mô hình là Lexora AI, Lexora AI Pro và Lexora AI Ultra, ánh xạ lần lượt Luna, Terra và Sol. Không có bằng chứng mọi mô hình đã chạy thật cho mọi tính năng. Desktop mới tra bản phát hành và mở trang HTTPS, chưa tự tải hoặc chạy bộ cài.

Nguồn tham chiếu

- [README và phạm vi bản hiện tại](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/README.md)
- [Chat, bài tập và công cụ](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-implementation.md)
- [Cách hệ thống tìm đoạn trong tài liệu](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/day08-implementation.md)
- [Ánh xạ mô hình, gói và hạn mức](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/ai/policy.py)

## Phụ lục D Có thể mở lại từng bằng chứng khi trao đổi

Ngoài thời lượng chính

Nguồn ghim main 503a129. Lần đối chiếu backend đạt 721 ca, hai bỏ qua trong tám phút sáu giây, dùng PostgreSQL riêng và mô hình mô phỏng. Báo cáo AI DEV v6 ghi 280 trên 300 đạt đầy đủ hành vi và 283 trên 300 đạt ngữ nghĩa, có dùng AI chấm mù. Trạng thái vẫn là DEV_FAIL và HELDOUT_LOCKED, tức chưa vượt điều kiện và bộ kiểm tra cuối độc lập chưa mở. Ảnh Reader có sẵn trong docs/images và dùng kết quả đã lưu.

Nguồn tham chiếu

- [Kiểm thử phần xử lý phía máy chủ](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-backend-test-report.md)
- [Kết quả đánh giá câu trả lời AI](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-ai-evaluation.md)
- [Điều kiện chấp nhận chất lượng AI](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/eval/chat/protocol-v6.json)
- [Quyền tài liệu, thử gửi lặp và chốt sử dụng](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/day09-qa-report.md)
- [Cơ sở dữ liệu PostgreSQL](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/day07-postgres.md)
- [Quyết định giữ tương thích Desktop](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/engineering/adr/005-compatibility.md)

## Phụ lục E So sánh theo công việc, có nguồn và giới hạn

Ngoài thời lượng chính

Bảng dùng tài liệu công khai chính thức, được tra ngày 20/12/2026. Notion có AI dịch và trích dẫn, NotebookLM có hỏi nguồn và học liệu, ChatPDF có hỏi đa ngôn ngữ và dẫn về PDF, DeepL có dịch tài liệu giữ định dạng. Vì vậy các tính năng đơn lẻ này không chứng minh sự mới của Lexora. Giá trị cần kiểm của Lexora là sự liền mạch trong luồng đọc song ngữ, kiểm nguồn và học, cùng lựa chọn Desktop cục bộ. Chưa có phép thử đối chứng hay dữ liệu người dùng để kết luận ưu thế.

Nguồn tham chiếu

- [Notion · trang và cơ sở dữ liệu](https://www.notion.com/help/what-is-a-database)
- [Notion AI · tìm kiếm và trích dẫn](https://www.notion.com/help/enterprise-search)
- [Notion AI · dịch nội dung](https://www.notion.com/help/notion-ai-faqs)
- [NotebookLM / Gemini Notebook · hỏi đáp có nguồn](https://support.google.com/gemininotebook/answer/16179559?hl=en)
- [NotebookLM / Gemini Notebook · học liệu](https://support.google.com/gemininotebook/answer/16206563?hl=en)
- [DeepL · dịch tài liệu](https://www.deepl.com/en/products/translator)
- [ChatPDF · hỏi PDF và mở nguồn](https://www.chatpdf.com/)
- [README và phạm vi bản hiện tại](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/README.md)
