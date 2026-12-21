# Khi điểm đánh giá chưa phản ánh đủ trải nghiệm người học

[Nhật ký ngày](../README.md) · [Số liệu và nguồn đối chiếu](../evidence/experiment-summary.md)

## Nhận định ban đầu còn thiếu điều gì?

Khi đã có bộ 300 tình huống, tôi có cơ sở để phát hiện hồi quy và so sánh ứng viên. Tuy nhiên, tôi đã có lúc đặt quá nhiều trọng tâm vào việc tăng số ca đạt. Để biết người dùng đã làm xong việc chưa, tôi cần quan sát rộng hơn việc câu trả lời có đạt rubric hay không.

Điều này không làm bộ đánh giá mất giá trị. Một phép đo luôn mô tả hành vi dưới điều kiện đã chọn. Vấn đề xuất hiện khi tôi dùng kết quả ấy để suy rộng sang tài liệu, cách hỏi, cấu hình hoặc đường chạy chưa được kiểm chứng.

Bộ DEV cũ cũng không chỉ đo API. Báo cáo có kiểm tra hành vi và quan sát khối giao diện. Tuy nhiên, một số bước đọc lại kết quả đã lưu hoặc bấm được một khối chưa tái hiện đầy đủ việc học liên tục trong Reader. Vì vậy, cách gọi “API tốt nhưng UI kém” vẫn chưa giải thích đủ sự khác biệt.

## Giữ riêng các mốc đánh giá

| Mốc được ghi nhận | Kết quả | Điều có thể kết luận |
|---|---|---|
| DEV v6, ứng viên đã chấm đủ 300 ca | 283/300 đạt ngữ nghĩa và 280/300 đạt đủ hành vi | Có kết quả đầy đủ của đúng ứng viên và protocol đó. Vẫn chưa vượt toàn bộ điều kiện nghiệm thu. |
| Hồi quy năm ca của một ứng viên sau | 5/5 ở hai lượt chấm | Những ca đã chọn đạt trong lần thử này. Không thay điểm 300 ca cũ bằng kết quả ghép. |
| Lượt DEV đầy đủ của ứng viên kế tiếp | Đã thu đủ phản hồi nhưng mới chấm 120/300, có 112 ca đạt đầy đủ | Chưa có tỷ lệ toàn bộ ứng viên. Không lấy 112 chia cho 300 để gọi là điểm cuối. |
| Một vòng Smoke Reader đã hoàn tất chấm | 3 đạt, 6 trượt, 1 cần duyệt trong 10 ca | Các hành trình nhỏ này còn nhiều thiếu sót. Không dùng 3/10 để phủ định hoặc thay thế điểm DEV của ứng viên khác. |

Các vòng dùng mã, gói bằng chứng và mục tiêu khác nhau. Số liệu chi tiết, kể cả các vòng có kết quả tốt hơn hoặc kém hơn, được giữ riêng trong [phụ lục thử nghiệm](../evidence/experiment-summary.md). Bộ kiểm tra cuối độc lập vẫn chưa được mở. Nhật ký không khẳng định bộ 300 câu đã đạt tuyệt đối.

## Từ đúng câu trả lời đến hoàn thành nhiệm vụ

**Answer Correctness** hỏi nội dung có đúng không. **Task Completion** hỏi người dùng có nhận đủ đầu ra và thực hiện được việc đã yêu cầu không. Một câu giải thích đúng khúc xạ có thể vẫn chưa hoàn thành yêu cầu nếu người học cần một sơ đồ để hình dung và sơ đồ không xuất hiện.

| Tình huống manual | Người dùng thực sự cần | Hệ thống từng làm | Khoảng cách cần khắc phục |
|---|---|---|---|
| “Dạy tôi từ đầu” | Xác định điểm xuất phát, giải thích khái niệm nền và kiểm tra hiểu | Đưa nhiều đoạn kiến thức có nguồn nhưng ít dẫn dắt | Thứ tự giảng dạy và mức độ giải thích chưa phù hợp người mới. |
| “Vẽ sơ đồ tương tác” | Nhìn được quan hệ giữa môi trường, tốc độ và hướng truyền | Có hai thẻ mô tả bước | Có thẻ chưa đủ để giải thích cơ chế. Cũng cần phân biệt sơ đồ đang hỗ trợ với dạng chưa hỗ trợ. |
| “Tôi chỉ còn 10 phút” | Chọn nội dung ưu tiên và chia thời gian khả thi | Từng loại lời khuyên vì không xác minh được từ PDF | Mười phút là ràng buộc của người dùng. Kế hoạch là đề xuất sư phạm, không phải dữ kiện cần xuất hiện trong tài liệu. |
| “Nhận xét bài tôi vừa làm” | Dùng đúng câu đã làm và đáp án đã nộp | Có lúc suy ra điểm yếu từ câu hỏi trước | Cần dữ liệu bài làm. Câu hỏi để kiểm tra AI không phải bằng chứng người học chọn sai. |
| “Vẽ sơ đồ rồi tạo năm câu” | Nhận đủ hai đầu ra hoặc biết rõ phần nào chưa làm được | Có lượt không có đầu ra sử dụng được, có lượt chỉ giữ một phần quiz | Phải theo dõi từng phần, tránh một lỗi làm mất những phần hợp lệ độc lập. |

Đây là quan sát trên các bản thử cụ thể, không phải tuyên bố mọi phiên bản đều còn cùng lỗi. Sau điều chỉnh đã có lượt tạo được năm câu có thể chọn và giữ lựa chọn sau tải lại. Một bản mới hơn lại lộ việc lời dẫn hé đáp án trước khi người học chọn. Kết quả ấy nhắc tôi rằng sửa một điều kiện không tự đảm bảo toàn bộ mục tiêu học tập.

## Độ bao phủ và điểm mù của phép đo

**Evaluation coverage** là phạm vi tình huống và thuộc tính mà bộ đánh giá thật sự quan sát. Có 300 câu không đồng nghĩa đã phủ hết các kết hợp giữa tài liệu, lịch sử hội thoại, thao tác và mục tiêu người học.

Những điểm mù đã lộ ra gồm việc mở Reader lại sau khi hỏi làm rõ, khôi phục đúng lựa chọn quiz, yêu cầu nhiều phần trong một câu và khả năng phân biệt dữ kiện PDF với lịch học do người dùng yêu cầu. Một phép kiểm từng coi số thông điệp khôi phục không âm là thành công, dù thực tế đọc được không thông điệp nào. Một phép kiểm khác chỉ xác minh lần mở nguồn đầu tiên trong tác vụ cần bao phủ nhiều phần. Bản thân công cụ đo cũng cần được kiểm tra.

Tôi cũng cần phòng nguy cơ **overfitting vào evaluation**. Khi liên tục sửa theo cùng một tập lỗi, hệ thống có thể phù hợp cách diễn đạt đã biết mà chưa giải quyết nguyên nhân chung. Đây là rủi ro phương pháp, chưa phải kết luận đã chứng minh Lexora overfit. Cách cải thiện là giữ nguyên kết quả lịch sử, tạo cách hỏi khác, dùng tài liệu chưa tham gia chỉnh prompt và giữ riêng bộ kiểm tra cuối.

Những phản ví dụ được đưa vào regression cần có nguồn gốc và mục đích rõ. Nếu phải sửa đáp án hoặc rubric, đó là phiên bản phép đo mới. Không sửa tiêu chí của một vòng đã khóa để biến kết quả trượt thành đạt.

## Các lớp kiểm chứng bổ sung cho nhau

| Cách kiểm | Trả lời câu hỏi nào? | Điều không nên suy ra |
|---|---|---|
| Manual testing | Người đọc có hiểu, nhận ra giới hạn và làm tiếp được không? | Một người phát triển dùng thử chưa đại diện mọi người học. |
| End-to-end testing | Gửi yêu cầu, thao tác, lưu, tải lại và mở nguồn có đi hết đường chạy không? | Hành trình chạy hết chưa chứng minh giải thích đúng hoặc dễ hiểu. |
| Semantic evaluation | Nội dung có đúng nghĩa, liên quan, đủ ý và có căn cứ không? | Nhãn do chính mô hình sinh không phải phép đánh giá độc lập. |
| Human evaluation | Người tham gia có hoàn thành việc và thấy hữu ích không? | Phiếu thử nghiệm chưa điền không được tính là kết quả người dùng. |
| Kiểm thử kỹ thuật offline | Quyền, schema, tính toán và chuyển trạng thái có giữ các điều kiện không? | Bộ mô phỏng qua không chứng minh mô hình thật sẽ chọn đúng hành động. |

Tài liệu Microsoft phân biệt kiểm truy xuất với groundedness, relevance và completeness của câu trả lời. Cách tách này phù hợp với điều tôi quan sát: nguồn đúng và nhận định không bịa vẫn chưa đảm bảo đủ phần việc người dùng cần. Đây là tham chiếu phương pháp, không phải bằng chứng Lexora đã chạy các evaluator đó. [Microsoft, RAG evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators?view=foundry-classic).

## So sánh phải giữ đúng điều kiện

Trước một phép so sánh, tôi cần chốt phiên bản mã và prompt, model cùng mức suy luận, dữ liệu và phiên bản PDF, phạm vi đọc, lịch sử, các cờ tính năng, bộ truy xuất, cache hoặc mô phỏng, renderer và cách chấm. Nếu muốn thay đổi một yếu tố, phải ghi đó chính là biến đang thử.

Ví dụ một bản nhận toàn bộ trang trực tiếp, còn bản kia chỉ nhận những đoạn tìm được, thì chênh lệch có thể đến từ ngữ cảnh chứ chưa phải khả năng suy luận. Tương tự, hai nhánh dùng cùng nguồn nhưng có thứ tự nguồn hoặc lịch sử khác vẫn chưa phải đối chứng hoàn toàn tương đương. Trạng thái HTTP thành công và chữ “completed” của run cũng chỉ mô tả kết thúc xử lý, chưa xác nhận đủ nhiệm vụ.

Trong những ngày tới, tôi muốn ghi tiêu chí hoàn thành theo đầu ra trước khi viết code. Chẳng hạn, một tác vụ ôn thi phải có kế hoạch đủ tổng thời gian, lý do ưu tiên, nguồn cho kiến thức và câu kiểm tra không hé đáp án. Tôi sẽ kiểm những điều kiện đó trên cả dữ liệu lưu và màn hình thật, thay vì chỉ đọc câu trả lời đầu tiên.
