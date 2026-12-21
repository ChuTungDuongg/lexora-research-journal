# Từ truy xuất cố định đến Agentic RAG có giới hạn

[Nhật ký ngày](../README.md) · [Trạng thái live, offline và đang phát triển](../evidence/experiment-summary.md)

## Khi nào quy trình cố định bắt đầu trở nên chật?

Ở đường Reader đã đối chiếu trên `main`, backend xác định phạm vi, tìm đoạn rồi xây ngữ cảnh trước khi yêu cầu mô hình trả lời. Cách này dễ quan sát và phù hợp tác vụ đã rõ. Tuy nhiên, truy vấn ban đầu không phải lúc nào cũng chứa đủ ý để tìm đúng bằng chứng.

Khi người học nói “tôi vẫn chưa hiểu chỗ đó”, từ khóa hiện tại có thể rất ít. Khi muốn ôn trong 10 phút, họ có thể cần một kế hoạch dựa trên phần vừa học hơn là một lượt tìm kiếm mới. Nếu backend quyết định quá sớm rằng không có nguồn, mô hình không còn cơ hội đề nghị tìm thêm hoặc hỏi lại.

```mermaid
flowchart TD
    U["Người học hỏi trong Reader"] --> P["Backend kiểm quyền và phạm vi"]
    P --> R["Backend tìm đoạn theo đường đã định"]
    R --> C["Ghép nguồn và lịch sử"]
    C --> L["Mô hình tạo câu trả lời"]
    L --> V["Kiểm nguồn và cấu trúc"]
    V --> O["Lưu rồi hiển thị kết quả"]
```

Sơ đồ mô tả đường trả lời thông thường đang nghiên cứu, không bao quát mọi nhánh review, công cụ hoặc xác nhận đã có trong sản phẩm. Việc dùng LangGraph cũng chưa tự biến một đường chạy cố định thành agent. Cần xem mô hình thực sự được quyết định điều gì.

## Phần nào nên giao mô hình, phần nào giữ ở backend?

Tôi từng tìm cách kiểm soát ý định bằng regex và danh sách từ khóa. Các quy tắc này hữu ích khi xử lý định dạng rõ hoặc ràng buộc xác định. Vấn đề là dùng cùng cách đó để quyết định người học cần giảng lại, hỏi thêm hay kết hợp nhiều đầu ra. Cách diễn đạt rất đa dạng, còn ý nghĩa phụ thuộc lịch sử.

| Quyết định | Vai trò của mô hình | Trách nhiệm backend |
|---|---|---|
| Xác định mục tiêu và mức giải thích | Hiểu câu hỏi, kiến thức nền và yêu cầu mới | Chỉ cung cấp lịch sử thuộc đúng hội thoại, phạm vi và quyền. |
| Có cần tìm thêm không? | Chọn trả lời, tìm kiếm, đọc trang hoặc hỏi lại | Chỉ mở các hành động đã cho phép, kiểm tham số và chặn truy cập ngoài phạm vi. |
| Viết lại truy vấn | Chọn từ ngữ hoặc ngôn ngữ tìm phù hợp | Giới hạn độ dài, tài liệu, trang và lượng bằng chứng. |
| Giải thích và tạo bài tập | Chọn cách dẫn dắt, ví dụ, đầu ra phù hợp | Kiểm schema, nguồn, số liệu và những giới hạn của renderer. |
| Tính toán từ bảng | Đề xuất phép toán và toán hạng có nguồn | Xác minh toán hạng, đơn vị và phép toán trong danh sách cho phép. |
| Chi tiền, sửa dữ liệu hoặc mở rộng quyền | Có thể đề xuất và giải thích nhu cầu | Giữ toàn quyền cấp phép, xác nhận, idempotency, thực thi và ghi sổ. |

Mô hình không tự cấp quyền đọc vì cho rằng một tài liệu có ích. Câu trả lời làm rõ cũng không phải sự đồng ý cho thao tác ngoài phạm vi. Đây là ranh giới giữa **agent autonomy**, tức quyền chọn cách giải quyết, và **backend guardrails**, tức những điều kiện bắt buộc của hệ thống.

Anthropic phân biệt workflow có đường điều phối định trước với agent để mô hình chọn tiến trình và công cụ. Tôi dùng cách phân biệt ấy để đặt câu hỏi thiết kế, đồng thời giữ các bước xác định khi sự linh hoạt không đem lại lợi ích rõ. [Building effective agents](https://www.anthropic.com/research/building-effective-agents).

## Vòng quyết định đang được thử nghiệm

```mermaid
flowchart TD
    U["Câu hỏi và ràng buộc của người học"] --> B["Backend kiểm quyền, phạm vi và ngân sách"]
    B --> C["Ngữ cảnh hợp lệ và danh sách hành động"]
    C --> L{"Mô hình chọn bước tiếp theo"}
    L -->|"Đủ thông tin"| A["Soạn câu trả lời"]
    L -->|"Cần bằng chứng"| T["Đề nghị tìm kiếm hoặc đọc trang"]
    T --> G["Backend kiểm tham số và chỉ đọc nguồn được phép"]
    G --> N["Trả kết quả mới, loại trùng và ghi trace"]
    N --> D{"Được phép gọi bước tiếp?"}
    D -->|"Có"| L
    D -->|"Không"| S["Dừng và ghi phần chưa hoàn thành"]
    L -->|"Thiếu thông tin quan trọng"| Q["Lưu câu hỏi làm rõ và trạng thái chờ"]
    Q --> H["Người dùng chọn, nhập hoặc bỏ qua"]
    Q -->|"Hủy"| X["Kết thúc công việc"]
    H --> R["Backend kiểm lại quyền và khôi phục trạng thái"]
    R --> D
    A --> V["Kiểm nguồn, số liệu và từng đầu ra"]
    V --> O["Lưu kết quả cùng phần còn thiếu"]
    S --> O
```

Đây là sơ đồ của hướng local, không phải kiến trúc đã merge toàn bộ. Nhánh đang thử giới hạn **tối đa ba lượt gọi mô hình và hai bước đọc nguồn bổ sung**. Lượt cuối phải trả lời trong khả năng hiện có hoặc nêu giới hạn. Các trần ngân sách có thể chặn sớm hơn, còn việc lặp lại cùng hành động cần kết thúc vòng đọc thay vì chạy vô hạn.

Hành động viết lại truy vấn được thực hiện bằng một đề nghị tìm kiếm mới với truy vấn khác, không phải một công cụ có quyền riêng. Công cụ ở vòng này là khả năng nội bộ đã có. Không cần thêm MCP chỉ để agent đọc tài liệu đang mở.

## Các khái niệm được hiểu bằng hành vi

**Conversational RAG** nối câu hỏi hiện tại với lịch sử phù hợp. Chẳng hạn “giải thích cách khác” cần biết đang nói về khúc xạ, nhưng nếu người dùng chuyển sang phản xạ thì không tiếp tục ép chủ đề cũ. Nguồn cũ chỉ được tái dùng khi còn đúng quyền, phiên bản và phạm vi.

**Adaptive grounding** là điều chỉnh cách dùng bằng chứng theo phần việc. Dữ kiện trong PDF cần nguồn hỗ trợ. Ví dụ ngoài PDF cần nhãn và tuân thủ chế độ người dùng chọn. Kế hoạch 10 phút lấy thời gian từ người học, còn kiến thức đưa vào kế hoạch vẫn cần căn cứ. Chế độ chỉ dùng tài liệu không cho phép lén thêm kiến thức ngoài nguồn.

**Query reformulation** là viết lại câu hỏi tìm kiếm khi kết quả đầu chưa đáp ứng mục tiêu. **Iterative retrieval** là đọc thêm qua các vòng có giới hạn rồi xem lại quyết định. Hai khả năng này có cấu trúc và kiểm thử offline, nhưng trace tìm một lần rồi trả lời chưa chứng minh chiến lược nhiều vòng luôn hiệu quả.

**Tool selection** là chọn một hành động trong danh sách được backend cấp. Trong thử nghiệm này, chọn tìm kiếm không đồng nghĩa có quyền sử dụng mọi công cụ đã tồn tại ở các phân hệ khác. Những luồng sandbox, nghiên cứu ngoài hoặc góp ý có hợp đồng và điều kiện riêng.

**Human-in-the-loop** cho phép người dùng góp thông tin hoặc duyệt thao tác. **Interactive clarification** là trường hợp hỏi một điều thật sự làm thay đổi cách trả lời, chẳng hạn muốn dàn ý nói hay bản ghi để đọc. Không nên hỏi lại điều người dùng đã cung cấp, và không biến mọi câu hỏi đơn giản thành một quy trình nhiều lượt.

## Hỏi lại phải giữ được công việc đang làm

Một câu hỏi làm rõ hữu ích cần lưu cả câu hỏi, lựa chọn và lý do đang chờ. Trong khi chờ, hệ thống không nên giữ một kết nối HTTP hay giao dịch cơ sở dữ liệu mở, cũng không gọi mô hình liên tục. Khi người dùng trả lời, backend kiểm lại quyền và trạng thái trước khi tiếp tục.

Checkpoint mới đã ghi nhận Luna thật sinh được thẻ hai lựa chọn. Backend vẫn giữ trạng thái chờ và không có khoản phát sinh trong khoảng chờ được quan sát. Mở lại đúng hội thoại trong Chat khôi phục được thẻ, nhưng tải lại Reader làm mất hội thoại đang mở. Sau khi chọn, vòng tiếp tục chưa tạo được đầu ra mong muốn vì không có bằng chứng hợp lệ trong ngữ cảnh cuối.

Điều đó chứng minh từng mảnh đã hoạt động, nhưng hành trình hỏi lại vẫn chưa hoàn tất. Các đường chọn, nhập tự do, bỏ qua, hủy và chống gửi lặp có kiểm offline. Không lấy các kiểm ấy để công bố toàn bộ hành trình trình duyệt đã đạt.

## Ranh giới bằng chứng hiện tại

| Năng lực | Bằng chứng Luna thật | Bằng chứng offline hoặc giới hạn |
|---|---|---|
| Tự tìm nguồn rồi trả lời | Có trace Market Days với tìm kiếm và câu trả lời cuối | Kết quả từng phiên còn thiếu ý, chưa đạt nghiệm thu đầy đủ. |
| Trả lời trực tiếp khi đủ ngữ cảnh | Có lượt dùng lựa chọn quiz đã nộp và trả kế hoạch | Chưa suy rộng thành khả năng tự cá nhân hóa ổn định. |
| Dạy tiếp theo hội thoại | Có lượt giữ chủ đề và đổi ví dụ | Chưa có human evaluation đủ mẫu. |
| Hỏi lại tương tác | Có thẻ do Luna sinh, lưu lựa chọn và resume | Reader reload và câu trả lời sau resume còn lỗi. |
| Đổi truy vấn, đọc trang, nhiều vòng | Có đường mã và hồi quy giới hạn | Không gán tất cả nhánh là đã nghiệm thu bằng Luna và trình duyệt. |
| Kế hoạch chỉ dùng PDF | Có bản sửa offline ràng buộc từng bước với nguồn | Chưa chạy lại live trên digest mới nhất tại điểm chốt. |

## Tiêu chí cho bước tiếp theo

Tôi muốn thử một hành trình hỏi lại mà người dùng có thể rời Reader, quay lại và tiếp tục đúng công việc. Sau đó mới mở rộng cách chọn công cụ. Một lần tìm kiếm thành công chưa đủ, vì chất lượng còn phụ thuộc mô hình có dùng đúng nguồn và giao đủ đầu ra hay không.

Tôi cũng cần đo số vòng, thời gian tới đầu ra hữu ích, phần việc chưa làm được và mức sử dụng thực tế. Quyền tự chủ cao hơn chỉ đáng giữ nếu giúp hoàn thành nhiệm vụ với chi phí và độ phức tạp chấp nhận được. Trạng thái hiện tại vẫn là thử nghiệm local, cờ mặc định tắt và chưa đủ điều kiện merge.
