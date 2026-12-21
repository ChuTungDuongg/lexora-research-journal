# Hạ tầng AI cần bắt đầu từ điều kiện phục hồi và số đo

[Nhật ký ngày](../README.md) · [Bằng chứng triển khai](../evidence/experiment-summary.md)

## Công nghệ đang dùng và công nghệ đang tìm hiểu

Các lỗi trải nghiệm khiến tôi đọc lại cả phần hạ tầng. Một câu trả lời chưa tới người dùng có thể do nội dung, trạng thái công việc, bước giữ ngân sách hoặc worker chưa nhận việc. Thêm một công nghệ mới không tự giải quyết những nguyên nhân này.

| Thành phần | Trạng thái được đối chiếu | Việc cần hiểu hoặc đo thêm |
|---|---|---|
| PostgreSQL | Đang lưu dữ liệu Web, trạng thái hội thoại, công việc, sự kiện và sổ sử dụng | Thời gian chờ khóa, tuổi công việc, truy vấn chậm và phục hồi sau gián đoạn. |
| Hàng đợi dựa trên PostgreSQL | Có trong nhập PDF, dịch và công cụ nền | Hành vi nhận lại việc sau khi worker chết, xử lý trùng và công việc bị bỏ quên. |
| Background worker | Có tiến trình riêng, heartbeat và cơ chế thuê quyền xử lý | Phân biệt API khỏe với đúng worker đang hoạt động. |
| LangGraph và checkpoint PostgreSQL | Có nền điều phối trong sản phẩm, vòng Agentic RAG mới nằm ở local | Khôi phục tiến trình và khôi phục đúng màn hình người dùng là hai việc riêng. |
| Rate limiting và quota | Có kiểm ở backend, gồm tốc độ yêu cầu và hạn mức token | Độ tranh chấp khi tăng tải, mức giữ trước và cách đối soát sử dụng. |
| Redis | Đang tìm hiểu cho cache, TTL hoặc trạng thái ngắn hạn | Chưa có bằng chứng nó cần thiết trên đường chạy đang khảo sát. |
| Kafka | Đang tìm hiểu cho luồng sự kiện bền vững và nhiều bên tiêu thụ | Chưa có yêu cầu tải hoặc replay độc lập chứng minh cần đưa vào ngay. |

“Chưa triển khai” ở đây nói về đường sản phẩm đã đọc và cấu hình đối chiếu, không phải kết luận máy local không có bất kỳ công cụ nào khác.

## Redis, cache và thời hạn sống

Cache giữ một kết quả để tái dùng thay vì tính hoặc đọc lại. TTL là thời gian sống của một mục trước khi hết hạn. Redis có lệnh đặt thời hạn cho khóa, nhưng lựa chọn TTL chỉ giải quyết một phần bài toán tính mới của dữ liệu. [Redis, EXPIRE](https://redis.io/docs/latest/commands/expire/).

Với Lexora, khóa cache có thể phải bao gồm phiên bản tài liệu, phạm vi, cấu hình mô hình và revision liên quan. Nếu cache chứa kết quả theo người dùng, còn cần tách owner và xử lý thay đổi quyền. Một mục chưa hết TTL vẫn có thể mất quyền đọc. Vì vậy cache không thay được bước kiểm quyền khi trả dữ liệu hoặc mở lại nguồn.

Tôi cũng cần phân biệt cache ứng dụng với cached input do nhà cung cấp mô hình báo. Hai loại có ý nghĩa khác nhau về tốc độ, tái dùng kết quả và chi phí. Việc một receipt có token đầu vào được cache không chứng minh Lexora đã dùng Redis hoặc đã trả lại câu trả lời cũ.

Nếu sau này có nhiều máy phục vụ, một bộ đếm nằm riêng trong bộ nhớ từng tiến trình không còn thể hiện toàn hệ thống. Redis là một phương án chia sẻ trạng thái ngắn hạn, còn PostgreSQL đang giữ nhiều trạng thái bền vững. Trước khi thêm Redis, tôi cần chỉ rõ dữ liệu nào có thể mất, dữ liệu nào phải phục hồi và nguồn nào có thẩm quyền cuối cùng.

## Rate limiting khác quota

Rate limiting hạn chế tốc độ hoặc số tác vụ đồng thời để tránh quá tải. Quota giới hạn mức sử dụng trong kỳ hoặc ngân sách được cấp. Một tài khoản còn nhiều token vẫn có thể phải chờ khi gửi quá nhanh. Ngược lại, yêu cầu gửi chậm vẫn không được chạy nếu không đủ khoản giữ trước.

Mã hiện tại có kiểm tốc độ dựa trên bản ghi yêu cầu của tài khoản và giao dịch PostgreSQL. Chưa có số đo cho thấy phải chuyển bộ đếm đó sang Redis. Khi có tải đủ đại diện, tôi cần đo thời gian chờ khóa, tỷ lệ bị chặn và chi phí truy vấn trước khi quyết định.

## Hàng đợi PostgreSQL và worker phục hồi

Hàng đợi bền vững giữ công việc sau khi API hoặc worker dừng. Worker nhận một việc, giữ quyền xử lý trong thời hạn, ghi tiến độ và chốt kết quả. Trong code có cơ chế nhận việc dùng khóa hàng và `SKIP LOCKED`. PostgreSQL mô tả lựa chọn này có thể phù hợp cho nhiều bên tiêu thụ bảng kiểu hàng đợi, đồng thời cảnh báo kết quả đọc không phải một ảnh nhất quán cho truy vấn chung. [PostgreSQL 17, SELECT](https://www.postgresql.org/docs/17/sql-select.html).

Không nên suy từ khóa hàng rằng mọi tác dụng phụ sẽ xảy ra đúng một lần. Worker có thể chết sau khi dịch vụ ngoài đã nhận yêu cầu nhưng trước khi ghi xong trạng thái. Cần phối hợp thời hạn thuê, mã thế hệ, idempotency và đối soát kết quả để tránh thực hiện hoặc ghi phí trùng.

Một quan sát local là job dịch đã vào hàng đợi và có khoản giữ trước, nhưng chưa có attempt nhà cung cấp vì worker dịch chưa được khởi động. Điều đó không đủ để nói model dịch bị treo. Trước hết phải xem worker đúng loại có heartbeat không, việc đã được nhận chưa và tiến độ có được lưu không.

Tôi cần theo dõi tuổi công việc lâu nhất, thời gian từ xếp hàng đến nhận việc, heartbeat, số lần nhận lại, điểm tiếp tục và công việc đã có kết quả nhưng chưa chốt. Đây là những số đo giúp phân biệt thiếu worker, lỗi dịch vụ ngoài và lỗi ghi trạng thái.

## Kafka giải quyết vấn đề nào khác?

Kafka hỗ trợ phát, lưu và đọc luồng sự kiện, kể cả xử lý lại theo lịch sử. Đây là cơ sở để cân nhắc khi nhiều hệ thống cần tiêu thụ cùng sự kiện theo tiến độ riêng. [Apache Kafka, Introduction](https://kafka.apache.org/intro/).

Sự kiện SSE gửi tới trình duyệt hiện tại không đồng nghĩa đã có Kafka. Một hàng đợi công việc cũng không tự có cùng mục tiêu với một nền tảng event streaming. Lexora chưa có số đo về lưu lượng, độ trễ hoặc nhu cầu nhiều bên replay độc lập buộc phải đổi kiến trúc.

Đưa Kafka vào sẽ thêm trách nhiệm về broker, phân vùng, lưu giữ, consumer lag, xử lý trùng và đồng bộ với transaction cơ sở dữ liệu. Tôi cần giải thích lợi ích cụ thể trước khi chấp nhận phần phức tạp ấy.

## Giữ trước, sử dụng thực và đối soát chi phí

Một lượt agent có thể gọi mô hình nhiều lần. Trước mỗi lần, backend cần xác định có đủ ngân sách để bắt đầu không. Khoản **reservation** là phần giữ trước cho rủi ro sử dụng, không phải số token đã tiêu. Sau khi có **actual usage**, hệ thống ghi mức dùng thực và xử lý phần còn lại theo hợp đồng.

```mermaid
flowchart TD
    A["Yêu cầu mới"] --> B["Kiểm quyền và ngân sách"]
    B --> C["Giữ trước"]
    C --> D["Gọi dịch vụ ngoài"]
    D --> E{"Đã biết mức sử dụng?"}
    E -->|"Có"| F["Đối soát và chốt một lần"]
    E -->|"Chưa"| G["Giữ trạng thái chưa rõ"]
    G --> F
    F --> H["Cập nhật số dư và kết quả"]
```

Một tác vụ bị từ chối trước dispatch không chứng minh provider đã lỗi. Ngược lại, mất phản hồi sau dispatch cũng không chứng minh chưa có chi phí. Không nên tự gửi lại để lấy câu trả lời đẹp hơn hoặc giải phóng khoản giữ khi chưa biết trạng thái bên ngoài.

Trong local, mức giữ trước có phần dự toán bảo thủ theo yêu cầu đã tuần tự hóa. Số byte của payload không phải số token thực tế của mô hình. Nếu muốn giảm dự toán, cần có phương pháp đếm và hợp đồng usage đủ tin cậy. Nhật ký không công bố số dư hoặc hạn mức của tài khoản cá nhân.

## Tiêu chí trước khi thêm công nghệ

| Tín hiệu quan sát | Việc nên đo trước | Phương án chỉ cân nhắc sau đó |
|---|---|---|
| Đọc lặp cùng dữ liệu chiếm phần lớn độ trễ | Tần suất lặp, tỷ lệ cache hit dự kiến và yêu cầu thu hồi quyền | Cache có khóa và cơ chế vô hiệu hóa phù hợp. |
| Bộ đếm tốc độ tranh chấp khi tăng máy phục vụ | Thời gian chờ, throughput và độ đúng khi cạnh tranh | Trạng thái chia sẻ chuyên biệt, có thể là Redis. |
| Hàng đợi làm ảnh hưởng truy vấn người dùng | Độ sâu, tuổi job và tải cơ sở dữ liệu | Tối ưu truy vấn, tách worker hoặc đổi hàng đợi theo số đo. |
| Nhiều hệ thống cần đọc lại cùng luồng sự kiện | Số consumer, thời hạn lưu và nhu cầu thứ tự, replay | Nền tảng event streaming, có thể là Kafka. |

Các ngưỡng vận hành cụ thể vẫn cần thiết kế và đo, chưa có tải thử đại diện trong đợt nhật ký này. Quyết định hiện tại là giữ nền đang có, cải thiện quan sát và khả năng phục hồi trước. Đây là lựa chọn có thể xem lại khi xuất hiện bằng chứng mới.
