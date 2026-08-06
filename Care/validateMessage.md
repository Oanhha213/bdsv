# CARE - Validation Messages

Tài liệu này tổng hợp riêng các validation message đã được đặc tả cho Chi phí vận hành, Công việc và Tài liệu CARE. CARE-SPEC.md tiếp tục là tài liệu spec nghiệp vụ gốc.

## 1. Chi phí vận hành

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Chưa nhập số tiền | `EXPENSE_AMOUNT_REQUIRED` | `Vui lòng nhập số tiền chi phí` | Dưới field Số tiền |
| Số tiền không phải số hợp lệ | `EXPENSE_AMOUNT_INVALID` | `Số tiền chi phí không hợp lệ` | Dưới field Số tiền |
| Số tiền bằng `0` hoặc âm | `EXPENSE_AMOUNT_NOT_POSITIVE` | `Số tiền chi phí phải lớn hơn 0` | Dưới field Số tiền |
| Số tiền có phần thập phân | `EXPENSE_AMOUNT_PRECISION_INVALID` | `Số tiền chi phí phải là số nguyên` | Dưới field Số tiền |
| Chưa chọn kỳ chi phí trong trường hợp bắt buộc | `EXPENSE_PERIOD_REQUIRED` | `Vui lòng chọn kỳ áp dụng chi phí` | Dưới field Kỳ chi phí |
| Kỳ chi phí không phù hợp loại chi phí | `EXPENSE_PERIOD_INVALID` | `Kỳ áp dụng không phù hợp với loại chi phí đã chọn` | Dưới field Kỳ chi phí |
| Ngày hiệu lực nằm ngoài kỳ | `EXPENSE_EFFECTIVE_DATE_OUT_OF_PERIOD` | `Ngày hiệu lực phải nằm trong kỳ chi phí đã chọn` | Dưới field Ngày hiệu lực |
| Khoảng hiệu lực không hợp lệ | `EXPENSE_EFFECTIVE_RANGE_INVALID` | `Ngày bắt đầu hiệu lực không được sau ngày kết thúc` | Dưới nhóm ngày hiệu lực |
| Khoảng hiệu lực bị chồng lấn | `EXPENSE_EFFECTIVE_RANGE_OVERLAP` | `Khoảng hiệu lực bị trùng với một mức chi phí định kỳ đã tồn tại` | Dưới nhóm ngày hiệu lực |
| Chưa chọn nhóm thanh toán | `PAYMENT_GROUP_REQUIRED` | `Vui lòng chọn nhóm thanh toán` | Dưới field Nhóm thanh toán |
| Nhóm thanh toán nằm ngoài enum hỗ trợ | `PAYMENT_GROUP_INVALID` | `Nhóm thanh toán không hợp lệ. Vui lòng chọn Nhóm thuê hoặc Nhóm cho thuê` | Dưới field Nhóm thanh toán |
| Đánh dấu được khấu trừ thuế nhưng chưa có hóa đơn | `EXPENSE_INVOICE_REQUIRED` | `Vui lòng tải lên ít nhất một hóa đơn hợp lệ` | Khu vực Hóa đơn |
| Gỡ hóa đơn cuối cùng khi hóa đơn đang là bắt buộc | `LAST_INVOICE_CANNOT_BE_REMOVED` | `Chi phí này bắt buộc có hóa đơn. Không thể xóa hóa đơn cuối cùng` | Modal hoặc toast |
| File đã được tải lên cho cùng bản ghi | `EXPENSE_FILE_DUPLICATE` | `Tệp này đã được tải lên cho chi phí hiện tại` | Tại dòng file |
| Định dạng file không được hỗ trợ | `EXPENSE_FILE_TYPE_INVALID` | `Định dạng tệp không được hỗ trợ. Chỉ chấp nhận JPG, JPEG, PNG hoặc PDF` | Tại dòng file |
| MIME hoặc chữ ký nội dung không khớp định dạng | `EXPENSE_FILE_CONTENT_INVALID` | `Nội dung tệp không đúng với định dạng được khai báo` | Tại dòng file |
| File vượt quá 10 MB | `EXPENSE_FILE_SIZE_EXCEEDED` | `Dung lượng mỗi tệp không được vượt quá 10 MB` | Tại dòng file |
| Vượt quá 10 file | `EXPENSE_FILE_COUNT_EXCEEDED` | `Chỉ được tải lên tối đa 10 tệp cho một chi phí` | Khu vực upload |
| Tổng dung lượng file vượt quá 30 MB | `EXPENSE_TOTAL_FILE_SIZE_EXCEEDED` | `Tổng dung lượng tệp không được vượt quá 30 MB` | Khu vực upload |
| File không vượt qua kiểm tra an toàn | `EXPENSE_FILE_UNSAFE` | `Tệp không vượt qua kiểm tra an toàn và không thể sử dụng` | Tại dòng file |
| Dữ liệu đã được người khác cập nhật | `EXPENSE_VERSION_CONFLICT` | `Chi phí đã được người khác cập nhật. Vui lòng tải lại trước khi lưu` | Banner hoặc modal, kèm hành động `Tải lại dữ liệu` |
| Bản ghi đã bị xóa mềm trong lúc chỉnh sửa | `EXPENSE_ALREADY_DELETED` | `Chi phí này đã bị xóa và không thể tiếp tục chỉnh sửa` | Modal, sau đó điều hướng về danh sách |
| Lưu thất bại do lỗi không xác định | `EXPENSE_SAVE_FAILED` | `Không thể lưu chi phí. Vui lòng kiểm tra dữ liệu và thử lại` | Toast |

Quy ước hiển thị validation:

- Lỗi thuộc một field phải hiển thị ngay bên dưới field và focus vào field đầu tiên bị lỗi.
- Lỗi chứng từ phải hiển thị tại đúng dòng file; không chỉ hiển thị toast chung.
- Xung đột phiên bản phải chặn lưu, giữ dữ liệu đang nhập và cung cấp hành động `Tải lại dữ liệu`.
- Frontend phải hiển thị đúng message theo `error_code` do API trả về; API vẫn là nơi kiểm tra cuối cùng đối với enum, checksum, giới hạn file, trạng thái record và `version`.

## 2. Công việc

Thông tin tác vụ:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Chưa nhập tên tác vụ | `TASK_TITLE_REQUIRED` | `Vui lòng nhập tên tác vụ` | Dưới field Tên tác vụ |
| Tên vượt quá 100 ký tự | `TASK_TITLE_MAX_LENGTH` | `Tên tác vụ không được vượt quá 100 ký tự` | Dưới field Tên tác vụ |
| Chưa chọn loại tác vụ | `TASK_TYPE_REQUIRED` | `Vui lòng chọn loại tác vụ` | Dưới field Loại tác vụ |
| Loại tác vụ không hợp lệ | `TASK_TYPE_INVALID` | `Loại tác vụ không hợp lệ. Vui lòng chọn lại` | Dưới field Loại tác vụ |
| Chưa nhập nội dung | `TASK_DESCRIPTION_REQUIRED` | `Vui lòng nhập nội dung tác vụ` | Dưới field Nội dung |
| Nội dung vượt quá 1.000 ký tự | `TASK_DESCRIPTION_MAX_LENGTH` | `Nội dung tác vụ không được vượt quá 1.000 ký tự` | Dưới field Nội dung |
| Chưa chọn mức ưu tiên | `TASK_PRIORITY_REQUIRED` | `Vui lòng chọn mức ưu tiên` | Dưới field Mức ưu tiên |
| Mức ưu tiên không hợp lệ | `TASK_PRIORITY_INVALID` | `Mức ưu tiên không hợp lệ. Vui lòng chọn lại` | Dưới field Mức ưu tiên |

Thời gian và nhắc việc:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Chưa nhập ngày bắt đầu | `TASK_START_AT_REQUIRED` | `Vui lòng chọn ngày bắt đầu` | Dưới field Ngày bắt đầu |
| Chưa nhập ngày kết thúc | `TASK_DUE_AT_REQUIRED` | `Vui lòng chọn ngày kết thúc` | Dưới field Ngày kết thúc |
| Giá trị ngày/giờ không hợp lệ | `TASK_DATETIME_INVALID` | `Ngày hoặc thời gian đã nhập không hợp lệ` | Dưới field tương ứng |
| Ngày bắt đầu sau ngày kết thúc | `TASK_DATE_RANGE_INVALID` | `Ngày bắt đầu không được sau ngày kết thúc` | Dưới nhóm ngày |
| Thời điểm nhắc sau ngày kết thúc | `TASK_REMINDER_AFTER_DUE` | `Thời điểm nhắc phải trước hoặc bằng ngày kết thúc` | Dưới field Thời điểm nhắc |
| Thời điểm nhắc không hợp lệ | `TASK_REMINDER_INVALID` | `Thời điểm nhắc không hợp lệ. Vui lòng chọn lại` | Dưới field Thời điểm nhắc |

Phase hiện tại không cấm chọn ngày bắt đầu trong quá khứ; không áp dụng validation này khi chưa có quy tắc nghiệp vụ bổ sung.

Người thực hiện và người theo dõi:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Chưa chọn người chịu trách nhiệm | `TASK_ASSIGNEE_REQUIRED` | `Vui lòng chọn người chịu trách nhiệm` | Dưới field Người chịu trách nhiệm |
| Người chịu trách nhiệm đã ngừng hoạt động | `TASK_ASSIGNEE_INACTIVE` | `Người chịu trách nhiệm đã chọn không còn hoạt động. Vui lòng chọn người khác` | Dưới field Người chịu trách nhiệm |
| Người chịu trách nhiệm không có quyền truy cập CARE | `TASK_ASSIGNEE_OUT_OF_SCOPE` | `Người chịu trách nhiệm không có quyền truy cập CARE này` | Dưới field Người chịu trách nhiệm |
| Thông tin người chịu trách nhiệm thay đổi khi lưu | `TASK_ASSIGNEE_CHANGED` | `Thông tin người chịu trách nhiệm đã thay đổi. Vui lòng chọn lại` | Dưới field Người chịu trách nhiệm |
| Người theo dõi đã ngừng hoạt động | `TASK_WATCHER_INACTIVE` | `Một hoặc nhiều người theo dõi không còn hoạt động` | Dưới field Người theo dõi |
| Người theo dõi không có quyền xem CARE | `TASK_WATCHER_OUT_OF_SCOPE` | `Một hoặc nhiều người theo dõi không có quyền xem CARE này` | Dưới field Người theo dõi |

Trạng thái và hoàn thành:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Chuyển trạng thái không hợp lệ | `TASK_STATUS_TRANSITION_INVALID` | `Không thể chuyển tác vụ từ trạng thái {current_status} sang {target_status}` | Modal hoặc toast |
| Thiếu kết quả hoàn thành | `TASK_COMPLETION_RESULT_REQUIRED` | `Vui lòng nhập kết quả hoàn thành tác vụ` | Dưới field Kết quả |
| Thiếu bằng chứng hoàn thành theo cấu hình | `TASK_COMPLETION_EVIDENCE_REQUIRED` | `Vui lòng bổ sung bằng chứng hoàn thành tác vụ` | Khu vực Bằng chứng |
| Đóng tác vụ chưa hoàn thành | `TASK_NOT_COMPLETED` | `Chỉ có thể đóng tác vụ đã hoàn thành` | Modal hoặc toast |
| Thiếu lý do mở lại | `TASK_REOPEN_REASON_REQUIRED` | `Vui lòng nhập lý do mở lại tác vụ` | Dưới field Lý do |
| Thiếu lý do hủy | `TASK_CANCEL_REASON_REQUIRED` | `Vui lòng nhập lý do hủy tác vụ` | Dưới field Lý do |
| Sửa trực tiếp tác vụ đã đóng | `TASK_CLOSED_READ_ONLY` | `Tác vụ đã đóng và không thể chỉnh sửa trực tiếp. Vui lòng mở lại tác vụ để tiếp tục` | Modal hoặc banner |
| Sửa tác vụ đã hủy | `TASK_CANCELLED_READ_ONLY` | `Tác vụ đã hủy và không thể chỉnh sửa hoặc khôi phục` | Modal hoặc banner |
| Trạng thái thay đổi trong lúc modal mở | `TASK_STATUS_CHANGED` | `Trạng thái tác vụ đã thay đổi. Vui lòng tải lại dữ liệu` | Modal |

Bình luận và tài liệu:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Gửi bình luận rỗng | `TASK_COMMENT_REQUIRED` | `Vui lòng nhập nội dung bình luận` | Dưới ô Bình luận |
| File sai định dạng | `TASK_FILE_TYPE_INVALID` | `Định dạng tệp không được hỗ trợ. Chỉ chấp nhận JPG, JPEG, PNG hoặc PDF` | Tại dòng file |
| File vượt quá 10 MB | `TASK_FILE_SIZE_EXCEEDED` | `Dung lượng mỗi tệp không được vượt quá 10 MB` | Tại dòng file |
| Tổng dung lượng file vượt quá 30 MB | `TASK_TOTAL_FILE_SIZE_EXCEEDED` | `Tổng dung lượng tệp không được vượt quá 30 MB` | Khu vực upload |
| File bị trùng | `TASK_FILE_DUPLICATE` | `Tệp này đã được tải lên cho tác vụ hiện tại` | Tại dòng file |
| File không vượt qua kiểm tra an toàn | `TASK_FILE_UNSAFE` | `Tệp không vượt qua kiểm tra an toàn và không thể sử dụng` | Tại dòng file |

Đồng thời và lỗi lưu:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Không có dữ liệu thay đổi | `TASK_NO_CHANGES` | `Không có thay đổi để lưu` | Toast |
| Xung đột phiên bản | `TASK_VERSION_CONFLICT` | `Tác vụ đã được người khác cập nhật. Vui lòng tải lại trước khi lưu` | Banner hoặc modal, kèm hành động `Tải lại dữ liệu` |
| Tác vụ không còn tồn tại | `TASK_NOT_FOUND` | `Tác vụ không tồn tại hoặc đã bị xóa` | Modal, sau đó làm mới danh sách |
| Bản ghi nguồn không còn truy cập được | `TASK_SOURCE_UNAVAILABLE` | `Bản ghi liên quan không tồn tại hoặc bạn không còn quyền truy cập` | Banner hoặc modal |
| Lưu thất bại | `TASK_SAVE_FAILED` | `Không thể lưu tác vụ. Vui lòng kiểm tra dữ liệu và thử lại` | Toast |

Quy ước hiển thị validation:

- Lỗi thuộc một field phải hiển thị ngay bên dưới field và focus vào field đầu tiên bị lỗi.
- Lỗi file phải hiển thị tại đúng dòng file; không chỉ hiển thị toast chung.
- Lỗi trạng thái hoặc xung đột phiên bản phải giữ modal mở, giữ dữ liệu người dùng đã nhập và không cập nhật trạng thái trên UI trước khi backend xác nhận.
- Frontend phải hiển thị đúng message theo `error_code` do API trả về; API kiểm tra cuối cùng đối với quyền, data scope, trạng thái, enum, file, idempotency key và `version`.

## 3. Tài liệu CARE

Tên và thông tin tài liệu:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Chưa nhập tên/ghi chú tài liệu | `DOCUMENT_NAME_REQUIRED` | `Vui lòng nhập tên hoặc ghi chú tài liệu` | Dưới field Tên/Ghi chú |
| Chỉ nhập khoảng trắng | `DOCUMENT_NAME_REQUIRED` | `Tên hoặc ghi chú tài liệu không được để trống` | Dưới field Tên/Ghi chú |
| Tên vượt quá 255 ký tự | `DOCUMENT_NAME_MAX_LENGTH` | `Tên hoặc ghi chú tài liệu không được vượt quá 255 ký tự` | Dưới field Tên/Ghi chú |
| Không có dữ liệu thay đổi | `DOCUMENT_NO_CHANGES` | `Không có thay đổi để lưu` | Toast |

Frontend phải trim khoảng trắng đầu/cuối trước khi kiểm tra độ dài và gửi API.

File tài liệu:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Chọn nhiều file cho một dòng | `DOCUMENT_FILE_COUNT_INVALID` | `Mỗi dòng tài liệu chỉ được đính kèm một tệp` | Khu vực upload của dòng |
| Định dạng file không hỗ trợ | `DOCUMENT_FILE_TYPE_INVALID` | `Định dạng tệp không được hỗ trợ. Chỉ chấp nhận PDF, JPG, JPEG hoặc PNG` | Tại dòng file |
| File từ 2 MB trở lên | `DOCUMENT_FILE_SIZE_EXCEEDED` | `Dung lượng tệp phải nhỏ hơn 2 MB` | Tại dòng file |
| MIME type không hợp lệ | `DOCUMENT_FILE_MIME_INVALID` | `Loại nội dung của tệp không hợp lệ` | Tại dòng file |
| Chữ ký nội dung không khớp định dạng | `DOCUMENT_FILE_SIGNATURE_INVALID` | `Nội dung tệp không đúng với định dạng được khai báo` | Tại dòng file |
| File rỗng hoặc không đọc được | `DOCUMENT_FILE_INVALID` | `Tệp bị rỗng, hỏng hoặc không thể đọc. Vui lòng chọn tệp khác` | Tại dòng file |
| File không vượt qua kiểm tra an toàn | `DOCUMENT_FILE_UNSAFE` | `Tệp không vượt qua kiểm tra an toàn và không thể sử dụng` | Tại dòng file |
| Checksum trùng phiên bản hiện hành | `DOCUMENT_FILE_DUPLICATE` | `Tệp này trùng với phiên bản hiện tại của tài liệu` | Tại dòng file |
| Upload file thất bại | `DOCUMENT_UPLOAD_FAILED` | `Không thể tải tệp lên. Vui lòng thử lại` | Tại dòng file |
| Tạo phiên bản mới thất bại | `DOCUMENT_VERSION_CREATE_FAILED` | `Không thể tạo phiên bản tài liệu mới. Phiên bản hiện tại không bị thay đổi` | Tại dòng file |

Lưu dòng không bắt buộc phải có file theo spec hiện tại; không áp dụng `DOCUMENT_FILE_REQUIRED`.

Xóa tài liệu:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Tài liệu đã có file hoặc lịch sử phiên bản | `DOCUMENT_DELETE_HAS_VERSION` | `Không thể xóa tài liệu đã có tệp hoặc lịch sử phiên bản. Vui lòng tải lên phiên bản thay thế` | Modal |
| Tài liệu đã được xác minh | `DOCUMENT_DELETE_VERIFIED` | `Không thể xóa tài liệu đã được xác minh. Vui lòng tạo phiên bản thay thế hoặc chuyển trạng thái phù hợp` | Modal |
| Tài liệu đang liên kết với hợp đồng/phụ lục | `DOCUMENT_DELETE_LINKED_CONTRACT` | `Không thể xóa tài liệu đang được liên kết với hợp đồng hoặc phụ lục` | Modal |
| Tài liệu là căn cứ phê duyệt | `DOCUMENT_DELETE_APPROVAL_REFERENCE` | `Không thể xóa tài liệu đang được sử dụng làm căn cứ phê duyệt` | Modal |
| Tài liệu liên kết Actual/Adjustment | `DOCUMENT_DELETE_FINANCIAL_REFERENCE` | `Không thể xóa tài liệu đang được sử dụng làm căn cứ cho dữ liệu tài chính` | Modal |
| Tài liệu đang được tác vụ khác xử lý | `DOCUMENT_DELETE_PROCESSING` | `Tài liệu đang được xử lý. Vui lòng thử lại sau` | Modal |
| Điều kiện chặn khác | `DOCUMENT_DELETE_BLOCKED` | `Không thể xóa tài liệu này vì đã phát sinh dữ liệu liên quan` | Modal |

Hệ thống phải ưu tiên trả nguyên nhân chặn cụ thể thay vì luôn trả `DOCUMENT_DELETE_BLOCKED`. Modal có thể cung cấp hành động `Tải phiên bản thay thế` khi phù hợp.

Đồng thời, quyền và trạng thái:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Tài liệu đã thay đổi khi người dùng đang sửa | `DOCUMENT_VERSION_CONFLICT` | `Tài liệu đã được người khác cập nhật. Vui lòng tải lại trước khi lưu` | Banner hoặc modal, kèm hành động `Tải lại dữ liệu` |
| Tài liệu không còn tồn tại | `DOCUMENT_NOT_FOUND` | `Tài liệu không tồn tại hoặc đã bị xóa` | Modal, sau đó làm mới danh sách |
| Mất quyền cập nhật khi lưu | `DOCUMENT_UPDATE_FORBIDDEN` | `Bạn không còn quyền cập nhật tài liệu này` | Modal hoặc toast |
| Không có quyền tải file | `DOCUMENT_DOWNLOAD_FORBIDDEN` | `Bạn không có quyền tải xuống tài liệu này` | Toast |
| Lưu dòng thất bại | `DOCUMENT_SAVE_FAILED` | `Không thể lưu tài liệu. Vui lòng kiểm tra dữ liệu và thử lại` | Tại dòng tài liệu |

Quy ước hiển thị validation:

- Lỗi tên phải hiển thị ngay dưới field của đúng dòng.
- Lỗi file phải hiển thị tại đúng dòng file; không chỉ hiển thị toast chung.
- Lỗi chặn xóa phải nêu rõ dữ liệu hoặc liên kết đang bảo vệ tài liệu.
- Lỗi upload hoặc lưu không được xóa tên hay file người dùng đã chọn.
- Frontend phải hiển thị đúng message theo `error_code` do API trả về; API kiểm tra cuối cùng đối với MIME, chữ ký nội dung, checksum, quét an toàn, quyền, trạng thái và liên kết nghiệp vụ.
