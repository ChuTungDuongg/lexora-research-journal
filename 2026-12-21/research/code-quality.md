# Code Quality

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

Đánh giá đầy đủ tại [engineering-main](engineering-main.md), đối chiếu [revision và phạm vi](main-state.md).
