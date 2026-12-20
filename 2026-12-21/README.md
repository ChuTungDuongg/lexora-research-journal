# 21/12/2026 · Bản tài liệu dành cho mentor

**[Code sản phẩm Lexora](https://github.com/ChuTungDuongg/Lexora-notebook)** · [Mốc main 503a129](https://github.com/ChuTungDuongg/Lexora-notebook/tree/503a129cd4a7b48f7e7733653a55416d36d1e5f535b8bc2fa547a5ea65dd6d32) · [Mục lục toàn repo](../README.md)

## Câu hỏi cần giải quyết

Làm sao để người chưa biết dự án hiểu Lexora trong 10 phút? Lexora khác gì Notion và NotebookLM? Mentor có thể kiểm tra tính năng, quyết định thiết kế và tiến độ ở đâu?

## Đầu ra hôm nay

|Đầu ra|Nội dung|
|---|---|
|[Pitch HTML](pitch/Lexora-Pitch-10-Minutes.html)|Viết lại theo một PDF giả định. Giải thích người dùng làm gì trước khi trình bày kỹ thuật. Có 16 slide chính trong 10 phút, kèm năm phụ lục.|
|[Lời nói](pitch/Lexora-Pitch-Speaker-Notes.md)|Kịch bản và nguồn theo từng slide. Autonomy là năng lực cá nhân, repo là bằng chứng.|
|[Proposal PDF](proposal/Lexora-VSF-Engineering-Report.pdf)|188 trang. Bổ sung đối chiếu sản phẩm và định vị Lexora tại trang 19–20.|
|[Mindmap PDF](mindmap/Lexora-Mindmap.pdf) và [XMind](mindmap/Lexora-Top-Down.xmind)|65 trang, 63 nhánh, 30 tình huống bậc thang. Bổ sung so sánh tại F02, trang 5.|
|[OPML](mindmap/Lexora-Top-Down.opml), [bản chữ](mindmap/ban-do.md), [cây JSON](mindmap/tree.json)|Cùng cây dữ liệu với XMind và PDF.|
|[Sprint PDF](sprints/Lexora-Dev-Sprints.pdf)|12 trang, giữ 15 ô đánh dấu. Thêm nghiên cứu so sánh theo P0 đến P3 ở trang 12.|
|[Phân tích so sánh](research/competitive-comparison.md)|Notion, NotebookLM, DeepL và ChatPDF, có nguồn chính thức và giới hạn kết luận.|
|[Bộ nguồn hồ sơ](sources/Lexora-VSF-Complete-Portfolio.zip) và [bộ nguồn pitch](pitch/Lexora-Pitch-Source.zip)|Nguồn chỉnh sửa và công cụ dựng lại.|

## Quyết định và lý do

Giữ một ví dụ bán hàng xuyên suốt pitch để nối vấn đề, thao tác, nguồn và cách thiết kế. Đưa tên kỹ thuật sau phần giải thích bằng ngôn ngữ thường. Giữ chi tiết mã ở phụ lục và ghi chú.

So sánh theo công việc và nguồn công khai. Không gọi chat, dịch hoặc trích dẫn là điểm độc quyền. Trọng tâm Lexora là đọc PDF song ngữ, hỏi và kiểm vùng nguồn trong một luồng, kèm Desktop dịch tại máy.

## Kết quả quan sát

[Kiểm PDF](evidence/pdfs-validation.json) không ghi lỗi vùng chữ, liên kết nội bộ hoặc cảnh báo biên dịch. [Kiểm pitch](evidence/pitch-validation.json) đạt các kiểm tra bố cục, điều hướng, ghi chú và xuất tệp ngoại tuyến. Đây là kiểm tra bộ tài liệu.

Kết quả backend 721 đạt và hai bỏ qua là lần chạy trên main ngày 20/12, được lưu lại cùng log. Không chạy lại toàn bộ bộ kiểm thử ứng dụng cho thay đổi tài liệu hôm nay. Số liệu AI lấy từ báo cáo DEV v6, chưa phải đánh giá mới.

## Giới hạn và việc tiếp theo

Chưa chạy so sánh đối chứng với sản phẩm khác. Các ảnh demo dùng nội dung lưu sẵn hoặc dữ liệu mẫu. Chất lượng AI vẫn chưa vượt đủ điều kiện. Tiếp theo là diễn tập pitch, chốt phạm vi bản dùng thử và xử lý các ca đánh giá còn thiếu.

## Cách đọc mindmap

Đọc từ trái sang phải theo ba cột: chủ đề, mục cần hiểu và giải thích. **F** là nhánh chức năng, **G** là hướng dẫn, **C** là tình huống, **T** là từng tầng giải thích trong trang hướng dẫn. Các bậc thang nối mục tiêu đến nghiệm thu, không phải biểu đồ tiến độ. Chương và trang dẫn chi tiết nằm trong PDF và bản chữ.

Ví dụ mã C2 trong trang hướng dẫn dùng để minh họa cách đọc. Khi đến trang tình huống C2, sơ đồ phân rã đầy đủ ví dụ trích dẫn theo mười bậc. Cần đọc tiêu đề trang cùng mã, không dùng riêng số trang để suy ra mã tình huống.
