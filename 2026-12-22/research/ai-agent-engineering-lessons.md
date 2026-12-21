# Bài học về kiểm chứng dữ liệu và trách nhiệm của người phát triển

[Nhật ký ngày](../README.md) · [Đối chiếu thử nghiệm và phiên bản](../evidence/experiment-summary.md)

## Market Days là một yêu cầu, nhưng có ba phần việc

Người dùng yêu cầu so sánh doanh thu hai tháng, giải thích nguyên nhân thay đổi và cho biết lợi nhuận tăng bao nhiêu. Để hoàn thành, trợ lý cần vừa đọc bảng vừa nhận ra giới hạn của dữ liệu.

| Đại lượng trong tài liệu mẫu | Tháng 3 | Tháng 4 |
|---|---:|---:|
| Lượng bán | 120 giỏ | 150 giỏ |
| Giá mỗi giỏ | 10 USD | 10 USD |
| Doanh thu | 1.200 USD | 1.500 USD |
| Chi phí | Không có dữ liệu để tính lợi nhuận | Không có dữ liệu để tính lợi nhuận |

Từ những dữ kiện này, chênh lệch doanh thu là **1.500 − 1.200 = 300 USD**. Lượng bán tăng **150 − 120 = 30 giỏ**, tương đương **25%** so với 120 giỏ. Vì giá giữ nguyên, phần thay đổi trong phép phân rã doanh thu này đến từ lượng bán. Dữ liệu chưa đủ để nói lợi nhuận tăng 300 USD.

Giải thích đóng góp của giá và lượng theo phép tính không đồng nghĩa xác định nguyên nhân kinh tế sâu hơn khiến khách mua nhiều. Tài liệu không cho phép tự thêm kết luận về quảng cáo, mùa vụ hoặc thay đổi hành vi khách hàng.

## Truy xuất đúng vẫn có thể thiếu câu trả lời cuối

Ở một bản thử, mô hình tự tìm được nguồn liên quan rồi tạo câu trả lời. Phần người dùng thấy cuối cùng chỉ còn giới hạn về lợi nhuận. Các nhận định so sánh đã bị loại ở bước kiểm chứng. Vì đầu ra có cấu trúc gốc không được lưu đầy đủ, tôi chưa biết chính xác cách mô hình viết từng giá trị hoặc đơn vị trong những nhận định bị loại.

Một chẩn đoán offline tái hiện được việc hàng bảng đầy đủ, nối các ô bằng dấu phân cách, không khớp phép kiểm vốn dựa vào câu văn. Điều đó cho thấy một hạn chế của cách biểu diễn bằng chứng. Nó chưa chứng minh chính nhận định lịch sử bị loại là đúng hoặc đã dùng đúng hàng.

Sau sửa cách tham chiếu hàng bảng, một lần Luna thật khác vẫn thiếu phần so sánh, nhưng nguyên nhân chặn được ghi ở nhóm kiểm số liệu. Bản tiếp theo bổ sung cách kiểm đơn vị cột và phép tính có toán hạng dẫn nguồn. Lượt live sau trả được doanh thu 1.200 lên 1.500 USD, tăng 300 USD và lượng bán thêm 30 giỏ, nhưng chưa nói rõ giá giữ nguyên. Kết quả cải thiện có thể quan sát được, còn tiêu chí giải thích vai trò giá vẫn chưa đạt.

Tôi cần giữ riêng ba nhận định: nguồn được tìm đúng, nội dung trung gian vượt bộ kiểm chứng và người dùng nhận đủ câu trả lời. Một kết quả ở bước trước không tự thay thế bằng chứng cho bước sau.

## Citation integrity và semantic grounding

**Citation integrity** là tính toàn vẹn kỹ thuật của trích dẫn: ID có thuộc tập đã cấp, tài liệu còn đúng phiên bản, trang và vùng trích còn tồn tại, người dùng còn quyền mở. **Semantic grounding** hỏi nguồn đó có thật sự hỗ trợ nhận định hay không.

Ví dụ nguồn nói “làm mát bắt đầu trước khi bật quạt”, nhưng câu trả lời nói “bật quạt gây ra làm mát”. ID và câu trích có thể đều hợp lệ trong khi quan hệ nhân quả vẫn sai. Các chẩn đoán local đã ghi nhận phản ví dụ kiểu đảo thứ tự, sai quan hệ và dẫn nguồn không liên quan vượt được một số phép kiểm kỹ thuật. Nhãn “có căn cứ” do mô hình tự ghi cũng chưa phải đánh giá độc lập.

Ngược lại, một phép kiểm quá chặt có thể chặn kết luận tính toán hợp lệ chỉ vì con số kết quả không xuất hiện nguyên văn trong nguồn. Đây là dạng **over-restrictive guardrails** cần điều tra, nhưng không nên sửa bằng cách cho mọi con số mới đi qua.

| Loại thông tin | Ví dụ | Cách kiểm phù hợp |
|---|---|---|
| Ghi trực tiếp trong nguồn | Doanh thu tháng 4 là 1.500 USD | Đọc cùng hàng, nhãn cột, thời điểm và đơn vị. |
| Tính từ dữ kiện có nguồn | Tăng 300 USD | Xác minh hai toán hạng, phép trừ, hướng chênh lệch và đơn vị. |
| Suy luận về đóng góp | Giá không đổi, lượng tăng nên phần tăng doanh thu đến từ lượng | Kiểm cả giá, lượng và quan hệ tính doanh thu. Không tự thêm nguyên nhân thị trường. |
| Dữ kiện không có | Lợi nhuận tăng bao nhiêu | Nêu thiếu chi phí, giữ phần so sánh doanh thu vẫn làm được. |

Code local mới dùng phép toán trong danh sách giới hạn và toán hạng gắn nguồn, không chạy tùy ý biểu thức do mô hình sinh. Cách này có ích cho số học xác định, nhưng chưa giải quyết mọi cách viết tiền tệ, bảng phức tạp, tỷ suất hoặc suy luận nhân quả. Tôi cần đánh giá riêng từng giới hạn ấy.

## Observability cần có từ đầu

Tôi muốn phân biệt ít nhất các lớp: yêu cầu được hiểu ra sao, nguồn tìm được, nguồn thực sự gửi vào mô hình, hành động đã chọn, nhận định bị giữ hoặc loại và nội dung đã lưu, hiển thị. Nếu chỉ lưu trạng thái kết thúc, một run “completed” có thể che việc hai phần ba yêu cầu chưa được giao.

Trace cũng cần phân biệt “không tìm được”, “tìm được nhưng không đưa vào”, “đưa vào nhưng không dùng” và “đã dùng nhưng bị loại”. Với bảng, nên ghi loại phép kiểm, mã nguồn, giá trị và đơn vị ở mức vừa đủ chẩn đoán. Không ghi mặc định toàn văn PDF, thông tin tài khoản hoặc toàn bộ phản hồi mô hình vào log.

Một thay đổi local đã bổ sung dấu vết tập nguồn gửi theo bước và lý do loại nhận định. Điều đó giúp các lần sau dễ điều tra hơn, nhưng không khôi phục được đầu ra đã thiếu của các lần trước. Tôi cần giữ sự không chắc chắn này trong báo cáo.

## Khi tốc độ coding agent vượt tốc độ hiểu hệ thống

Trong quá trình phát triển, AI Coding Agent giúp tôi tạo và nối nhiều phần nhanh hơn. Tuy nhiên, tôi cũng thấy một thiếu sót trong cách làm của mình: nếu liên tục chuyển sang yêu cầu tiếp theo mà chưa đọc kỹ thay đổi, tôi có thể biết hệ thống vừa thêm tính năng gì nhưng chưa giải thích được vì sao tính năng ấy chạy đúng hoặc sai.

Technical debt khi đó không chỉ nằm ở đoạn code dài hoặc phụ thuộc chặt. Nó còn nằm ở những giả định tôi chưa kiểm, những quyết định không ghi lại và các cơ chế chỉ coding agent đang sửa mới hiểu rõ. Khi gặp lỗi, tôi dễ yêu cầu thêm một điều kiện vào prompt hoặc một nhánh trong backend mà chưa xác định lỗi nằm ở truy xuất, kiểm chứng hay trạng thái giao diện.

Khả năng tự giải thích kiến trúc là một phần công việc của tôi. Nếu không mô tả được đường đi từ nút Gửi tới nguồn, model, ledger và kết quả lưu, tôi chưa nên chấp nhận một thay đổi lớn chỉ vì bản demo trông tốt hơn.

## Cách tôi muốn cải thiện ngay

| Thói quen cần đổi | Cách làm cụ thể | Bằng chứng cần giữ |
|---|---|---|
| Giao một yêu cầu quá rộng | Chia theo hành trình có đầu vào, đầu ra và tình huống lỗi | Tiêu chí nghiệm thu trước khi sửa. |
| Đọc mỗi mô tả bàn giao | Đọc diff từ một yêu cầu thật, theo cả backend và UI | Giải thích được điểm kiểm quyền, nguồn, chi phí và lưu trạng thái. |
| Giao nhiều agent chồng phạm vi | Chốt người phụ trách giao diện, người phụ trách nghiệp vụ và người tích hợp | Phiên bản nguồn từng bên và kết quả tích hợp. |
| Thêm nhiều sửa đổi giữa hai lần thử | Giữ bản đối chứng, chốt candidate và ghi yếu tố thay đổi | Kết quả mỗi phiên bản, không lấy bản cũ lấp phần chưa thử. |
| Coi test xanh là đủ | Tự đi hết luồng, gồm tải lại và câu hỏi tiếp | Quan sát màn hình cùng dữ liệu lưu và kết quả có căn cứ. |
| Tiếp tục thử để có câu trả lời đẹp | Dừng khi đủ bằng chứng hoặc hết ngân sách đã cấp | Checkpoint trung thực, giữ cả thất bại và phần chưa biết. |

Ở một số lần bàn giao, công cụ thực thi phía frontend bị chặn quyền trong môi trường headless. Tôi cần ghi đúng đó là phần kiểm chưa chạy được, thay vì coi việc có mã thẻ tương tác là đã xong Browser E2E. Phân công nhiều coding agent chỉ có ích khi trách nhiệm tích hợp và xác nhận cuối vẫn rõ.

## Autonomy at Work là trách nhiệm của tôi

Tính tự chủ của AI Agent trong sản phẩm là một quyết định kiến trúc. Autonomy at Work của người kỹ sư là việc tự xác định vấn đề, cân nhắc phương án, kiểm chứng, nhận giới hạn và biết khi nào cần hỏi. Hai khái niệm liên quan nhưng không thay thế nhau.

Tôi có thể dùng coding agent để đề xuất và triển khai, nhưng quyết định cuối cùng về phạm vi, tiêu chí, quyền truy cập và phần bàn giao vẫn thuộc tôi. Những ngày tới, tôi muốn mỗi thay đổi quan trọng đều có một giải thích ngắn do chính mình hiểu được, một phép kiểm phù hợp và một kết luận đủ khiêm tốn với bằng chứng hiện có.

## Những nguyên tắc tôi muốn duy trì

- Bắt đầu từ hành trình người dùng và điều họ đang cố hoàn thành.
- Viết tiêu chí hoàn thành trước khi viết code hoặc giao cho coding agent.
- Kiểm riêng độ đúng câu trả lời và khả năng hoàn thành tác vụ.
- Bổ sung evaluation từ tình huống thực, giữ nguyên kết quả lịch sử.
- Cho AI quyền chọn cách làm trong phạm vi quyền và ngân sách được kiểm soát.
- Thiết kế observability ngay từ đầu để biết phần nào được giữ, loại hoặc chưa thực hiện.
- Đo điểm nghẽn trước khi tối ưu hoặc thêm công nghệ.
- Duy trì khả năng tự giải thích kiến trúc và những thay đổi mình chấp nhận.
