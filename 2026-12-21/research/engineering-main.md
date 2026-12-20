# Đánh giá kỹ thuật theo main 503a129

Đánh giá này dùng mã đã gộp ngày 20/12/2026. Các nhận định về thiết kế dựa trên đường gọi và trách nhiệm của mô đun. Số đo kiểm thử và AI có phạm vi riêng. Không suy ra chất lượng kiến trúc chỉ từ số lượng lớp, tên mẫu hoặc kết quả lint.

## SOLID và ranh giới thực tế

### S · Một trách nhiệm thay đổi

LibraryPolicy tập trung vào quyền mở phiên bản tài liệu. Retrieval tìm và mở lại bằng chứng. TokenLedgerRepository xử lý bút toán. Các mô đun này giúp kiểm thử một thay đổi mà không khởi chạy giao diện.

Phần điều phối còn lớn. IngestionWorker.process_one_job dài 214 dòng và TranslationWorker.process_one_job dài 244 dòng theo số dòng vật lý trong revision chốt. Mỗi hàm phối hợp lease, xử lý trang hoặc lô, lỗi và công bố trạng thái. Chat.accept dài 192 dòng, vừa xác định phạm vi, kiểm quyền, chuẩn bị nội dung vừa nhận hạn mức. Kích thước là dấu hiệu cần đọc kỹ, chưa tự chứng minh sai SRP.

Ưu tiên tách việc lấy lease, xử lý một trang hoặc lô và công bố kết quả thành các hàm có đầu vào rõ. Giữ giao dịch quyết toán trong một ranh giới để việc tách hàm không làm lộ kết quả chưa chốt. Kiểm lại bằng test worker dừng giữa chừng, thu hồi quyền và hai tiến trình tranh công việc.

### O · Mở rộng qua hợp đồng ổn định

BatchProvider cung cấp hợp đồng translate để MockBatchProvider và LunaBatchProvider cùng trả BatchResult. Thay cách dịch không đòi hỏi đổi toàn bộ luồng nhập PDF. AiGatewayService tiếp nhận provider và repository qua tham số khi cần kiểm thử.

Luồng Chat vẫn tạo ChatProvider trực tiếp trong hàm khởi tạo. Nhánh theo loại khối trong content.payload và content.verify tiếp tục tăng khi bổ sung bài học mới. Để thêm công cụ hoặc provider thường xuyên, nên dùng registry có kiểm tra kiểu và giới hạn khả năng. Chưa cần tạo cây kế thừa cho từng lựa chọn giao diện.

### L · Thay thế mà vẫn giữ hợp đồng

Mock và provider thật phải thống nhất số phần tử, mã nguồn, trạng thái lỗi và số token có thể xác nhận. Outcome cho phép có usage hoặc thiếu usage. Usage kiểm tra dữ liệu số không âm và quan hệ token cache với token đầu vào.

Thành công của mock không chứng minh provider thật luôn đáp ứng. Khi thay model, giữ các ca trả thiếu đoạn, sai ID, từ chối và timeout. Nếu một lần đã gửi mà thiếu usage, giữ trạng thái UNKNOWN và phần hạn mức chưa rõ. Không ép kiểu thành thành công với mức dùng bằng 0.

### I · Giao diện theo nhu cầu của bên gọi

Các Protocol TranslationProvider, StructuredTranslationClient và OfflineModel trong Desktop có phạm vi nhỏ. BatchProvider phía Web chỉ yêu cầu translate. Các schema của công cụ cô lập tách kiểu đầu vào và đầu ra theo thao tác.

Chat nhận gateway lớn và truy cập trực tiếp repo, db, settings, now qua gateway. Những chỗ dùng Any làm hợp đồng phụ thuộc khó nhìn thấy. Có thể tách cổng Ledger, Clock và Search trong bước sửa tiếp theo, ưu tiên phần đã có nhiều cách triển khai hoặc cần kiểm thử lỗi độc lập.

### D · Phụ thuộc vào ranh giới nghiệp vụ

PageWorkflow nhận adapter PDF và provider. IngestionWorker, TranslationService và AiGatewayService hỗ trợ truyền cộng tác viên khi kiểm thử. Những điểm này giúp thử hành vi mà không gọi API thật.

Sự đảo chiều phụ thuộc chưa đồng đều. Chat gọi phương thức nội bộ như repo._operation và repo._release, đồng thời có SQL trong tầng điều phối. LexoraDatabase còn gộp session, danh tính, release và seed mẫu. Trước khi đổi cơ sở dữ liệu hoặc provider, nên tạo các phương thức nghiệp vụ công khai cho giữ, đọc và giải phóng operation. Mọi thay đổi cần bảo toàn transaction và thứ tự khóa.

## Mười mẫu thiết kế được đối chiếu lại

| Mẫu | Bằng chứng trong main | Đánh giá và giới hạn |
|---|---|---|
| Strategy | BatchProvider, MockBatchProvider, LunaBatchProvider trong backend/translation/provider.py; hai cách dịch của Desktop | Có lựa chọn thuật toán qua cùng hợp đồng. Cần giữ kiểm thử kết quả thiếu và cấu hình model. |
| Adapter | backend/ai/responses.py chuyển HTTP thành Outcome và Usage; Desktop có adapter provider | Có chuyển đổi ranh giới. Không coi mọi hàm gọi HTTP là một tầng provider hoàn chỉnh. |
| Observer | backend/chat/store.py ghi event, router phát SSE và tiếp tục theo ID | Có hành vi thông báo cho giao diện. Đây là luồng sự kiện bền vững, khác callback trong bộ nhớ của Desktop. |
| Facade | PageWorkflow.translate_page và Questions.ask điều phối nhiều bước cho bên gọi | Có điểm vào gọn. Những hàm điều phối dài cần giữ lớp ngoài tập trung vào thứ tự bước. |
| Factory Method | create_web_app và create_app lắp ứng dụng cùng phụ thuộc | Đây là application factory. Chưa có lớp con ghi đè phương thức tạo theo mẫu GoF Factory Method. |
| State | held, dispatched, unknown, settled, released trong Gateway; graph và trạng thái lượt chat | Có máy trạng thái với lưu trữ. Chưa cần lớp State riêng cho mỗi nhãn. Điều kiện chuyển cần kiểm bằng dữ liệu và transaction. |
| Chain of Responsibility | Chuỗi xác thực, kiểm quyền, giữ token và kiểm đầu ra | Là chuỗi kiểm tra có thứ tự. Chưa thấy chuỗi đối tượng handler chuyển quyền xử lý theo GoF. Giữ tên pipeline phù hợp với cách triển khai hiện tại. |
| Template Method | PageWorkflow và worker tổ chức các bước cố định | Là quy trình dùng composition. Chưa có phương thức khuôn trong lớp cha cho lớp con ghi đè các bước. |
| Decorator | Hook đo lường, kiểm quyền và giới hạn nằm tại điểm vào dịch vụ | Chưa đủ bằng chứng cho mẫu Decorator riêng. Khi tách wrapper phải giữ đúng một lần dispatch và một lần chốt. |
| Command | Turn, operation, chat_jobs, đề xuất có xác nhận và khóa chống lặp | Đã có lệnh bền vững, được xác thực trước thực thi. Đây là thay đổi so với nền Desktop có một worker trong hồ sơ cũ. |

### Repository và Unit of Work

backend/library/repository.py, backend/ai/repository.py và backend/chat/store.py tập trung nhiều phép truy cập dữ liệu. db.transaction tạo phạm vi commit hoặc rollback. Tuy nhiên repository và dịch vụ vẫn biết chi tiết psycopg và SQL. Có thể mô tả đây là lớp truy cập dữ liệu và giao dịch tường minh. Không cần khẳng định dự án đã đạt một ORM hoặc Unit of Work độc lập hoàn toàn.

retry_transaction chỉ được dùng với giao dịch cơ sở dữ liệu phù hợp. Hàm HTTP post_response được mô tả là không tự thử lại. Đây là ranh giới cần bảo toàn vì gọi lại bên ngoài có thể tạo thêm chi phí.

### Ports and Adapters

FastAPI và Next.js là đầu vào. Provider, kho tệp và PostgreSQL là đầu ra. Protocol của Desktop và BatchProvider là một số cổng đã rõ. Phần Chat và Database còn phụ thuộc trực tiếp nên mức áp dụng hiện là từng phần. Khi tách cổng mới, chọn nơi có nhu cầu thay thế hoặc thử lỗi cụ thể.

### Hàng đợi công việc và xử lý ít nhất một lần

Worker nhập liệu và dịch dùng lease cùng checkpoint. Worker Chat lấy việc bằng FOR UPDATE SKIP LOCKED. Idempotency-Key, khóa duy nhất và dấu đã dispatch giúp hạn chế tác động lặp khi người dùng gửi lại hoặc worker phục hồi.

Không gọi toàn hệ thống là exactly-once. Mạng có thể mất phản hồi sau khi provider xử lý. Khi đó operation giữ UNKNOWN để đối soát. Thuộc tính cần thử là mỗi intent không tự tạo thêm lần gửi hoặc thêm bút toán khi mở lại.

## Clean Code và khả năng bảo trì

### Tên gọi và hợp đồng dữ liệu

Tên LibraryPolicy, Retrieval, BatchResult và Usage thể hiện phần lớn trách nhiệm. Những tên ngắn c, r, s, Row và Any xuất hiện nhiều trong Chat nên người đọc phải lần theo luồng để biết kiểu thực tế. Có thể đổi tại các biên dài thành connection, run, service và dùng TypedDict hoặc dataclass nhỏ. Không thay tên hàng loạt nếu chưa có kiểm thử cho dữ liệu trả về.

Schema giới hạn chiều dài, phạm vi giá trị và trường thừa giúp kiểm đầu vào khi chạy. TypeScript phía Web vẫn cần đối chiếu JSON thực. Một kiểu TypeScript hợp lệ không thay thế kiểm tra quyền và version ở máy chủ.

### Kích thước hàm và cấu trúc mô đun

Bộ đo AST tại evidence/main/code-audit.json đếm trên tệp được Git theo dõi. Backend có 17.707 dòng vật lý, Web có 45.189, Desktop có 6.870. Đây gồm dòng trống và chú thích, không phải giờ công hoặc năng lực sản phẩm.

Các hàm cần ưu tiên đọc gồm content.payload 222 dòng, content.verify 213 dòng và hai worker trên 200 dòng. Nên tách theo bước có bất biến rõ, như dựng ngữ cảnh, kiểm khối học tập hoặc công bố kết quả. Tách đơn thuần để giảm số dòng có thể làm khó theo dõi transaction.

### Ngoại lệ, lỗi và nhật ký

LedgerError và các mã lỗi giúp giao diện hiểu lỗi quyền, cấu hình, hạn mức hoặc nội dung. Dữ liệu nhạy cảm cần được lọc trước khi log. Các nhánh thiếu bằng chứng phải giữ kết quả từ chối rõ ràng.

create_web_app bắt ImportError khi lắp một số router tùy chọn. Điều này có thể giúp lắp mô đun trong quá trình phát triển nhưng cũng có thể che lỗi import bên trong. Nên giới hạn router thật sự tùy chọn và kiểm route bắt buộc trong smoke của bản dựng. Đây là nhận xét cần kiểm chứng khi sửa mã, chưa được ghi thành lỗi vận hành đã xảy ra.

### Trùng lặp và quyền

Chat.live, LibraryPolicy.authorize, Retrieval.access và các phương thức QA kiểm lại quyền ở nhiều thời điểm khác nhau. Một phần lặp là cần thiết vì quyền có thể bị thu hồi khi chờ provider. Khi gom mã, giữ điểm kiểm trước tìm, trước gửi, sau nhận và trước mở lại. Không xóa các lần kiểm chỉ vì chúng cùng đọc trạng thái tài khoản.

### Dữ liệu mẫu và nghiệp vụ thật

LexoraDatabase.seed_dev_fixtures dài 188 dòng và còn nằm cùng lớp dữ liệu ứng dụng. Tách bộ nạp mẫu thành mô đun dev giúp nhìn rõ cấu hình phục vụ người dùng. Các báo cáo Day05 và Day06 còn nói SQLite vì ghi tại thời điểm trước migration. Trong hồ sơ mới, chúng là bằng chứng lịch sử. PostgreSQL là cơ sở dữ liệu Web đang dùng trên main.

## Quality theo từng lớp bằng chứng

### Kiểm tra tĩnh và bộ thử kỹ thuật

Lần đối chiếu hồ sơ chạy Ruff trên backend và không ghi nhận lỗi theo cấu hình của dự án. Bộ kiểm thử PostgreSQL tại main 503a129 đạt 721 ca, bỏ qua hai ca và không có lỗi. Lần chạy này dùng provider mô phỏng và ngân sách trực tuyến bằng 0. Log và revision nằm trong evidence/main.

Các bài thử bao gồm tài khoản chéo, nguồn hết quyền, job phục hồi, tranh hạn mức, idempotency, UNKNOWN, sai cấu hình provider và phần Chat. Kết quả chỉ xác nhận các hành vi đã được đặt thành phép thử. Chưa đo coverage mới trong lần này và chưa chạy lại CI từ xa.

### Chất lượng AI

Báo cáo main ghi DEV v6 có 283/300 ca đạt ngữ nghĩa, 280/300 đạt đủ hành vi và 29/30 ca nêu thiếu căn cứ đúng lúc. Protocol vẫn DEV_FAIL, HELDOUT_LOCKED. Các tỷ lệ trích dẫn 614/614 và độ bao phủ 425/425 chỉ áp dụng cho mẫu số tương ứng của DEV tổng hợp.

Cần sửa lỗi, duyệt các ca đang mở và đánh giá bộ heldout theo quy trình đã khóa. Không dùng số khối giao diện hiển thị được để thay điểm chất lượng trả lời. Lần cập nhật proposal không gọi lại model trả phí.

### Hiệu năng và khả năng chịu lỗi

RRF, chỉ mục GIN, worker riêng và khóa hàng tạo nền cho tải đồng thời. Các test tranh một số dư hoặc một công việc không chứng minh SLA khi có hàng nghìn phiên. Trước khi mở rộng, cần đo thời gian xếp hàng, độ trễ từng bước và tỷ lệ lỗi với dữ liệu đại diện.

Kiểm tra phục hồi cần bao phủ trước dispatch, sau dispatch, mất ACK và restart. Phần chưa rõ chi phí được giữ riêng. Việc hoàn hold sớm để giao diện trông có số dư sẽ làm sai sổ.

### Bảo mật và triển khai

Mã có phiên, CSRF, kiểm quyền theo owner và version, cờ bật tính năng cùng giới hạn ngân sách. API không chạy Docker trực tiếp. Worker sandbox nhận việc có kiểu và giới hạn tài nguyên.

Những cơ chế này chưa thay cho đánh giá triển khai Production. Cần kiểm cấu hình OIDC, cookie, proxy SSE, lưu trữ, quản lý khóa và phục hồi trên môi trường đích. Mã có thể từ chối cấu hình sai trong test nhưng vận hành thực tế còn phụ thuộc cách triển khai.

## Thứ tự cải thiện từ P0 đến P3

| Giai đoạn | Việc kỹ thuật ưu tiên | Bằng chứng cần bổ sung |
|---|---|---|
| P0 | Sửa abstain và review, gom tài liệu trạng thái, giữ regression cho quyền, nguồn và sổ token | DEV qua đủ gate, heldout theo protocol, log bản dựng và thử trình duyệt cuối |
| P1 | Tách các hàm điều phối lớn theo ranh giới giao dịch, thay Any tại cổng quan trọng, giảm phụ thuộc private repository | Kiểm thử hợp đồng provider, phục hồi, coverage theo mô đun và đối soát chi phí |
| P2 | Mở rộng registry công cụ, nguồn nghiên cứu và đánh giá truy xuất nhiều ngành | Giới hạn vòng, phạm vi dữ liệu, chi phí từng bước và so với luồng đơn |
| P3 | Tách dịch vụ khi tải hoặc quyền vận hành đòi hỏi, mở rộng provider và cập nhật tài nguyên | Số đo tải, chi phí, tính tương thích dữ liệu và phục hồi từng đợt |

Mười mẫu GoF, năm nguyên tắc SOLID và các chỉ số chất lượng được dùng để giải thích quyết định. Không đặt mục tiêu triển khai đủ mọi mẫu trong code.

## Mã và kiểm thử được đối chiếu

| Tệp tại revision chốt | Phạm vi đọc |
|---|---|
|[backend/translation/provider.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/translation/provider.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/ai/responses.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/ai/responses.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/ai/repository.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/ai/repository.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/ai/service.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/ai/service.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/chat/service.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/chat/service.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/chat/content.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/chat/content.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/chat/store.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/chat/store.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/chat/router.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/chat/router.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/chat/review.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/chat/review.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/chat/worker.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/chat/worker.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/database.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/database.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/app.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/app.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/library/policy.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/library/policy.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/retrieval/service.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/retrieval/service.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/qa/service.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/qa/service.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/ingestion/worker.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/ingestion/worker.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[backend/translation/worker.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/backend/translation/worker.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[songngu/translation/contracts.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/songngu/translation/contracts.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[songngu/translation/workflow.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/songngu/translation/workflow.py)|Trách nhiệm, phụ thuộc và đường chạy|
|[tests/test_chat.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/tests/test_chat.py)|Kiểm thử hồi quy|
|[tests/test_day09_qa.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/tests/test_day09_qa.py)|Kiểm thử hồi quy|
|[tests/test_day07_postgres.py](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/tests/test_day07_postgres.py)|Kiểm thử hồi quy|
