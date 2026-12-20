# Lexora theo main ngày 20/12/2026

Bản đối chiếu được chốt ở commit [503a129](https://github.com/ChuTungDuongg/Lexora-notebook/commit/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32). Mã main đã được fetch ngày 20/12/2026. Ngày trong tên Day02 đến Day09 là thứ tự của hạng mục phát triển. Một số hạng mục được gộp sớm hơn lịch tham chiếu 18/12 đến 01/01.

## Cách hiểu trạng thái

**Có mã** nghĩa là đã thấy đường gọi trong main. **Đã kiểm thử** chỉ áp dụng cho phạm vi và môi trường được nêu. **Giới hạn hoặc mô phỏng** là chức năng có cờ bật, dữ liệu mẫu hoặc provider giả. **Kế hoạch** là phần chưa có đủ đường chạy hay bằng chứng nghiệm thu. Có mã và vượt qua kiểm thử kỹ thuật chưa đồng nghĩa sẵn sàng mở Production.

## Các mốc đã gộp

| Mốc main | Thay đổi liên quan proposal |
|---|---|
| 5f9ab2e · 18/12 | Desktop đổi tên Lexora, thêm mẫu kinh tế và tài liệu nền. |
| f85ab9e, cf54451 · 19/12 | Xác thực, ba vai trò, API bản phát hành và thư viện theo chủ sở hữu. |
| 1da8a15, 2ccc362 · 19/12 | Nhập PDF có checkpoint, chống gửi lặp, sổ token, trợ cấp bản dịch Free và xử lý UNKNOWN. |
| 5ea33e8 · 19/12 | Dịch Web, màn vận hành Admin và giao diện kiểm tra bản mới trên Desktop. |
| 1d94bae, 50c0500 · 20/12 | Tách giao diện Web và Desktop, chuyển Web sang PostgreSQL, Reader theo trang và vùng. |
| 640929d, a1c3769 · 20/12 | Tìm trong nguồn được phép, hợp nhất RRF, câu trả lời có bằng chứng và quyết toán theo thao tác. |
| f162a30, 44e385b · 20/12 | Dàn bản dịch Web bằng SongNgu và tích hợp Reader với hỏi đáp có nguồn. |
| 156cb6e · 20/12 | Chat AI, học tương tác, SSE, bộ nhớ, công cụ xác nhận, sandbox và luồng nhiều bước. |
| b78efe9, 503a129 · 20/12 | Phông tiếng Việt không phụ thuộc Windows và README kèm ảnh sản phẩm. |

Lịch sử trên là các mốc lựa chọn, không phải tổng số commit hoặc số ngày công.

## Kiến trúc đang chạy

Trình duyệt dùng Next.js 16.5.3 và React 19.3.1 trong frontend/web. FastAPI ở backend kiểm phiên, quyền tài liệu và hạn mức. PostgreSQL giữ dữ liệu Web, migration, sổ token và checkpoint. Kho LocalPrivateStorage giữ tệp riêng trên máy chủ. Worker nhập liệu, dịch và công cụ chat chạy riêng.

Desktop tiếp tục dùng gói songngu cùng frontend/desktop. Phần trích, dàn trang và xuất PDF được Web tái sử dụng. Mã phông mới có đường dự phòng cho tiếng Việt trên hệ thống thiếu phông Windows.

Truy xuất Web dùng chỉ mục GIN toàn văn, mở rộng từ khóa tiếng Việt qua từ điển và nhánh bản dịch tương thích. RRF gộp thứ hạng. Main chưa sinh embedding, chưa cài pgvector và chưa dùng Redis, S3 hoặc kho trace phân tán. Các thành phần này vẫn là lựa chọn mở rộng.

| Đường mã | Trách nhiệm hiện tại |
|---|---|
| frontend/web | Thư viện, Reader, Chat AI, Admin và Staff |
| frontend/desktop, songngu | Trình đọc Windows, dịch ngoại tuyến, dàn PDF, xuất và sao lưu |
| backend/auth_router.py, security.py | Phiên, CSRF, xác thực và kiểm quyền |
| backend/library, ingestion | Notebook, phiên bản PDF, quyền nguồn, job và checkpoint |
| backend/ai, translation | Hạn mức, bút toán, provider, dịch và quyết toán |
| backend/retrieval, qa, vision | Tìm nguồn, chứng minh câu trả lời và xử lý ảnh có giới hạn |
| backend/chat | Hội thoại, bộ nhớ, học tập, đề xuất, MCP và công cụ cô lập |
| backend/admin_ops | FinOps, monitoring, MLOps và cấu hình bí danh khóa |
| backend/migrations | Tám revision SQL từ 001 đến 008 |
| eval, tests, scripts | Protocol, nhãn, kiểm thử và công cụ đánh giá |

## Tính năng đã thêm và ranh giới

| Phân hệ | Có trong main | Giới hạn cần giữ trong proposal |
|---|---|---|
| Danh tính và quyền | Phiên, ba vai trò, grant Staff có hạn, đình chỉ và khôi phục, nhật ký | Dev IdP phục vụ thử nghiệm. Production cần cấu hình OIDC và kiểm chứng triển khai riêng. |
| Thư viện | Notebook và version có chủ sở hữu, kiểm quyền khi mở, trích dẫn và công việc | Admin có quyền quản trị nhưng không mặc nhiên đọc mọi PDF. |
| Nhập PDF | Kiểm tệp, checkpoint từng trang, lease worker và chống tạo lặp | Có trường hợp trang cần OCR hoặc chưa duyệt. Không giả vờ tìm được nội dung chưa xử lý. |
| Dịch và Reader | Dịch theo job, bản gốc và bản dịch, đồng bộ theo nguồn, dàn trang PDF | Không suy ra mọi PDF giữ bố cục hoàn hảo. Tách bản dịch lưu thật với mẫu mô phỏng. |
| Truy xuất và QA | Phạm vi PDF, trang, vùng chọn, notebook hoặc tập nguồn theo API; kiểm lại quyền và version | Dữ liệu OCR chưa duyệt bị loại. Chỉ số cần tách theo corpus và loại tài liệu. |
| Hạn mức | Hold, dispatch, settle, release, UNKNOWN và đối soát trễ; token tổng và bucket con | UNKNOWN giữ phần chưa rõ. Chưa có đối soát hóa đơn provider tự động đầy đủ. |
| Vận hành | Trang và API FinOps, monitoring, MLOps, bản ánh xạ model và quyền | Một số đánh giá dùng fixture. Chưa đủ bằng chứng vận hành Production hoặc tự động duyệt model. |
| Desktop update | API /v1/releases/latest và giao diện kiểm tra, xem thay đổi, mở trang HTTPS đã duyệt | Chưa tự tải hoặc chạy bộ cài. U05 và U06 cần kiểm trên bản đóng gói phù hợp. |
| Thanh toán | Các gói, quyền và hạn mức đã có chính sách trong mã | Thu tiền định kỳ, hóa đơn, webhook thanh toán và nâng gói tính tiền còn kế hoạch. |

## Chat AI và học tập

Chat toàn màn hình và trợ lý trong Reader dùng cùng backend. Người dùng có thể hỏi chung hoặc chọn PDF, trang và đoạn. SSE gửi sự kiện tiến độ và hỗ trợ tiếp tục từ mã sự kiện. Mỗi hội thoại có giới hạn một lượt đang xử lý. Đổi phạm vi làm thay đổi ngữ cảnh được phép đưa vào mô hình.

Bộ nhớ mặc định tắt. Khi bật, tổng nội dung tối đa 20.000 ký tự, mỗi mục tối đa 500 ký tự. Chat tạm và ảnh chưa gắn có hạn một giờ. Các con số này đến từ cấu hình và hợp đồng hiện tại, không phải cam kết lưu trữ lâu dài.

Các khối học tập gồm sơ đồ quy trình, phân nhánh, kim tự tháp, biểu đồ tham số, câu hỏi luyện tập và câu điền khuyết có nguồn. Trình duyệt đọc dữ liệu có kiểu đã kiểm tra. Khi người học hỏi tiếp, máy chủ lấy lại phiên bản khối và tính lại từ các tham số. Bản demo CI/CD có bài soạn sẵn nên cần ghi rõ chế độ mô phỏng.

MCP đã có server đọc thư mục bài báo qua fixture hoặc Crossref. Công cụ chỉ trả thông tin nhận diện bài như DOI và tiêu đề. Người dùng xác nhận từ khóa trước khi gửi. Chức năng này chưa chứng minh nội dung toàn văn hoặc tự tải bài báo.

Sandbox chỉ hỗ trợ các thao tác định trước, có xác nhận. Worker riêng chạy container không mạng, không gắn thư mục host, tài khoản không đặc quyền, hệ thống tệp chỉ đọc và giới hạn tài nguyên. Đây chưa phải môi trường chạy mã tùy ý. Luồng nhiều tác nhân dùng LangGraph và checkpoint PostgreSQL, bật bằng cờ riêng và chịu ngân sách của từng bước.

## Mô hình, gói và chi phí

| Nhãn người dùng | Chính sách trong mã | Quyền sử dụng |
|---|---|---|
| Lexora AI | gpt-6-luna | Free, Plus, Pro, Ultra |
| Lexora AI Pro | gpt-6.1-terra | Trong hạn mức con của Pro và Ultra |
| Lexora AI Ultra | gpt-6.2-sol | Trong hạn mức con của Ultra |

Admin có API cập nhật bản ánh xạ có phiên bản. Mã thực thi Luna còn yêu cầu cấu hình provider và xác minh model phía máy chủ. Việc có một nhãn trong bảng không chứng minh model đó đã được thử trực tuyến cho mọi tính năng.

Free có 200.000 token và tối đa ba PDF mỗi tháng. Plus có 800.000, Pro có 2 triệu với 100.000 cho AI Pro, Ultra có 10 triệu với 400.000 cho AI Pro và 100.000 cho AI Ultra. Bucket con nằm trong tổng. Main chưa đặt trần số PDF cho gói trả phí ở chính sách này. Các con số dung lượng và số sách của proposal vẫn là mục tiêu sản phẩm.

Trợ cấp Free có điều kiện nhận việc, quyền sở hữu và trần ngân sách riêng. Khi bản dịch được nhận theo chính sách này, phần vượt được ghi vào trợ cấp và khóa lượt nhập tiếp theo theo quy tắc hiện hành. Ví dụ 100 trang chỉ là tình huống ước lượng. Chi phí thực phụ thuộc token, cache, ảnh, những lần gửi bổ sung và bảng giá có hiệu lực.

Giá 39.000, 99.000 và 449.000 đồng trong phần tài chính là đề xuất ngày 18/12. Main chưa triển khai bán thuê bao. Không dùng bảng đó làm báo cáo chi phí thật hoặc bảo đảm lợi nhuận.

## Bằng chứng đánh giá và trạng thái nghiệm thu

Báo cáo trên main ghi nhận dialogue-19 đạt 283/300 về ngữ nghĩa và 280/300 khi tính hành vi đầy đủ trên DEV v6. Có 29/30 ca nêu thiếu căn cứ đúng lúc, hai ca còn chờ duyệt. Kết luận protocol vẫn là DEV_FAIL và HELDOUT_LOCKED. Không cộng các vòng v3, v4, v5 và v6 thành một mẫu lớn hơn.

Báo cáo backend ghi 721 ca đạt, hai bỏ qua ở lần chạy PostgreSQL trước. Các ca chat nằm trong tổng đó. Lần chạy lại tại main 503a129 trong lần đồng bộ này đạt 721 ca, bỏ qua hai ca, không có lỗi, trong 8 phút 6 giây. Log riêng ở evidence/main dùng PostgreSQL 17 cô lập, provider mô phỏng và ngân sách API bằng 0. Lần này không chạy lại Luna, Crossref trực tuyến hoặc bộ heldout.

Ảnh Reader trên main dùng bản dịch và cuộc trò chuyện đã lưu. Trang Admin trong ảnh dùng dữ liệu mẫu. Các ảnh chứng minh bố cục và thao tác minh họa, không chứng minh tải, SLA hoặc mức sẵn sàng Production.

## Lộ trình được điều chỉnh

| Giai đoạn | Phần đã có | Việc còn cần hoàn tất |
|---|---|---|
| P0 | Web nhiều vai trò, thư viện riêng, nhập PDF, Gateway, Reader, QA và Chat | Sửa ca thiếu căn cứ, duyệt hai ca còn mở, chạy heldout đúng protocol, kiểm tài khoản thật và gói Desktop, quyết định mở Demo theo bằng chứng |
| P1 | Nền FinOps, monitoring, MLOps, bảng model và dữ liệu đánh giá | Thanh toán thật, chống lạm dụng, đối soát provider, phục hồi và cập nhật Desktop có xác minh |
| P2 | MCP metadata, graph nhiều bước, bộ nhớ và một số công cụ có giới hạn | Nghiên cứu nhiều nguồn đại diện, toàn văn, bảng bằng chứng, đánh giá độc lập và kiểm phạm vi công cụ |
| P3 | Các hợp đồng phiên bản và quyền làm nền | Cộng tác tổ chức, đa nhà cung cấp, phát hành từng đợt và cập nhật tài nguyên AI |

Từ ngày 21/12 đến 01/01, ưu tiên hoàn tất điều kiện nghiệm thu và chạy thử có kiểm soát. Giữ quỹ 2 đến 3 giờ thông thường, tối đa 4 giờ mỗi ngày kể cả cuối tuần. Lịch 49 giờ là dự toán tham chiếu ban đầu, chưa đo được số giờ đã thực hiện.

## Đường dẫn kiểm chứng

- [README tại revision chốt](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/README.md)
- [Các báo cáo theo ngày](https://github.com/ChuTungDuongg/Lexora-notebook/tree/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs)
- [Báo cáo chất lượng AI](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/docs/chat-ai-evaluation.md)
- [Protocol v6](https://github.com/ChuTungDuongg/Lexora-notebook/blob/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32/eval/chat/protocol-v6.json)
- [Kiểm thử trực tiếp](../evidence/pytest-main.log)
