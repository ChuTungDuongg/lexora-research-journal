# Design Patterns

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

Đánh giá đầy đủ tại [engineering-main](engineering-main.md), đối chiếu [revision và phạm vi](main-state.md).
