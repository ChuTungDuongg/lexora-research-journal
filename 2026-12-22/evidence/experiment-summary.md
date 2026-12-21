# Phụ lục đối chiếu thử nghiệm ngày 21 đến đầu ngày 22/12/2026

[Nhật ký ngày](../README.md) · [Danh mục nguồn và hash](source-index.json) · [Manifest của bộ nhật ký](../MANIFEST-SHA256.json)

## Phạm vi và cách đọc

Phụ lục này tổng hợp hồ sơ đã có, không phải kết quả chạy thử mới. Nội dung checkpoint được chụp tại **00:56:06 ngày 22/12/2026, UTC+7**. Git sản phẩm được đối chiếu tại **00:57:46**. Các thay đổi sau những mốc này không tự trở thành bằng chứng của nhật ký.

Đã đối chiếu README, mẫu nhật ký, ba ngày lưu trước, lịch sử commit sản phẩm, các checkpoint Reader và báo cáo thử nghiệm local liên quan. Danh mục nguồn gồm **39 hồ sơ** được giữ hash để phân biệt đúng bản. Nội dung local được biên tập thành tóm tắt đã loại thông tin riêng tư. Không sao chép dữ liệu tài khoản, đường dẫn máy, khóa, số dư hoặc quota cá nhân vào repo.

Quy ước bằng chứng gồm: **Luna thật qua API**, **Luna thật qua Reader**, **offline hoặc replay**, **mới có mã**, **chưa đủ điều kiện**. Một hành vi chạy được trong một lượt không được suy rộng thành cả tính năng đã đạt.

## 1. Mốc GitHub và local

| Mốc | Trạng thái xác minh |
|---|---|
| GitHub `main` sản phẩm | `1b6c8cdd8994ba424e209c8a37787ae55587028c07ffa9e445e86ea068f050cb`, merge PR #14 lúc 21:32:55 ngày 21/12/2026. |
| Nội dung tích hợp trước merge | Reader evaluation, tổng hợp có nguồn, lưu lựa chọn QuickCheck, hiệu đính và xuất PDF cùng các cập nhật UI. Không suy từ phạm vi commit rằng mọi khả năng đã được nghiệm thu live. |
| Nhánh thử nghiệm local | `codex/reader-rc3`, commit `ef3feef2a7c8a3d403027732ac427e8ec1f98a0bc80ae5aed2d75d5c5de0ecd1`, lưu lúc 00:56:38 ngày 22/12. Có một commit hơn `main`, cây làm việc sạch tại mốc kiểm. |
| Trạng thái remote của nhánh thử | Chưa có nhánh remote cùng tên tại mốc kiểm. Không mô tả đây là thay đổi đã push hoặc merge. |
| Cờ mặc định | Các cờ tổng hợp và Reader cần cấu hình. Cờ Agentic RAG mới tắt mặc định trong local, chưa có trong cấu hình `main` đã đối chiếu. |
| Runtime thử cuối trong checkpoint | Digest `789dcb7e…`, ghi trong hồ sơ local. Digest runtime, hash prompt và Git SHA là các định danh khác nhau. Chưa có live retest cho mọi thay đổi cuối. |

Mở [main được ghim](https://github.com/ChuTungDuongg/Lexora-notebook/tree/1b6c8cdd8994ba424e209c8a37787ae55587028c07ffa9e445e86ea068f050cb), [PR #14](https://github.com/ChuTungDuongg/Lexora-notebook/pull/14) và [phần thay đổi đã merge](https://github.com/ChuTungDuongg/Lexora-notebook/commit/1b6c8cdd8994ba424e209c8a37787ae55587028c07ffa9e445e86ea068f050cb). Không tạo liên kết giả tới commit local chưa xuất hiện trên GitHub.

## 2. Các mốc DEV được giữ riêng

Nguồn công khai là [báo cáo AI tại main đã ghim](https://github.com/ChuTungDuongg/Lexora-notebook/blob/1b6c8cdd8994ba424e209c8a37787ae55587028c07ffa9e445e86ea068f050cb/docs/chat-ai-evaluation.md) và [checkpoint tiếp tục](https://github.com/ChuTungDuongg/Lexora-notebook/blob/1b6c8cdd8994ba424e209c8a37787ae55587028c07ffa9e445e86ea068f050cb/docs/chat-resume.md).

| Phiên bản và ứng viên | Mẫu và kết quả | Giới hạn |
|---|---|---|
| DEV v5, dialogue-13 | 245/300 đạt ngữ nghĩa, 239/300 đạt đầy đủ | Kết quả lịch sử của ứng viên này. |
| DEV v6, dialogue-19 | 283/300 đạt ngữ nghĩa, 280/300 đạt đầy đủ | Vẫn ghi `DEV_FAIL`, `HELDOUT_LOCKED`, còn ca cần duyệt và điều kiện nêu thiếu căn cứ. |
| Hồi quy sau v6 | Có nhóm năm ca đạt 5/5 qua hai lượt chấm | Chỉ là nhóm đã chọn, không biến kết quả toàn bộ thành 300/300. |
| Một lượt đủ phản hồi nhưng không hoàn tất xác nhận | 634 phản hồi được đối chiếu, hồ sơ chính thức không hoàn tất do Git HEAD đổi | Bản chấm chẩn đoán có 30/300, không phải kết quả nghiệm thu. |
| Dialogue-20 | Đủ suy luận 300 ca, mới chấm 120/300. Trong phần đã chấm, 114 đạt ngữ nghĩa và 112 đạt đầy đủ, có một ca cần duyệt | Chưa có điểm toàn bộ ứng viên. So sánh trên cùng 120 đề còn khác phiên bản gói bằng chứng chấm. |

Báo cáo v6 có kiểm hành vi và giao diện, không nên gọi đây là bộ chỉ kiểm API. Các hồ sơ Reader sau đó khảo sát thêm hành trình học, mở nguồn, tải lại và tiếp tục hội thoại. Không gộp mẫu giữa các ứng viên, các lần chấm hoặc các loại phép đo.

## 3. Chuỗi đánh giá Reader trước Agentic RAG

Tên dialogue trong bảng chỉ dùng để tra phiên bản ở phụ lục. Các con số là kết quả của từng hồ sơ, không phải tiến độ hoàn thành toàn sản phẩm.

| Hồ sơ | Kết quả ghi nhận | Cách hiểu |
|---|---|---|
| Khởi tạo bộ Reader-50 offline | Một ca kỹ thuật đạt, 49 ca chưa chạy live | Có bộ đo và oracle, chưa có 50 kết quả chất lượng thật. Một phần tài sản là dữ liệu dựng thay thế. |
| Replay kiểm bộ đo | Bốn lỗi tổng hợp được phát hiện | Kiểm khả năng phát hiện sai của runner, không đo năng lực Luna. |
| Reader dialogue-22, ba hành trình | 0 đạt, 2 cần duyệt, 1 trượt | Có source và tương tác nhưng thiếu giải thích hoặc bao phủ. |
| A/B dialogue-23 | Mỗi nhánh có 3 hành trình, 4 attempts. Cả hai ghi 2 cần duyệt và 1 trượt | Có hạn chế runner mở nguồn đầu tiên. Giữ verdict cũ, không sửa thành đạt sau khi sửa runner. |
| Smoke dialogue-23, 10 ca | 3 đạt, 3 trượt, 4 cần duyệt | Có lỗi quiz, nguồn và khả năng khôi phục. |
| Dialogue-24, bản cập nhật đối soát trong báo cáo stabilization | 4 đạt, 3 trượt, 1 cần duyệt, 2 chưa chạy | Khác báo cáo tạm dừng ban đầu còn nhiều ca chờ chấm. Đây là cập nhật cùng hồ sơ, không cộng như vòng mới. |
| Smoke dialogue-26, 10 ca | 5 đạt, 4 trượt, 1 cần duyệt | Quiz và một số hành trình vẫn chưa đủ tiêu chí. |
| Dialogue-27, hai ca nhắm đích | Cả hai trượt | Có thể khôi phục các block quiz không đồng nghĩa đủ số câu hoặc khôi phục lựa chọn. |
| Dialogue-28, trước chấm ngữ nghĩa | 1 đạt, 2 trượt, 7 cần duyệt | Mốc trung gian của cùng vòng. |
| Dialogue-28, sau chấm theo judge v2 | 3 đạt, 6 trượt, 1 cần duyệt | Giữ riêng trạng thái trước và sau chấm. Không coi là hai mẫu độc lập. |

Phiếu human evaluation vẫn chờ, chưa có 15 người hoặc tác vụ được điền đủ. Vòng Reader-50 và bộ kiểm tra cuối độc lập chưa được nghiệm thu. Các kiểm offline có số test chồng nhau, nên không cộng thành tổng số test duy nhất.

## 4. Các quan sát manual và bản sửa tích hợp

Mười lượt trên tài liệu mẫu ánh sáng được checkpoint đối soát trong khoảng **18:09 đến 18:15 ngày 21/12**. Các lượt có model Luna thật, phạm vi tài liệu và dữ liệu hội thoại được đối chiếu. Thông tin định danh tài khoản, phiên và môi trường local không được công bố ở đây.

| Quan sát | Dữ kiện đủ căn cứ | Điều chưa được phép kết luận |
|---|---|---|
| Yêu cầu sơ đồ chỉ có hai thẻ | Backend lưu hai nút tiến trình | Chưa thấy một sơ đồ đầy đủ bị UI làm mất trong chính lượt này. |
| Yêu cầu sơ đồ cộng năm câu thất bại | Provider ghi đầu ra bị cắt ở trần 4.800 output token, có một attempt đã kết toán và không có assistant message | Không dùng trần 1.600 của vòng khác để giải thích lượt này. |
| Nhận xét bài làm sau lượt thất bại | Chưa có quiz thành công và lựa chọn được lưu trong chuỗi liên quan | Không suy ra điểm yếu từ các câu người dùng dùng để hỏi hoặc kiểm tra AI. |
| Yêu cầu ôn trong 10 phút bị từ chối | Có 20 nguồn được cấp, ba nhận định bị nhóm kiểm số liệu loại, không lưu raw output | Chưa xác định chính xác số hoặc đơn vị nào trong đầu ra gây chặn. |
| Thử bản sửa tích hợp sau đó | Một lượt có 5/5 quiz chọn được và kế hoạch 8 phút. Lựa chọn sai còn khi mở Chat đầy đủ và tải lại, không có khoản model phát sinh từ việc bấm hoặc điều hướng | Lượt này không xác nhận riêng ca tư vấn 10 phút hoặc nhận xét sau quiz bằng Luna. |

Nguồn manual là checkpoint và bản mô tả vấn đề của chủ dự án, không phải một chiến dịch human evaluation độc lập. Bản sửa tích hợp có kết quả tích cực cụ thể, nhưng không lấp các ca chưa được chạy.

## 5. Market Days qua từng bản local

| Bản thử | Quan sát | Kết luận được giữ |
|---|---|---|
| Digest `939a170f…` | Luna chọn tìm kiếm, có 8 nguồn mới, trả lời. Hai nhận định bị `QUOTE_MISMATCH`, chỉ còn phần thiếu chi phí. Mở được nguồn trang 1 | Kết quả một phần. Chưa có raw output để quy nguyên nhân chính xác cho từng câu bị loại. |
| Sửa cách dẫn hàng bảng offline | Cho phép tham chiếu cấu trúc hàng với ID đã cấp và kiểm hàng đầy đủ. Giữ quyền, trích dẫn thông thường và kiểm số | Có regression, chưa chứng minh nội dung lịch sử bị loại là đúng. |
| Digest `d02fd503…` | Reader live chọn tìm kiếm rồi trả lời, 8 nguồn gửi vào lượt cuối. Hai nhận định bị `QUANTITY_MISMATCH`. Còn phần không thể tính lợi nhuận. Khoảng 9 giây | Vẫn một phần. 4.732 token qua hai lần gọi thuộc một run, không tính là hai tác vụ đạt. |
| Digest `12825949…` | Sau sửa kiểm số, Reader live nêu doanh thu 1.200 lên 1.500 USD, tăng 300 USD, bán thêm 30 giỏ và 25%. Không suy đoán lợi nhuận. Khoảng 12 giây, 5.917 token | Cải thiện nhưng chưa đạt đủ giải thích vì thiếu nêu rõ giá bán không đổi. Không có loại claim do hai nhóm lỗi trên trong lượt này. |

Các thời gian là quan sát của từng lượt, chưa có phân phối độ trễ. Việc nguồn mở được ở lượt trước không tự xác nhận mọi nguồn của lượt sau đã được bấm. Các số usage ở bảng là mức dùng của thử nghiệm được ghi trong checkpoint, không phải quota hoặc số dư tài khoản.

## 6. Gia sư, hỏi lại và những giới hạn mới

| Hành trình | Trạng thái tại điểm chốt |
|---|---|
| Đối chứng bản đã merge | Kiểm được lựa chọn còn sau reload và nguồn mở đúng. Lượt nhận xét sau quiz bị chặn ngân sách trước dispatch, còn ca tư vấn riêng chưa gửi trong đợt đối chứng đó. Không xem là Luna trả lời sai. |
| Hỏi làm rõ trên `12825949…` | Luna sinh thẻ hai lựa chọn. Backend giữ pending, không ghi thêm sử dụng trong khoảng chờ đã quan sát. Reader reload mất hội thoại đang mở, nhưng Chat Workspace khôi phục card. Chọn xong có resume nhưng thiếu nguồn hợp lệ và chưa có dàn ý. |
| Dạy và giải thích tiếp trên `12825949…` | Có Luna thật dạy khúc xạ, lượt tiếp đổi ví dụ và giữ chủ đề. Không suy từ hai lượt thành chất lượng sư phạm đã ổn định. |
| Kế hoạch 10 phút và tạo quiz trên cùng bản | Bị điều kiện đòi dữ liệu bài làm chặn dù chưa yêu cầu chấm bài. Đây là lỗi phạm vi điều kiện. |
| Bản `37a13d4e…` sau sửa điều kiện | Tạo được một quiz có nguồn. Có lượt dùng lựa chọn sai đã nộp để trả lời trực tiếp và chia 2+3+3+2 phút. Lời dẫn hé đáp án trước khi chọn, chưa đạt mục tiêu tự kiểm. Chưa kiểm reload quiz của bản này. |
| Một PDF bài báo dài làm đối chứng | Chỉ dùng nguồn đang mở, nhưng hai nhận định bị kiểm quote loại và phần kế hoạch bị chế độ chỉ tài liệu chặn. Không đủ toàn bộ lý do và lịch 10 phút. Không công bố PDF hoặc dữ liệu người dùng cung cấp. |
| Bản sửa kế hoạch chỉ dùng tài liệu sau đó | Có kiểm offline với điều kiện mỗi bước phải có nguồn và tổng thời gian phù hợp. Chưa live retest trên digest cuối. |

Choice, nhập tự do, bỏ qua, hủy và idempotency có kiểm backend fixture. Chưa có Browser E2E hoàn chỉnh cho tất cả nhánh. Trở ngại quyền chạy harness frontend được ghi là chưa thực hiện được, không phải một lần kiểm đã đạt.

## 7. Điều đã biết về hạ tầng

Đọc code cho thấy PostgreSQL đang giữ hàng đợi, sự kiện, trạng thái và sổ sử dụng. Có worker riêng, heartbeat, lease và các đường nhận việc với `SKIP LOCKED`. Rate limiting được kiểm ở backend. Không thấy Redis hoặc Kafka trong đường triển khai đang đối chiếu.

Checkpoint ghi nhận một job dịch xếp hàng, giữ trước nhưng chưa có provider attempt khi worker dịch không chạy. Không coi đó là lỗi suy luận model. Phần nhật ký này không khởi động worker, không gửi yêu cầu model, không chấm lại và không thay hạn mức.

Nguồn mã công khai: [nhận việc nhập PDF](https://github.com/ChuTungDuongg/Lexora-notebook/blob/1b6c8cdd8994ba424e209c8a37787ae55587028c07ffa9e445e86ea068f050cb/backend/ingestion/repository.py), [worker dịch](https://github.com/ChuTungDuongg/Lexora-notebook/blob/1b6c8cdd8994ba424e209c8a37787ae55587028c07ffa9e445e86ea068f050cb/backend/translation/worker.py), [kiểm tốc độ và gửi lặp](https://github.com/ChuTungDuongg/Lexora-notebook/blob/1b6c8cdd8994ba424e209c8a37787ae55587028c07ffa9e445e86ea068f050cb/backend/chat/store.py), [vòng đời sử dụng AI](https://github.com/ChuTungDuongg/Lexora-notebook/blob/1b6c8cdd8994ba424e209c8a37787ae55587028c07ffa9e445e86ea068f050cb/backend/ai/service.py).

## 8. Những điều chưa được kết luận

Chưa có đối chứng đủ điều kiện để nói Agentic RAG tốt hơn bản đã merge trên toàn bộ hành trình. Chưa có human evaluation đủ mẫu, mức chất lượng đa ngành hoặc số đo tải để quyết định cần Redis hay Kafka. Các kết quả offline chưa thay thế hành vi Luna thật, và một lượt live chưa chứng minh tính ổn định.

Trạng thái cuối của hướng local vẫn **chưa đủ điều kiện merge**. Những điểm cần giải quyết gồm khôi phục hỏi lại trong Reader, ngữ cảnh sau resume, tránh hé đáp án, live retest kế hoạch chỉ tài liệu và kiểm đủ các nhánh giao diện. Quyết định này giữ nguyên dù một số câu trả lời đã hữu ích hơn.
