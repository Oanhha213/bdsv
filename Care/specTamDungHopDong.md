# CARE — Đề xuất nghiệp vụ: Tạm dừng Hợp đồng (bản rút gọn, chỉ logic nghiệp vụ)

> Đây là bản trình bày lại đề xuất tại [CARE-SPEC-UPDATE-CONTRACT-PAUSE.md](CARE-SPEC-UPDATE-CONTRACT-PAUSE.md) theo hướng **chỉ nêu logic nghiệp vụ**, bỏ toàn bộ chi tiết kỹ thuật (tên field, tên enum, mã lỗi, mô hình dữ liệu, transaction/idempotency...). Dùng để trao đổi với người ra quyết định nghiệp vụ. Khi đã thống nhất, các quyết định này sẽ được chuyển thành đặc tả kỹ thuật đầy đủ trong file gốc.

## 1. Mục đích

Cho phép tạm dừng một hợp đồng thuê đang hoạt động khi xảy ra lý do bất khả kháng (thiên tai, quyết định của cơ quan nhà nước, sự cố hư hỏng tài sản cần khắc phục, tranh chấp pháp lý...), để trong thời gian đó **khách thuê không phải trả tiền thuê nhà**, nhưng hợp đồng vẫn được giữ và có thể tiếp tục hoạt động bình thường sau khi hết lý do tạm dừng.

## 2. Khi nào được tạm dừng

- Chỉ áp dụng cho hợp đồng đang hoạt động (đã bắt đầu tính tiền, chưa hết hạn, chưa chấm dứt).
- Hợp đồng chưa từng bắt đầu hoặc đã kết thúc (hết hạn, đã chấm dứt, đã bị thay thế, đã hủy) thì không tạm dừng được — vì không có nghĩa vụ đang chạy để tạm dừng.
- Một hợp đồng chỉ được tạm dừng một lần tại một thời điểm; muốn tạm dừng đợt mới phải kết thúc đợt tạm dừng đang có trước.
- Việc tạm dừng do người phụ trách hợp đồng thực hiện trực tiếp, áp dụng ngay, không cần ai khác duyệt.

## 3. Thông tin cần nhập khi tạm dừng

- **Ngày bắt đầu tạm dừng.** Có thể là hôm nay, một ngày trong quá khứ (áp dụng cho tình huống phát hiện muộn) hoặc một ngày trong tương lai gần.
- **Ngày dự kiến kết thúc tạm dừng.** Đây là mốc để nhắc việc và theo dõi, không bắt buộc hệ thống phải tự động kết thúc đúng ngày này — ngày kết thúc thực tế có thể khác.
- **Lý do tạm dừng.** Chọn từ một số lý do phổ biến (thiên tai, yêu cầu/quyết định của cơ quan nhà nước, tài sản hư hỏng cần sửa chữa, tranh chấp/vướng pháp lý, lý do khác) và bắt buộc ghi chú rõ hơn.
- Có thể đính kèm giấy tờ/chứng từ chứng minh lý do nếu có.

## 4. Trong thời gian tạm dừng, tiền được tính như thế nào

- **Tiền thuê nhà (rent) được miễn hoàn toàn** trong đúng khoảng thời gian tạm dừng. Nếu khoảng tạm dừng chỉ trùng một phần của kỳ thu tiền, chỉ phần ngày trùng với thời gian tạm dừng được miễn; phần ngày còn lại của kỳ đó vẫn tính tiền thuê bình thường.
- **Các loại phí khác vẫn tính và thu bình thường theo lịch đã thỏa thuận** — ví dụ điện, nước, phí dịch vụ, phí quản lý, phí gửi xe... kể cả các phí tính theo mức tiêu thụ thực tế. Đề xuất này không thay đổi cách tính các phí đó; khách thuê vẫn phải thanh toán các khoản này trong thời gian tạm dừng như bình thường.
- Các khoản thuế hoặc khoản thu hộ khác cũng không bị ảnh hưởng bởi việc tạm dừng.

## 5. Trường hợp đã lỡ thu tiền thuê cho giai đoạn được tạm dừng

Vì ngày bắt đầu tạm dừng được phép chọn cả trong quá khứ, có thể xảy ra tình huống: tiền thuê của những ngày lẽ ra được miễn đã được tính vào hóa đơn hoặc đã được khách thanh toán trước đó. Khi đó:

- Hệ thống sẽ tự động ghi nhận một khoản giảm trừ tương ứng với đúng số tiền thuê của những ngày được miễn, để nghĩa vụ phải thu của khách được cập nhật đúng.
- Số liệu gốc (hóa đơn/kỳ thu cũ, các khoản đã thu trước đó) được **giữ nguyên, không bị sửa hoặc xóa** — chỉ có thêm một khoản điều chỉnh giảm để phản ánh đúng số tiền thuê thực tế phải trả.
- Nếu khách đã trả tiền nhiều hơn số tiền thuê thực tế phải trả sau khi được miễn (tức là đã trả dư), hệ thống **không tự động hoàn tiền lại cho khách**. Phần chênh lệch này cần được xử lý bằng cách trừ vào kỳ thu tiền sắp tới, hoặc xử lý hoàn tiền theo quy trình kế toán riêng ngoài phạm vi tính năng này.
- Trước khi xác nhận tạm dừng có ảnh hưởng đến các kỳ đã thu tiền/đã chốt sổ, hệ thống sẽ cảnh báo rõ cho người thực hiện biết để cân nhắc và xử lý phần chênh lệch nói trên.

## 6. Kết thúc tạm dừng

- Việc kết thúc tạm dừng (đưa hợp đồng trở lại hoạt động bình thường) là một thao tác **chủ động, thủ công** — người phụ trách phải bấm xác nhận, hệ thống không tự động kết thúc đúng vào "ngày dự kiến kết thúc" đã nhập ban đầu.
- Khi kết thúc, người dùng nhập lại ngày tạm dừng thực tế đã kết thúc (có thể khác ngày dự kiến ban đầu).
- Sau khi kết thúc tạm dừng, hợp đồng quay lại trạng thái hoạt động bình thường và tiếp tục tính tiền thuê từ đúng ngày kết thúc tạm dừng.
- Nếu đến gần ngày dự kiến kết thúc mà chưa có ai xác nhận kết thúc tạm dừng, hệ thống nên nhắc việc cho người phụ trách để tránh hợp đồng bị "treo" tạm dừng quá lâu ngoài ý muốn.
- Nếu trong lúc đang tạm dừng mà cần chấm dứt hẳn hợp đồng (ví dụ bất khả kháng dẫn tới không thể tiếp tục cho thuê), vẫn có thể chấm dứt trực tiếp từ trạng thái tạm dừng mà không cần phải khôi phục hoạt động trước.

## 7. Tác động đến thời hạn hợp đồng

- Việc tạm dừng **không tự động kéo dài** ngày kết thúc hợp đồng. Ví dụ hợp đồng hết hạn 31/12, tạm dừng 15 ngày thì hợp đồng vẫn hết hạn đúng 31/12 — thời gian thuê thực tế bị rút ngắn tương ứng số ngày tạm dừng.
- Nếu muốn bù lại đúng số ngày đã tạm dừng vào thời hạn hợp đồng, cần thực hiện riêng bằng cách điều chỉnh thời hạn hợp đồng (phụ lục gia hạn) như một thao tác độc lập, không tự động đi kèm việc tạm dừng.

## 8. Tác động đến các nghiệp vụ liên quan khác

- **Gia hạn hợp đồng:** trong thời gian đang tạm dừng, chưa thể thao tác gia hạn hợp đồng — phải kết thúc tạm dừng (hoặc chấm dứt hẳn) trước.
- **Trạng thái vận hành tài sản (đang cho thuê / đang trống / đang tạm dừng khai thác):** việc tạm dừng hợp đồng **không tự động** làm thay đổi trạng thái vận hành thực tế của tài sản. Nếu tài sản trên thực tế cũng ngừng khai thác theo, người phụ trách cần cập nhật thêm thông tin đó một cách riêng biệt — hai việc này độc lập với nhau, giống như nguyên tắc hiện có giữa trạng thái tài sản và trạng thái CARE.
- **Báo cáo, thống kê doanh thu:** hợp đồng đang tạm dừng không được tính vào doanh thu tiền thuê đang hoạt động trong đúng khoảng thời gian tạm dừng, nhưng vẫn được hiển thị như một trạng thái riêng trong danh sách/báo cáo để không bị "biến mất" khỏi tầm theo dõi. Nên có thêm chỉ số riêng để phát hiện các hợp đồng đang tạm dừng quá lâu so với ngày dự kiến kết thúc.

## 9. Ghi nhận lịch sử

- Mỗi lần tạm dừng và mỗi lần kết thúc tạm dừng đều được ghi lại đầy đủ: ai thực hiện, thời điểm thực hiện, khoảng thời gian tạm dừng, lý do, và các khoản tiền đã được điều chỉnh do việc tạm dừng — để tra cứu và giải trình về sau khi cần.

---

## 10. Các điểm cần người ra quyết định xác nhận

- Danh sách lý do tạm dừng đề xuất ở mục `3` đã đủ chưa, hay cần thêm/bớt?
- Có cần giới hạn số lần tạm dừng hoặc tổng số ngày tạm dừng tối đa trên một hợp đồng để tránh bị lạm dụng không?
- Việc "không tự động hoàn tiền khi khách đã trả dư" (mục `5`) có phù hợp với quy trình kế toán thực tế hiện nay không, hay cần một cơ chế hoàn tiền/khấu trừ tự động hơn?
