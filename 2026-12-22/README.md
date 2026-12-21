# 22/12/2026 · Từ một AI trả lời đúng đến một trợ lý thực sự hữu ích cho người dùng

**[Source code Lexora](https://github.com/ChuTungDuongg/Lexora-notebook)** · **[Mục lục nhật ký](../README.md)** · [Bằng chứng và phiên bản đối chiếu](evidence/experiment-summary.md)

Nhật ký đầu ngày 22/12 nhìn lại quá trình thử nghiệm ngày 21/12 và rạng sáng 22/12. Hồ sơ thử nghiệm được chốt lúc **00:56 ngày 22/12, giờ Việt Nam**. Phần đối chiếu Git được kiểm lại sau đó. Đây là bài học từ phát triển và sử dụng thử, chưa phải báo cáo nghiệm thu toàn bộ sản phẩm.

## Câu hỏi hôm nay

Tôi đã dành nhiều thời gian xây bộ đánh giá 300 tình huống và cải thiện câu trả lời. Tuy nhiên, khi dùng Lexora như một người học, tôi vẫn gặp những câu trả lời có nguồn nhưng chưa giúp mình hiểu bài hoặc hoàn thành việc đang làm. Điều tôi muốn tìm hiểu là khoảng cách ấy hình thành ở đâu và nên điều chỉnh cách thiết kế trợ lý như thế nào.

Mốc DEV đã chấm đủ từng ghi nhận **280/300 ca đạt đầy đủ hành vi**. Một ứng viên sau đó mới chấm **120/300 ca, trong đó 112 ca đạt**. Hai kết quả thuộc hai ứng viên khác nhau và đều không có nghĩa mọi hành trình Reader đã đạt. Tôi giữ nguyên các mốc này, không cộng kết quả hồi quy vào điểm toàn bộ.

## Những điều sử dụng thực tế đã làm tôi nghĩ lại

Khi nhờ dạy từ đầu, tôi mong lời giải thích có dẫn dắt, nhưng có lúc nhận được nhiều đoạn kiến thức nối tiếp nhau. Khi xin sơ đồ tương tác, hai thẻ văn bản vẫn chưa làm rõ cơ chế. Khi nói chỉ còn 10 phút ôn thi, điều tôi cần là thứ tự ưu tiên và một kế hoạch khả thi, trong khi hệ thống từng từ chối vì không xác minh được từ PDF.

Yêu cầu nhận xét bài làm còn cho thấy một vấn đề khác. Câu hỏi trước của người học không chứng minh người đó đã chọn sai đáp án. Hệ thống cần có bài đã tạo, lựa chọn đã nộp và dữ liệu đã lưu trước khi nhận xét. Với câu hỏi gồm nhiều nhiệm vụ, việc trả được một phần cũng chưa có nghĩa đã hoàn thành yêu cầu.

Tôi nhận ra mình cần xác định **người dùng làm xong việc gì** trước khi xác định AI phải tạo ra cấu trúc nào. Câu trả lời đúng, nguồn mở được, giao diện tương tác và tiến trình được giữ sau tải lại là những điều kiện liên quan nhưng phải kiểm riêng.

## Điều chỉnh tư duy thiết kế

Tôi từng có xu hướng thêm từ khóa và quy tắc cố định khi gặp câu trả lời chưa như mong muốn. Cách này giúp kiểm soát một số trường hợp, nhưng cũng có thể khiến trợ lý bị ép vào nhánh xử lý không phù hợp. Tôi cần phân biệt quyết định về ý nghĩa với những ranh giới hệ thống bắt buộc phải giữ.

Hướng thử nghiệm mới cho phép mô hình chọn trả lời ngay, tìm thêm tài liệu hoặc hỏi lại người dùng. Backend vẫn quyết định quyền đọc, phạm vi nguồn, ngân sách, tính hợp lệ của dữ liệu và việc xác nhận thao tác có tác dụng phụ. Khả năng làm việc tự chủ của AI cần nằm trong những ranh giới ấy.

Thử nghiệm đã cho thấy mô hình thật có thể tự chọn tìm nguồn rồi trả lời. Tuy nhiên, thẻ hỏi lại còn gặp lỗi khôi phục hội thoại trong Reader và chưa hoàn thành tốt bước trả lời sau khi người dùng chọn. Tôi chưa xem đây là một luồng Agentic RAG đã sẵn sàng đưa vào dùng rộng rãi.

## Một bài học cụ thể từ Market Days

Tài liệu mẫu ghi doanh thu từ 1.200 lên 1.500 USD, lượng bán từ 120 lên 150 giỏ và giá mỗi giỏ giữ ở 10 USD. Người dùng yêu cầu so sánh, giải thích nguyên nhân và tính mức tăng lợi nhuận. Một bản thử đã tìm được nguồn nhưng câu cuối chỉ còn phần chưa đủ chi phí để tính lợi nhuận, còn hai phần đầu bị loại ở bước kiểm chứng.

Bản thử sau trả được chênh lệch 300 USD và lượng bán tăng 30 giỏ. Tuy vậy, câu trả lời vẫn chưa nêu rõ vai trò của giá không đổi. Kết quả đã cải thiện nhưng chưa đủ tiêu chí ban đầu. Với các lần thiếu đầu ra gốc, tôi cũng không thể kết luận phần bị loại chắc chắn đúng. Bài học là phải quan sát cả đường đi từ nguồn, nhận định, kiểm chứng đến nội dung người đọc thực sự thấy.

## Bài học về hạ tầng và cách làm việc

Tôi tìm hiểu thêm Redis, Kafka và trạng thái phân tán, nhưng chưa có bằng chứng rằng Lexora cần thêm chúng ngay. Hệ thống đang dùng PostgreSQL để lưu trạng thái và công việc nền. Một công việc đã vào hàng đợi vẫn có thể chưa có worker nhận, nên cần theo dõi tiến trình và khoản giữ trước thay vì chỉ nhìn trạng thái API. Quyết định thêm công nghệ phải bắt đầu bằng số đo về điểm nghẽn và yêu cầu phục hồi.

Tôi cũng nhận thấy tốc độ thay đổi do AI Coding Agent tạo ra có thể vượt tốc độ mình hiểu hệ thống. Tôi cần đọc diff theo hành trình người dùng, tự giải thích các điểm kiểm quyền và chi phí, đồng thời chốt tiêu chí trước khi giao việc. Với tôi, Autonomy at Work là khả năng tự quyết định có căn cứ và chịu trách nhiệm về phần bàn giao.

## Kết quả và giới hạn

`main` sản phẩm đã có bản tích hợp Reader tối 21/12. Nhánh Agentic RAG được lưu thành **một commit local chưa push, chưa merge** tại thời điểm đối chiếu. Các ca Luna thật, ca chỉ kiểm offline và phần chưa đạt được tách trong [bảng bằng chứng](evidence/experiment-summary.md). Việc biên soạn nhật ký này không chạy thêm inference hoặc bộ chấm AI.

## Việc tiếp theo và câu hỏi cho mentor

Tôi sẽ bắt đầu từ hành trình người dùng, định nghĩa điều kiện hoàn thành, kiểm cả câu trả lời lẫn thao tác, rồi mới sửa hoặc mở rộng agent. Tôi cần ghi trace ngay từ đầu, đo trước khi tối ưu và duy trì khả năng tự giải thích những thay đổi mình chấp nhận.

- Nên giao mô hình quyền lựa chọn hành động đến mức nào để vẫn kiểm soát được độ trễ và chi phí?
- Khi bộ kiểm chứng có thể loại nhầm nội dung hữu ích, nên ưu tiên cải thiện phép kiểm, hỏi lại hay trả kết quả một phần?
- Cần những bằng chứng nào trước khi mời người dùng mới thử một trợ lý học tập, ngoài điểm trên bộ đánh giá?

## Đọc sâu

| Chủ đề | Tài liệu |
|---|---|
| Đánh giá và trải nghiệm | [Vì sao điểm tốt chưa đủ](research/evaluation-and-user-experience.md) |
| Tự chủ và truy xuất nhiều bước | [Từ RAG đến Agentic RAG](research/agentic-rag-and-autonomy.md) |
| Dữ liệu bảng và cách làm engineering | [Bài học từ agent và AI Coding Agent](research/ai-agent-engineering-lessons.md) |
| Hạ tầng và chi phí | [Các quyết định cần đo trước](research/infrastructure-decisions.md) |
| Số liệu, phiên bản và giới hạn | [Tóm tắt thử nghiệm](evidence/experiment-summary.md) |
