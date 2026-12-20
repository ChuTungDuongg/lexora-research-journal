# Tự chủ trong công việc

> Đối chiếu main 503a129 ngày 20/12/2026. Đọc [trạng thái triển khai](main-state.md) và [đánh giá kỹ thuật](engineering-main.md). Các kiến trúc mở rộng và giá trong phần này là đề xuất khi chưa có bằng chứng tương ứng.


## Đối chiếu nền tảng SongNgu Notebook tại 82cfb8f

## Chịu trách nhiệm từ yêu cầu đến bằng chứng

Một yêu cầu như “dịch lại nhưng giữ công sức hiệu đính” cần được làm rõ ở cả hai chế độ. Khi giữ sửa, có thể có mục đã đổi tọa độ. Khi ép thay, người dùng cần biết phần nào sẽ mất. Kỹ sư phải mô tả ngoại lệ và cách phục hồi trước khi quyết định phạm vi thay đổi.

**Quy trình review đề xuất cho một thay đổi rủi ro cao.**

```mermaid
flowchart LR
 A["Rủi ro"] --> B["Ca tái hiện"]
 B --> C["Đối chiếu ADR"]
 C --> D["Đo và kiểm thử"]
 D --> E{"Đạt?"}
 E -->|Có| F["Ghi bằng chứng"]
 E -->|Chưa| B
```

### PR 1 · Giảm phạm vi ảnh hưởng

Audit `f7ed171` ghi nhận rủi ro tương thích. Thay toàn bộ tầng lưu trữ cùng lúc sẽ làm khó phân biệt lỗi dữ liệu với lỗi điều phối. `91887df` tách trạng thái và workflow. `10afdab` tự động hóa kiểm tra. `60d6747` thay cấu trúc package và cập nhật đường đóng gói. Đối chiếu hai app độc lập, refresh và restore để kiểm tra ranh giới mới. Chưa giải quyết giao dịch nhiều tệp. Bài học là phân rã công việc theo bất biến phải giữ.

### PR 2 · Một lần thử lại có điều kiện

`8646aaa` chỉ sửa `installer/test_reinstall.py`. Khi mong đợi cài thành công nhưng Inno trả 7, harness đọc log để nhận diện khóa tệp. Bộ kiểm thử chờ hai giây và thử lại trong cửa sổ 60 giây. Ca yêu cầu từ chối hoặc lỗi khác không được thử lại tùy tiện. Cửa sổ này không phải timeout cứng của từng subprocess. Cần Windows để xác nhận lại. Quy tắc thử lại của bộ cài chỉ áp dụng cho tình huống khóa tệp.

### Vai trò của AI và người phê duyệt

AI hỗ trợ đọc mã, thiết kế phản ví dụ, đối chiếu log và biên soạn hồ sơ này. Với đề xuất code hoặc refactor, cần kiểm chữ ký, diff, dữ liệu biên và test âm tính. AI có thể bịa nguồn hoặc thêm lớp thừa. Người phụ trách phải tự quyết định, công bố kiểm tra còn thiếu và nêu điều kiện dừng. Lịch sử Git không cho biết tỷ lệ đóng góp của từng công cụ.

## Trách nhiệm trong kế hoạch hai tuần

Dùng [mốc và ca kiểm trong proposal](../proposal/Lexora-VSF-Engineering-Report.pdf) để quyết định mỗi ngày. Chủ động nêu giả định về bản quyền nguồn, dung lượng, số dư và chi phí trước khi chọn hạ tầng. Ngày 4 nếu chưa chứng minh được giữ nguyên tử, khóa đường provider thật và trình diễn với bộ kết nối giả. Ngày 7 nếu trích dẫn sai, ưu tiên khắc phục trước khi thêm model. Khi bàn giao ghi kết quả âm, quyết định cần duyệt và chủ sở hữu của rủi ro.

AI có thể đề nghị cách viết code, refactor, test và review. Người thực hiện cần tự đọc API chính thức, chạy lại ca thất bại và từ chối thay đổi không có nhu cầu. Không đưa bí mật, tài liệu nhạy cảm hay dữ liệu người dùng vào prompt. Bốn mẫu dưới đây để dùng sau này, không phải nhật ký lịch sử.

### Daily Engineering Log

|Ngày|Mục tiêu|Công việc|Phát hiện|Khó khăn|Quyết định|Minh chứng|Tiếp theo|
|---|---|---|---|---|---|---|---|
| | | | | | | | |

### Decision Log

|ID|Bối cảnh|Lựa chọn|Quyết định|Căn cứ|Hệ quả|Kiểm chứng|Điều kiện xem lại|
|---|---|---|---|---|---|---|---|
| | | | | | | | |

### Risk Register

Ước lượng định tính, chưa đo tần suất. Hàng cuối là mẫu trống.

|ID|Nguy cơ|Khả năng|Tác động|Giảm thiểu|Dự phòng|Trạng thái|
|---|---|---|---|---|---|---|
|R1|Lệch memory và trang|Vừa|Cao|Thử crash giữa lần ghi|Khôi phục bản sao|Mở|
|R2|Lỗi số bị che|Đã quan sát|Cao|Tách cảnh báo|Bắt buộc so gốc|Mở|
|R3|Gửi sai engine|Thấp|Cao|Test khóa và engine|Dừng cloud|Theo dõi|
|R4|Trừ trùng hoặc vượt quota|Vừa|Cao|Unique và Q03–04|Khóa route, đối soát|Web dự kiến|
|R5|Mất usage sau SSE|Vừa|Cao|UNKNOWN và Q08|Rà soát có audit|Web dự kiến|
|R6|Lộ nguồn người khác|Chưa đo|Rất cao|ACL và Q11|Thu hồi quyền, ngừng truy vấn|Web dự kiến|
|R7|Quá tải hai tuần|Cao|Cao|Mốc ngày 4, 5, 8|Giảm số model và mẫu tài liệu|Web dự kiến|
| | | | | | | |

### Definition of Done

- [ ] Nêu acceptance criteria và người duyệt.
- [ ] Review diff, hợp đồng và phương án quay lại.
- [ ] Unit test và ca lỗi đạt trong phạm vi đã thống nhất.
- [ ] Integration test và kiểm tra giao dịch có log.
- [ ] Phân tích tĩnh đúng phạm vi, giải thích ngoại lệ.
- [ ] Kiểm quyền, bí mật, nội dung log và retry có phí.
- [ ] Tài liệu, sơ đồ, ADR và traceability cùng revision.
- [ ] Kiểm tương thích dữ liệu, cài lại và khôi phục.
- [ ] Build từ môi trường sạch, chạy smoke.
- [ ] Ghi giới hạn, quyết định còn mở và người theo dõi.
