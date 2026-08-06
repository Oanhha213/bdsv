# CARE - Functional and Data Specification

## 1. Phạm vi module

CARE là module độc lập phục vụ quản lý tài sản cho thuê, hợp đồng thuê, kế toán và vận hành sau khi giao dịch được chốt. CARE không thuộc chức năng của Sale và không cho phép đối tác thứ ba truy cập trực tiếp dữ liệu CRM.

Module CARE bao gồm:

- Quản lý hồ sơ vận hành của tài sản cho thuê.
- Quản lý hợp đồng thuê và file hợp đồng.
- Quản lý lịch giá và kỳ thanh toán.
- Quản lý dòng tiền dự kiến, dòng tiền thực tế và công nợ.
- Ghi nhận chi phí vận hành tổng hợp theo từng CARE.
- Theo dõi hiệu quả tài sản.
- Lưu trữ và tra cứu thông tin đối tác liên quan đến hợp đồng.
- Báo cáo kế toán và báo cáo vận hành cho thuê.

### 1.1. Phạm vi phase hiện tại

Phase hiện tại triển khai mức tối thiểu cho chi phí vận hành: mỗi CARE có một tab để người dùng tự nhập sáu khoản chi phí tổng hợp, dùng cùng dòng tiền để tính doanh thu thuần của tài sản thuê. Các nghiệp vụ chi tiết về điện, nước, Internet, gửi xe, nhà cung cấp, kỳ chi phí, hóa đơn chi phí, phân bổ bên chịu chi phí và Actual/Expected Expense vẫn được quản lý riêng tại [CARE-SPEC-BACKLOG.md](CARE-SPEC-BACKLOG.md#2-quản-lý-chi-phí-vận-hành).

Module Thuế tại Hub Khách hàng cũng thuộc backlog phase sau. Phase hiện tại không xây dựng giao diện, tính toán, cảnh báo, task, hồ sơ kê khai/nộp hoặc đồng bộ tự động liên quan đến thuế.

Trong phase hiện tại:


- Không sinh kỳ chi phí định kỳ và không theo dõi trạng thái đã đóng/chưa đóng/quá hạn.
- Không yêu cầu cấu hình nhà cung cấp, mã khách hàng dịch vụ hoặc người chịu chi phí.
- Chỉ dùng sáu khoản chi phí tổng hợp để tính doanh thu thuần của tài sản; chưa tính ROI, công nợ chi phí hoặc phân chia lợi nhuận.
- Không tính tỷ lệ, số tiền phân chia, lợi nhuận, công nợ hoặc kỳ đối soát tài chính với đối tác; thông tin đối tác chỉ phục vụ lưu trữ và tra cứu.
- Không dùng dữ liệu chi phí vận hành làm điều kiện tạo, kiểm tra hoặc kích hoạt hợp đồng; các trường được phép để trống và được quy đổi thành `0` khi tính.
- Phí dịch vụ hoặc khoản thu khác được ghi rõ trong hợp đồng vẫn có thể được quản lý như một khoản phải thu; không đồng nghĩa với việc triển khai module chi phí vận hành.

Khi có mâu thuẫn giữa nội dung chi phí hoặc thuế ở các phần dưới và mục này, phạm vi phase hiện tại tại mục 1.1 được ưu tiên áp dụng.

## 2. Nguyên tắc tổ chức dữ liệu

### 2.1. Dữ liệu gốc

- `List hàng hóa` là nguồn dữ liệu gốc của tài sản.
- `List khách hàng` là nguồn dữ liệu gốc của chủ nhà và các bên liên quan.
- Một tài sản chỉ có một mã duy nhất trong hệ thống.
- Một khách hàng chỉ có một hồ sơ dùng chung; vai trò có thể gồm chủ nhà, người thuê, người mua hoặc bên liên quan.
- CARE không tạo bản sao riêng của tài sản hoặc chủ nhà.

### 2.2. CARE record

- Mỗi tài sản có tối đa một CARE record xuyên suốt vòng đời cho thuê.
- CARE record được tạo ngay khi người dùng chủ động đưa tài sản vào quản lý vận hành cho thuê hoặc khi hợp đồng thuê đầu tiên được tạo cho tài sản, kể cả khi hợp đồng còn ở trạng thái Nháp; không cần chờ hợp đồng chuyển sang hiệu lực.
- Các hợp đồng thuê là dữ liệu con của CARE record.
- Một CARE record có thể có nhiều hợp đồng thuê cùng hiệu lực tại một thời điểm.
- CARE chỉ ghi nhận và tổng hợp số hợp đồng đã liên kết với tài sản; không quản lý số phòng, sức chứa hoặc công suất cho thuê của tài sản.
- Không đặt giới hạn số hợp đồng trên một tài sản và không chặn tạo/kích hoạt hợp đồng do số hợp đồng vượt số phòng, số tầng, số khu vực hoặc do thời hạn các hợp đồng trùng nhau.
- Khi hợp đồng cũ kết thúc và có hợp đồng mới, hệ thống tiếp tục sử dụng CARE record hiện tại để giữ toàn bộ lịch sử.

CARE record có thể được tạo từ các nguồn sau:

- Từ Hub Hàng hóa của tài sản.
- Tạo trực tiếp tại module CARE.
- Từ Lead.
- Từ Deal.
- Được hệ thống tự động tạo khi hợp đồng thuê đầu tiên được tạo cho tài sản.

Quy tắc nguồn tạo CARE:

- Mọi CARE record bắt buộc liên kết với đúng một `product_id`, không phụ thuộc nguồn tạo.
- Khi tạo từ Hub Hàng hóa, hệ thống tự động sử dụng `product_id` của tài sản hiện tại.
- Khi tạo trực tiếp, người dùng bắt buộc chọn tài sản từ List hàng hóa.
- Khi tạo từ Lead hoặc Deal, Lead/Deal phải liên kết với một `product_id` hợp lệ. Nếu chưa có tài sản master, người dùng phải tạo hoặc liên kết tài sản trước khi tạo CARE.
- Hệ thống phải tra cứu CARE theo `product_id` trước khi tạo. Nếu tài sản đã có CARE record, không tạo thêm record mà mở hoặc liên kết tới CARE hiện có.
- CARE tạo từ Lead phải lưu `care_source_type = lead` và `source_lead_id`; CARE tạo từ Deal phải lưu `care_source_type = deal` và `source_deal_id`.
- CARE tạo từ Hub Hàng hóa lưu `care_source_type = product`; CARE tạo trực tiếp lưu `care_source_type = direct`; CARE do luồng tạo hợp đồng tự động sinh lưu `care_source_type = contract` và tham chiếu hợp đồng cùng Lead/Deal nguồn nếu có.
- Dữ liệu kế thừa từ Lead/Deal chỉ là dữ liệu khởi tạo. Hệ thống không được ghi đè master data; người có `care_contract.update` phải kiểm tra và hoàn thiện dữ liệu trước khi kích hoạt hợp đồng.
- Việc tạo CARE và liên kết nguồn phải được ghi audit gồm nguồn tạo, bản ghi nguồn, người thực hiện và thời điểm.

Quan hệ tổng quát:

```text
Chủ nhà -> Tài sản -> CARE record
                       |- Hợp đồng thuê
                       |- Lịch giá
                       |- Occupancy timeline
                       |- Expected cashflow
                       |- Actual cashflow
                       |- Công nợ
                       |- Chi phí vận hành
                       |- Phân chia lợi nhuận
                       |- Timeline và tác vụ
```

Quy ước tên màn hình:

- `Danh sách CARE`: màn hiển thị nhiều CARE record để tìm kiếm, theo dõi và truy cập từng hồ sơ.
- `Hub CARE`: màn chi tiết của một CARE record cụ thể, tương tự Hub Hàng hóa hoặc Hub Khách hàng.
- Không sử dụng tên `Hub CARE` để chỉ màn Danh sách CARE.

#### 2.2.1. Section CARE tại Hub Hàng hóa

Màn chi tiết của một hàng hóa/tài sản, còn gọi là `Hub Hàng hóa`, không có tab CARE riêng. Màn này chỉ cần một section/thẻ tóm tắt CARE để thể hiện quan hệ giữa tài sản gốc và hồ sơ vận hành cho thuê.

Nguyên tắc hiển thị:

- Section CARE không sao chép hoặc hiển thị chi tiết nghiệp vụ của hồ sơ CARE; ngoại lệ duy nhất là trạng thái CARE tối thiểu cần thiết để phát hiện và giải thích cảnh báo sai lệch trạng thái.
- Hợp đồng hiện tại, lịch sử hợp đồng, giá thuê, kỳ thu tiếp theo, công nợ, chủ nhà, người thuê, nhân viên CARE phụ trách và cảnh báo rủi ro chỉ được hiển thị và quản lý trong hồ sơ CARE của tài sản.
- Section CARE tại Hub Hàng hóa đóng vai trò điểm truy cập vào hồ sơ CARE và hiển thị cảnh báo nhất quán dữ liệu theo mục 2.2.1.1; không trở thành màn xử lý nghiệp vụ CARE.

Quy tắc hiển thị theo quyền `care.view`:

- Có `care.view` và tài sản nằm trong data scope: hiển thị Section CARE theo các quy tắc bên dưới.
- Không có `care.view`: ẩn toàn bộ Section CARE tại Hub Hàng hóa, bao gồm trạng thái có/chưa có CARE, mã CARE, cảnh báo sai lệch, badge, nút `Mở hồ sơ CARE` và nút `Tạo CARE`.
- Có `care.view` nhưng tài sản nằm ngoài data scope CARE: ẩn toàn bộ Section CARE; không hiển thị placeholder hoặc thông báo làm lộ việc tài sản có CARE record.
- Việc ẩn Section CARE không ảnh hưởng các section master data khác của Hub Hàng hóa mà người dùng có quyền xem.
- Có `care.view` nhưng không có `care.create`: vẫn hiển thị trạng thái có/chưa có CARE; nếu chưa có CARE thì không hiển thị hành động `Tạo CARE`.
- Có `care.view` và `care.create`: hiển thị `Tạo CARE` khi tài sản chưa có record và thỏa mãn data scope/quy tắc tạo.
- Có `care.view` nhưng không có `care.update`: được xem cảnh báo nhưng không hiển thị hành động `Cập nhật trạng thái vận hành CARE`; hành động cập nhật trạng thái Hàng hóa vẫn phụ thuộc quyền sửa Hàng hóa riêng.
- API dùng để tải Section CARE phải kiểm tra `care.view` và data scope trước khi trả dữ liệu; frontend không được tải trước dữ liệu rồi chỉ ẩn bằng CSS.

Nếu tài sản đã có CARE record, section CARE phải:

- Cho biết tài sản đã có hồ sơ CARE.
- Hiển thị mã CARE record hoặc định danh đủ để người dùng nhận biết hồ sơ.
- Có hành động `Mở hồ sơ CARE` để chuyển đến CARE record của chính tài sản đó.
- Không cung cấp chức năng tạo thêm CARE record vì mỗi tài sản có tối đa một CARE record.

Nếu tài sản chưa có CARE record, section CARE phải:

- Cho biết tài sản chưa có hồ sơ CARE.
- Có hành động `Tạo CARE` từ chính Hub Hàng hóa.
- Khi tạo, hệ thống tự động gắn `product_id` của hàng hóa hiện tại; người dùng không phải chọn lại tài sản.
- Sau khi tạo thành công, section chuyển sang trạng thái đã có CARE và cung cấp hành động `Mở hồ sơ CARE`.

Ngoài Hub Hàng hóa, người có `care.create` có thể tạo CARE trực tiếp tại module CARE hoặc từ Lead/Deal. Tất cả các luồng phải áp dụng cùng quy tắc duy nhất theo `product_id` và mở CARE hiện có nếu tài sản đã có hồ sơ.

Trạng thái hàng hóa:

- Trạng thái `Đang thuê`, `Trống`, `Tạm dừng` hoặc các trạng thái tương đương trên hồ sơ Hàng hóa được người dùng thiết lập thủ công.
- Trạng thái Hàng hóa không được tự động suy ra từ hợp đồng, CARE record, Rent Schedule hoặc Occupancy Timeline.
- Việc tạo, kích hoạt, hết hạn, hủy hoặc chấm dứt hợp đồng không tự động thay đổi trạng thái Hàng hóa.
- Việc tạo, kích hoạt, tạm dừng hoặc đóng CARE record không tự động thay đổi trạng thái Hàng hóa.
- Nếu trạng thái Hàng hóa khác với trạng thái vận hành ghi nhận trong CARE, hệ thống vẫn giữ hai giá trị độc lập; bắt buộc hiển thị cảnh báo dữ liệu tại Hub Hàng hóa nhưng không tự động đồng bộ hoặc ghi đè.

Giải thích Timeline CARE:

- `Timeline CARE`, còn gọi là `Occupancy Timeline` hoặc `Timeline vận hành`, là lịch sử trạng thái khai thác thực tế của toàn bộ tài sản trong CARE theo từng khoảng thời gian.
- Timeline gồm ba trạng thái tối thiểu: `Occupied` - đang vận hành cho thuê, `Vacancy` - đang trống và `Pause` - tạm dừng khai thác.
- Mỗi giai đoạn lưu trạng thái, ngày bắt đầu, ngày kết thúc, căn cứ, ghi chú và người cập nhật. Các giai đoạn của cùng một CARE không được chồng lấn.
- Timeline không phải lịch hợp đồng, lịch giá hoặc trạng thái Hàng hóa. Một tài sản có thể có nhiều hợp đồng cùng hiệu lực nhưng tại một thời điểm chỉ có một trạng thái vận hành tổng thể trong Timeline CARE.
- Trạng thái hiện tại của CARE là trạng thái thuộc giai đoạn Timeline có hiệu lực tại ngày xem. Khi cập nhật trạng thái, hệ thống đóng giai đoạn hiện tại và tạo giai đoạn mới để giữ lịch sử, không sửa đè dữ liệu cũ.

##### 2.2.1.1. Cảnh báo sai lệch trạng thái CARE tại Hub Hàng hóa

Hub Hàng hóa phải kiểm tra trạng thái Hàng hóa với trạng thái hiện tại từ Occupancy Timeline của CARE và hiển thị cảnh báo trong Section CARE. Đây là cảnh báo nhất quán dữ liệu giữa hai module, không phải cảnh báo rủi ro nghiệp vụ chi tiết của CARE.

Điều kiện cảnh báo tối thiểu:

| Trạng thái Hàng hóa | Trạng thái CARE/Occupancy | Cảnh báo | Mức độ |
|---|---|---|---|
| `Trống` | `Occupied` | Hàng hóa đang được đánh dấu Trống nhưng CARE ghi nhận đang có hoạt động cho thuê | Cao |
| `Đang thuê` | `Vacancy` | Hàng hóa đang được đánh dấu Đang thuê nhưng CARE ghi nhận đang trống | Cao |
| `Tạm dừng` | `Occupied` | Hàng hóa đang Tạm dừng nhưng CARE ghi nhận đang có hoạt động cho thuê | Cao |
| `Đang thuê` | `Pause` | Hàng hóa đang Đang thuê nhưng CARE đang tạm dừng khai thác | Trung bình |
| Có trạng thái `Đang thuê` | Chưa có CARE record | Hàng hóa đang Đang thuê nhưng chưa có hồ sơ CARE | Cao |
| Có CARE record | Không có trạng thái Occupancy hiện tại | CARE chưa có trạng thái vận hành có hiệu lực tại ngày hiện tại | Trung bình |

Danh sách trạng thái tương đương phải được cấu hình mapping; không hard-code duy nhất nhãn hiển thị tiếng Việt.

Cách hiển thị:

- Hiển thị icon cảnh báo và banner nổi bật trong Section CARE của Hub Hàng hóa.
- Banner phải nêu rõ trạng thái Hàng hóa, trạng thái CARE, thời điểm bắt đầu trạng thái CARE và thời điểm kiểm tra gần nhất.
- Nếu có nhiều sai lệch, hiển thị số lượng và cho phép mở danh sách chi tiết.
- Cảnh báo trên Hub Hàng hóa hiển thị theo quyền xem của Hub đó; dữ liệu CARE chi tiết yêu cầu `care.view`, còn hành động tạo/cập nhật CARE yêu cầu `care.create`/`care.update` tương ứng.
- Cảnh báo không được tính chung với cảnh báo rủi ro tài chính/vận hành trong Hub CARE, nhưng phải có liên kết mở đúng CARE record nguồn.

Hành động trên cảnh báo:

- `Mở hồ sơ CARE`: mở Hub CARE của tài sản.
- `Cập nhật trạng thái Hàng hóa`: chỉ hiển thị với người có quyền sửa Hàng hóa; mở màn Sửa Hàng hóa của tài sản hiện tại và đưa người dùng đến đúng trường trạng thái. Người dùng tự chọn và lưu trạng thái trên màn Hàng hóa; CARE không tự điền hoặc tự lưu giá trị.
- `Cập nhật trạng thái vận hành CARE`: chỉ hiển thị với người có `care.update`; mở màn Sửa CARE tại Section `Trạng thái vận hành` để người dùng tạo giai đoạn Timeline CARE mới theo mục 2.2.2.2.6.


Quy tắc xử lý:

- Hệ thống không tự động thay đổi trạng thái Hàng hóa hoặc Occupancy Timeline từ hành động cảnh báo.
- Cảnh báo tự đóng khi hai trạng thái trở nên nhất quán hoặc điều kiện thiếu dữ liệu đã được xử lý.
- Không có hành động bỏ qua cảnh báo sai lệch. Cảnh báo tiếp tục hiển thị cho đến khi trạng thái Hàng hóa và trạng thái vận hành CARE nhất quán hoặc dữ liệu còn thiếu đã được bổ sung.
- Khi ngoại lệ hết hiệu lực mà sai lệch vẫn tồn tại, hệ thống tự mở lại cảnh báo.
- Mọi thao tác cập nhật trạng thái và việc hệ thống mở hoặc đóng cảnh báo phải lưu người thực hiện nếu có, thời điểm, trạng thái trước/sau và nguồn thay đổi trong audit.

#### 2.2.2. Màn Danh sách CARE

Màn Danh sách CARE là điểm truy cập tập trung đến toàn bộ hồ sơ CARE. Mỗi dòng tương ứng với một CARE record và không đại diện cho một hợp đồng riêng lẻ. Màn này không phải Hub CARE; Hub CARE là màn chi tiết của một record cụ thể.

Các cột hiển thị:

| Cột | Nội dung và quy tắc |
|---|---|
| `Mã CARE` | Hiển thị mã định danh của CARE record. Nếu CARE có kỳ thanh toán chưa trọn chu kỳ đang chờ xác nhận total, hiển thị badge số lượng record cần xử lý cạnh tên/mã CARE theo quy tắc phân quyền bên dưới. |
| `Hàng hóa` | Chỉ hiển thị mã hàng hóa `product_code`, không hiển thị `product_id`. `product_code` là hyperlink; khi nhấp phải mở Hub Hàng hóa tương ứng trong tab mới và giữ nguyên màn danh sách CARE hiện tại. |
| `Trạng thái CARE` | Hiển thị trạng thái của CARE record hoặc trạng thái vận hành trong CARE. Không sử dụng trạng thái Hàng hóa làm trạng thái CARE vì hai dữ liệu này độc lập. |
| `Chủ nhà` | Hiển thị tên chủ nhà đang có hiệu lực theo lịch sử sở hữu. Tên chủ nhà là hyperlink; khi nhấp phải mở Hub Khách hàng tương ứng trong tab mới. |
| `Người thuê / Hợp đồng` | Hiển thị người thuê và hợp đồng đang hiệu lực. Nếu có nhiều hợp đồng đồng thời, hiển thị số lượng và cho phép xem chi tiết trong Hub CARE. |
| `Kỳ thu tiếp theo` | Hiển thị ngày đến hạn và số tiền Expected gần nhất chưa hoàn tất. |
| `Công nợ` | Hiển thị tổng số tiền còn phải thu của CARE record; khoản quá hạn phải được thể hiện rõ. |
| `Hợp đồng sắp hết hạn` | Hiển thị ngày hết hạn gần nhất hoặc số ngày còn lại của hợp đồng đang hiệu lực. Cột này có thể được cấu hình ẩn/hiện. |
| `Cảnh báo` | Hiển thị số cảnh báo chưa xử lý của CARE record. |
| `Phụ trách CARE` | Hiển thị nhân viên Finance/Rental đang phụ trách hồ sơ. |
| `Cập nhật gần nhất` | Hiển thị thời điểm CARE record được cập nhật gần nhất. Cột này có thể được cấu hình ẩn/hiện. |
| `Thao tác` | `Hub` dùng `care.view`, `Sửa` dùng `care.update`, `Xóa` dùng `care.delete`. |

Quy tắc hyperlink:

- `product_code` phải liên kết bằng `product_id` đến đúng Hub Hàng hóa.
- Tên chủ nhà phải liên kết bằng `owner_id` đang có hiệu lực đến đúng Hub Khách hàng.
- Các hyperlink phải mở trong tab mới.
- Nhấp hyperlink không được đồng thời kích hoạt hành động của dòng hoặc mở Hub CARE.
- Nếu dữ liệu liên kết không tồn tại, hiển thị `—`.
- Nếu người dùng không có quyền xem Hub liên quan, giá trị được hiển thị dạng văn bản thường và không cung cấp hyperlink.

Quy tắc badge kỳ chờ nhập total:

- Badge hiển thị dạng số đếm nổi cạnh tên/mã CARE và thể hiện số `expected_period` có trạng thái `total_input_required` thuộc CARE đó.
- Badge hiển thị cho người có `care.view` khi CARE và các record chờ xử lý nằm trong data scope.
- Số badge chỉ đếm record trong data scope của người xem; vai trò Admin hoặc `internal_manager_id` không tự mở rộng quyền hay phạm vi.
- Người không có `care.view` hoặc record nằm ngoài data scope không thấy badge và không được suy ra số lượng record chờ xử lý.
- Nhấp badge mở danh sách đã lọc các record `Cần nhập total`, gồm hợp đồng, người thuê, loại kỳ, khoảng kỳ chuẩn, khoảng tính tiền thực tế, total gợi ý nếu có, hạn xử lý và người phụ trách chính.
- Khi record được xác nhận total, hủy hợp lệ hoặc chuyển sang Adjustment, badge phải được tính lại ngay.

Các thao tác trên từng dòng:

- `Hub`: mở Hub của CARE record tương ứng trong tab mới.
- `Sửa`: mở màn Edit CARE của CARE record tương ứng trong tab mới.
- `Xóa`: mở modal xác nhận; không thực hiện xóa ngay khi người dùng nhấp nút.
- Nút thao tác chỉ hiển thị hoặc được kích hoạt khi người dùng có đúng quyền CRUD nêu trên và record nằm trong data scope.
- Nếu hồ sơ bị khóa hoặc người dùng chỉ có quyền xem, hành động `Sửa` phải bị ẩn hoặc vô hiệu hóa.

Modal xác nhận xóa phải:

- Hiển thị mã CARE và `product_code` của hàng hóa liên quan.
- Nêu rõ ảnh hưởng của thao tác xóa và cảnh báo nếu hành động không thể hoàn tác.
- Có hai hành động `Hủy` và `Xác nhận xóa`.
- Không đóng modal hoặc xóa dữ liệu khi người dùng chọn `Hủy`.
- Khóa nút xác nhận trong thời gian đang xử lý để tránh gửi yêu cầu nhiều lần.
- Sau khi xóa thành công, đóng modal, thông báo kết quả và cập nhật lại danh sách CARE.
- Nếu xóa thất bại, giữ modal hoặc hiển thị lỗi rõ ràng để người dùng xử lý.

Quy tắc xóa CARE:

- Chỉ người có `care.delete` và record nằm trong data scope mới được thực hiện hành động này.
- Tại thời điểm xóa, CARE record không được còn liên kết với bất kỳ hợp đồng nào, bao gồm cả hợp đồng Nháp, và không được có Rent Schedule, Expected/Actual Cashflow, công nợ, lịch sử vận hành, lịch sử sở hữu, tài liệu hoặc audit nghiệp vụ cần bảo toàn.
- Hợp đồng Nháp được tính là hợp đồng đã phát sinh trong thời gian còn tồn tại và ngăn việc xóa cứng CARE record.
- Xóa hoặc hủy bản Nháp cuối cùng không tự động xóa CARE. Sau đó, người có `care.delete` có thể yêu cầu xóa cứng CARE nếu record đáp ứng toàn bộ điều kiện xóa tại thời điểm kiểm tra.
- CARE record đã phát sinh dữ liệu nghiệp vụ không được xóa cứng. Người dùng phải chuyển hồ sơ sang trạng thái ngừng hoạt động hoặc thực hiện quy trình đóng phù hợp để bảo toàn lịch sử.
- Việc xóa thành công phải được ghi audit với người thực hiện, thời điểm và lý do nếu hệ thống yêu cầu nhập lý do.

#### 2.2.2.1. Màn Tạo CARE

Màn Tạo CARE dùng để đưa một tài sản đã tồn tại trong List Hàng hóa vào quản lý vận hành cho thuê. Màn hình có ba biến thể theo điểm bắt đầu: tạo trực tiếp từ module CARE, tạo từ Hub Hàng hóa và tạo từ Lead/Deal. Cả ba biến thể sử dụng cùng một API và cùng quy tắc duy nhất CARE theo `product_id`, nhưng khác nhau ở dữ liệu ngữ cảnh được điền sẵn.

##### 2.2.2.1.1. Điều kiện mở màn

- Người dùng phải có `care.create` và quyền xem dữ liệu nguồn liên quan.
- Tài sản, Lead hoặc Deal phải thuộc data scope của người dùng.
- Trước khi mở màn và trước khi tạo, hệ thống phải tra cứu CARE theo `product_id` nếu đã xác định được tài sản.
- Nếu tài sản đã có CARE, không mở hoặc không tiếp tục màn tạo; hiển thị thông báo `Tài sản đã có hồ sơ CARE` và hành động `Mở Hub CARE`.
- Nếu người dùng mất quyền hoặc dữ liệu nguồn thay đổi trong thời gian đang nhập, API tạo phải kiểm tra lại và từ chối an toàn.

##### 2.2.2.1.2. Bố cục và trường dùng chung

Phần đầu màn hình hiển thị:

- Breadcrumb theo nguồn: `CARE / Tạo CARE`, `Hàng hóa / {product_code} / Tạo CARE` hoặc `Lead/Deal / {source_code} / Tạo CARE`.
- Tên màn hình tương ứng: `Tạo CARE trực tiếp`, `Tạo CARE từ Hub Hàng hóa` hoặc `Tạo CARE từ Lead/Deal`.
- Badge nguồn tạo để người dùng nhận biết dữ liệu nào được kế thừa.
- Hành động `Hủy` và `Tạo hồ sơ CARE`.

Các trường tối thiểu:

| Trường | Bắt buộc | Quy tắc |
|---|---:|---|
| `source_type` - Nguồn tạo | Có | Hệ thống xác định theo điểm mở màn: `direct`, `product`, `lead` hoặc `deal`; hiển thị chỉ đọc. |
| `source_lead_id` / `source_deal_id` | Có điều kiện | Lưu khi tạo từ Lead/Deal; hiển thị mã và tên bản ghi nguồn. |
| `product_id` - Tài sản | Có | Tham chiếu List Hàng hóa; không cho nhập tên tự do. |
| `owner_id` - Chủ nhà | Có | Tham chiếu List Khách hàng; có thể được điền sẵn theo quy tắc nguồn hàng của tài sản bên dưới. |
| `internal_manager_id` - Phụ trách CARE | Có | Chọn người dùng đang hoạt động, có vai trò và data scope phù hợp. |
| `operational_status` - Trạng thái vận hành ban đầu | Có | `Occupied`, `Vacancy` hoặc `Pause`; không tự suy ra từ trạng thái Hàng hóa. |
| `status_effective_from` - Hiệu lực từ ngày | Có | Ngày bắt đầu giai đoạn Occupancy Timeline đầu tiên. |
| `status_basis` - Căn cứ trạng thái | Có | Hợp đồng, biên bản bàn giao, xác nhận chủ nhà hoặc căn cứ khác. |
| `status_note` - Ghi chú | Có điều kiện | Bắt buộc khi căn cứ là `Khác` hoặc trạng thái CARE khác trạng thái Hàng hóa. |

Thông tin chỉ đọc sau khi xác định tài sản gồm `product_code`, tên/địa chỉ tài sản, loại tài sản, trạng thái Hàng hóa và thông tin Section Nguồn hàng. CARE chỉ lưu tham chiếu đến master data, không tạo bản sao để người dùng sửa tại màn này.

##### 2.2.2.1.3. Luồng 1 - Tạo trực tiếp từ màn CARE

Điểm bắt đầu là nút `Tạo CARE` tại Màn Danh sách CARE.

Quy tắc:

- `source_type = direct` được hệ thống xác định nhưng không được coi là dữ liệu nghiệp vụ do người dùng nhập.
- Khi màn hình mở, tất cả các field nhập liệu đều để trống, bao gồm Tài sản, Chủ nhà, người phụ trách, trạng thái vận hành, ngày hiệu lực, căn cứ và ghi chú.
- Người dùng bắt buộc chọn Tài sản từ List Hàng hóa.
- Sau khi người dùng chọn Tài sản, hệ thống tải thông tin Hàng hóa và kiểm tra CARE trùng nhưng không tự động điền Chủ nhà trong luồng trực tiếp; người dùng phải chủ động chọn/xác nhận Chủ nhà.
- Hệ thống có thể hiển thị gợi ý Chủ nhà lấy từ Section Nguồn hàng của tài sản nhưng không tự ghi giá trị vào field Chủ nhà đối với luồng trực tiếp.
- Nếu người dùng đổi Tài sản, hệ thống xóa mọi gợi ý hoặc giá trị liên kết phụ thuộc tài sản cũ và kiểm tra lại CARE trùng.

##### 2.2.2.1.4. Luồng 2 - Tạo từ Hub Hàng hóa

Điểm bắt đầu là nút `Tạo CARE` trong Section CARE tại Hub Hàng hóa.

Quy tắc Tài sản:

- `source_type = product`.
- Hệ thống điền sẵn `product_id` của Hub Hàng hóa hiện tại.
- Field Tài sản hiển thị chỉ đọc/khóa; người dùng không phải và không được chọn lại tài sản trên màn này.
- Hệ thống hiển thị `product_code`, tên, địa chỉ và trạng thái Hàng hóa để người dùng đối chiếu.

Quy tắc Chủ nhà:

- Hệ thống đọc Section `Nguồn hàng` trên hồ sơ Hàng hóa.
- Nếu field `Nguồn hàng = Chủ nhà`, hệ thống điền sẵn `owner_id` bằng giá trị của field `Khách hàng` trong chính Section Nguồn hàng của tài sản.
- Tên hiển thị của field Chủ nhà lấy từ hồ sơ Khách hàng được tham chiếu bởi field `Khách hàng`, không lấy từ chuỗi văn bản tự do hoặc tên snapshot.
- Field Chủ nhà điền sẵn phải hiển thị chỉ đọc trong luồng này và ghi rõ nguồn `Hàng hóa > Nguồn hàng > Khách hàng`.
- Nếu `Nguồn hàng = Chủ nhà` nhưng field `Khách hàng` trống, không hợp lệ hoặc người dùng không có quyền xem khách hàng đó, không tự suy đoán Chủ nhà; để trống field, hiển thị lỗi và yêu cầu hoàn thiện dữ liệu nguồn trước khi tạo CARE.
- Nếu `Nguồn hàng` không phải `Chủ nhà`, không điền sẵn Chủ nhà; người dùng phải chọn Chủ nhà từ List Khách hàng.

##### 2.2.2.1.5. Luồng 3 - Tạo từ Lead/Deal

Điểm bắt đầu là hành động `Tạo CARE` từ Lead hoặc Deal.

Quy tắc Lead/Deal và Tài sản:

- `source_type = lead` hoặc `deal`; lưu `source_lead_id` hoặc `source_deal_id` tương ứng.
- Hiển thị Lead/Deal nguồn dạng chỉ đọc và cung cấp hyperlink mở bản ghi nguồn nếu người dùng có quyền.
- Nếu Lead/Deal đã liên kết `product_id`, hệ thống điền sẵn field Tài sản bằng tài sản đó và khóa field Tài sản.
- Nếu Lead/Deal chưa có tài sản, field Tài sản để trống. Người dùng phải liên kết/tạo tài sản master cho Lead/Deal trước; không cho nhập tên tài sản tự do hoặc tạo CARE chỉ từ mô tả trên Lead/Deal.
- Sau khi tài sản được liên kết vào Lead/Deal, màn hình tải lại thông tin tài sản và thực hiện kiểm tra CARE trùng.

Quy tắc Chủ nhà sau khi xác định tài sản:

- Áp dụng cùng quy tắc nguồn hàng như luồng từ Hub Hàng hóa.
- Nếu tài sản có field `Nguồn hàng = Chủ nhà`, hệ thống điền sẵn `owner_id` từ field `Khách hàng` tại Section Nguồn hàng của tài sản và hiển thị nguồn `Hàng hóa > Nguồn hàng > Khách hàng`.
- Không lấy Chủ nhà trực tiếp từ tên người liên hệ, người tạo Lead, khách hàng trên Deal hoặc dữ liệu văn bản khác nếu các giá trị đó không phải field `Khách hàng` của Section Nguồn hàng trên tài sản.
- Nếu `Nguồn hàng` không phải `Chủ nhà`, field Chủ nhà để trống để người dùng chọn.
- Nếu Lead/Deal tham chiếu một Chủ nhà khác với Chủ nhà lấy từ tài sản, hệ thống hiển thị cảnh báo sai lệch và không tự ghi đè dữ liệu master; người có `care.create` phải xử lý hoặc xác nhận cảnh báo trong chính luồng tạo, không yêu cầu quyền xác nhận riêng.

##### 2.2.2.1.6. Kiểm tra và hành động tạo

Khu vực `Kiểm tra trước khi tạo` phải hiển thị tối thiểu:

- Luồng và bản ghi nguồn.
- Tài sản và `product_code`.
- Chủ nhà và nguồn xác định Chủ nhà.
- Người phụ trách CARE.
- Trạng thái vận hành ban đầu và ngày hiệu lực.
- Kết quả kiểm tra CARE trùng.
- Cảnh báo sai lệch trạng thái Hàng hóa/CARE hoặc sai lệch Chủ nhà nếu có.

Nút `Tạo hồ sơ CARE` chỉ được kích hoạt khi các field bắt buộc hợp lệ. Khi người dùng xác nhận:

1. Kiểm tra lại `care.create`, data scope và sự tồn tại của dữ liệu nguồn.
2. Kiểm tra duy nhất CARE theo `product_id`.
3. Kiểm tra quan hệ Chủ nhà theo quy tắc của luồng đang sử dụng.
4. Tạo CARE record và lưu `care_source_type`, `source_lead_id` hoặc `source_deal_id` khi áp dụng.
5. Tạo giai đoạn Occupancy Timeline ban đầu từ trạng thái và ngày hiệu lực đã nhập.
6. Ghi audit gồm nguồn tạo, dữ liệu được điền sẵn, dữ liệu người dùng xác nhận, người thực hiện và thời điểm.
7. Chuyển đến Hub CARE vừa tạo.

Việc tạo CARE, tạo Occupancy Timeline ban đầu và liên kết nguồn phải nằm trong cùng một transaction. Nếu bất kỳ bước nào thất bại, toàn bộ thao tác phải rollback.

##### 2.2.2.1.7. Chống trùng và xử lý thay đổi dữ liệu nguồn

- Database phải bảo đảm mỗi `product_id` có tối đa một CARE record.
- API tạo CARE phải hỗ trợ idempotency key; retry cùng yêu cầu không tạo thêm CARE hoặc Occupancy Timeline.
- Nếu hai người đồng thời tạo CARE cho cùng tài sản, chỉ một yêu cầu được tạo thành công; yêu cầu còn lại nhận CARE hiện có và hành động `Mở Hub CARE`.
- Dữ liệu điền sẵn phải được tải lại hoặc kiểm tra phiên bản tại thời điểm tạo. Nếu Tài sản, Nguồn hàng, field Khách hàng, Lead hoặc Deal đã thay đổi, hệ thống yêu cầu người dùng xác nhận dữ liệu mới trước khi tiếp tục.
- Việc tạo CARE không tự động sửa Hàng hóa, Section Nguồn hàng, Lead, Deal hoặc hồ sơ Khách hàng.
- Sau khi tạo thành công, CARE xuất hiện trong Danh sách CARE; Section CARE tại Hub Hàng hóa và Lead/Deal nguồn hiển thị liên kết đến Hub CARE.
#### 2.2.2.2. Màn Sửa CARE

Màn Sửa CARE dùng để cập nhật thông tin quản lý của một CARE record đã tồn tại. Màn này không được sửa trực tiếp master data của Hàng hóa, Khách hàng, Hợp đồng, Expected, Actual hoặc lịch sử vận hành đã phát sinh.

##### 2.2.2.2.1. Điều kiện mở màn

Người dùng chỉ được mở màn khi:

- Có quyền `care.view` và `care.update`.
- CARE record thuộc data scope của người dùng.
- CARE record vẫn tồn tại và không bị khóa bởi một quy trình khác.
- Người dùng có quyền xem Hàng hóa và các Khách hàng liên quan.

Nếu chỉ có `care.view`, hệ thống mở Hub CARE ở chế độ chỉ đọc và không hiển thị hành động `Sửa CARE`.

API phải kiểm tra lại quyền, data scope và trạng thái record; không chỉ phụ thuộc việc frontend ẩn nút.

##### 2.2.2.2.2. Phần đầu màn hình

Hiển thị:

- Breadcrumb `Danh sách CARE / {care_code} / Chỉnh sửa`.
- Mã CARE.
- Trạng thái CARE hiện tại.
- Tài sản liên kết.
- Người cập nhật và thời điểm cập nhật gần nhất.
- Cảnh báo nếu dữ liệu đang được người khác chỉnh sửa.
- Các hành động `Hủy` và `Lưu thay đổi`.

Nếu CARE đã phát sinh dữ liệu tài chính hoặc hợp đồng, hiển thị thông báo:

> Một số thông tin đã bị khóa để bảo toàn hợp đồng, dòng tiền và lịch sử vận hành.

##### 2.2.2.2.3. Phân loại trường

| Trường | Khả năng sửa | Quy tắc |
|---|---|---|
| `care_code` | Không | Mã định danh hệ thống |
| `care_source_type` | Không | Giữ nguyên nguồn tạo ban đầu |
| `source_lead_id` / `source_deal_id` | Không | Chỉ đọc, phục vụ truy vết |
| `product_id` - Tài sản | Không | Không cho chuyển CARE sang tài sản khác |
| `product_code`, tên, địa chỉ | Không | Lấy trực tiếp từ master Hàng hóa |
| `owner_id` - Chủ nhà | Không sửa trực tiếp | Quản lý bằng Lịch sử sở hữu |
| `internal_manager_id` | Có | Chọn người dùng đang hoạt động và đúng data scope |
| `care_status` | Có điều kiện | Chỉ thay đổi qua các hành động trạng thái hợp lệ |
| `operational_status` | Không sửa đè | Thay đổi bằng cách tạo giai đoạn Occupancy Timeline mới |
| `status_effective_from` | Không sửa đè | Điều chỉnh Timeline phải có ngày hiệu lực và audit |
| `note` - Ghi chú quản lý | Có | Không thay thế dữ liệu pháp lý hoặc tài chính |
| `tag_ids` - Nhãn quản lý | Có | Chọn từ danh mục được cấu hình |
| `document_ids` | Có điều kiện | Thêm tài liệu bằng `care.update`; không ghi đè tài liệu cũ |
| `version` | Hệ thống | Dùng kiểm soát cập nhật đồng thời |

##### 2.2.2.2.4. Thông tin tài sản và nguồn tạo

Section `Tài sản & nguồn tạo` hiển thị dạng chỉ đọc:

- Mã và tên tài sản.
- Địa chỉ, loại tài sản.
- Trạng thái Hàng hóa hiện tại.
- Nguồn hàng.
- Khách hàng trong Section Nguồn hàng.
- Nguồn tạo CARE.
- Lead/Deal nguồn nếu có.
- Ngày tạo và người tạo CARE.

Quy tắc:

- Không cho đổi `product_id`.
- Không sửa master Hàng hóa từ màn Sửa CARE.
- Cung cấp hyperlink mở Hub Hàng hóa, Hub Khách hàng hoặc Lead/Deal nếu người dùng có quyền.
- Nếu thông tin nguồn đã thay đổi sau khi CARE được tạo, hiển thị giá trị hiện tại và lịch sử nguồn tạo; không ghi đè audit ban đầu.

##### 2.2.2.2.5. Thay đổi Chủ nhà

Field Chủ nhà trên CARE không được sửa trực tiếp như một field thông thường.

Khi người dùng chọn `Thay đổi chủ nhà`:

1. Mở quy trình cập nhật Lịch sử sở hữu.
2. Nhập chủ mới và ngày hiệu lực.
3. Hệ thống tự tạo bản Nháp hợp đồng thay thế cho từng hợp đồng bị ảnh hưởng.
4. Người dùng kiểm tra hợp đồng thay thế, dữ liệu dòng tiền bị ảnh hưởng và nhập lý do thay đổi.
5. Chọn `Lưu nháp` hoặc `Xác nhận đổi chủ`; hệ thống áp dụng ngay nếu ngày hiệu lực là hôm nay hoặc lập lịch nếu ngày hiệu lực ở tương lai.

Hệ thống không được:

- Ghi đè `owner_id` lịch sử.
- Tự thay Chủ nhà chỉ vì Section Nguồn hàng của Hàng hóa thay đổi.
- Sửa Actual.
- Sửa kỳ đã khóa/đối soát hoặc Payment Allocation đang hoạt động thuộc phạm vi bị ảnh hưởng.

Nếu Chủ nhà hiện tại khác field Khách hàng tại Section Nguồn hàng, màn hình hiển thị cảnh báo nhưng không tự đồng bộ.
##### 2.2.2.2.6. Thay đổi trạng thái vận hành

Người dùng phải có `care.update`, đúng data scope và CARE ở trạng thái cho phép cập nhật. Đây là thao tác áp dụng trực tiếp, không có gửi duyệt, người duyệt, từ chối hoặc quyền phê duyệt riêng.

Section `Trạng thái vận hành` hiển thị:

- Trạng thái hiện tại.
- Ngày bắt đầu.
- Căn cứ.
- Ghi chú.
- Người cập nhật gần nhất.
- Hành động `Cập nhật trạng thái`.

Khi cập nhật, hệ thống mở modal xác nhận ngắn; người thao tác tự xác nhận thay đổi và chịu trách nhiệm về ngày hiệu lực/căn cứ. Đây không phải bước phê duyệt.

Khi cập nhật:

- Người dùng chọn trạng thái mới: `Occupied`, `Vacancy` hoặc `Pause`.
- Nhập ngày hiệu lực.
- Chọn căn cứ.
- Nhập ghi chú nếu có sai lệch hoặc thay đổi hồi tố.
- Có thể đính kèm tài liệu.

Hệ thống phải:

1. Đóng giai đoạn Timeline hiện tại tại ngày liền trước ngày hiệu lực mới.
2. Tạo giai đoạn Occupancy Timeline mới.
3. Không sửa đè giai đoạn cũ.
4. Kiểm tra các giai đoạn không chồng lấn.
5. Ghi audit đầy đủ.

Thay đổi trạng thái CARE không tự động:

- Sửa trạng thái Hàng hóa.
- Chấm dứt hoặc kích hoạt Hợp đồng.
- Xóa hoặc giảm Expected.
- Tạo Actual.
- Xóa công nợ.

Nếu cần thay đổi nghĩa vụ tài chính, người dùng phải thực hiện qua Hợp đồng hoặc Adjustment.

##### 2.2.2.2.7. Thay đổi người phụ trách CARE

Người dùng có `care.update` và đúng data scope được thay `internal_manager_id`.

Quy tắc:

- Chỉ chọn người dùng đang hoạt động.
- Người được chọn phải có quyền truy cập CARE và tài sản liên quan.
- Hiển thị người phụ trách hiện tại và người thay thế.
- Có thể yêu cầu lý do bàn giao.
- Sau khi lưu, cập nhật người phụ trách trên Danh sách CARE và Hub CARE.
- Không tự chuyển các tác vụ đã giao cho người cũ.

Nếu còn tác vụ mở, hệ thống hiển thị lựa chọn:

- Giữ nguyên người thực hiện tác vụ.
- Chuyển các tác vụ mở cho người phụ trách mới.

Việc chuyển tác vụ phải được xác nhận riêng và ghi audit.

##### 2.2.2.2.8. Cập nhật ghi chú và tài liệu

Cho phép cập nhật:

- Ghi chú quản lý nội bộ.
- Nhãn phân loại.
- Tài liệu vận hành liên quan.

Quy tắc tài liệu:

- Không ghi đè file cũ.
- File mới phải lưu phiên bản, checksum, người và thời điểm tải lên.
- Tài liệu hợp đồng phải cập nhật trong module Hợp đồng.
- Chứng từ thanh toán phải cập nhật trên Actual tương ứng.
- Tài liệu sở hữu phải cập nhật trong quy trình thay đổi chủ.
- Việc gỡ tài liệu đã xác minh yêu cầu `care.update`, lý do và audit.

##### 2.2.2.2.9. Khu vực xem trước ảnh hưởng

Trước khi lưu, màn hình hiển thị:

- Các field đã thay đổi.
- Giá trị trước và sau.
- Người phụ trách mới.
- Giai đoạn Timeline sẽ được tạo.
- Tác vụ mở có thể bị ảnh hưởng.
- Cảnh báo sai lệch với Hàng hóa.
- Hợp đồng hoặc kỳ tài chính liên quan.

Nếu thay đổi chỉ là ghi chú, nhãn hoặc người phụ trách, không cần tính lại Cashflow.

Nếu thao tác có thể ảnh hưởng Hợp đồng, Expected, Actual hoặc quyền truy cập, hệ thống phải chuyển người dùng sang quy trình nghiệp vụ tương ứng thay vì lưu trực tiếp tại màn Sửa CARE.

##### 2.2.2.2.10. Hành động

`Hủy`:

- Không lưu thay đổi.
- Nếu form đã thay đổi, hiển thị xác nhận rời màn.

`Lưu thay đổi`:

1. Kiểm tra lại `care.update` và data scope.
2. Kiểm tra phiên bản CARE.
3. Validate dữ liệu.
4. Lưu các field CARE được phép sửa.
5. Tạo Timeline hoặc lịch sử phân công nếu có.
6. Ghi audit.
7. Quay về Hub CARE và hiển thị thông báo thành công.

Không đóng màn nếu lưu thất bại. Hệ thống phải giữ dữ liệu người dùng đã nhập và hiển thị lỗi tại đúng field.

##### 2.2.2.2.11. Kiểm soát cập nhật đồng thời

CARE phải sử dụng optimistic locking thông qua `version` hoặc `updated_at`.

Nếu record đã được người khác cập nhật:

- Không ghi đè âm thầm.
- Hiển thị người và thời điểm cập nhật gần nhất.
- Cho phép tải dữ liệu mới nhất.
- Hiển thị các field bị xung đột nếu có.
- Người dùng phải xem lại trước khi gửi lại.

##### 2.2.2.2.12. Audit

Audit tối thiểu gồm:

- `care_record_id`.
- Loại thao tác.
- Field thay đổi.
- Giá trị trước và sau.
- Lý do thay đổi khi bắt buộc.
- Người thực hiện.
- Thời điểm.
- Nguồn giao diện/API.
- Tài liệu hoặc quy trình liên quan.
- Phiên bản record trước và sau.

Không ghi nội dung nhạy cảm của file hoặc thông tin bí mật vào audit log.
#### 2.2.3. Màn Hub CARE

`Hub CARE` là màn chi tiết của một CARE record cụ thể. Màn này tập hợp dữ liệu vận hành, hợp đồng, dòng tiền, công nợ và lịch sử của một tài sản mà không sao chép master data từ Hàng hóa hoặc Khách hàng.

##### 2.2.3.1. Bố cục và hành động chung

Phần đầu màn hình phải có:

- Breadcrumb `Danh sách CARE / Mã CARE`.
- Mã CARE, `product_code`, trạng thái CARE và nhân viên Finance/Rental phụ trách.
- Quan hệ hiện tại `Chủ nhà -> Hàng hóa -> Người thuê`.
- `product_code` là hyperlink mở Hub Hàng hóa trong tab mới.
- Tên chủ nhà và người thuê là hyperlink mở Hub Khách hàng tương ứng trong tab mới.
- Nếu có nhiều người thuê/hợp đồng cùng hiệu lực, hiển thị số lượng và cho phép mở danh sách chi tiết; không tự chọn một người thuê duy nhất làm đại diện.

Các hành động đầu màn hình:

- `Tạo hợp đồng`: mở luồng tạo hợp đồng và tự động gắn `care_record_id`, `product_id` của CARE hiện tại.
- `Tạo tác vụ`: yêu cầu `care.update`, mở form tạo tác vụ và tự động gắn CARE record hiện tại.
- `Chỉnh sửa`: yêu cầu `care.update` và mở màn Edit CARE.
- `Tạo hợp đồng` yêu cầu `care_contract.create`; các hành động thêm hoặc thay đổi record trong tab yêu cầu `care.update`. Hành động phải bị ẩn hoặc vô hiệu hóa khi thiếu quyền, ngoài data scope hoặc hồ sơ đang bị khóa.

Các chỉ số tóm tắt:

- Expected của kỳ hiện tại.
- Actual đã ghi nhận của kỳ hiện tại.
- Công nợ còn phải thu và phần đã quá hạn.
- Số hợp đồng đang hiệu lực.
- Số cảnh báo chưa xử lý.
- Mọi chỉ số phải cho phép truy ngược về kỳ, hợp đồng hoặc bản ghi nguồn.

Hub CARE gồm các tab:

1. `Tổng quan`.
2. `Hợp đồng`.
3. `Dòng tiền`.
4. `Công nợ`.
5. `Chi phí vận hành`.
6. `Timeline vận hành`.
7. `Lịch sử sở hữu`.
8. `Lịch sử bán`.
9. `Tác vụ`.
10. `Tài liệu`.

##### 2.2.3.2. Tab Tổng quan

Tab Tổng quan cung cấp các thông tin cần xử lý nhanh, không thay thế các tab chi tiết.

Nội dung tối thiểu:

- Hợp đồng hiện tại: mã hợp đồng, người thuê, loại hợp đồng, thời hạn, giá đang áp dụng, chu kỳ thanh toán và trạng thái.
- Nếu có nhiều hợp đồng đang hiệu lực, hiển thị số lượng và danh sách rút gọn; không giả định CARE chỉ có một hợp đồng hiện tại.
- Dòng tiền kỳ hiện tại: Expected, Actual, số còn phải thu và tỷ lệ đã thu.
- Thanh tiến độ thu tiền được tính bằng `Actual đã phân bổ / Expected sau Adjustment`.
- Khu vực `Cần chú ý`: công nợ quá hạn, kỳ thu tiếp theo, hợp đồng sắp hết hạn, dữ liệu thiếu hoặc cảnh báo nghiệp vụ khác.
- Lịch sử hoạt động gần đây: tạo/sửa CARE, thay đổi hợp đồng, ghi nhận hoặc phân bổ Actual, thay đổi trạng thái vận hành, thay đổi chủ sở hữu, tài liệu và tác vụ.
- Mỗi hoạt động phải hiển thị thời điểm, người thực hiện, loại hành động và bản ghi liên quan.
- Các thẻ thông tin phải có hành động mở bản ghi nguồn tương ứng.

##### 2.2.3.3. Tab Hợp đồng

Tab Hợp đồng hiển thị toàn bộ hợp đồng đã liên kết với CARE record, bao gồm Nháp, chờ bắt đầu, đang hiệu lực, sắp hết hạn, hết hạn, chấm dứt, hủy và được thay thế.

Phần tổng hợp:

- Tổng số hợp đồng trong toàn bộ lịch sử.
- Số hợp đồng đang hiệu lực.
- Số hợp đồng sắp hết hạn theo ngưỡng cảnh báo.

Danh sách hợp đồng tối thiểu có:

- Mã hợp đồng.
- Người thuê.
- Loại hợp đồng.
- Mô tả phạm vi thuê nếu có.
- Ngày bắt đầu và ngày kết thúc.
- Giá hiện đang áp dụng từ Rent Schedule.
- Trạng thái.
- Công nợ còn lại của hợp đồng.
- Mở Hub Hợp đồng yêu cầu `care_contract.view`; hành động Sửa hợp đồng Nháp yêu cầu `care_contract.update`.

Quy tắc:

- Hợp đồng Nháp phải xuất hiện ngay sau khi được gắn với CARE.
- Cho phép nhiều hợp đồng cùng hiệu lực và không coi thời gian trùng nhau là lỗi chặn.
- Khi chọn một hợp đồng, hiển thị Rent Schedule và lịch sử phụ lục/điều chỉnh của hợp đồng đó.
- Không sửa trực tiếp Rent Schedule hoặc dữ liệu hợp đồng đã kích hoạt từ Hub CARE. Thay đổi Rent Schedule phải qua Phụ lục; Adjustment chỉ xử lý Expected đã sinh.
- Hành động `Tạo hợp đồng` tự động sử dụng CARE và Hàng hóa hiện tại, người dùng không chọn lại CARE record.

##### 2.2.3.4. Tab Dòng tiền

Tab Dòng tiền dùng để so sánh Expected và Actual theo từng kỳ và truy xuất nguồn sinh số liệu.

Chức năng:

- Lọc theo năm, khoảng thời gian, hợp đồng và trạng thái kỳ.
- Tổng hợp Expected, Actual đã ghi nhận và chênh lệch trong phạm vi lọc.
- Hiển thị tỷ lệ thu tiền nhưng không dùng tỷ lệ này để thay đổi trạng thái Expected.

Danh sách kỳ dòng tiền tối thiểu có:

- Kỳ doanh thu.
- Hợp đồng nguồn.
- Ngày đến hạn.
- Tổng Expected gốc của kỳ.
- Danh sách thành phần: tiền thuê và từng loại phí.
- Adjustment tăng/giảm theo từng thành phần.
- Expected sau Adjustment của từng thành phần và toàn kỳ.
- Actual đã phân bổ theo từng thành phần.
- Chênh lệch còn lại của từng thành phần và toàn kỳ.
- Trạng thái kỳ.
- Hành động xem chi tiết và lịch sử phân bổ.

Quy tắc:

- Actual không được sửa hoặc ghi đè Expected.
- Một Actual có thể được phân bổ cho nhiều thành phần Expected trong một hoặc nhiều kỳ; một thành phần Expected có thể nhận nhiều Actual.
- Người nhập liệu bắt buộc chọn rõ kỳ, thành phần khoản thu và số tiền phân bổ; hệ thống không tự suy đoán thành phần được thanh toán.
- Kỳ và màn chi tiết phải hiển thị riêng tiền thuê, từng loại phí, Adjustment, Actual đã phân bổ và số còn lại của từng thành phần.
- Kỳ đi qua nhiều Rent Schedule phải giữ tham chiếu đến dòng giá nguồn.
- Các kỳ đã khóa phải chỉ đọc. Muốn điều chỉnh, người dùng phải có quyền Sửa của Hub đang thao tác, mở khóa kỳ với lý do và audit trước, sau đó mới được tạo và áp dụng Adjustment.

##### 2.2.3.5. Tab Công nợ

Tab Công nợ tập trung vào các khoản còn phải thu và quy trình xử lý thu hồi, không lặp lại toàn bộ giao dịch đã thu đủ.

Phần tổng hợp:

- Tổng số tiền còn phải thu.
- Tổng số tiền đã quá hạn.
- Số khoản quá hạn.
- Khoản sắp đến hạn gần nhất.

Danh sách công nợ tối thiểu có:

- Kỳ công nợ/Expected.
- Hợp đồng.
- Người thuê có nghĩa vụ thanh toán.
- Ngày đến hạn.
- Số phải thu sau Adjustment.
- Số đã thu và phân bổ.
- Số còn lại.
- Số ngày quá hạn.
- Trạng thái `Chưa đến hạn`, `Đến hạn`, `Thu một phần`, `Quá hạn` hoặc `Đã thu đủ`.
- Người phụ trách xử lý.
- Next Action và hạn xử lý.

Hành động:

- `Ghi nhận thanh toán`: tạo Actual và chuyển đến bước phân bổ, không cập nhật trực tiếp số đã thu trên dòng công nợ.
- `Phân bổ thanh toán`: gán Actual hiện có vào một hoặc nhiều thành phần Expected; người nhập bắt buộc chỉ rõ số tiền thanh toán cho từng thành phần.
- `Tạo tác vụ`: mở modal Tạo tác vụ, tự gắn kỳ công nợ và hợp đồng nguồn; người dùng nhập nội dung nhắc nợ trong tên, mô tả và Next Action của tác vụ. Không có nút hoặc loại bản ghi `Tạo nhắc nợ` riêng.
- `Xem chi tiết`: mở kỳ Expected, các thành phần tiền thuê/phí, Actual đã phân bổ, số còn lại và Adjustment liên quan.

Luồng `Ghi nhận thanh toán`:

1. Người dùng nhập ngày giao dịch, số tiền, phương thức thanh toán, tài khoản nhận, mã tham chiếu và ghi chú.
2. Người dùng có thể đính kèm một hoặc nhiều ảnh chụp hoặc file PDF của chứng từ thanh toán.
3. Hệ thống tải file lên vùng tạm, kiểm tra định dạng, dung lượng, checksum và kết quả quét an toàn trước khi cho lưu.
4. Khi lưu Nháp, hệ thống tạo Actual ở trạng thái `draft`; Actual chưa làm giảm công nợ.
5. Người dùng có quyền Sửa của Hub đang thao tác được dùng `Ghi nhận` hoặc `Ghi nhận & phân bổ`; đây là hai lựa chọn của cùng luồng, không dùng hai quyền riêng. Nếu bước phân bổ được mở nhưng chưa hoàn tất, Actual vẫn giữ `record_status = recorded` và có `allocation_status = unallocated` hoặc `partially_allocated`.
6. Chỉ Payment Allocation hợp lệ mới cập nhật số đã thu và số còn lại của từng thành phần Expected.

Trước khi ghi nhận, hệ thống mở modal xác nhận ngắn hiển thị ngày giao dịch, số tiền, tiền tệ, phương thức, tài khoản nhận, mã tham chiếu và số chứng từ đã đính kèm. Modal cảnh báo `Actual sau khi ghi nhận không thể sửa, xóa hoặc đảo trong phase hiện tại` và yêu cầu người dùng xác nhận số tiền đã được đối chiếu, không bao gồm khoản ứng trước, trả thừa hoặc khoản cần hoàn. Nếu dữ liệu chưa được xử lý xong ngoài hệ thống, người dùng phải quay lại Nháp và không ghi nhận Actual. Người có quyền Sửa của Hub đang thao tác có thể chọn `Ghi nhận` hoặc `Ghi nhận & phân bổ`; lựa chọn này không phụ thuộc quyền nghiệp vụ riêng.

Hệ thống phải kiểm tra trùng trong cùng tài khoản nhận và data scope. Trùng chính xác mã tham chiếu đã chuẩn hóa hoặc checksum chứng từ của một Actual đã ghi nhận là lỗi chặn. Trùng ngày giao dịch, số tiền và tiền tệ nhưng khác mã tham chiếu/chứng từ là cảnh báo nghi trùng; hiển thị giao dịch liên quan và cho người dùng chọn `Quay lại kiểm tra` hoặc `Vẫn ghi nhận` sau khi nhập lý do. Đây là xác nhận của người thao tác, không phải phê duyệt.

Quy tắc chứng từ thanh toán:

- Chấp nhận `JPG`, `JPEG`, `PNG` và `PDF`; kiểm tra cả phần mở rộng, MIME type và chữ ký nội dung file, không chỉ tên file.
- Cho phép nhiều file trên một Actual; mỗi file tối đa 10 MB và tổng dung lượng file của một Actual tối đa 30 MB.
- Mỗi file lưu tên gốc, MIME type, dung lượng, checksum, tham chiếu lưu trữ, người tải lên và thời điểm tải lên.
- Cảnh báo và không tạo bản sao khi file có cùng checksum đã được gắn vào chính Actual đó.
- File lỗi định dạng, vượt dung lượng, không đọc được hoặc không vượt qua kiểm tra an toàn không được chấp nhận; các file hợp lệ khác vẫn được giữ để người dùng sửa và gửi lại.
- Chứng từ không bắt buộc khi lưu Nháp. Khi ghi nhận Actual, chứng từ là bắt buộc nếu phương thức thanh toán hoặc cấu hình loại giao dịch yêu cầu bằng chứng.
- File tải lên tạm nhưng người dùng hủy thao tác phải được dọn theo chính sách lưu trữ tạm và không được tạo document nghiệp vụ mồ côi.
- Người có quyền Xem của Hub đang mở được xem/tải chứng từ trong data scope. Người có quyền Sửa của Hub đó được thêm hoặc gỡ file khi Actual còn `draft`.
- Sau khi Actual đã ghi nhận, không cho xóa hoặc ghi đè chứng từ. Việc bổ sung file tạo document mới có audit; việc loại bỏ file sai phải ghi lý do, giữ metadata/lịch sử và yêu cầu quyền Sửa của Hub đang thao tác.
- Xóa hoặc đảo Payment Allocation không tự động xóa chứng từ của Actual.

##### 2.2.3.6. Tab Chi phí vận hành

Tab `Chi phí vận hành` cho phép người dùng tự nhập các khoản chi phí tổng hợp của CARE. Bộ trường được fix cứng trong phase hiện tại:

| Field số tiền | Field chu kỳ | Nhãn hiển thị | Validation |
|---|---|---|---|
| `operating_cost` | `operating_cost_cycle` | Chi phí vận hành | Số tiền là Integer không âm; chu kỳ là Enum |
| `repair_maintenance_cost` | `repair_maintenance_cost_cycle` | Chi phí sửa chữa, bảo dưỡng | Số tiền là Integer không âm; chu kỳ là Enum |
| `renovation_cost` | `renovation_cost_cycle` | Chi phí cải tạo | Số tiền là Integer không âm; chu kỳ là Enum |
| `tax_and_fee_cost` | `tax_and_fee_cost_cycle` | Thuế và phí | Số tiền là Integer không âm; chu kỳ là Enum |
| `brokerage_management_cost` | `brokerage_management_cost_cycle` | Chi phí môi giới, quản lý | Số tiền là Integer không âm; chu kỳ là Enum |
| `other_cost` | `other_cost_cycle` | Chi phí khác | Số tiền là Integer không âm; chu kỳ là Enum |

Quy tắc nhập và tính toán:

- UI sử dụng input `type = number`, `min = 0`, `step = 1`; backend/API bắt buộc kiểm tra lại số nguyên không âm.
- Không chấp nhận số âm, số thập phân, `NaN`, `Infinity` hoặc chuỗi không biểu diễn số nguyên hợp lệ.
- Field để trống được lưu `null` và quy đổi thành `0` khi tổng hợp.
- Mỗi khoản có dropdown chu kỳ gồm `one_time` (Một lần), `monthly` (Hàng tháng), `quarterly` (Hàng quý) và `yearly` (Hàng năm).
- Khi số tiền lớn hơn `0`, chu kỳ tương ứng là bắt buộc. Khi số tiền trống hoặc bằng `0`, chu kỳ được phép để trống.
- Số tiền là mức chi phí của một chu kỳ, không phải tổng tự động của toàn bộ thời gian.
- `one_time` được ghi nhận một lần tại thời điểm cấu hình khoản chi phí; các chu kỳ lặp lại được tính từ thời điểm cấu hình.
- `total_operating_cost` trong một khoảng báo cáo bằng tổng `số tiền × số lần đến chu kỳ` của sáu khoản trong chính khoảng đó; đây là trường tính toán, không cho nhập trực tiếp.
- `net_rental_revenue = recorded_actual_cashflow_of_care - total_operating_cost`.
- Actual Cashflow chỉ gồm khoản đã ghi nhận và đã phân bổ hợp lệ cho CARE trong cùng phạm vi thời gian báo cáo.
- Tab hiển thị `Tổng chi phí vận hành`, `Dòng tiền thực nhận` và `Doanh thu thuần` sau chi phí.
- Khi lưu, hệ thống tính lại các tổng liên quan và ghi audit giá trị trước/sau, người sửa, thời điểm.
- Phase hiện tại không quản lý giao dịch chi, kỳ chi, chứng từ, nhà cung cấp, trạng thái thanh toán hoặc phân bổ chi phí.

##### 2.2.3.7. Tab Timeline vận hành

Tab Timeline vận hành hiển thị các giai đoạn `Occupied`, `Vacancy` và `Pause` của CARE record theo thời gian.

Nội dung:

- Trạng thái vận hành hiện tại và ngày bắt đầu.
- Timeline trực quan theo tháng/năm.
- Danh sách các giai đoạn gồm trạng thái, từ ngày, đến ngày, căn cứ và ghi chú.
- Tổng số ngày theo từng trạng thái trong phạm vi lọc.

Quy tắc:

- Trạng thái vận hành CARE độc lập với trạng thái Hàng hóa được nhập thủ công.
- Các giai đoạn của cùng CARE record không được chồng lấn.
- Việc có nhiều hợp đồng cùng hiệu lực không tự động tạo nhiều giai đoạn Occupied.
- Không tự động sửa trạng thái Hàng hóa khi Timeline vận hành thay đổi.
- Thay đổi hồi tố bắt buộc nhập lý do và ghi audit. Nếu khoảng bị ảnh hưởng đã khóa, hệ thống chặn cập nhật và yêu cầu mở khóa theo luồng hiện có; không có quyền hoặc cấp duyệt để bỏ qua.

##### 2.2.3.8. Tab Lịch sử sở hữu

Tab Lịch sử sở hữu hiển thị chủ sở hữu và tỷ lệ hưởng doanh thu theo từng giai đoạn.

Nội dung:

- Chủ sở hữu hiện tại, tỷ lệ hưởng doanh thu và ngày bắt đầu hiệu lực.
- Danh sách lịch sử gồm chủ sở hữu, hiệu lực từ/đến, tỷ lệ, căn cứ chuyển giao và trạng thái.
- Hyperlink từ tên chủ sở hữu đến Hub Khách hàng.
- Hành động `Thay đổi chủ sở hữu` yêu cầu đồng thời `care.update`, `care_contract.update` và đúng data scope do thay đổi cả CARE và hợp đồng liên quan.

Quy tắc đổi chủ và phân bổ doanh thu áp dụng theo mục `2.3. Lịch sử sở hữu và thay đổi chủ tài sản`; không sửa đè hoặc xóa giai đoạn sở hữu cũ.

##### 2.2.3.9. Tab Lịch sử bán

Tab Lịch sử bán hiển thị các giao dịch bán đã lưu để tham khảo.

Danh sách tối thiểu có:

- Ngày giao dịch.
- Giá bán và loại tiền.
- Bên bán.
- Bên mua.
- Số hợp đồng/văn bản chuyển nhượng.
- Số lượng tài liệu đính kèm.
- `care.view` cho phép xem chi tiết; thêm hoặc sửa bản ghi lịch sử bán yêu cầu `care.update`.

Quy tắc áp dụng theo mục `2.5. Tab Lịch sử bán tài sản`. Bản ghi lịch sử bán không tự động đổi chủ, đổi mục đích sử dụng, ngừng CARE hoặc sinh dòng tiền bán.

##### 2.2.3.10. Tab Tác vụ

Tab Tác vụ tập hợp các tác vụ và cảnh báo cần xử lý của CARE record. Phần tổng hợp gồm số tác vụ đang mở, quá hạn, sắp đến hạn và đã hoàn thành trong phạm vi thời gian.

Danh sách tác vụ tối thiểu có:

| Cột | Nội dung và hành vi |
|---|---|
| `Tên tác vụ` | Nhấp tên hoặc vùng không phải control của dòng để mở modal `Chi tiết tác vụ`. |
| `Loại tác vụ/rủi ro` | Loại nghiệp vụ hoặc cảnh báo nguồn. |
| `Bản ghi nguồn` | Hợp đồng, kỳ công nợ, cảnh báo, tài liệu hoặc bản ghi liên quan; có hyperlink khi có quyền. |
| `Người chịu trách nhiệm` | Người đang được phân công xử lý. |
| `Ngày bắt đầu` | Ngày/giờ dự kiến bắt đầu. |
| `Ngày kết thúc` | Hạn hoàn thành tác vụ. |
| `Mức ưu tiên` | `Thấp`, `Trung bình`, `Cao` hoặc `Khẩn cấp`. |
| `Trạng thái` | `Mới`, `Đang thực hiện`, `Chờ phản hồi`, `Hoàn thành`, `Đã đóng` hoặc `Đã hủy`; quá hạn hiển thị thêm badge. |
| `Next Action` | Hành động xử lý tiếp theo nếu có. |
| `Thao tác` | `Xem chi tiết` dùng quyền Xem; `Chỉnh sửa` dùng quyền Sửa của Hub đang mở, có tooltip và nhãn trợ năng. |

Hành vi danh sách:

- Nút `Tạo tác vụ` mở modal `Tạo tác vụ` trên màn hình hiện tại; không chuyển trang hoặc mở tab mới.
- Nhấp `Tên tác vụ`, `Xem chi tiết` hoặc vùng không phải control của dòng mở modal `Chi tiết tác vụ`.
- Nhấp `Chỉnh sửa` trong cột `Thao tác` mở trực tiếp modal `Chỉnh sửa tác vụ` với dữ liệu mới nhất của đúng tác vụ.
- Hyperlink nguồn và nút thao tác không đồng thời kích hoạt sự kiện nhấp dòng.
- Sau khi tạo/sửa thành công, làm mới nhất quán danh sách, bộ đếm và modal chi tiết đang mở.
- Cảnh báo hệ thống có thể tạo tác vụ nhưng không tự hoàn thành khi điều kiện nguồn chưa được xử lý.
- Mọi thay đổi lưu người thao tác, thời điểm và giá trị trước/sau.

###### 2.2.3.10.1. Modal Tạo tác vụ

Có thể mở modal `Tạo tác vụ` từ phần đầu Hub CARE, tab Tác vụ của Hub CARE/Hub Hợp đồng hoặc hành động tại dòng công nợ, cảnh báo, kỳ thanh toán, tài liệu hay bản ghi liên quan. Modal mở tại chỗ; nguồn mở quyết định CARE, Hàng hóa, Hợp đồng và bản ghi nguồn được điền sẵn dạng chỉ đọc.

| Trường | Bắt buộc | Quy tắc |
|---|---:|---|
| `title` - Tên tác vụ | Có | Tối đa 100 ký tự, có bộ đếm. |
| `task_type` - Loại tác vụ | Có | Thu hồi công nợ, Gia hạn hợp đồng, Hoàn thiện hồ sơ, Kiểm tra dòng tiền, Bảo trì/vận hành, Xử lý cảnh báo, Chăm sóc chủ nhà/người thuê hoặc Khác. |
| `description` - Nội dung tác vụ | Có | Tối đa 1.000 ký tự, có bộ đếm. |
| `start_at` - Ngày bắt đầu | Có | Chọn ngày/giờ; không sau ngày kết thúc. |
| `due_at` - Ngày kết thúc | Có | Chọn ngày/giờ; bằng hoặc sau ngày bắt đầu. |
| `assignee_id` - Người chịu trách nhiệm | Có | Người đang hoạt động và có quyền truy cập CARE liên quan. |
| `priority` - Mức ưu tiên | Có | Mặc định `Trung bình`. |
| `next_action` - Hành động tiếp theo | Không | Nội dung xử lý gần nhất. |
| `reminder_at` - Thời điểm nhắc | Không | Trước hoặc bằng ngày kết thúc. |
| `watcher_ids` - Người theo dõi | Không | Chọn nhiều người có quyền xem. |
| `attachment_ids` - Tài liệu đính kèm | Không | Tuân theo định dạng, dung lượng, phiên bản và quyền. |

- Tác vụ luôn gắn `care_record_id`; từ Hub CARE tự gắn `product_id`, từ Hub Hợp đồng tự gắn `contract_id`, từ bản ghi cụ thể lưu `source_type`, `source_id`.
- `Hủy` đóng không lưu. `Tạo tác vụ` tạo trạng thái `Mới`, chống gửi lặp và đóng khi thành công.
- Nếu lỗi, giữ dữ liệu đã nhập và hiển thị lỗi đúng vị trí.
- Khi giao, người chịu trách nhiệm nhận thông báo; nhắc việc không tự đổi trạng thái.
- Quá `due_at` mà chưa hoàn thành/đóng/hủy thì hiển thị `Quá hạn`.
- Tác vụ từ cảnh báo không tự làm cảnh báo biến mất.
- Sau khi tạo, làm mới tab Tác vụ và các chỉ số liên quan.

###### 2.2.3.10.2. Modal Chi tiết tác vụ

Modal `Chi tiết tác vụ` tham khảo UI đính kèm: tiêu đề, nút đóng góc phải, vùng nội dung cuộn dọc độc lập và không làm mất trạng thái/bộ lọc màn phía sau.

Thông tin chỉ đọc gồm:

- `Tên tác vụ`; trạng thái; người chịu trách nhiệm; ngày bắt đầu/kết thúc theo hai cột trên màn hình rộng và một cột trên màn hình nhỏ.
- `Nội dung tác vụ` trong khung riêng; thời điểm và người tạo.
- Loại, ưu tiên, Next Action, nhắc việc, người theo dõi nếu có.
- CARE, Hàng hóa, Hợp đồng và bản ghi nguồn; có hyperlink theo quyền.
- Kết quả, người/thời điểm hoàn thành và danh sách bằng chứng khi đã hoàn thành/đóng.
- Lịch sử trạng thái, phân công, thời hạn và nội dung.

Khu vực `Thảo luận` có danh sách bình luận; sắp xếp `Mới nhất`/`Cũ nhất`; ô nhập và nút `Gửi bình luận`; không gửi rỗng. Bình luận hiển thị người, thời điểm, nội dung; tạo/sửa/xóa yêu cầu quyền Sửa của Hub đang mở và phải audit. Hỗ trợ tải thêm/phân trang; lỗi bình luận không làm mất thông tin tác vụ.

Hành động `Chỉnh sửa`, `Bắt đầu thực hiện`, `Cập nhật trạng thái`, `Hoàn thành`, `Đóng`, `Mở lại`, `Hủy tác vụ` yêu cầu quyền Sửa của Hub đang mở và trạng thái hợp lệ. Hoàn thành phải nhập kết quả/bằng chứng; đóng/hủy yêu cầu xác nhận; mở lại bắt buộc lý do.

###### 2.2.3.10.3. Modal Chỉnh sửa tác vụ

Modal tham khảo UI đính kèm: tiêu đề `Chỉnh sửa tác vụ`, nút đóng; các trường `Tên tác vụ`, `Nội dung tác vụ`, `Ngày bắt đầu` và `Ngày kết thúc` cùng hàng, `Người chịu trách nhiệm`, `Trạng thái`; cuối modal có `Hủy`, `Lưu`.

- Tên bắt buộc tối đa 100 ký tự; nội dung bắt buộc tối đa 1.000 ký tự; có bộ đếm.
- Ngày bắt buộc, hỗ trợ ngày/giờ; ngày kết thúc không trước ngày bắt đầu.
- Cho phép phân công lại cho người hợp lệ; lưu người cũ/mới, thông báo người mới, không đổi người tạo.
- Trạng thái chỉ hiển thị đích hợp lệ; sửa loại, ưu tiên, Next Action, nhắc việc, người theo dõi hoặc đính kèm yêu cầu quyền Sửa của Hub đang mở.
- Tải dữ liệu mới nhất theo `task_id`; API kiểm tra quyền, data scope, trạng thái, phiên bản.
- `Hủy` không lưu; có thay đổi chưa lưu thì xác nhận khi đóng bằng `Hủy`, `X`, `Esc` hoặc nhấp ngoài.
- `Lưu` chỉ bật khi hợp lệ và có thay đổi, khóa lúc gửi. Không sửa trực tiếp `Đã đóng`/`Đã hủy`.
- Xung đột phiên bản không ghi đè âm thầm; lỗi giữ dữ liệu đã nhập.
- Thành công đóng modal sửa, làm mới dòng và modal chi tiết nếu đang mở.

###### 2.2.3.10.4. Trạng thái, kết quả và bằng chứng hoàn thành

| Từ trạng thái | Có thể chuyển sang |
|---|---|
| `Mới` | `Đang thực hiện`, `Đã hủy` |
| `Đang thực hiện` | `Chờ phản hồi`, `Hoàn thành`, `Đã hủy` |
| `Chờ phản hồi` | `Đang thực hiện`, `Hoàn thành`, `Đã hủy` |
| `Hoàn thành` | `Đã đóng`; hoặc `Đang thực hiện` qua `Mở lại` |
| `Đã đóng` | `Đang thực hiện` qua `Mở lại` |
| `Đã hủy` | Không chuyển; phase hiện tại không hỗ trợ khôi phục |

Khi `Hoàn thành`, bắt buộc nhập `completion_result`; `completion_evidence_ids` bắt buộc theo cấu hình loại tác vụ. Bằng chứng hỗ trợ nhiều file `JPG`, `JPEG`, `PNG`, `PDF`, mỗi file tối đa 10 MB, tổng tối đa 30 MB.

- Chỉ chuyển `Hoàn thành` sau khi lưu đủ kết quả/bằng chứng; lưu `completed_by`, `completed_at`.
- `Đóng` xác nhận không còn hành động; lưu `closed_by`, `closed_at`; không tự đóng cảnh báo/sửa nguồn.
- `Mở lại` bắt buộc lý do, giữ kết quả/bằng chứng cũ; lưu `reopened_by`, `reopened_at`.
- `Hủy tác vụ` bắt buộc lý do, không xóa dữ liệu/liên kết; lưu `cancelled_by`, `cancelled_at`.
- Bằng chứng lưu metadata, checksum, tham chiếu, người/thời điểm; không ghi đè file cũ.
- Quyền Xem của Hub cho phép xem/tải; bổ sung hoặc loại bỏ yêu cầu quyền Sửa của Hub. Thay đổi sau hoàn thành bắt buộc lý do và audit.
- Mọi cập nhật dùng version và chống gửi lặp; lỗi giữ modal mở, không hiển thị trạng thái chưa được backend xác nhận.
##### 2.2.3.11. Tab Tài liệu

Tab Tài liệu tập hợp tài liệu được gắn trực tiếp với CARE hoặc với các hợp đồng, phụ lục và nghiệp vụ liên quan.

Danh sách tối thiểu có:

- Tên tài liệu.
- Loại tài liệu.
- CARE/hợp đồng/bản ghi nghiệp vụ liên quan.
- Số văn bản và ngày hiệu lực nếu có.
- Phiên bản.
- Người và thời điểm tải lên.
- Trạng thái `Chờ xác minh` hoặc `Đã xác minh`.
- Xem/tải xuống yêu cầu `care.view`; tải phiên bản mới hoặc xác minh yêu cầu `care.update`.

Quy tắc:

- Không ghi đè file cũ khi tải phiên bản mới.
- Phải lưu checksum, nguồn tài liệu và audit.
- Tài liệu thuộc hợp đồng vẫn được hiển thị tại Hub CARE nhưng giữ liên kết với hợp đồng nguồn.
- Xóa tài liệu đã được sử dụng làm căn cứ cho dữ liệu tài chính hoặc phê duyệt phải bị chặn; chỉ cho phép tạo phiên bản thay thế hoặc chuyển trạng thái theo quy trình.

###### 2.2.3.11.1. Component thêm và tải tài liệu dùng chung

Tab Tài liệu của Hub CARE và Hub Hợp đồng sử dụng component dạng bảng nhiều dòng theo cùng một pattern giao diện. Component cho phép tạo trước một dòng mô tả tài liệu rồi tải file ngay hoặc bổ sung file sau.

Phần đầu component:

- Nút `Thêm dòng mới` nằm phía trên, căn phải và có icon thêm.
- Mỗi lần nhấp tạo một dòng mới ở cuối bảng với trạng thái `Bản nháp chưa lưu`; chưa tạo document record ở backend.
- Không tự mở file picker khi thêm dòng mới.

Các cột:

| Cột | Nội dung và quy tắc |
|---|---|
| `STT` | Số thứ tự hiển thị của dòng trong bảng; hệ thống tự đánh lại sau khi thêm hoặc xóa dòng. |
| `Tên / Ghi chú tài liệu` | Ô nhập tên hoặc mô tả ngắn, ví dụ `Căn cước công dân - Nguyễn Văn A`. Bắt buộc trước khi lưu dòng; tối đa 255 ký tự; trim khoảng trắng đầu/cuối. |
| `Đính kèm tài liệu` | Vùng chọn file có nhãn `Tải tài liệu lên`; hỗ trợ nhấp để chọn và kéo-thả file. Chấp nhận PDF và ảnh `JPG`, `JPEG`, `PNG`; mỗi file phải nhỏ hơn 2 MB. Mỗi dòng gắn một file hiện hành. |
| `Tập tin đã tải` | Chưa có file hiển thị `Chưa có tập tin`. Có file hiển thị tên file, dung lượng và hành động xem/tải theo quyền. File mới được chọn nhưng dòng chưa lưu phải hiển thị trạng thái chờ lưu, không được trình bày như file đã lưu thành công. |
| `Thao tác` | Dòng chưa lưu hiển thị nút `Lưu dòng` và icon xóa. Dòng đã lưu hiển thị trạng thái `Đã lưu` và icon xóa; khi người dùng thay đổi tên hoặc chọn file mới, trạng thái chuyển lại thành có thay đổi chưa lưu và hiển thị `Lưu dòng`. |

Quy tắc lưu từng dòng:

- `Lưu dòng` chỉ bật khi `Tên / Ghi chú tài liệu` hợp lệ. Cho phép lưu dòng chưa có file để người dùng tạo trước danh mục hồ sơ cần bổ sung.
- Khi có file, hệ thống phải kiểm tra phần mở rộng, MIME type, chữ ký nội dung, dung lượng, checksum và kết quả quét an toàn trước khi lưu.
- Trong lúc lưu, khóa nút của đúng dòng đang xử lý để chống gửi lặp; các dòng khác vẫn có thể thao tác.
- Lưu thành công tạo hoặc cập nhật document record, tự gắn `care_record_id`; nếu mở tại Hub Hợp đồng thì tự gắn thêm `contract_id`. Hiển thị `Đã lưu` kèm dấu xác nhận.
- Lưu thất bại giữ nguyên tên và file người dùng đã chọn, hiển thị lỗi tại đúng dòng và không đánh dấu `Đã lưu`.
- Việc sửa tên/ghi chú không tạo phiên bản file mới. Chọn file thay thế cho tài liệu đã có phải tạo phiên bản mới, không ghi đè file cũ.
- Nếu checksum trùng với phiên bản hiện hành của chính tài liệu đó, hệ thống cảnh báo và không tạo phiên bản trùng.

Quy tắc xóa:

- Icon xóa trên dòng nháp chưa lưu chỉ loại dòng khỏi giao diện, không gọi API xóa document.
- Xóa dòng đã lưu nhưng chưa có file phải yêu cầu xác nhận trước khi xóa record.
- Tài liệu đã có file, phiên bản, đã được xác minh hoặc đã liên kết với hợp đồng, phụ lục, phê duyệt, Actual, Adjustment hay dữ liệu tài chính không được xóa cứng. Hệ thống phải chặn xóa và hướng dẫn tải phiên bản thay thế hoặc chuyển trạng thái phù hợp.
- Sau khi xóa thành công, đánh lại STT và cập nhật phần tổng hợp.

Phần cuối bảng:

- Bên trái hiển thị `Tổng số {n} tài liệu`, tính cả dòng đã lưu và dòng nháp đang hiển thị.
- Bên phải hiển thị số lượng theo trạng thái: `Đã lưu: {n}` với chỉ báo màu xanh và `Bản nháp chưa lưu: {n}` với chỉ báo màu cam.
- Số lượng phải cập nhật ngay khi thêm dòng, lưu thành công hoặc xóa dòng.

Điều hướng và cảnh báo chưa lưu:

- Nếu còn dòng nháp hoặc thay đổi chưa lưu, khi đóng tab, chuyển trang hoặc rời Hub phải hiển thị xác nhận mất dữ liệu.
- Chọn ở lại phải giữ nguyên toàn bộ dòng, tên/ghi chú và file đang chờ lưu.
- Component phải hỗ trợ thao tác bàn phím, nhãn trợ năng cho vùng tải file và tooltip cho icon xóa.

### 2.3. Lịch sử sở hữu và thay đổi chủ tài sản

Một tài sản có thể thay đổi chủ sở hữu trong thời gian được CARE quản lý. Việc đổi chủ không tạo CARE record mới, không ghi đè dữ liệu của chủ cũ và không sử dụng luồng gửi duyệt/phê duyệt.

Người dùng thực hiện đổi chủ cần có đồng thời quyền `care.update`, `care_contract.update` và phạm vi dữ liệu phù hợp. Hệ thống sử dụng một luồng trực tiếp, có bước xác nhận ngắn và lưu đầy đủ lịch sử thay đổi.

#### 2.3.1. Trạng thái hồ sơ đổi chủ

```text
draft      = Nháp
scheduled  = Đã lập lịch, chờ ngày hiệu lực
effective  = Đã có hiệu lực
cancelled  = Đã hủy trước khi có hiệu lực
```

Chuyển trạng thái:

- `draft -> scheduled` khi ngày hiệu lực ở tương lai và người dùng chọn xác nhận.
- `draft -> effective` khi ngày hiệu lực là hôm nay và toàn bộ điều kiện áp dụng hợp lệ.
- `scheduled -> effective` do job chạy tại ngày hiệu lực.
- `draft/scheduled -> cancelled` khi người dùng hủy trước ngày hiệu lực.
- Không có trạng thái chờ duyệt, từ chối hoặc hành động gửi duyệt/phê duyệt.
- Hồ sơ `effective` không được sửa hoặc hủy. Nếu khai báo sai, người dùng tạo một hồ sơ đổi chủ mới với ngày hiệu lực hiện tại hoặc tương lai; không cho hồi tố để ghi đè lịch sử.

#### 2.3.2. Dữ liệu hồ sơ và lịch sử sở hữu

Hồ sơ đổi chủ lưu tối thiểu:

| Trường | Bắt buộc | Ý nghĩa |
|---|---:|---|
| `ownership_change_id` | Hệ thống | ID duy nhất của hồ sơ đổi chủ |
| `product_id` | Có | Tài sản trong List hàng hóa |
| `current_owner_id` | Có | Chủ sở hữu đang có hiệu lực tại thời điểm tạo hồ sơ |
| `new_owner_id` | Có | Chủ sở hữu mới trong List khách hàng |
| `ownership_effective_date` | Có | Ngày chủ mới bắt đầu sở hữu và hưởng doanh thu |
| `status` | Có | `draft`, `scheduled`, `effective` hoặc `cancelled` |
| `reason` | Có khi xác nhận | Lý do thay đổi chủ sở hữu |
| `note` | Không | Ghi chú bổ sung |
| `transfer_reference` | Không | Hợp đồng chuyển nhượng, biên bản hoặc tài liệu liên quan |
| `created_by`, `created_at`, `updated_by`, `updated_at` | Có | Thông tin tạo và cập nhật hồ sơ |
| `confirmed_by`, `confirmed_at` | Có khi xác nhận | Người và thời điểm xác nhận/lập lịch |
| `effective_by`, `effective_at` | Có khi có hiệu lực | Người hoặc job và thời điểm áp dụng thành công |
| `cancelled_by`, `cancelled_at`, `cancellation_reason` | Có khi hủy | Thông tin hủy hồ sơ |

Hệ thống lưu quan hệ sở hữu theo nhiều giai đoạn, gồm `product_id`, `owner_id`, `effective_from`, `effective_to`, `revenue_share_rate` và tham chiếu hồ sơ đổi chủ. Giai đoạn hiện tại có `effective_to = null`.

Quy tắc:

- `new_owner_id` phải khác `current_owner_id`.
- `ownership_effective_date` chỉ được là hôm nay hoặc một ngày trong tương lai; không cho đổi chủ hồi tố.
- Ngày bắt đầu tính lại dòng tiền luôn bằng `ownership_effective_date`, hệ thống tự xác định và không hiển thị một field riêng cho người dùng sửa.
- Tại một thời điểm, mỗi tài sản chỉ có tối đa một hồ sơ đổi chủ ở trạng thái `scheduled`. Khi sửa hồ sơ Nháp, hệ thống phải dùng lại hồ sơ hiện có thay vì tạo trùng.
- Các giai đoạn sở hữu của cùng một quyền hưởng doanh thu không được chồng lấn ngoài trường hợp đồng sở hữu đã được khai báo.
- Khi có hiệu lực, hệ thống đóng giai đoạn của chủ cũ vào ngày liền trước ngày hiệu lực và tạo giai đoạn mới cho chủ mới; không sửa đè hoặc xóa quan hệ cũ.
- Doanh thu trước ngày hiệu lực thuộc chủ cũ; doanh thu từ ngày hiệu lực thuộc chủ mới. Mốc xác định là thời gian phát sinh doanh thu, không phải ngày nhận tiền.
- Actual phát sinh sau ngày đổi chủ nhưng được phân bổ vào Expected hoàn toàn trước ngày đổi chủ vẫn thuộc chủ cũ.
- Adjustment phải kế thừa chủ sở hữu của Expected/kỳ doanh thu gốc, không gán theo chủ hiện tại của tài sản. Phase hiện tại không quản lý giao dịch hoàn tiền.
- Báo cáo theo chủ nhà, công nợ, doanh thu và đối soát sử dụng `owner_id` đã chốt trên từng kỳ doanh thu; đổi chủ không làm thay đổi dữ liệu lịch sử đã khóa.

#### 2.3.3. Hợp đồng thay thế

Khi bắt đầu luồng đổi chủ, hệ thống tự tạo đúng một bản Nháp hợp đồng thay thế cho mỗi hợp đồng của chủ cũ có thời gian hiệu lực giao với hoặc nằm sau `ownership_effective_date` và đang ở một trong các trạng thái `active`, `expiring` hoặc `pending_start`.

Hợp đồng thay thế:

- Liên kết `ownership_change_id`, `replaces_contract_id`, `replacement_reason = owner_transfer`, cùng `care_record_id`, `product_id` và người thuê của hợp đồng cũ.
- Kế thừa có kiểm soát loại hợp đồng, phạm vi thuê, điều khoản giá/phí còn hiệu lực, Rent Schedule, Payment Schedule và tài liệu dùng chung.
- Có ngày bắt đầu bằng `ownership_effective_date` đối với hợp đồng đang `active/expiring`; nếu hợp đồng cũ đang `pending_start` và có ngày bắt đầu sau ngày đổi chủ thì dùng ngày bắt đầu của hợp đồng cũ.
- Giữ ngày kết thúc của hợp đồng cũ. Người dùng phải bổ sung hoặc sửa dữ liệu bắt buộc của chủ mới, người thụ hưởng, tài khoản nhận tiền và điều khoản kế thừa trước khi xác nhận.
- Không sao chép Actual, Payment Allocation hoặc audit lịch sử sang hợp đồng mới.

Khi `Lưu nháp`, hồ sơ đổi chủ và toàn bộ hợp đồng thay thế vẫn ở trạng thái `draft`. Khi xác nhận cho ngày tương lai, hồ sơ đổi chủ chuyển `scheduled` và các hợp đồng thay thế hợp lệ chuyển `pending_start`.

Tại ngày đổi chủ:

- Hợp đồng cũ chuyển `replaced`, giữ nguyên snapshot bên ký, dữ liệu lịch sử, Actual và chứng từ, đồng thời lưu `replaced_by_contract_id`.
- Hợp đồng thay thế cho hợp đồng đang `active/expiring` chuyển `active`.
- Hợp đồng thay thế có ngày bắt đầu sau ngày đổi chủ tiếp tục ở `pending_start` và được kích hoạt bởi job bắt đầu hợp đồng vào đúng ngày bắt đầu.
- Không dùng Phụ lục hợp đồng để thay thế việc tạo hợp đồng mới khi đổi chủ.

Mỗi cặp `ownership_change_id + replaces_contract_id` chỉ có tối đa một hợp đồng thay thế chưa hủy. Việc một tài sản có nhiều hợp đồng hoặc các hợp đồng có khoảng thời gian giao nhau không phải là điều kiện chặn đổi chủ. Hệ thống xử lý độc lập từng cặp hợp đồng cũ - hợp đồng thay thế và chỉ chặn khi thiếu hoặc không hợp lệ một hợp đồng thay thế bắt buộc.

#### 2.3.4. Phân bổ kỳ đi qua ngày đổi chủ

Hệ thống chỉ sử dụng phương pháp `prorata_by_day`; người dùng không chọn phương pháp toàn kỳ hoặc tùy chỉnh. Ngày chủ mới có hiệu lực được tính cho chủ mới:

```text
daily_component_amount
  = component_final_amount / số ngày thực tế của kỳ

old_owner_amount
  = daily_component_amount
  x số ngày từ đầu kỳ đến trước ngày đổi chủ

new_owner_amount
  = component_final_amount - old_owner_amount
```

Quy tắc làm tròn áp dụng theo cấu hình tiền tệ hiện có; phần chênh lệch do làm tròn được cộng vào phần của chủ mới để tổng hai phần luôn bằng `component_final_amount`.

Phương pháp được áp dụng riêng cho từng thành phần tiền thuê và từng loại chi phí. Tổng tiền người thuê phải trả không thay đổi chỉ vì đổi chủ; chỉ thay đổi hợp đồng nguồn, chủ hưởng doanh thu và công nợ quy thuộc theo chủ.

#### 2.3.5. Xử lý Expected, Actual và Payment Allocation

Khi hồ sơ có hiệu lực:

- Expected/Expected Component có thời gian dịch vụ hoàn toàn trước ngày đổi chủ giữ nguyên trên hợp đồng cũ/chủ cũ.
- Expected/Expected Component có thời gian dịch vụ hoàn toàn từ ngày đổi chủ trở đi được gắn với hợp đồng thay thế/chủ mới.
- Expected/Expected Component đi qua ngày đổi chủ được tách theo công thức prorata tại mục 2.3.4.
- Actual luôn giữ nguyên; hệ thống không sửa, xóa hoặc chuyển Actual sang hợp đồng khác.
- Kỳ đã khóa hoặc đã đối soát thuộc phạm vi phải tách/chuyển là điều kiện chặn. Người dùng phải mở khóa kỳ theo quy trình hiện có trước khi xác nhận; không tạo Adjustment để vượt qua điều kiện chặn.
- Nếu có Payment Allocation đang hoạt động gắn với thành phần có `service_period_end >= ownership_effective_date`, hệ thống chặn xác nhận và hướng dẫn người dùng dùng `Đảo phân bổ`. Sau khi đổi chủ có hiệu lực, người dùng có thể phân bổ lại Actual vào các thành phần mới.
- Payment Allocation chỉ gắn với thành phần hoàn toàn trước ngày đổi chủ không bị ảnh hưởng và không phải đảo.
- Nếu cần lưu vết chênh lệch trước/sau khi tách Expected, hệ thống có thể tạo `Ownership Reallocation Adjustment` ở trạng thái `applied`, chiều `reallocation`, tổng tăng/giảm thuần bằng 0 và chỉ dùng làm tham chiếu audit. Bản ghi do system actor tạo trong cùng transaction đổi chủ; người dùng không cần quyền nào ngoài quyền Sửa đã yêu cầu cho luồng đổi chủ, và quyền này không thay thế điều kiện mở khóa kỳ hoặc đảo Payment Allocation.

Đổi chủ không bị chặn chỉ vì hợp đồng cũ còn công nợ, có Actual chưa phân bổ, có nhiều hợp đồng/giai đoạn giao nhau hoặc tiền cọc chưa được chuyển giao.

#### 2.3.6. Tiền cọc

Luồng đổi chủ chỉ hiển thị và lưu một trong hai trạng thái thông tin:

- `Chưa chuyển giao cọc`.
- `Đã chuyển giao ngoài hệ thống`.

Hệ thống không tự sinh giao dịch cọc, không khấu trừ cọc, không chuyển cọc thành tiền thuê/chi phí hàng tháng và không sửa record cọc lịch sử. Việc chưa chuyển giao cọc không chặn đổi chủ.

#### 2.3.7. Điều kiện chặn xác nhận

Hệ thống không cho xác nhận/lập lịch khi có một trong các trường hợp:

1. Chủ mới trùng chủ hiện tại.
2. Ngày hiệu lực nằm trong quá khứ.
3. Tài sản đã có một hồ sơ đổi chủ khác ở trạng thái `scheduled`.
4. Không tự tạo đủ một hợp đồng thay thế cho mỗi hợp đồng bị ảnh hưởng.
5. Hợp đồng thay thế thiếu dữ liệu bắt buộc, Rent Schedule/Payment Schedule không hợp lệ hoặc không thể chuyển sang `pending_start/active`.
6. Có kỳ đã khóa/đối soát thuộc phạm vi phải tách hoặc chuyển.
7. Có Payment Allocation đang hoạt động thuộc phạm vi từ ngày đổi chủ trở đi hoặc đi qua ngày đổi chủ.
8. Dữ liệu nguồn đã thay đổi sau khi người dùng mở form; hệ thống yêu cầu tải lại ảnh hưởng trước khi xác nhận.
9. Người dùng thiếu quyền hoặc phạm vi dữ liệu.

Hệ thống phải hiển thị rõ từng lỗi và liên kết đến hợp đồng, kỳ hoặc phân bổ cần xử lý. Không chặn do các trường hợp đã nêu là không gây xung đột tại mục 2.3.3, 2.3.5 và 2.3.6.

#### 2.3.8. Job áp dụng, hủy và audit

Khi ngày hiệu lực là hôm nay, thao tác xác nhận chạy ngay. Khi ngày hiệu lực ở tương lai, job đổi chủ chạy đầu ngày hiệu lực và được phân biệt với job gia hạn hợp đồng bằng `replacement_reason = owner_transfer`.

Trong một transaction idempotent, hệ thống:

1. Kiểm tra lại điều kiện chặn và phiên bản dữ liệu nguồn.
2. Đóng giai đoạn sở hữu cũ, tạo giai đoạn sở hữu mới.
3. Tách/chuyển Expected và Expected Component hợp lệ.
4. Chuyển hợp đồng cũ sang `replaced`, kích hoạt các hợp đồng thay thế đến ngày bắt đầu và giữ các hợp đồng tương lai ở `pending_start`.
5. Cập nhật hồ sơ đổi chủ thành `effective`.
6. Ghi audit, lịch sử chỉnh sửa hợp đồng và làm mới dữ liệu CARE, Hợp đồng, Dòng tiền, Công nợ, Lịch sử sở hữu và Báo cáo.

Nếu một bước lỗi, toàn bộ transaction rollback. Với thao tác áp dụng ngay, hồ sơ và hợp đồng thay thế giữ trạng thái `draft`; với job đến ngày hiệu lực, hồ sơ giữ `scheduled` và hợp đồng thay thế giữ `pending_start`. Hệ thống ghi lỗi kỹ thuật, tạo tác vụ cho người phụ trách và cho phép retry an toàn mà không tạo trùng dữ liệu.

Người dùng được hủy hồ sơ `draft/scheduled` trước ngày hiệu lực, bắt buộc nhập lý do. Khi hủy hồ sơ `scheduled`, các hợp đồng thay thế do hồ sơ này tạo chuyển `cancelled`; hợp đồng cũ và lịch sử sở hữu hiện tại giữ nguyên.

Audit phải lưu tối thiểu trạng thái trước/sau, chủ cũ/chủ mới, ngày hiệu lực, lý do, tài liệu, từng cặp hợp đồng cũ - mới, dữ liệu Expected trước/sau, người thao tác, thời gian, request ID và idempotency key.

### 2.4. Chuyển đổi mục đích sử dụng tài sản

Tài sản đang được CARE quản lý cho thuê có thể chuyển sang mục đích khác như `Bán`, `Chủ nhà tự sử dụng`, `Cải tạo`, `Ngừng khai thác` hoặc mục đích khác. Luồng sử dụng cơ chế lập lịch trực tiếp, không có gửi duyệt, người duyệt, cấp duyệt hoặc phê duyệt Finance.

#### 2.4.1. Trạng thái và dữ liệu

```text
draft     = Nháp
scheduled = Đã lập lịch
effective = Đã có hiệu lực
cancelled = Đã hủy lịch
```

- `draft`: được sửa hoặc xóa; chưa ảnh hưởng tài sản, CARE, hợp đồng hoặc dòng tiền.
- `scheduled`: đã xác nhận lịch chuyển đổi; chờ ngày dừng hợp đồng và ngày chuyển mục đích.
- `effective`: hệ thống đã chuyển mục đích và cập nhật các bản ghi bị ảnh hưởng.
- `cancelled`: lịch bị hủy trước `contract_stop_date`; giữ lịch sử, không thực hiện chuyển đổi.

Mỗi bản ghi lưu:

| Trường | Bắt buộc | Ý nghĩa |
|---|---:|---|
| `product_id`, `care_record_id` | Có | Tài sản và hồ sơ CARE bị tác động |
| `from_purpose` | Có | Mục đích hiện tại |
| `to_purpose` | Có | Mục đích mới |
| `contract_stop_date` | Có | Ngày cuối hợp đồng còn được tính dòng tiền |
| `effective_at` | Có | Ngày/giờ chuyển mục đích chính thức |
| `reason` | Có | Lý do chuyển mục đích |
| `note` | Không | Ghi chú nội bộ |
| `affected_contract_ids` | Có | Danh sách hợp đồng bị ảnh hưởng tại thời điểm lập lịch |
| `document_ids` | Không | Quyết định, thông báo, biên bản hoặc tài liệu liên quan |
| `status` | Có | `draft`, `scheduled`, `effective` hoặc `cancelled` |
| `created_by`, `created_at` | Hệ thống | Người và thời gian tạo |
| `updated_by`, `updated_at` | Hệ thống | Người và thời gian sửa Nháp gần nhất |
| `scheduled_by`, `scheduled_at` | Hệ thống | Người và thời gian xác nhận lập lịch |
| `effective_by`, `effective_at_system` | Hệ thống | `system` và thời gian job thực hiện chuyển đổi |
| `cancelled_by`, `cancelled_at` | Hệ thống | Người và thời gian hủy lịch |
| `cancellation_reason` | Có khi hủy | Lý do hủy lịch |
| `idempotency_key` | Có khi lập lịch/thực hiện | Chống lập hoặc thực hiện trùng |

#### 2.4.2. Quyền và điểm bắt đầu

- Người dùng chọn `Chuyển đổi mục đích sử dụng` tại Hub CARE của tài sản.
- Người dùng phải có `care.update` và tài sản phải thuộc data scope.
- Người có `care.view` nhưng không có `care.update` chỉ được xem lịch đã lập và lịch sử.
- Không có quyền phê duyệt chuyển mục đích riêng.
- API phải kiểm tra lại quyền, data scope và version; không chỉ dựa vào việc frontend hiển thị nút.

#### 2.4.3. Form chuyển mục đích

Form hiển thị:

- Tài sản, CARE và mục đích hiện tại dạng chỉ đọc.
- Mục đích mới.
- `contract_stop_date`.
- `effective_at`.
- Lý do.
- Ghi chú.
- Tài liệu liên quan.
- Danh sách toàn bộ hợp đồng đang hiệu lực, sắp hiệu lực hoặc chờ bắt đầu bị ảnh hưởng.
- Expected, công nợ, Actual, tiền cọc và Timeline CARE liên quan.

Hành động:

- `Hủy`: đóng form; nếu có thay đổi chưa lưu thì yêu cầu xác nhận mất dữ liệu.
- `Lưu nháp`: lưu `draft`, chưa thay đổi dữ liệu nghiệp vụ.
- `Lập lịch chuyển đổi`: validate và mở modal xác nhận.

#### 2.4.4. Validation

Không hỗ trợ chuyển đổi hồi tố trong phase hiện tại:

- `contract_stop_date` không được trước ngày hiện tại.
- `effective_at` không được trước thời điểm hiện tại.
- `contract_stop_date` không được sau `effective_at`.
- `to_purpose` phải khác `from_purpose`.
- Bắt buộc nhập lý do.
- Phải xác định được toàn bộ hợp đồng bị ảnh hưởng.
- Không cho có nhiều hơn một bản ghi `scheduled` trên cùng tài sản.
- Không cho lập lịch nếu dữ liệu nguồn đã thay đổi và danh sách hợp đồng/Expected bị ảnh hưởng chưa được tải lại.

Nếu người dùng nhập ngày quá khứ, hệ thống hiển thị lỗi và yêu cầu chọn ngày hiện tại hoặc tương lai; không có quyền hoặc cấp duyệt để bỏ qua.

#### 2.4.5. Modal Xác nhận lập lịch

Khi người dùng chọn `Lập lịch chuyển đổi`, hệ thống mở modal hiển thị:

- Tài sản.
- Mục đích hiện tại và mục đích mới.
- Ngày cuối tính dòng tiền.
- Ngày chuyển mục đích.
- Danh sách hợp đồng bị ảnh hưởng.
- Số kỳ Expected bị tác động.
- Công nợ, Actual và tiền cọc còn tồn.
- Timeline CARE bị ảnh hưởng.
- Lý do và tài liệu.

Hành động:

- `Quay lại`: đóng modal và giữ nguyên form.
- `Xác nhận lập lịch`: chuyển bản ghi sang `scheduled`.

Quy tắc:

- Không yêu cầu nhập lại lý do trong modal; sử dụng `reason` từ form.
- Nút xác nhận bị khóa trong thời gian xử lý.
- Request dùng idempotency key để không lập lịch trùng.
- Hệ thống tính lại danh sách bị ảnh hưởng từ dữ liệu mới nhất. Nếu dữ liệu thay đổi, chặn xác nhận và yêu cầu người dùng kiểm tra lại.
- Không có gửi duyệt, người/cấp duyệt, four-eyes hoặc từ chối.

Sau khi lập lịch thành công:

- Tài sản, Hub CARE và các hợp đồng bị ảnh hưởng hiển thị banner đã lên lịch chuyển mục đích.
- Chưa thay đổi mục đích tài sản ngay.
- Hợp đồng và dòng tiền tiếp tục hoạt động đến hết `contract_stop_date`.
- Lưu `scheduled_by`, `scheduled_at`, dữ liệu trước/sau và audit.

#### 2.4.6. Job thực hiện tự động

Hết `contract_stop_date`, hệ thống:

1. Ngừng sinh Expected mới cho các hợp đồng bị ảnh hưởng.
2. Xử lý kỳ chứa ngày dừng theo logic kỳ cuối chưa trọn chu kỳ.
3. Giữ nguyên Expected, Actual, Payment Allocation và công nợ đã phát sinh.
4. Chuyển Expected chưa có Actual và nằm hoàn toàn sau ngày dừng sang `cancelled` kèm lý do chuyển mục đích; không xóa bản ghi.
5. Đóng hiệu lực Rent Schedule và Payment Schedule tại ngày dừng nhưng giữ lịch sử.
6. Chỉ cập nhật Occupancy Timeline khi trạng thái vận hành thực tế của toàn tài sản thay đổi.

Tại `effective_at`, hệ thống:

1. Đổi mục đích tài sản sang `to_purpose`.
2. Chuyển CARE sang `inactive_due_to_purpose_change`.
3. Chuyển các hợp đồng chưa kết thúc sang `terminated_due_to_asset_purpose_change`.
4. Chuyển bản ghi chuyển đổi sang `effective`.
5. Lưu người thực hiện là `system`, thời gian, dữ liệu trước/sau và audit.

Job phải idempotent. Nếu một bước trong cùng mốc xử lý thất bại, transaction rollback hoặc job giữ trạng thái có thể retry; không để tài sản đã đổi mục đích nhưng CARE/hợp đồng chưa được cập nhật tương ứng.

#### 2.4.7. Dòng tiền và nghĩa vụ còn tồn

- Doanh thu có kỳ phát sinh đến hết `contract_stop_date` vẫn được tính bình thường.
- Không sinh Expected cho thời gian sau `contract_stop_date`, kể cả Rent Schedule cũ còn thời hạn.
- Expected đi qua ngày dừng được xử lý theo kỳ cuối chưa trọn chu kỳ; không sửa đè Expected đã có Actual.
- Component cần điều chỉnh được xử lý bằng Adjustment `applied` sau khi kỳ đã được mở khóa nếu đang khóa.
- Công nợ, Actual, tiền cọc, đối soát và nghĩa vụ trước ngày dừng tiếp tục được theo dõi đến khi xử lý xong.
- Actual thu sau ngày dừng nhưng thanh toán cho kỳ trước ngày dừng vẫn được ghi nhận và phân bổ bình thường.
- Tài sản chuyển sang bán không bị xóa khỏi CARE; hồ sơ giữ chế độ xem lịch sử và xử lý nghĩa vụ còn tồn.

#### 2.4.8. Hủy lịch chuyển đổi

- Chỉ cho `Hủy lịch chuyển đổi` khi bản ghi đang `scheduled` và ngày hiện tại còn trước `contract_stop_date`.
- Người dùng phải có `care.update`, thuộc data scope và bắt buộc nhập lý do hủy.
- Hủy thành công chuyển bản ghi sang `cancelled`, gỡ banner và không thay đổi tài sản, CARE, hợp đồng hoặc dòng tiền.
- Khi đã đến hoặc qua `contract_stop_date`, không cho hủy lịch trực tiếp và không tự phục hồi dữ liệu. Người dùng phải tạo nghiệp vụ mới phù hợp.
- Không xóa bản ghi lịch đã hủy.

#### 2.4.9. Audit và lịch sử

Mỗi lần tạo, sửa Nháp, lập lịch, hủy hoặc job thực hiện phải lưu:

- Mục đích trước/sau.
- Ngày dừng hợp đồng và ngày chuyển mục đích.
- Danh sách hợp đồng/kỳ bị ảnh hưởng.
- Lý do, tài liệu và lý do hủy nếu có.
- Người thực hiện và thời gian.
- Trạng thái trước/sau.
- Dữ liệu tài chính trước/sau trong phạm vi bị tác động.
- Request ID và idempotency key.

Lịch sử là bất biến và hiển thị tại:

- Tab `Lịch sử & Audit` của Hub CARE.
- Timeline của từng hợp đồng bị ảnh hưởng.
- Tab `Lịch sử chỉnh sửa Hợp đồng` khi trạng thái hoặc dữ liệu hợp đồng thay đổi.

Bản ghi chuyển mục đích, dữ liệu CARE/hợp đồng, audit và lịch sử phải được lưu trong cùng transaction tại từng mốc xử lý; nếu không lưu được lịch sử thì thao tác rollback.

### 2.5. Tab Lịch sử bán tài sản

Hồ sơ CARE của tài sản cần có tab `Lịch sử bán` để lưu thông tin các giao dịch bán đã phát sinh. Đây là dữ liệu tham khảo/lưu trữ, không phải module xử lý giao dịch bán.

Một tài sản có thể có nhiều bản ghi lịch sử bán. Mỗi bản ghi tối thiểu gồm:

| Trường | Bắt buộc | Ý nghĩa |
|---|---:|---|
| `sale_record_id` | Có | Mã bản ghi lịch sử bán |
| `product_id`, `care_record_id` | Có | Tài sản và hồ sơ CARE liên quan |
| `transaction_date` | Có | Ngày phát sinh/hoàn tất giao dịch bán |
| `sale_price` | Có | Giá bán được ghi nhận |
| `currency` | Có | Loại tiền tệ |
| `seller_id` | Không | Bên bán trong List khách hàng nếu đã có dữ liệu |
| `buyer_id` | Không | Bên mua trong List khách hàng nếu đã có dữ liệu |
| `seller_name_snapshot` | Không | Tên bên bán tại thời điểm giao dịch |
| `buyer_name_snapshot` | Không | Tên bên mua tại thời điểm giao dịch |
| `contract_number` | Không | Số hợp đồng/văn bản chuyển nhượng |
| `document_ids` | Không | File hợp đồng, chứng từ hoặc tài liệu liên quan |
| `note` | Không | Ghi chú |
| `created_by`, `created_at` | Có | Người và thời điểm tạo |
| `updated_by`, `updated_at` | Có | Người và thời điểm cập nhật gần nhất |

Màn hình tab `Lịch sử bán` gồm:

- Danh sách các lần bán theo thứ tự mới nhất trước.
- Hiển thị ngày giao dịch, giá bán, loại tiền, bên bán, bên mua và số hợp đồng.
- `care.view` cho phép xem chi tiết; `care.update` cho phép tạo, sửa và đính kèm tài liệu.
- Có audit log cho thao tác tạo, sửa và tải tài liệu.

Giới hạn nghiệp vụ:

- Bản ghi lịch sử bán chỉ mang tính lưu trữ.
- Không tự động thay đổi chủ sở hữu của tài sản.
- Không tự động chuyển mục đích sử dụng tài sản.
- Không tự động ngừng CARE hoặc thay đổi trạng thái hợp đồng thuê.
- Không sinh Expected/Actual, công nợ, doanh thu hoặc dòng tiền bán.
- Không sử dụng giá bán để tính ROI, Yield, lợi nhuận, thuế hoặc báo cáo hiệu quả trong phase hiện tại.
- Nếu cần đổi chủ hoặc ngừng cho thuê, người dùng phải thực hiện riêng luồng `Lịch sử sở hữu` và/hoặc `Chuyển đổi mục đích sử dụng tài sản`.

### 2.6. Tích hợp CARE tại Hub Khách hàng

Hub Khách hàng cần bổ sung các tab liên quan CARE để tổng hợp quan hệ sở hữu, doanh thu thuê và công nợ của khách hàng có vai trò `Chủ nhà`; đồng thời bổ sung section `Đối tác CARE` để hiển thị các hợp đồng và CARE mà khách hàng được gắn làm đối tác.

Các tab trong phase hiện tại:

1. `CARE`.
2. `Doanh thu thuê`.
3. `Công nợ`.

Module Thuế không nằm trong các tab của phase hiện tại; xem [CARE-SPEC-BACKLOG.md](CARE-SPEC-BACKLOG.md#3-module-thuế-tại-hub-khách-hàngchủ-nhà). Section `Đối tác CARE` độc lập với ba tab trên và không yêu cầu khách hàng có vai trò `Chủ nhà`.

#### 2.6.1. Nguyên tắc chung

- Dữ liệu được tổng hợp theo `customer_id`, `owner_id`, `ownership_period_id` và tỷ lệ hưởng doanh thu có hiệu lực; không tổng hợp chỉ dựa trên tên khách hàng.
- Hub Khách hàng không sao chép hoặc cho sửa trực tiếp dữ liệu CARE, hợp đồng, Expected, Actual và công nợ.
- Mọi số liệu phải cho phép drill-down đến Bất động sản/Hàng hóa, CARE, hợp đồng, kỳ và thành phần Expected nguồn.
- Chỉ tính phần doanh thu/công nợ thuộc quyền hưởng của khách hàng trong thời gian sở hữu; không lấy toàn bộ số liệu của tài sản nếu khách hàng chỉ sở hữu một phần hoặc trong một phần thời gian.
- Khi đổi chủ giữa kỳ, số liệu sử dụng kết quả phân bổ còn hiệu lực theo mục 2.3 và hợp đồng thay thế tương ứng.
- Kỳ `total_input_required` chưa xác nhận total không được cộng vào doanh thu hoặc công nợ chính thức; hiển thị riêng cho người có `care.view` khi record nằm trong data scope.
- Các tab áp dụng `care.view` và phạm vi dữ liệu hiện có; không kiểm tra thêm quyền xem tài chính riêng.

Quy tắc hiển thị theo quyền `care.view` tại Hub Khách hàng:

- Không có `care.view`: ẩn hoàn toàn ba tab `CARE`, `Doanh thu thuê` và `Công nợ`, bao gồm nhãn tab, badge, tổng số, nội dung, hyperlink và API dữ liệu tương ứng.
- Có `care.view` và khách hàng nằm trong data scope CARE: hiển thị các tab liên quan CARE cùng toàn bộ số liệu thuộc scope.
- Có `care.view` nhưng khách hàng nằm ngoài data scope CARE: ẩn ba tab; không hiển thị trạng thái rỗng hoặc số `0` làm lộ quan hệ CARE.
- Nếu khách hàng nằm trong scope nhưng thực sự chưa có quan hệ CARE, được hiển thị tab `CARE` với empty state `Khách hàng chưa có dữ liệu CARE`; tab `Doanh thu thuê` và `Công nợ` chỉ hiển thị theo cấu hình sản phẩm hoặc khi có dữ liệu.
- `care.view` cho phép xem cả quan hệ CARE và số tiền trong Tab `Doanh thu thuê`, `Công nợ` thuộc data scope; không có quyền tài chính riêng.
- Không có `care_contract.view`: dữ liệu tổng hợp theo Bất động sản vẫn có thể hiển thị theo `care.view`, nhưng mã/tên hợp đồng và hyperlink Hub Hợp đồng phải bị ẩn hoặc hiển thị dạng văn bản không tương tác theo scope.
- Việc ẩn các tab CARE không ảnh hưởng các tab master data khác của Hub Khách hàng.
- API của từng tab phải kiểm tra quyền và scope trước khi query/tổng hợp; tổng số, badge và kết quả filter không được bao gồm record ngoài quyền xem.

#### 2.6.2. Tab CARE

Tab `CARE` cung cấp danh sách quan hệ giữa khách hàng/chủ nhà và các tài sản CARE.

Chỉ số tối thiểu:

- Tổng số tài sản đang sở hữu.
- Tổng số CARE record liên quan.
- Số hợp đồng đang hiệu lực.
- Số hợp đồng sắp hết hạn.
- Số record kỳ thanh toán chưa trọn chu kỳ đang `total_input_required` trong data scope của người có `care.view`.

Danh sách tối thiểu:

| Cột | Nội dung |
|---|---|
| `Bất động sản` | `product_code`, tên tài sản và hyperlink mở Hub Hàng hóa |
| `CARE` | Mã CARE và hyperlink mở Hub CARE |
| `Quan hệ sở hữu` | Hiện tại, đã kết thúc hoặc đồng sở hữu |
| `Hiệu lực sở hữu` | Ngày bắt đầu/Ngày kết thúc |
| `Tỷ lệ hưởng doanh thu` | Tỷ lệ có hiệu lực |
| `Hợp đồng hiệu lực` | Số hợp đồng đang hiệu lực |
| `Trạng thái vận hành` | Occupied, Vacancy hoặc Pause từ Occupancy Timeline |
| `Chuyên viên phụ trách chính` | `internal_manager_id` của hợp đồng/CARE liên quan |
| `Cần xử lý` | Số cảnh báo hoặc record `total_input_required` thuộc data scope của người có `care.view` |

Mặc định chỉ hiển thị quan hệ sở hữu hiện tại. Bộ lọc `Bao gồm lịch sử` cho phép xem tài sản khách hàng từng sở hữu.

#### 2.6.3. Tab Doanh thu thuê

Tab `Doanh thu thuê` trả lời hai yêu cầu:

- Tổng doanh thu thuê của chủ nhà theo năm.
- Doanh thu thuê theo từng Bất động sản mà khách hàng sở hữu trong năm.

Định nghĩa mặc định:

```text
rental_revenue_of_owner
  = SUM(payment_allocations.amount
        của expected_component có component_type = rent
        và revenue_owner_id = customer_id)
```

- Chỉ sử dụng Actual đã ghi nhận và đã phân bổ vào thành phần tiền thuê.
- Không cộng phí dịch vụ, phí gửi xe, tiền cọc, khoản thu hộ, Actual chưa phân bổ hoặc chi phí vận hành vào `rental_revenue_of_owner`. Chi phí chỉ được khấu trừ tại chỉ số `net_rental_revenue`.
- Doanh thu được ghi nhận vào năm của kỳ doanh thu/Expected nguồn, không theo ngày Actual được nhận. Actual thu muộn cho kỳ năm trước vẫn thuộc doanh thu của năm trước.
- Khi một thành phần được chia cho nhiều chủ hoặc nhiều giai đoạn sở hữu, chỉ tính phần allocation thuộc khách hàng.

Phần tổng hợp đầu tab:

- Bộ chọn năm; mặc định năm hiện tại.
- `Tổng doanh thu thuê năm`.
- Expected Rent của năm để đối chiếu.
- Actual Rent đã xác nhận.
- Chênh lệch Expected Rent và Actual Rent.
- Số Bất động sản tạo doanh thu trong năm.

Danh sách doanh thu theo Bất động sản:

| Cột | Nội dung |
|---|---|
| `Bất động sản` | `product_code`, tên và hyperlink Hub Hàng hóa |
| `CARE` | Mã CARE và hyperlink Hub CARE |
| `Thời gian sở hữu trong năm` | Khoảng ngày khách hàng có quyền hưởng doanh thu |
| `Tỷ lệ hưởng` | Tỷ lệ áp dụng; hiển thị nhiều giai đoạn nếu thay đổi |
| `Hợp đồng` | Số lượng và danh sách hợp đồng nguồn |
| `Expected Rent` | Tổng thành phần tiền thuê phải thu thuộc khách hàng trong năm |
| `Actual Rent` | Tổng Actual đã phân bổ vào tiền thuê thuộc khách hàng |
| `Chênh lệch` | Expected Rent trừ Actual Rent |
| `Tỷ trọng` | Actual Rent của Bất động sản/Tổng Actual Rent năm |

Cho phép drill-down theo chuỗi:

```text
Năm
  -> Bất động sản/CARE
      -> Hợp đồng
          -> Expected Rent Component
              -> Actual và Payment Allocation
```

#### 2.6.4. Tab Công nợ

Tab `Công nợ` trả lời hai yêu cầu:

- Tổng công nợ thuộc chủ nhà theo năm.
- Công nợ theo từng Bất động sản mà khách hàng sở hữu trong năm.

```text
component_outstanding_of_owner
  = MAX(0, component_original_amount
      + component_adjustments
      - component_paid_amount)

annual_outstanding_of_owner
  = SUM(component_outstanding_of_owner
        của các kỳ thuộc năm được chọn
        và revenue_owner_id = customer_id)
```

- Công nợ bao gồm các thành phần phải thu từ người thuê thuộc quyền hưởng của chủ nhà: tiền thuê và các loại phí có `included_in_rent = false`.
- Tiền cọc, phí đã bao gồm trong tiền thuê, Actual chưa phân bổ và record chưa xác nhận total không được cộng vào tổng công nợ này.
- Công nợ phải tính theo từng thành phần trước khi tổng hợp lên kỳ, hợp đồng, Bất động sản và khách hàng.
- Với năm hiện tại, số liệu tính đến thời điểm hiện tại. Với năm quá khứ, số liệu mặc định là trạng thái tại ngày 31/12 của năm được chọn, dựa trên Actual/Adjustment có ngày hiệu lực không sau ngày chốt.

Phần tổng hợp đầu tab:

- Bộ chọn năm; mặc định năm hiện tại.
- `Tổng công nợ năm`.
- Tổng công nợ chưa đến hạn.
- Tổng công nợ quá hạn.
- Số kỳ còn nợ.
- Số Bất động sản có công nợ.

Danh sách công nợ theo Bất động sản:

| Cột | Nội dung |
|---|---|
| `Bất động sản` | `product_code`, tên và hyperlink Hub Hàng hóa |
| `CARE` | Mã CARE và hyperlink Hub CARE |
| `Thời gian sở hữu trong năm` | Khoảng ngày khách hàng có quyền hưởng công nợ |
| `Hợp đồng` | Số lượng và danh sách hợp đồng liên quan |
| `Phải thu` | Tổng Expected sau Adjustment thuộc khách hàng |
| `Đã thu` | Tổng Actual đã phân bổ thuộc khách hàng |
| `Còn phải thu` | Tổng component outstanding |
| `Quá hạn` | Số tiền đã quá hạn |
| `Số kỳ còn nợ` | Số kỳ có component outstanding lớn hơn 0 |
| `Kỳ quá hạn lâu nhất` | Hạn thanh toán và số ngày quá hạn lớn nhất |
| `Chuyên viên phụ trách chính` | Người phụ trách hợp đồng có công nợ |

Cho phép drill-down đến từng hợp đồng, kỳ, thành phần tiền thuê/phí, Actual và lịch sử phân bổ.

#### 2.6.5. Bộ lọc và phân quyền

Các tab hỗ trợ tối thiểu:

- Năm.
- Bất động sản.
- CARE record.
- Hợp đồng.
- Quan hệ sở hữu hiện tại hoặc lịch sử.
- Trạng thái hợp đồng.
- Có/không có công nợ.
- Có/không có khoản quá hạn.
- Chuyên viên phụ trách chính.

Quyền:

- Người có `care.view` được xem dữ liệu CARE trong data scope được cấp; vai trò Admin không tạo ngoại lệ quyền.
- Chuyên viên phụ trách chính chỉ xem dữ liệu trong phạm vi hợp đồng/CARE được giao khi có `care.view`.

- Không có quyền xem tài chính riêng; số tiền được hiển thị khi người dùng có quyền Xem của Hub tương ứng và dữ liệu nằm trong scope.
- Hyperlink chỉ hoạt động khi người dùng có quyền xem bản ghi đích.

#### 2.6.6. Cập nhật dữ liệu

Ba tab và Section `Đối tác CARE` phải được làm mới theo dữ liệu liên quan khi có một trong các thay đổi:

- Tạo, kích hoạt, chấm dứt hoặc thay thế hợp đồng.
- Thay đổi chủ sở hữu hoặc tỷ lệ hưởng doanh thu.
- Tạo, xác nhận hoặc Adjustment Expected.
- Xác nhận total kỳ thanh toán chưa trọn chu kỳ.
- Ghi nhận hoặc phân bổ Actual.
- Thay đổi trạng thái công nợ/quá hạn.
- Thay đổi Chuyên viên phụ trách chính.
- Thêm, sửa hoặc ngừng hiệu lực quan hệ `contract_partner`.

Các tổng số là dữ liệu tính toán từ bản ghi nguồn, không cho nhập tay tại Hub Khách hàng.

#### 2.6.7. Section Đối tác CARE

Section `Đối tác CARE` hiển thị các hợp đồng và CARE mà khách hàng hiện tại được tham chiếu bởi `contract_partner.partner_id = customer_id`.

Nguyên tắc:

- Section chỉ thể hiện quan hệ thông tin; không hiển thị hoặc tính tỷ lệ chia, lợi nhuận, số phải trả, công nợ hoặc kỳ đối soát tài chính với đối tác.
- Không yêu cầu hồ sơ khách hàng có vai trò hoặc phân loại `partner`.
- Quan hệ đối tác không làm thay đổi vai trò, master data hoặc quyền truy cập của khách hàng.
- Mặc định hiển thị các quan hệ `active` có hiệu lực tại ngày hiện tại; bộ lọc `Bao gồm lịch sử` cho phép xem quan hệ `inactive` hoặc đã hết hiệu lực.
- Một hợp đồng chỉ xuất hiện một lần cho mỗi quan hệ đối tác và vai trò có hiệu lực; không gộp các vai trò khác nhau thành một dòng.
- Dữ liệu lấy trực tiếp từ `contract_partner`, hợp đồng và CARE liên quan; không sao chép vào hồ sơ khách hàng.

Chỉ số tối thiểu:

- Tổng số CARE có quan hệ đối tác đang hiệu lực.
- Tổng số hợp đồng có quan hệ đối tác đang hiệu lực.
- Số quan hệ theo từng vai trò đối tác.

Danh sách tối thiểu:

| Cột | Nội dung và quy tắc |
|---|---|
| `CARE` | Mã CARE; hyperlink mở Hub CARE nếu người dùng có `care.view` và record nằm trong data scope |
| `Hợp đồng` | Mã hợp đồng; hyperlink mở Hub Hợp đồng nếu người dùng có `care_contract.view` và record nằm trong data scope |
| `Hàng hóa` | `product_code`; hyperlink mở Hub Hàng hóa nếu người dùng có quyền xem |
| `Vai trò đối tác` | Vai trò từ `partner_role`: nguồn bàn giao, vận hành, giới thiệu, phối hợp hoặc khác |
| `Hiệu lực` | `effective_from` và `effective_to` |
| `Trạng thái` | `active` hoặc `inactive` |
| `Mã tham chiếu` | `reference_code` nếu có |
| `Tài liệu` | Tài liệu liên quan khi người dùng có `care.view` và record nằm trong data scope |
| `Ghi chú` | `note` được hiển thị bằng `care.view` trong data scope |

Quyền và bảo mật:

- Không có `care.view`: ẩn toàn bộ Section `Đối tác CARE`, bao gồm nhãn, số đếm, empty state và API dữ liệu.
- Có `care.view`: chỉ tính và hiển thị CARE/hợp đồng nằm trong data scope của người dùng.
- Không có `care_contract.view`: có thể hiển thị quan hệ CARE nếu đủ quyền, nhưng mã hợp đồng chỉ là văn bản thường và không mở Hub Hợp đồng.
- Các số đếm và kết quả lọc không được bao gồm bản ghi ngoài quyền xem.
- Section không hiển thị số tiền; dữ liệu quan hệ được kiểm soát bằng `care.view` và data scope.
- Nếu người dùng có `care.view` nhưng khách hàng không có quan hệ đối tác, hiển thị empty state `Khách hàng chưa được gắn làm đối tác của hợp đồng CARE nào`.
- API phải kiểm tra quyền và data scope trước khi trả dữ liệu; frontend không được tải dữ liệu ngoài scope rồi chỉ ẩn bằng giao diện.

## 3. Tách lớp nghiệp vụ

### 3.1. Sale layer

Sale chịu trách nhiệm:

- Tạo và chăm sóc lead/người thuê.
- Tìm và đề xuất tài sản phù hợp.
- Tạo deal thuê.
- Đàm phán và cập nhật tiến độ deal.
- Chuyển deal sang trạng thái `Đã chốt`.
- Gửi yêu cầu tạo nguồn hàng cho thuê mới khi tài sản được gửi trực tiếp từ chủ nhà hoặc từ nguồn khác.

Sale không thực hiện:

- Hạch toán dòng tiền.
- Xác nhận thanh toán.
- Quản lý công nợ kế toán.
- Thay đổi dữ liệu tài chính đã phát sinh.
- Xác lập thông tin đối tác chính thức trên hợp đồng.

### 3.2. Finance / Rental layer

Finance / Rental là lớp tài khoản và nghiệp vụ độc lập, kết hợp kế toán với vận hành cho thuê.

Finance / Rental chịu trách nhiệm:

- Tiếp nhận deal đã chốt từ Sale.
- Kiểm tra tài sản, chủ nhà, người thuê và điều kiện bàn giao.
- Nhập và kích hoạt hợp đồng thuê.
- Lưu file hợp đồng và phụ lục.
- Thiết lập lịch giá và kỳ thanh toán.
- Sinh và quản lý Expected Cashflow.
- Ghi nhận Actual Cashflow và phân bổ thanh toán.
- Theo dõi công nợ phải thu/phải trả.
- Quản lý chi phí vận hành chi tiết theo kỳ/giao dịch (phase sau).
- Theo dõi hiệu quả khai thác tài sản.
- Lưu trữ và tra cứu thông tin đối tác liên quan đến hợp đồng.
- Lập báo cáo kế toán và báo cáo vận hành.

Tài khoản Finance / Rental phải được tách riêng với tài khoản Sale và áp dụng quyền theo vai trò. Người dùng Finance/Rental là nhân sự nội bộ làm việc trên CRM/CARE chính theo phạm vi được giao. Phase hiện tại không tạo tài khoản, Partner Portal hoặc nhóm quyền riêng cho nhân sự của đối tác.

## 4. Luồng bàn giao Sale sang Finance / Rental

```text
SALE
  |
  |- Tạo deal thuê
  |- Hoàn tất đàm phán
  |- Chuyển trạng thái "Đã chốt"
  |     hoặc gửi yêu cầu tạo nguồn hàng cho thuê mới
  v
FINANCE / RENTAL
  |
  |- Kiểm tra dữ liệu bàn giao
  |- Liên kết/tạo CARE record theo tài sản
  |- Nhập hợp đồng thuê
  |- Lưu file hợp đồng
  |- Thiết lập lịch giá và kỳ thanh toán
  |- Kích hoạt hợp đồng
  |- Theo dõi dòng tiền và công nợ
  `- Theo dõi hiệu quả và thông tin đối tác
```

### 4.1. Dữ liệu bàn giao tối thiểu

- Deal đã chốt.
- Tài sản có mã hợp lệ hoặc yêu cầu tạo tài sản mới.
- Chủ nhà.
- Người thuê.
- Giá thuê đã thỏa thuận.
- Thời hạn thuê dự kiến.
- Tiền đặt cọc.
- Chu kỳ và hạn thanh toán.
- Phí môi giới hoặc các khoản chia sẻ liên quan.
- Hồ sơ/tài liệu đính kèm.
- Nhân viên Sale phụ trách.

### 4.2. Trạng thái bàn giao

- `Chưa bàn giao`.
- `Chờ Finance/Rental tiếp nhận`.
- `Cần bổ sung thông tin`.
- `Đã tiếp nhận`.
- `Đã tạo hợp đồng`.
- `Đã kích hoạt vận hành`.

Finance/Rental có quyền từ chối tiếp nhận và trả lại Sale kèm lý do nếu dữ liệu chưa đủ.

## 5. Hợp đồng và lịch giá

- Module hợp đồng thuê phải hỗ trợ hai luồng tạo hợp đồng:
  1. Tạo từ Deal đã chốt.
  2. Tạo trực tiếp, không qua Deal.
- Một CARE record có nhiều hợp đồng theo thời gian.
- Một hợp đồng có nhiều giai đoạn giá.
- Không sử dụng một mức giá cố định cho toàn bộ thời hạn hợp đồng.
- Các giai đoạn giá không được chồng lấn và phải nằm trong thời hạn hợp đồng.
- Điều chỉnh điều khoản giá tương lai phải đi qua Phụ lục và tạo dòng Rent Schedule mới; Adjustment chỉ xử lý Expected đã sinh, không sửa Rent Schedule.
- File hợp đồng và phụ lục phải có phiên bản, người tải lên và thời điểm tải lên.

### 5.1. Luồng 1 - Tạo hợp đồng từ Deal đã chốt

Điều kiện:

- Deal thuộc loại giao dịch thuê.
- Deal đã chuyển sang trạng thái `Đã chốt`.
- Deal đã liên kết với tài sản, chủ nhà và người thuê trong master data.
- Deal chưa được dùng để tạo một hợp đồng thuê còn hiệu lực, trừ trường hợp nghiệp vụ cho phép tạo phụ lục hoặc hợp đồng thay thế.

Khi Finance/Rental chọn `Tạo hợp đồng từ Deal`, hệ thống phải:

1. Kế thừa `deal_id`, tài sản, chủ nhà, người thuê và nhân viên Sale phụ trách.
2. Kế thừa các điều khoản đã chốt như giá thuê, tiền đặt cọc, thời hạn và chu kỳ thanh toán nếu có.
3. Cho phép Finance/Rental kiểm tra và hoàn thiện dữ liệu còn thiếu.
4. Không tự động ghi đè master data khi thông tin trên Deal khác dữ liệu hiện tại.
5. Lưu nguồn tạo hợp đồng là `deal` và bắt buộc có `source_deal_id`.
6. Cập nhật trạng thái bàn giao sau khi hợp đồng được tạo/kích hoạt.
7. Liên kết hợp đồng vào CARE record hiện có của tài sản hoặc tạo CARE record nếu chưa có.

### 5.2. Luồng 2 - Tạo hợp đồng trực tiếp

Luồng này dùng cho hợp đồng phát sinh ngoài quy trình Sale, ví dụ:

- Hợp đồng được chủ nhà gửi trực tiếp.
- Hợp đồng cũ được nhập để quản lý vận hành.
- Hợp đồng do đối tác hoặc nguồn khác bàn giao.
- Hợp đồng được ký mà không có Deal trên CRM.

Khi Finance/Rental chọn `Tạo hợp đồng trực tiếp`, hệ thống phải:

1. Không yêu cầu `deal_id`.
2. Bắt buộc người dùng chọn tài sản từ master data.
3. Tự động lấy chủ nhà có hiệu lực tại ngày bắt đầu hợp đồng từ lịch sử sở hữu của tài sản và cho phép xác nhận lại.
4. Bắt buộc chọn người thuê từ master data; nếu chưa tồn tại phải tạo hồ sơ master trước khi hoàn tất hợp đồng.
5. Yêu cầu nhập nguồn hợp đồng, lý do tạo trực tiếp và người/đơn vị bàn giao.
6. Lưu nguồn tạo hợp đồng là `direct`; `source_deal_id` để trống.
7. Liên kết hợp đồng vào CARE record hiện có hoặc tạo CARE record cho tài sản nếu chưa có.
8. Đi qua quy trình kiểm tra/kích hoạt của Finance/Rental như hợp đồng tạo từ Deal.

### 5.3. Liên kết master data bắt buộc

Dù được tạo theo luồng nào, hợp đồng thuê phải liên kết với:

- `product_id`: tài sản trong List hàng hóa.
- `owner_id`: chủ nhà trong List khách hàng.
- `tenant_id`: người thuê trong List khách hàng.
- `care_record_id`: hồ sơ CARE của tài sản.

#### 5.3.1. Tự động gắn hợp đồng vào CARE của tài sản

Khi người dùng chọn `product_id` và tạo hợp đồng thuê, hệ thống phải tự động gắn hợp đồng vào CARE record của chính tài sản đó cho mọi luồng tạo hợp đồng:

- Tạo hợp đồng từ Deal đã chốt.
- Tạo hợp đồng trực tiếp, không qua Deal.

Quy tắc:

- Người dùng không phải chọn hoặc gắn CARE record thủ công.
- Hệ thống tra cứu CARE record theo `product_id`.
- Nếu tài sản đã có CARE record, hợp đồng được liên kết vào record hiện có.
- Nếu tài sản chưa có CARE record, hệ thống tự động tạo một CARE record cho tài sản rồi liên kết hợp đồng, kể cả khi hợp đồng còn ở trạng thái Nháp; không chờ hợp đồng chuyển sang hiệu lực.
- Việc tạo hợp đồng và tự động tạo CARE phải nằm trong cùng một transaction. Nếu tạo hợp đồng thất bại, hệ thống phải rollback CARE vừa tạo để không để lại record rỗng ngoài ý muốn.
- Mỗi hợp đồng chỉ được liên kết với một CARE record tại một thời điểm.
- CARE record được liên kết phải thuộc đúng `product_id` của hợp đồng.
- Không tạo CARE record mới nếu tài sản đã có CARE record.
- Hợp đồng phải xuất hiện ngay trong danh sách hợp đồng của CARE tài sản, kể cả khi đang ở trạng thái Nháp; trạng thái hợp đồng phải được hiển thị rõ.
- Số lượng hợp đồng trên CARE được hệ thống tính lại từ các hợp đồng đang liên kết, không nhập tay.
- Nếu đổi tài sản khi hợp đồng còn ở trạng thái Nháp, hệ thống tự động gỡ liên kết CARE cũ, gắn sang CARE của tài sản mới và ghi audit.
- Khi hợp đồng đã kích hoạt, không được đổi `product_id` trực tiếp; phải tạo hợp đồng thay thế hoặc thực hiện nghiệp vụ phù hợp đã được đặc tả để bảo toàn dòng tiền và lịch sử, không dùng phê duyệt để bỏ qua quy tắc khóa.
- Xóa/hủy bản nháp không xóa CARE record hoặc các hợp đồng khác của tài sản.
- Hủy, hết hạn hoặc chấm dứt hợp đồng chỉ cập nhật trạng thái trong CARE, không gỡ hợp đồng khỏi lịch sử tài sản.

Không cho phép lưu hợp đồng chính thức chỉ bằng tên nhập tự do. Tên, số điện thoại và địa chỉ có thể được lưu dưới dạng snapshot của thời điểm ký, nhưng ID master vẫn bắt buộc.

Nếu thông tin trên hợp đồng khác master data, hệ thống phải:

- Hiển thị cảnh báo sai khác.
- Cho phép người có quyền cập nhật master data qua quy trình riêng.
- Không tự động sửa master data chỉ vì người dùng lưu hợp đồng.
- Lưu snapshot thông tin pháp lý được sử dụng trên hợp đồng để bảo toàn lịch sử.

### 5.4. Kiểm tra trùng và liên kết

Trước khi tạo hoặc kích hoạt hợp đồng, hệ thống phải kiểm tra:

- Trùng số hợp đồng.
- Trùng file hoặc mã tham chiếu từ đối tác.
- Người thuê và chủ nhà có hồ sơ master trùng hay không.
- Deal đã được chuyển thành hợp đồng trước đó hay chưa.

Các hợp đồng cùng liên kết với một tài sản được phép trùng thời gian. Hệ thống chỉ hiển thị danh sách và số lượng hợp đồng hiện có trên tài sản để người dùng tham khảo, không coi đây là xung đột và không dùng làm điều kiện chặn.

Hợp đồng trực tiếp phải có `created_by`, `created_at`, `source_type`, `source_note` và thông tin đơn vị bàn giao để phục vụ audit.

### 5.5. Mô hình dữ liệu nguồn hợp đồng

```text
contract_source_type = deal | direct

Nếu source_type = deal:
  source_deal_id = bắt buộc
  direct_source_type = null

Nếu source_type = direct:
  source_deal_id = null
  direct_source_type = owner | partner | legacy_import | other
  source_note = bắt buộc
```

### 5.6. Lịch giá thuê - Rent/Price Schedule

#### 5.6.1. Nguyên tắc

- Không sử dụng một trường `rent_price` cố định làm nguồn tính toán cho toàn bộ thời hạn hợp đồng.
- Một hợp đồng thuê có thể có một hoặc nhiều giai đoạn giá; mỗi giai đoạn là một bản ghi Rent Schedule độc lập.
- Expected Cashflow, công nợ và báo cáo sử dụng dòng giá đã áp dụng và có hiệu lực trong khoảng doanh thu thực tế.
- Không sửa đè dòng giá đã áp dụng. Khi giá thay đổi, phải giữ giai đoạn cũ và tạo dòng mới qua Phụ lục.
- Rent Schedule không có gửi duyệt, người duyệt, chờ duyệt, đã duyệt hoặc từ chối.
- Tách riêng trạng thái dữ liệu của dòng giá, trạng thái validation của toàn lịch giá và trạng thái thời gian hiển thị; không gộp các khái niệm này vào một field.
- Mọi thay đổi phải lưu lịch sử, nguồn thay đổi, người thực hiện, thời gian và giá trị trước/sau.

#### 5.6.2. Dữ liệu và trạng thái dòng Rent Schedule

Mỗi bản ghi `rent_schedule` lưu tối thiểu:

- `id`, `contract_id`.
- `effective_from`, `effective_to`.
- `amount`, `currency`, `billing_unit`.
- `adjustment_type`, `adjustment_value`, `base_schedule_id` nếu có.
- `reason`.
- `source_type = contract | appendix` và `source_id` tương ứng.
- `appendix_id` khi nguồn là Phụ lục.
- `record_status`.
- `created_by`, `created_at`, `updated_by`, `updated_at`.
- `applied_by`, `applied_at` khi dòng giá được áp dụng.

Trạng thái dữ liệu:

```text
draft    = Nháp
applied  = Đã áp dụng
```

Quy tắc:

- `draft`: được sửa hoặc xóa khi hợp đồng/Phụ lục nguồn còn Nháp; chưa được dùng để sinh Expected chính thức.
- `applied`: là dữ liệu giá đã trở thành một phần của hợp đồng; chỉ đọc, không sửa hoặc xóa trực tiếp.
- `draft -> applied` chỉ xảy ra trong transaction kích hoạt/chuyển Chờ bắt đầu của hợp đồng hoặc transaction áp dụng Phụ lục.
- `applied` không có nghĩa là đã được phê duyệt; đây là trạng thái nghiệp vụ cho biết dòng giá đã được áp dụng.
- Không có trạng thái `pending_approval`, `approved` hoặc `rejected`.

Loại điều chỉnh `adjustment_type` tối thiểu gồm:

```text
initial             = Giá ban đầu
agreement_fixed     = Mức giá cố định theo thỏa thuận
appendix_fixed      = Mức giá cố định theo phụ lục
percentage_increase = Tăng/giảm theo phần trăm
amount_increase     = Tăng/giảm một số tiền cố định
periodic_review     = Điều chỉnh theo kỳ đánh giá
other               = Loại khác
```

#### 5.6.3. Trạng thái validation của toàn lịch giá

`rent_schedule_validation_status` là field tính toán ở cấp hợp đồng:

```text
missing     = Chưa có dòng Rent Schedule
incomplete  = Đã có dữ liệu nhưng thiếu field hoặc chưa bao phủ đủ khoảng cần tính tiền
valid       = Đầy đủ và vượt qua toàn bộ validation
invalid     = Có dữ liệu vi phạm quy tắc
```

Trạng thái được tính lại khi thêm, sửa, xóa dòng Nháp; thay đổi thời hạn/ngày tính tiền của hợp đồng; hoặc thay đổi Phụ lục giá Nháp. `valid` là điều kiện bắt buộc để kích hoạt/chuyển `pending_start` và để áp dụng Phụ lục giá.

#### 5.6.4. Ví dụ lịch giá

Hợp đồng ba năm với mức giá xác định trước:

| Hiệu lực từ | Hiệu lực đến | Giá thuê | Loại điều chỉnh |
|---|---|---:|---|
| 01/01/2026 | 31/12/2026 | 20.000.000/tháng | Giá ban đầu |
| 01/01/2027 | 31/12/2027 | 22.000.000/tháng | Theo thỏa thuận |
| 01/01/2028 | 31/12/2028 | 24.000.000/tháng | Theo thỏa thuận |

Hợp đồng tăng 10% từ năm thứ ba:

```text
Giai đoạn 1:
  effective_from = ngày bắt đầu hợp đồng
  effective_to   = hết năm thứ hai
  amount         = 25.000.000/tháng
  adjustment_type = initial

Giai đoạn 2:
  effective_from = đầu năm thứ ba
  effective_to   = ngày kết thúc hợp đồng
  adjustment_type = percentage_increase
  adjustment_value = 10%
  base_schedule_id = giai đoạn 1
  amount = 27.500.000/tháng
```

Hệ thống lưu cả công thức điều chỉnh và số tiền đã tính ra để báo cáo lịch sử không thay đổi khi quy tắc cấu hình thay đổi sau này.

#### 5.6.5. Quy tắc kiểm tra dữ liệu

- Khoảng hiệu lực phải nằm trong thời hạn tính tiền của hợp đồng.
- `effective_from` không được sau `effective_to`.
- Các giai đoạn giá dùng cho cùng một khoảng nghĩa vụ không được chồng lấn.
- Không được để khoảng trống giá trong thời gian hợp đồng có nghĩa vụ thu tiền, trừ khoảng được cấu hình miễn/giảm tiền thuê hợp lệ.
- Mức giá phải lớn hơn hoặc bằng `0`; giá bằng `0` bắt buộc có lý do.
- Điều chỉnh theo phần trăm/số tiền phải xác định dòng giá cơ sở.
- `appendix_id` bắt buộc khi `source_type = appendix` hoặc `adjustment_type = appendix_fixed`.
- Không cho xóa dòng `applied`, dòng đã dùng để sinh Expected hoặc đã có Actual liên quan.
- Validation phải chỉ rõ dòng, khoảng thời gian và nguyên nhân; không chỉ trả về trạng thái `invalid` chung.

#### 5.6.6. Kiểm tra và áp dụng lịch giá ban đầu

Khi hợp đồng còn `draft`, người dùng có `care_contract.update` được nhập/sửa/xóa các dòng Rent Schedule Nháp. `Lưu nháp` cho phép lịch giá `missing`, `incomplete` hoặc `invalid` và chưa sinh Expected chính thức.

Khi chọn `Kiểm tra & kích hoạt`, hệ thống:

1. Kiểm tra `care_contract.update`, data scope và phiên bản mới nhất của hợp đồng.
2. Tính lại `rent_schedule_validation_status` cùng validation của master data, file hợp đồng, Payment Schedule và field bắt buộc.
3. Nếu có lỗi, giữ hợp đồng/Rent Schedule ở `draft`, hiển thị lỗi tại đúng field/dòng và không mở bước xác nhận.
4. Nếu hợp lệ, mở modal xác nhận ngắn hiển thị hợp đồng, thời hạn, ngày bắt đầu tính tiền, số dòng giá, giá đầu tiên, số kỳ dự kiến và các cảnh báo không chặn.
5. Người dùng chọn `Kích hoạt` nếu ngày bắt đầu đã đến hoặc `Xác nhận & chuyển Chờ bắt đầu` nếu ngày bắt đầu ở tương lai.

Trong cùng một transaction idempotent:

- Hợp đồng chuyển `active` hoặc `pending_start` theo ngày bắt đầu.
- Toàn bộ dòng Rent Schedule Nháp hợp lệ chuyển `applied`, lưu `applied_by`, `applied_at`.
- Hợp đồng `active` sinh Expected theo quy tắc hiện có. Hợp đồng `pending_start` chưa sinh Expected chính thức cho đến khi job kích hoạt tại ngày bắt đầu.
- Lưu `activated_by`, `activated_at` khi hợp đồng thực sự chuyển `active`.
- Ghi audit và lịch sử hợp đồng/Rent Schedule trước-sau.

Nếu một bước lỗi, toàn bộ transaction rollback; không để hợp đồng đã kích hoạt nhưng Rent Schedule còn Nháp hoặc ngược lại. Không có bước phê duyệt hợp đồng/Rent Schedule và không có quyền phê duyệt riêng.

#### 5.6.7. Sinh Expected Cashflow

Khi sinh kỳ phải thu, hệ thống:

1. Xác định khoảng thời gian của kỳ thanh toán.
2. Chỉ đối chiếu các dòng Rent Schedule `applied` có hiệu lực trong khoảng đó.
3. Đối chiếu điều khoản hợp đồng, thời gian tính tiền và các miễn/giảm hoặc Adjustment hợp lệ.
4. Tính số tiền Expected theo mức giá thực tế của từng khoảng.
5. Lưu `rent_schedule_id` trên từng dòng Expected để truy xuất nguồn giá.

Nếu kỳ thanh toán đi qua nhiều dòng giá, ưu tiên tách thành nhiều Expected Component theo từng giai đoạn; chỉ dùng prorata theo số ngày khi hợp đồng đã cấu hình cách tính này.

Occupancy Timeline không tham gia công thức sinh hoặc tính lại Expected. Trạng thái `Occupied`, `Vacancy` hoặc `Pause` chỉ phản ánh vận hành thực tế và phục vụ KPI/cảnh báo vận hành; việc dừng, giảm hoặc không phát sinh nghĩa vụ phải xuất phát từ hợp đồng, ngày dừng nghĩa vụ, Phụ lục hoặc Adjustment hợp lệ.

Không lấy giá hiển thị hiện tại để tính lại kỳ lịch sử và không dùng dòng Rent Schedule Nháp để sinh Expected.

#### 5.6.8. Thay đổi giá sau khi hợp đồng đã kích hoạt

- Hợp đồng `active/expiring` không được sửa Rent Schedule trực tiếp.
- Thay đổi điều khoản giá tương lai phải đi qua Phụ lục loại `Điều chỉnh giá` theo mục 12.2.3.
- Phụ lục Nháp tạo/cập nhật các dòng Rent Schedule `draft` liên kết `appendix_id`; chưa thay đổi dữ liệu đang áp dụng.
- Khi áp dụng Phụ lục, hệ thống rút ngắn `effective_to` của dòng cũ nếu cần, tạo/áp dụng dòng mới và lưu toàn bộ trước-sau trong cùng transaction.
- Expected chưa có Actual và chưa khóa được tính lại theo Phụ lục. Kỳ đã có Actual xử lý chênh lệch bằng Adjustment `applied` theo luồng Phụ lục; không sửa Actual hoặc Payment Allocation. Chặn áp dụng nếu thay đổi làm `component_final_amount < component_paid_amount`.
- Kỳ đã khóa phải mở khóa trước khi áp dụng Phụ lục ảnh hưởng giá.
- Adjustment độc lập chỉ điều chỉnh Expected đã sinh; không tạo, sửa hoặc chuyển trạng thái Rent Schedule.
- Nếu Phụ lục đã áp dụng sai, tạo Phụ lục mới liên kết `related_appendix_id`; không sửa hoặc đảo dòng Rent Schedule `applied` cũ.

#### 5.6.9. Hiển thị và báo cáo

Tab `Lịch giá` hiển thị tối thiểu:

- Khoảng hiệu lực, mức giá, tiền tệ và đơn vị tính.
- Loại/công thức điều chỉnh và dòng giá cơ sở.
- Nguồn `Hợp đồng` hoặc `Phụ lục`, kèm liên kết nguồn.
- Trạng thái dữ liệu `Nháp/Đã áp dụng`.
- Trạng thái thời gian được tính theo ngày xem: `Tương lai`, `Đang áp dụng` hoặc `Đã kết thúc`.
- Người/thời gian tạo, áp dụng.
- Số kỳ Expected đã sinh từ dòng giá.

Báo cáo doanh thu, công nợ, lợi nhuận và hiệu quả tài sản phải truy ngược được theo chuỗi:

```text
Báo cáo -> Expected -> Rent Schedule applied -> Hợp đồng/Phụ lục
```

Giá thuê hiện tại trên màn CARE chỉ là giá từ dòng Rent Schedule `applied` có hiệu lực tại ngày xem và không thay thế lịch giá đầy đủ.

### 5.7. Contract Data Dictionary

#### 5.7.1. Nguyên tắc

- `contracts` chỉ lưu định danh, các bên, thời hạn và điều khoản nền.
- Giá thuê theo thời gian thuộc `rent_schedules`; dòng tiền thuộc các bảng Expected/Actual; trạng thái khai thác thuộc `occupancy_timeline`.
- Tài sản, chủ nhà và người thuê phải liên kết master data bằng ID.
- Thông tin pháp lý tại thời điểm ký phải được lưu snapshot để master data thay đổi không làm sai lịch sử.
- Hợp đồng phải vượt qua validation và được người có `care_contract.update` kích hoạt trước khi sinh Expected hoặc cập nhật vận hành theo quy tắc; không có bước phê duyệt hợp đồng riêng.

#### 5.7.2. Định danh và nguồn hợp đồng

| Trường | Kiểu | Bắt buộc | Nguồn nhập | Quy tắc |
|---|---|---:|---|---|
| `id` | ID | Có | Hệ thống | Khóa chính, không thay đổi |
| `contract_code` | String | Có | Hệ thống | Mã duy nhất nội bộ |
| `contract_number` | String | Có | Finance/Rental | Số trên hợp đồng; kiểm tra trùng |
| `contract_name` | String | Không | Finance/Rental | Tên hiển thị |
| `contract_type` | Enum | Có | Finance/Rental | `new`, `renewal`, `replacement`, `extension`, `legacy` |
| `source_type` | Enum | Có | Hệ thống | `deal` hoặc `direct` |
| `source_deal_id` | ID | Có điều kiện | Hệ thống | Bắt buộc khi tạo từ Deal |
| `direct_source_type` | Enum | Có điều kiện | Finance/Rental | `owner`, `partner`, `legacy_import`, `other` |
| `source_note` | Text | Có điều kiện | Finance/Rental | Bắt buộc khi tạo trực tiếp |

| `parent_contract_id` | ID | Có điều kiện | Finance/Rental | Hợp đồng gốc khi gia hạn/thay thế |
| `care_record_id` | ID | Có | Hệ thống | CARE record của tài sản |

#### 5.7.3. Liên kết master data

| Trường | Kiểu | Bắt buộc | Nguồn nhập | Quy tắc |
|---|---|---:|---|---|
| `product_id` | ID | Có | Chọn từ List hàng hóa | Tài sản cho thuê |
| `owner_id` | ID | Có | Tự lấy từ tài sản, Finance xác nhận | Chủ nhà trong List khách hàng |
| `tenant_id` | ID | Có | Chọn từ List khách hàng | Người/công ty thuê |
| `asset_snapshot_id` | ID | Có | Hệ thống | Snapshot tài sản tại thời điểm ký |
| `owner_snapshot_id` | ID | Có | Hệ thống | Snapshot chủ nhà tại thời điểm ký |
| `tenant_snapshot_id` | ID | Có | Hệ thống | Snapshot người thuê tại thời điểm ký |
| `internal_manager_id` | ID | Có | Finance/Admin | Chuyên viên phụ trách chính của hợp đồng; trường này phục vụ phân công và data scope, không tự cấp quyền xác nhận total |
| `sale_owner_id` | ID | Không | Kế thừa Deal | Sale phụ trách giao dịch |


Không được kích hoạt hợp đồng khi thiếu `product_id`, `owner_id`, `tenant_id` hoặc `care_record_id`.

#### 5.7.4. Snapshot pháp lý của các bên

Mỗi snapshot chủ nhà/người thuê cần có:

| Trường | Kiểu | Bắt buộc | Ghi chú |
|---|---|---:|---|
| `legal_name` | String | Có | Tên cá nhân/pháp nhân trên hợp đồng |
| `party_type` | Enum | Có | `individual`, `organization` |
| `identity_number` | String mã hóa | Theo loại bên | CCCD/hộ chiếu/mã doanh nghiệp |
| `tax_code` | String | Không | Mã số thuế |
| `issue_date`, `issue_place` | Date/String | Không | Thông tin cấp giấy tờ |
| `registered_address` | Text | Có | Địa chỉ pháp lý |
| `contact_address` | Text | Không | Địa chỉ nhận thông báo |
| `representative_name` | String | Có điều kiện | Đại diện ký của tổ chức |
| `representative_title` | String | Có điều kiện | Chức vụ người đại diện |
| `phone`, `email` | String | Không | Thông tin liên hệ khi ký |
| `bank_account_name` | String mã hóa | Không | Chủ tài khoản |
| `bank_account_number` | String mã hóa | Không | Số tài khoản |
| `bank_name` | String | Không | Ngân hàng |

Snapshot không tự thay đổi theo master data. Người có `care_contract.view` được xem dữ liệu định danh và ngân hàng trong data scope; không có quyền field riêng, và truy cập phải được audit.

#### 5.7.5. Phạm vi tài sản thuê

| Trường | Kiểu | Bắt buộc | Ghi chú |
|---|---|---:|---|
| `rental_scope_type` | Enum | Không | Mô tả tham khảo: `whole_asset`, `partial_asset`, `room`, `floor`, `area`, `other` |
| `rental_scope_description` | Text | Không | Mô tả tự do phạm vi ghi trên hợp đồng; không dùng để kiểm tra sức chứa hoặc giới hạn số hợp đồng |
| `rental_area`, `rental_area_unit` | Decimal/Enum | Không | Diện tích thuê |
| `usage_purpose` | Enum/String | Có | Ở, văn phòng, thương mại... |
| `maximum_occupants` | Integer | Không | Số người sử dụng tối đa |
| `included_furniture` | Relation | Không | Nội thất/thiết bị bàn giao |
| `parking_entitlement` | Relation/Text | Không | Quyền sử dụng chỗ đỗ xe |
| `other_entitlements` | Text | Không | Tiện ích/quyền khác |

Một tài sản có thể có nhiều hợp đồng thuê đồng thời mà không cần mô hình `rental_units`. Nếu hợp đồng có ghi phòng, tầng, khu vực hoặc diện tích thuê, thông tin này chỉ được lưu dưới dạng mô tả nghiệp vụ của hợp đồng.

Quy tắc quản lý số hợp đồng:

- Chỉ cần liên kết mỗi hợp đồng với `product_id` và CARE record tương ứng.
- Không yêu cầu khai báo số phòng hoặc danh sách đơn vị cho thuê trước khi nhập hợp đồng.
- Không có giới hạn tối đa số hợp đồng trên một tài sản.
- Không kiểm tra số hợp đồng so với số phòng, sức chứa, diện tích hoặc công suất khai thác.
- Không coi các hợp đồng trùng thời gian hoặc trùng mô tả phạm vi thuê là lỗi chặn.
- CARE phải tổng hợp được tổng số hợp đồng, số hợp đồng đang hiệu lực, sắp hết hạn, đã hết hạn/chấm dứt và cho phép mở danh sách chi tiết.
- Chi phí dùng chung vẫn có thể phân bổ cho nhiều hợp đồng theo quy tắc phân bổ được khai báo riêng.

#### 5.7.6. Thời hạn

| Trường | Kiểu | Bắt buộc | Ghi chú |
|---|---|---:|---|
| `signed_date` | Date | Có | Ngày ký |
| `effective_date` | Date | Có | Ngày có hiệu lực pháp lý |
| `lease_start_date` | Date | Có | Ngày bắt đầu thuê |
| `lease_end_date` | Date | Có | Ngày kết thúc theo hợp đồng |
| `actual_handover_date` | Date | Không | Ngày bàn giao thực tế |
| `actual_move_in_date` | Date | Không | Ngày bắt đầu sử dụng thực tế |
| `actual_termination_date` | Date | Không | Ngày kết thúc thực tế |
| `notice_period_days` | Integer | Không | Số ngày báo trước |
| `renewal_type` | Enum | Có | `none`, `manual`, `automatic`, `negotiated` |
| `renewal_notice_date` | Date tính toán | Không | Ngày bắt đầu nhắc gia hạn |

`lease_start_date` không được sau `lease_end_date`. Rent Schedule phải nằm trong thời hạn thuê.

#### 5.7.7. Điều khoản thanh toán

| Trường | Kiểu | Bắt buộc | Ghi chú |
|---|---|---:|---|
| `billing_frequency` | Enum | Có | Tháng, quý, 6 tháng, năm hoặc tùy chỉnh |
| `billing_interval` | Integer | Có điều kiện | Khoảng cách giữa các kỳ tùy chỉnh |
| `payment_timing` | Enum | Có | `in_advance`, `in_arrears` |
| `due_day` | Integer | Có | Ngày đến hạn trong kỳ |
| `first_due_date` | Date | Có | Hạn kỳ đầu |
| `currency` | Enum | Có | Đồng tiền hợp đồng |
| `proration_method` | Enum | Có | Theo ngày thực, tháng 30 ngày, không prorate hoặc tùy chỉnh |
| `grace_period_days` | Integer | Không | Thời gian ân hạn |
| `late_fee_type` | Enum | Không | Cố định, phần trăm, theo ngày hoặc không phạt |
| `late_fee_value` | Decimal | Có điều kiện | Giá trị phạt |
| `payment_method` | Enum/List | Không | Phương thức thanh toán |
| `collection_bank_account_id` | ID | Không | Tài khoản nhận tiền đã phê duyệt |
| `invoice_required` | Boolean | Có | Có xuất hóa đơn không |
| `tax_included` | Boolean | Không | Metadata điều khoản giá đã gồm thuế chưa; không dùng để tính thuế trong phase hiện tại |
| `service_fee_included` | Boolean | Có | Giá trị mặc định/legacy; khi có nhiều loại phí, `contract_fee.included_in_rent` của từng dòng là nguồn áp dụng |

Giá cụ thể không lưu tại đây; phải lấy từ Rent Schedule.

Payment Schedule xác định kỳ, khoảng áp dụng và ngày đến hạn dùng chung cho tiền thuê cùng các khoản phí thu theo hợp đồng. Mỗi kỳ có thể sinh nhiều thành phần Expected nhưng chỉ có một tổng phải thu của kỳ.

##### 5.7.7.1. Trạng thái Lịch thanh toán

Lịch thanh toán thể hiện các kỳ dự kiến theo điều khoản hợp đồng. Mỗi kỳ phải phân biệt rõ trạng thái tạo Expected với trạng thái thu tiền.

| Mã trạng thái | Nhãn hiển thị | Ý nghĩa |
|---|---|---|
| `planned` | Dự kiến | Kỳ đã được lập từ cấu hình hợp đồng nhưng chưa tạo Expected. |
| `receivable_created` | Đã tạo kỳ phải thu | Hệ thống đã tạo một hoặc nhiều Expected cho kỳ và lưu liên kết `expected_ids`. |
| `generation_paused` | Tạm dừng tạo kỳ phải thu | Chưa tạo Expected vì hợp đồng/CARE đang được xử lý hoặc có điều kiện tạm dừng được phê duyệt. |
| `not_applicable` | Không tạo kỳ phải thu | Kỳ không phát sinh nghĩa vụ do miễn tiền thuê, hủy hoặc căn cứ hợp lệ khác. |
| `adjustment_required` | Cần điều chỉnh | Giá, phụ lục, thời hạn hoặc điều khoản thay đổi khiến kỳ cần được xem xét và tạo Adjustment. |
| `total_input_required` | Cần nhập total | Kỳ đầu, kỳ cuối hoặc kỳ chuyển tiếp có khoảng tính nghĩa vụ ngắn hơn kỳ chuẩn và đang chờ người có quyền Sửa của Hub tương ứng xác nhận tổng phải thu. |
| `locked` | Đã khóa | Kỳ đã được chốt; không được tự động tạo lại hoặc sửa đè. |

Quy tắc:

- Giao diện sử dụng nhãn `Đã tạo kỳ phải thu`, không dùng nhãn rút gọn `Đã sinh`.
- `Đã tạo kỳ phải thu` chỉ xác nhận Expected đã được tạo; không có nghĩa đã xuất hóa đơn, đã thu tiền, đã ghi nhận Actual hoặc đã hết công nợ.
- Trạng thái thu tiền như `Chưa đến hạn`, `Đến hạn`, `Thu một phần`, `Quá hạn`, `Đã thu đủ` được tính trên Expected/công nợ, không lưu thay cho trạng thái Lịch thanh toán.
- Khi tạo Expected thành công, kỳ chuyển từ `planned` sang `receivable_created` và lưu liên kết đến Expected nguồn.
- Một kỳ chỉ được thực hiện thao tác tạo kỳ phải thu một lần theo khóa chống trùng. Nếu kỳ đi qua nhiều Rent Schedule, một kỳ Lịch thanh toán có thể liên kết với nhiều dòng Expected được tách theo giai đoạn giá.
- Thay đổi giá hoặc điều khoản sau khi Expected đã được tạo không được sinh thêm Expected trùng kỳ; phải chuyển kỳ sang `adjustment_required` và xử lý bằng Adjustment.
- Kỳ đã có Actual hoặc đã khóa không được xóa hoặc tính lại tự động.
- Hệ thống có thể tạo Expected khi kích hoạt hợp đồng, tạo trước hạn theo số ngày cấu hình hoặc tạo theo lịch định kỳ; phương thức được chọn phải nhất quán và lưu audit.
##### 5.7.7.2. Kỳ thanh toán chưa trọn chu kỳ - bắt buộc xác nhận total

Một Payment Period được xác định là chưa trọn chu kỳ khi khoảng tính nghĩa vụ thực tế ngắn hơn khoảng kỳ chuẩn được sinh từ Payment Schedule.

```text
is_partial_period
  = actual_charge_from > nominal_period_from
  OR actual_charge_to < nominal_period_to
```

Kỳ chưa trọn chu kỳ có thể phát sinh:

- Ở đầu hợp đồng khi ngày bắt đầu tính tiền nằm sau ngày bắt đầu kỳ chuẩn.
- Ở cuối hợp đồng khi ngày kết thúc có hiệu lực hoặc ngày chấm dứt sớm nằm trước ngày cuối kỳ chuẩn.
- Ở giữa hợp đồng khi Payment Schedule thay đổi, nghĩa vụ bị tạm dừng/tiếp tục hoặc Phụ lục thay đổi ngày tính tiền giữa kỳ.

Phân loại vị trí:

```text
partial_period_position
  = first
  | last
  | transitional
```

Nguyên nhân:

```text
partial_period_reason
  = contract_start
  | charge_start
  | contract_end
  | early_termination
  | payment_schedule_change
  | obligation_pause
  | obligation_resume
  | other
```

Quy tắc xác định:

- Kỳ đầu dùng `charge_start_date`, không mặc định dùng ngày ký hoặc ngày bắt đầu hợp đồng.
- Kỳ cuối dùng ngày kết thúc có hiệu lực, gồm ngày kết thúc hợp đồng, chấm dứt sớm hoặc ngày dừng nghĩa vụ được duyệt.
- Kỳ chuyển tiếp được tạo khi thay đổi điều khoản làm khoảng tính nghĩa vụ ngắn hơn kỳ chuẩn ở giữa thời hạn hợp đồng.
- Không phải mọi kỳ đầu/kỳ cuối đều là kỳ chưa trọn; chỉ đánh dấu khi khoảng tính thực tế không bao phủ toàn bộ kỳ chuẩn.
- Mỗi component có thể có quy tắc prorata riêng. Không mặc định prorata phí chỉ vì tiền thuê được prorata.

Cách xử lý theo `proration_method`:

| Phương pháp | Xử lý |
|---|---|
| Theo ngày thực tế | Hệ thống tính `suggested_total` theo số ngày thực tế |
| Tháng 30 ngày | Hệ thống tính theo mẫu số 30 ngày |
| Không prorate | Gợi ý bằng toàn bộ kỳ hoặc `0` theo điều khoản |
| Total thủ công | Không có total chính thức trước khi xác nhận |
| Công thức tùy chỉnh | Hệ thống tính gợi ý và yêu cầu người có quyền Sửa của Hub tương ứng xác nhận |

Mọi kỳ chưa trọn chu kỳ chuyển sang `total_input_required`. Số do hệ thống tính chỉ là `suggested_total`, không tự trở thành nghĩa vụ chính thức cho đến khi người có quyền Sửa của Hub tương ứng xác nhận.

###### 5.7.7.2.1. Modal Xác nhận số tiền kỳ chưa trọn chu kỳ

Khi người dùng nhấp badge `Cần nhập total` hoặc hành động `Nhập total`, hệ thống mở modal trên màn hình hiện tại.

Thông tin chỉ đọc:

- CARE, Hợp đồng và Người thuê.
- Mã kỳ và loại kỳ: Kỳ đầu, Kỳ cuối hoặc Kỳ chuyển tiếp.
- Nguyên nhân phát sinh.
- Chu kỳ thanh toán chuẩn.
- Khoảng kỳ chuẩn `nominal_period_from` - `nominal_period_to`.
- Khoảng tính tiền thực tế `actual_charge_from` - `actual_charge_to`.
- Số ngày kỳ chuẩn và số ngày tính tiền.
- Currency và người phụ trách chính.
- Rent Schedule, Contract Fee và điều khoản nguồn của từng component.

Phần số tiền gợi ý hiển thị:

- Giá trị đầy đủ của kỳ.
- Phương pháp prorata.
- Công thức và số ngày sử dụng.
- `suggested_total`.
- Số gợi ý theo từng component.

Field nhập liệu:

| Field | Bắt buộc | Quy tắc |
|---|---:|---|
| `confirmed_total_amount` - Tổng phải thanh toán | Có | Lớn hơn hoặc bằng `0` |
| Số xác nhận từng component | Có | Tổng component phải bằng total xác nhận |
| `confirmation_reason` - Căn cứ xác nhận | Có | Chọn từ danh mục lý do |
| `confirmation_note` - Giải trình | Có điều kiện | Bắt buộc khi total/component xác nhận khác số gợi ý |
| `document_ids` - Chứng từ/căn cứ | Có điều kiện | Bắt buộc theo loại lý do, với kỳ từng bị khóa và đã được mở khóa để xử lý, hoặc khi thay đổi hồi tố |

Mã lý do tối thiểu:

```text
confirm_suggested_prorata
contractual_fixed_amount
owner_tenant_agreement
early_termination
fee_not_prorated
manual_correction
other
```

Khu vực so sánh phải hiển thị từng component với các cột `Đầy đủ kỳ`, `Gợi ý`, `Xác nhận` và `Chênh lệch`. Chênh lệch khác `0` phải được làm nổi bật.

Quy tắc component:

- Người nhập phải phân bổ `confirmed_total_amount` xuống từng `expected_component`.
- Tổng số xác nhận của component bắt buộc bằng total xác nhận.
- Thành phần có `included_in_rent = true` giữ số phải thu riêng bằng `0` và không dùng để cân total.
- Component có số xác nhận bằng `0` trong khi số kỳ đầy đủ lớn hơn `0` phải có căn cứ.
- Tiền thuê và từng loại phí có thể sử dụng phương pháp prorata khác nhau.

Hành động:

- `Hủy`: đóng modal, không thay đổi record.
- `Lưu nháp`: lưu dữ liệu đang nhập; kỳ vẫn `total_input_required`, chưa tham gia công nợ và chưa cho phân bổ Actual.
- `Xác nhận total`: validate, tạo/hoàn thiện Expected Component, chuyển kỳ sang `receivable_created`, tính công nợ, ghi audit và cập nhật badge.

Nút `Xác nhận total` phải bị khóa trong thời gian xử lý. Request phải dùng idempotency key để retry không tạo trùng Expected hoặc xác nhận.

###### 5.7.7.2.2. Quyền và trạng thái dữ liệu

- Xác nhận từ Hub Hợp đồng yêu cầu `care_contract.update`; xác nhận từ Hub CARE yêu cầu `care.update`. Không có quyền xác nhận riêng hoặc ngoại lệ mặc định cho Admin/người phụ trách.
- `internal_manager_id` chỉ tham gia xác định data scope; người phụ trách vẫn phải có quyền Sửa của Hub đang thao tác.
- Quyền không cho phép sửa total của kỳ đầy đủ, hợp đồng ngoài scope hoặc dữ liệu tài chính đã khóa.
- Record chưa xác nhận không tham gia doanh thu/công nợ chính thức, không quá hạn và không cho phân bổ Actual; hiển thị `Chờ xác nhận total`.
- Không cho hoàn tất kích hoạt nghĩa vụ kỳ đầu, xử lý tài chính kỳ cuối khi hợp đồng hết hạn/chấm dứt hoặc áp dụng thay đổi tạo kỳ chuyển tiếp khi còn record liên quan chưa xử lý. Người có quyền Sửa của Hub tương ứng được hủy record chờ xử lý khi trạng thái cho phép và có lý do/căn cứ hợp lệ; không có ngoại lệ riêng cho Admin.

Nếu Expected hoặc Actual đã tồn tại trước khi khoảng tính tiền thay đổi:

- Không sửa đè Expected gốc.
- Chuyển record sang `adjustment_required`.
- Modal vẫn cho nhập total cuối cùng và component tương ứng.
- Khi xác nhận, hệ thống tạo Adjustment tăng/giảm có audit.
- Giữ nguyên Actual và Payment Allocation.
- Chặn xác nhận total mới nếu `component_paid_amount > component_final_amount` dự kiến. Người dùng phải xử lý chênh lệch ngoài hệ thống trước khi nhập/xác nhận; phase hiện tại không có credit, hoàn tiền hoặc phân bổ khoản thừa.
- Kỳ đã khóa phải được người có quyền Sửa của Hub đang thao tác mở khóa và ghi audit trước khi xác nhận total hoặc áp dụng Adjustment; không cho dùng Adjustment để bỏ qua khóa kỳ.

Trường bổ sung trên `expected_period`:

- `is_partial_period`.
- `partial_period_position = first | last | transitional`.
- `partial_period_reason`.
- `nominal_period_from`, `nominal_period_to`.
- `actual_charge_from`, `actual_charge_to`.
- `nominal_day_count`, `chargeable_day_count`.
- `requires_manual_total`.
- `suggested_total`.
- `confirmed_total_amount`.
- `total_confirmation_status = pending | draft | confirmed | cancelled | adjustment_required`.
- `total_confirmed_by`, `total_confirmed_at`.
- `confirmation_reason`, `confirmation_note`.
- `total_confirmation_idempotency_key`.

Audit lưu total gợi ý/xác nhận, giá trị từng component trước/sau, lý do, ghi chú, chứng từ, người xác nhận, thời điểm và nguồn phát sinh kỳ chưa trọn.
#### 5.7.8. Miễn/giảm tiền thuê

| Trường | Kiểu | Bắt buộc | Ghi chú |
|---|---|---:|---|
| `incentive_type` | Enum | Không | `rent_free`, `discount_fixed`, `discount_percentage`, `other` |
| `effective_from`, `effective_to` | Date | Có điều kiện | Khoảng áp dụng |
| `value` | Decimal | Có điều kiện | Số tiền hoặc tỷ lệ |
| `reason` | Text | Có | Căn cứ áp dụng |
| `appendix_id` | ID | Không | Phụ lục/chứng từ |

Ưu đãi phải được áp dụng khi sinh Expected và truy ngược được về điều khoản nguồn.

#### 5.7.9. Tiền đặt cọc

| Trường | Kiểu | Bắt buộc | Ghi chú |
|---|---|---:|---|
| `deposit_type` | Enum | Có | Số tiền cố định, số tháng thuê hoặc không có |
| `deposit_value` | Decimal | Có điều kiện | Số tiền/số tháng cọc |
| `deposit_expected_amount` | Decimal | Có điều kiện | Số tiền cọc tại thời điểm ký |
| `deposit_due_date` | Date | Có điều kiện | Hạn nộp cọc |
| `deposit_received_amount` | Decimal tính toán | Không | Tổng giao dịch Thu cọc đã xác nhận và còn hiệu lực |
| `deposit_refunded_amount` | Decimal tính toán | Không | Tổng giao dịch Hoàn cọc đã xác nhận và còn hiệu lực |
| `deposit_balance_amount` | Decimal tính toán | Không | `deposit_received_amount - deposit_refunded_amount` |
| `deposit_status` | Enum tính toán | Có | `not_collected`, `partially_collected`, `collected`, `partially_refunded` hoặc `refunded` |
| `deposit_refund_due_date` | Date | Không | Hạn hoàn cọc |
| `deposit_refund_condition` | Text | Không | Điều kiện hoàn cọc |


Tiền cọc là nghĩa vụ tài chính riêng, không cộng vào doanh thu thuê. Phase hiện tại chỉ hỗ trợ giao dịch `Thu cọc` và `Hoàn cọc`; mỗi giao dịch phải có chứng từ và audit. Không hỗ trợ khấu trừ cọc, mất cọc hoặc chuyển số dư cọc thành thanh toán tiền thuê hay chi phí hàng tháng.

#### 5.7.10. Điều khoản giá và trách nhiệm chi phí

| Trường | Kiểu | Bắt buộc | Ghi chú |
|---|---|---:|---|
| `rent_adjustment_summary` | Text | Không | Tóm tắt điều khoản tăng giá |
| `rent_review_frequency` | Integer/Enum | Không | Chu kỳ xem xét giá |
| `rent_adjustment_notice_days` | Integer | Không | Số ngày báo trước |
| `rent_schedule_validation_status` | Enum tính toán | Có | `missing`, `incomplete`, `valid`, `invalid` |
| `brokerage_fee` | Decimal | Không | Phí môi giới |
| `brokerage_payer` | Enum | Không | Bên chịu phí môi giới |
| `utility_responsibility` | Relation | Không | Trách nhiệm điện, nước, internet... |
| `service_fee_responsibility` | Enum | Có | Chủ nhà, người thuê, công ty hoặc chia sẻ |
| `maintenance_responsibility` | Relation/Text | Không | Trách nhiệm sửa chữa/bảo trì |

Danh mục khoản thu/phí trên hợp đồng:

- Các khoản thu ngoài tiền thuê phải lấy từ menu `Setting > Danh mục phí` đã có sẵn trong hệ thống; không nhập tự do hoặc hard-code danh sách phí trong màn hợp đồng.
- Mỗi loại phí được thêm vào hợp đồng thành một dòng `contract_fee` và lưu tối thiểu:
  - `id`, `contract_id`.
  - `fee_category_id`: loại phí trong Danh mục phí.
  - `fee_name_snapshot`: tên loại phí tại thời điểm thêm vào hợp đồng.
  - `amount`: mức phí áp dụng cho mỗi kỳ thanh toán.
  - `effective_from`, `effective_to`: mặc định theo thời hạn tính tiền của hợp đồng.
  - `billing_frequency`, `due_rule`: mặc định kế thừa Payment Schedule của hợp đồng.
  - `included_in_rent`: phí đã bao gồm trong giá thuê hay phải thu thêm.
  - `status`, `note`, `created_by`, `created_at`.
- Các loại phí được thu theo cùng kỳ thanh toán của tiền thuê. Ngày hiệu lực, chu kỳ và ngày đến hạn kế thừa từ hợp đồng/Payment Schedule, trừ khi có Adjustment hoặc Phụ lục hợp lệ quy định khác.
- Nếu `included_in_rent = true`, phí chỉ được hiển thị để thuyết minh cơ cấu giá, có số phải thu riêng bằng `0`, không cộng thêm vào tổng Expected và không được phân bổ Actual riêng.
- Nếu `included_in_rent = false`, hệ thống sinh một thành phần Expected riêng cho loại phí và cộng thành phần đó vào tổng phải thu của kỳ.
- Không được thêm trùng cùng `fee_category_id` trong một hợp đồng, trừ khi Danh mục phí cho phép nhiều dòng theo mục đích hoặc phạm vi khác nhau.
- Việc đổi tên hoặc ngừng sử dụng loại phí trong Setting không làm thay đổi snapshot và điều khoản lịch sử của hợp đồng.
- Người dùng được chọn phạm vi điều chỉnh phí là `Chỉ kỳ này` hoặc `Từ kỳ này trở đi`. Thay đổi phải tạo Adjustment có lý do, ngày hiệu lực và audit.
- Với kỳ chưa có Actual, Adjustment được dùng để tính lại thành phần và tổng phải thu sau điều chỉnh. Với kỳ đã có Actual hoặc đã khóa, không sửa số gốc; chỉ tạo Adjustment tăng/giảm và không ghi đè allocation còn hiệu lực. Adjustment giảm bị chặn nếu làm Expected sau điều chỉnh nhỏ hơn Actual đã phân bổ.

Yêu cầu chi tiết về các loại và điều khoản chi phí vận hành đã được tách sang [CARE-SPEC-BACKLOG.md](CARE-SPEC-BACKLOG.md#211-điều-khoản-chi-phí-vận-hành-trên-hợp-đồng). Nội dung này không thuộc phạm vi phase hiện tại.

#### 5.7.11. Chấm dứt và gia hạn

| Trường | Kiểu | Bắt buộc | Ghi chú |
|---|---|---:|---|
| `early_termination_allowed` | Boolean | Có | Có được kết thúc trước hạn không |
| `early_termination_notice_days` | Integer | Có điều kiện | Số ngày báo trước |
| `early_termination_penalty` | Rule/Text | Không | Quy tắc phạt |
| `default_terms` | Text | Không | Điều kiện vi phạm |
| `termination_reason` | Enum/Text | Có điều kiện | Bắt buộc khi kết thúc trước hạn/hủy |
| `termination_note` | Text | Không | Ghi chú xử lý |
| `handover_required` | Boolean | Có | Có yêu cầu bàn giao cuối kỳ không |
| `handover_status` | Enum | Không | Chưa làm, đang làm, hoàn tất, tranh chấp |
| `renewal_decision` | Enum | Không | Chờ quyết định, gia hạn, không gia hạn, thay thế |
| `replaces_contract_id` | ID | Có khi thay thế | Hợp đồng bị thay thế |
| `replaced_by_contract_id` | ID | Không | Hợp đồng mới thay thế hợp đồng hiện tại |
| `replacement_reason` | Enum | Có khi thay thế | `owner_transfer`, `renewal`, `contract_restructure` hoặc lý do khác |
| `ownership_change_id` | ID | Có khi `replacement_reason = owner_transfer` | Hồ sơ đổi chủ đã tạo hợp đồng thay thế |
| `replacement_effective_date` | Date | Có khi thay thế | Ngày hợp đồng mới bắt đầu thay thế hợp đồng cũ |

Chấm dứt hợp đồng phải cập nhật Occupancy Timeline nhưng không xóa lịch sử hợp đồng, lịch giá hoặc dòng tiền.

Riêng trạng thái `replaced` do `owner_transfer` không tự động thay đổi Occupancy Timeline vì người thuê và hoạt động khai thác vẫn tiếp tục qua hợp đồng thay thế. Timeline chỉ thay đổi khi trạng thái vận hành thực tế của tài sản thay đổi.

Quy tắc gia hạn hợp đồng:

- Nút `Gia hạn` chỉ hiển thị khi hợp đồng đang `active` hoặc `expiring`, còn không quá một tháng đến `end_date` và chưa có hợp đồng gia hạn con ở trạng thái `draft`, `pending_start` hoặc `active`.
- Nhấp `Gia hạn` mở form Tạo Hợp đồng mới và tự gắn `parent_contract_id`, `replaces_contract_id`, `care_record_id`, `product_id` cùng hợp đồng gốc.
- Form kế thừa có kiểm soát loại hợp đồng, chủ nhà, người thuê, phạm vi thuê, lịch giá, lịch thanh toán, phí và điều khoản còn áp dụng. Người dùng phải kiểm tra và được phép sửa dữ liệu của hợp đồng mới trước khi lưu.
- `start_date` của hợp đồng mới mặc định bằng ngày liền sau `end_date` của hợp đồng cũ và không cho chọn ngày sớm hơn. `end_date` của hợp đồng mới để trống để người dùng nhập; đây là field bắt buộc trước khi đưa hợp đồng vào trạng thái `pending_start`.
- `Lưu nháp` giữ hợp đồng mới ở `draft`. Hợp đồng Nháp không tự chuyển trạng thái khi hợp đồng cũ hết hạn và không sinh Payment Schedule hoặc Expected chính thức.
- Khi người dùng hoàn tất form và chọn `Tạo hợp đồng`, hợp đồng mới chuyển `pending_start` - Chờ bắt đầu. Trạng thái này chưa sinh kỳ chính thức trước ngày bắt đầu.
- Khi hợp đồng cũ đến hết `end_date`, job hệ thống chuyển hợp đồng cũ sang `expired`; tại đầu ngày `start_date`, hợp đồng gia hạn `pending_start` tự chuyển `active` và sinh chu kỳ, Expected nối tiếp hợp đồng cũ, không chồng lấn hoặc bỏ ngày giữa hai hợp đồng.
- Trước khi tự kích hoạt, hệ thống phải kiểm tra lại master data, file hợp đồng đã xác minh, Rent Schedule, Payment Schedule và các field bắt buộc. Nếu không hợp lệ, giữ `pending_start`, không sinh kỳ và tạo cảnh báo/tác vụ cho người phụ trách.
- Chỉ một hợp đồng gia hạn được phép ở `pending_start` hoặc `active` cho cùng một hợp đồng gốc. Request tạo và job kích hoạt phải idempotent.

Quy tắc chấm dứt hợp đồng:

- Không cung cấp nút `Chấm dứt` riêng tại Hub. Người dùng có `care_contract.update` mở màn Sửa Hợp đồng và đổi trạng thái từ `active` hoặc `expiring` sang `terminated` - Chấm dứt hợp đồng.
- Người dùng bắt buộc nhập ngày chấm dứt; ngày này không được trước ngày bắt đầu hợp đồng hoặc sau ngày kết thúc hiện tại.
- Nếu hợp đồng còn công nợ tại thời điểm lưu, hệ thống mở modal cảnh báo: `Hợp đồng vẫn còn công nợ, bạn có chắc chắn đổi trạng thái thành chấm dứt hợp đồng hay không?` với hai hành động `Không` và `Có, tiếp tục`.
- Chọn `Không` đóng modal và giữ dữ liệu trên màn Sửa. Chọn `Có, tiếp tục` không xóa công nợ mà tiếp tục luồng lưu và mở modal `Xác nhận chỉnh sửa hợp đồng` để nhập lý do như mục 12.2.1.2.6.
- Ngày chấm dứt trở thành ngày kết thúc có hiệu lực. Kỳ chứa ngày này được xử lý theo logic kỳ cuối chưa trọn chu kỳ tại mục 5.7.7.2; các kỳ tương lai sau ngày chấm dứt không được sinh hoặc phải được hủy hiệu lực nếu chưa có Actual.
- Lưu thành công chuyển hợp đồng sang `terminated`; hợp đồng và toàn bộ công nợ, Actual, tài liệu, audit vẫn được giữ để tiếp tục xử lý.
- Tại record cọc của hợp đồng, hiển thị banner đỏ `Hợp đồng liên quan đã chấm dứt`. Banner không tự hoàn cọc hoặc thay đổi số dư cọc.
- Chấm dứt chỉ cập nhật Occupancy Timeline khi trạng thái vận hành tổng thể thực tế của tài sản thay đổi; không tự chuyển tài sản sang `Vacancy` nếu vẫn còn hợp đồng hoặc hoạt động cho thuê khác.

#### 5.7.12. File và phụ lục

Mỗi file cần lưu:

- `document_id`, `contract_id`.
- `document_type`: hợp đồng, phụ lục, bàn giao, giấy tờ, hóa đơn hoặc loại khác.
- Số văn bản và phiên bản.
- Ngày hiệu lực.
- Tham chiếu file và checksum.
- Nguồn: nội bộ, Sale, chủ nhà, đối tác hoặc import.
- Người và thời gian tải lên.
- Trạng thái `pending` hoặc `verified`.
- Người và thời gian xác minh.

Thông tin đối tác trên hợp đồng không tự cấp quyền. `care_contract.view` cho phép xem/tải file; thêm, thay phiên bản, xác minh hoặc loại bỏ file yêu cầu `care_contract.update` và đúng data scope.

#### 5.7.13. Trạng thái hợp đồng

```text
draft                 = Nháp
pending_start         = Chờ bắt đầu
active                = Đang hiệu lực
expiring              = Sắp hết hạn
expired               = Hết hạn
terminated            = Chấm dứt trước hạn
terminated_due_to_asset_purpose_change = Ngừng do tài sản đổi mục đích sử dụng
cancelled             = Hủy trước hiệu lực
replaced              = Được hợp đồng khác thay thế
```

Không được chuyển `active/pending_start` nếu thiếu master data, file hợp đồng đã xác minh, `rent_schedule_validation_status = valid`, chu kỳ/hạn thanh toán hoặc field bắt buộc. Số lượng hợp đồng hiện có, thời gian trùng nhau và mô tả phạm vi thuê không phải điều kiện chặn kích hoạt.

Quy tắc chuyển trạng thái từ Nháp:

- Người thao tác phải có `care_contract.update` và đúng data scope; không có quyền kích hoạt/phê duyệt riêng.
- Ngày bắt đầu đã đến: `draft -> active`.
- Ngày bắt đầu ở tương lai: `draft -> pending_start`.
- Hợp đồng và toàn bộ Rent Schedule Nháp phải chuyển trạng thái nguyên tử theo mục 5.6.6; lỗi một bước thì rollback toàn bộ.

#### 5.7.14. Kiểm soát và audit

| Trường | Kiểu | Bắt buộc | Ghi chú |
|---|---|---:|---|
| `status` | Enum | Có | Trạng thái hiện tại |
| `created_by`, `created_at` | ID/Datetime | Có | Người và thời gian tạo |
| `updated_by`, `updated_at` | ID/Datetime | Có | Cập nhật gần nhất |
| `pending_start_by`, `pending_start_at` | ID/Datetime | Không | Người/thời gian chuyển Chờ bắt đầu |
| `activated_by`, `activated_at` | ID/Datetime | Không | Người hoặc job/thời gian kích hoạt |
| `locked_at`, `lock_reason` | Datetime/Text | Không | Khóa dữ liệu |
| `data_source` | Enum | Có | `internal`, `deal`, `partner`, `import` |


Audit trước/sau là bắt buộc khi thay đổi tài sản, các bên, đối tác, thời hạn, thanh toán, đặt cọc, trách nhiệm chi phí hoặc trạng thái.

#### 5.7.15. Gợi ý cấu hình quyền theo vai trò

| Nhóm dữ liệu | Sale | Kế toán nội bộ | Admin |
|---|---:|---:|---:|
| Deal bàn giao | Tạo/sửa trước khi chốt | Xác nhận | Có |
| Tạo hợp đồng từ Deal | Không | Có | Có |
| Tạo hợp đồng trực tiếp | Không | Có | Có |
| Liên kết master data | Đề xuất | Chọn/xác nhận | Có |
| Thông tin đối tác | Đề xuất | Nhập/xác nhận | Có |
| Snapshot pháp lý | Không | Nhập/xác nhận | Có |
| Điều khoản thanh toán | Không | Nhập/sửa trước khi kích hoạt | Có |
| Rent Schedule | Không | Nhập/sửa Nháp và áp dụng khi kích hoạt bằng `care_contract.update` | Có |
| Kích hoạt/chuyển Chờ bắt đầu | Không | Có khi có `care_contract.update` và đúng data scope | Có |
| Hợp đồng đã kích hoạt | Xem hạn chế | Không sửa trường bị khóa | Điều chỉnh theo quy trình |
| Hủy/chấm dứt | Không | Có khi có `care_contract.update`, đúng data scope và bắt buộc nhập lý do | Có khi được cấp `care_contract.update` |
| Đổi chủ/tạo hợp đồng thay thế | Không | Thực hiện khi có `care.update` và `care_contract.update` trong phạm vi dữ liệu | Có |
| Xác nhận total kỳ thanh toán chưa trọn chu kỳ | Không | Có khi có quyền Sửa của Hub đang thao tác và đúng data scope | Có khi được cấp quyền Sửa tương ứng |
Bảng trên chỉ là gợi ý cấu hình mặc định theo vai trò. Quyền thực tế đối với CARE và Hợp đồng phải lấy từ tám quyền CRUD trong module Phân quyền tại mục 9.2, kết hợp data scope và trạng thái bản ghi; tên vai trò, kể cả Admin hoặc người phụ trách, không tự cấp hay bỏ qua quyền.

#### 5.7.16. Các bảng liên quan

```text
contracts
  |- contract_party_snapshots
  |- contract_partners
  |- contract_asset_snapshots
  |- contract_documents
  |- contract_amendments
  |- rent_schedules
  |- rent_incentives
  |- contract_fees
  |- payment_schedules
  |- deposit_obligations
  |- occupancy_timeline
  |- expected_periods
  |    |- expected_components
  |- actual_cashflows
  |    |- actual_payment_documents
  |- payment_allocations
  |- cashflow_adjustments
  |- audit_logs
```

Không gom Rent Schedule, Occupancy Timeline, Expected hoặc Actual vào bảng `contracts`.

## 6. Dòng tiền và công nợ

### 6.0. Kiến trúc ba lớp bắt buộc

Hệ thống quản lý tài sản cho thuê phải tách độc lập ba lớp dữ liệu:

```text
1. Rent Schedule
   Bảng giá theo thời gian
   -> Nguồn đơn giá cho Lớp 3 - Cashflow

2. Occupancy Timeline
   Occupied | Vacancy | Pause
   -> Nguồn KPI và cảnh báo vận hành
   -> Không sinh, giảm hoặc xóa Expected/công nợ

3. Cashflow
   Expected: sinh từ hợp đồng, Rent Schedule, Payment Schedule và Adjustment
   Actual: giao dịch thực tế được nhập và phân bổ vào từng thành phần Expected
```

Ba lớp có quan hệ tham chiếu nhưng không được gộp chung thành một bảng hoặc một trạng thái tổng hợp. Rent Schedule và điều khoản hợp đồng là nguồn tính Cashflow; Occupancy Timeline là nguồn đo lường vận hành và không phải nguồn xác định nghĩa vụ tài chính.

#### Lớp 1 - Rent Schedule

- Quản lý nhiều giai đoạn giá của một hợp đồng.
- Mỗi dòng có `effective_from`, `effective_to` và mức giá cụ thể.
- Không cố định một giá cho toàn bộ hợp đồng.
- Là nguồn xác định đơn giá khi sinh Expected.
- Chi tiết dữ liệu và quy tắc điều chỉnh được quy định tại mục 5.6.

#### Lớp 2 - Occupancy Timeline

- Quản lý trạng thái khai thác của tài sản theo từng khoảng thời gian.
- Không chỉ lưu một trạng thái hiện tại trên tài sản.
- Mỗi giai đoạn cần có:
  - `product_id`.
  - `contract_id`, nếu liên quan.
  - `status`.
  - `effective_from`.
  - `effective_to`.
  - Lý do và ghi chú.
  - `source_type = user | contract_event | asset_purpose_change | system` và `source_id` nếu có.
  - `created_by`, `created_at`; system job dùng system actor.
  - Lịch sử thay đổi, dữ liệu trước/sau, người thao tác, thời gian và request ID.

Trạng thái tối thiểu:

```text
occupied = Đang có người thuê
vacancy  = Đang trống
pause    = Tạm dừng khai thác
```

Ý nghĩa vận hành:

| Trạng thái | Ảnh hưởng Expected/công nợ | Ý nghĩa |
|---|---|---|
| Occupied | Không tự sinh hoặc thay đổi | Tài sản đang được ghi nhận có hoạt động cho thuê |
| Vacancy | Không tự giảm hoặc xóa | Tài sản đang được ghi nhận trống |
| Pause | Không tự giảm hoặc xóa | Tạm dừng khai thác do sửa chữa, bảo trì hoặc trường hợp đặc biệt |

Occupancy Timeline phản ánh trạng thái vận hành tổng thể của tài sản, không phản ánh số phòng hoặc sức chứa. Trong timeline của cùng một tài sản, các khoảng trạng thái vận hành không được chồng lấn; việc có nhiều hợp đồng cùng hiệu lực không tự động tạo lỗi timeline và không được dùng để suy ra số đơn vị đang thuê.

Việc thay đổi Occupancy Timeline không tự sinh, hủy, giảm, tăng hoặc tính lại Expected, công nợ, Actual hay Payment Allocation. Nghĩa vụ tài chính chỉ thay đổi theo hợp đồng, Rent Schedule, Payment Schedule, ngày bắt đầu/dừng nghĩa vụ, Phụ lục hoặc Adjustment hợp lệ.

Trạng thái tổng hợp của tài sản:

```text
occupied = tài sản đang được ghi nhận vận hành cho thuê
vacancy  = tài sản đang được ghi nhận trống
pause    = tài sản đang tạm dừng khai thác
```

#### Lớp 3 - Cashflow

- `Expected Cashflow` được hệ thống tự động sinh từ hợp đồng, Rent Schedule, Payment Schedule, ngày bắt đầu/dừng nghĩa vụ, miễn/giảm và các Adjustment hợp lệ.
- `Actual Cashflow` được nhập riêng theo giao dịch thực tế.
- Actual phải được phân bổ vào một hoặc nhiều `expected_component`; không phân bổ trực tiếp vào tổng kỳ.
- Expected và Actual không được lưu chung trong một bảng nghiệp vụ.
- Thành phần tiền thuê phải lưu `rent_schedule_id`; thành phần phí phải lưu `source_contract_fee_id`. Mọi thành phần phải lưu khoảng dịch vụ/tính tiền, Payment Schedule và điều khoản được sử dụng khi tính.

### 6.0.1. Quy tắc bất biến

Các quy tắc sau là bắt buộc:

1. Không sử dụng một giá cố định cho toàn bộ hợp đồng làm nguồn tính dòng tiền.
2. Không được sửa số tiền gốc của kỳ hoặc thành phần Expected khi thành phần đó đã có Actual được phân bổ.
3. Không được để Actual ghi đè hoặc làm thay đổi Rent Schedule.
4. Công nợ phải được tính riêng theo từng thành phần Expected trước khi tổng hợp lên kỳ.
5. Mọi khoảng thời gian tài sản được xác nhận ở trạng thái trống phải được lưu trong Occupancy Timeline cấp tài sản.
6. ROI, Yield, Occupancy Rate và `estimated_property_vacancy_loss` phải sử dụng timeline cấp tài sản thực tế, không suy đoán chỉ từ ngày hợp đồng và không tính theo rental unit trong phase hiện tại.
7. Các thay đổi sau khi kỳ đã có Actual phải thực hiện bằng Adjustment; nếu kỳ đồng thời đã khóa sổ thì người dùng phải có quyền Sửa của Hub đang thao tác, mở khóa và ghi audit trước khi tạo hoặc áp dụng Adjustment.
8. Occupancy Timeline chỉ dùng cho KPI, trạng thái và cảnh báo vận hành; không được dùng để tự sinh, giảm, hủy hoặc tính lại Expected và công nợ.

### 6.0.2. Khóa Expected khi đã có Actual

Ngay khi một thành phần Expected có ít nhất một Actual được phân bổ:

- Khóa các trường nguồn của thành phần gồm kỳ áp dụng, số tiền gốc, hạn thanh toán, `rent_schedule_id` hoặc `source_contract_fee_id`, `fee_category_id` và `contract_id`.
- Không cho phép regenerate hoặc ghi đè trực tiếp Expected đó.
- Cho phép bổ sung Actual mới để thanh toán tiếp phần còn nợ.
- Cho phép tạo và áp dụng Adjustment có lý do, audit và quyền phù hợp.
- Nếu phân bổ Actual sai, phải thực hiện quy trình hủy/đảo phân bổ có audit, không xóa âm thầm.

### 6.0.3. Công nợ theo thành phần và từng kỳ

Mỗi thành phần Expected phải theo dõi riêng:

- Kỳ thanh toán và loại thành phần.
- Ngày đến hạn.
- Số phải thu sau Adjustment.
- Tổng Actual đã phân bổ.
- Số còn nợ.
- Số ngày quá hạn.
- Trạng thái thu tiền.

```text
component_paid_amount
  = SUM(payment_allocations.amount theo expected_component_id)

component_outstanding
  = MAX(0, component_original_amount + component_adjustments - component_paid_amount)

period_outstanding
  = SUM(component_outstanding của kỳ)

days_overdue
  = max(0, ngày hiện tại - due_date), nếu component_outstanding > 0
```

Hệ thống áp dụng bất biến `0 <= component_paid_amount <= component_final_amount`. Mọi thao tác có thể làm số đã phân bổ lớn hơn nghĩa vụ phải bị chặn trước khi ghi dữ liệu. Hệ thống không tạo công nợ âm, credit balance hoặc trạng thái trả thừa.

Trạng thái phải được tính theo từng thành phần, sau đó tổng hợp lên kỳ, hợp đồng, tài sản, chủ nhà hoặc dashboard.

### 6.0.4. Thời gian trống và hiệu quả tài sản

Occupancy Timeline phải lưu đầy đủ thời gian tài sản thực tế ở trạng thái `Vacancy`, bao gồm khoảng trống giữa các hoạt động cho thuê. Khoảng thời gian giữa hai hợp đồng không mặc nhiên là `Vacancy` nếu tài sản vẫn có hợp đồng hoặc hoạt động cho thuê khác.

Các chỉ số tối thiểu ở cấp tài sản:

```text
available_property_days = số ngày trong kỳ - số ngày Pause
occupied_property_days  = số ngày Occupied trong kỳ
vacancy_property_days   = số ngày Vacancy trong kỳ
occupancy_rate          = occupied_property_days / available_property_days
vacancy_rate            = vacancy_property_days / available_property_days
actual_yield            = doanh thu thực nhận sau điều chỉnh / giá trị tài sản
```

- `Occupancy Rate` và `Vacancy Rate` là chỉ số vận hành ở cấp tài sản, không phải tỷ lệ lấp đầy theo phòng, tầng, diện tích hoặc phạm vi thuê.
- Tài sản được tính là `Occupied` nếu có bất kỳ hoạt động cho thuê nào được ghi nhận; nhiều hợp đồng đồng thời không làm tăng `occupied_property_days`.
- Khoảng `Pause` phải được hiển thị riêng và không tính vào mẫu số hiệu suất. Nếu `available_property_days = 0`, tỷ lệ phải hiển thị `N/A`, không hiển thị `0%`.
- Không tính `vacancy_loss` theo rental unit trong phase hiện tại. Nếu cần hiển thị tổn thất trống ước tính ở cấp tài sản, chỉ số phải mang tên `estimated_property_vacancy_loss`, nêu rõ phương pháp và không được coi là tổn thất chính xác khi tài sản được thuê một phần.
- `estimated_property_vacancy_loss` chỉ là KPI ước tính, không tạo Expected, không cộng vào công nợ và không thay đổi nghĩa vụ hợp đồng.
- Báo cáo phải phân biệt doanh thu tiềm năng, Expected đã sinh và Actual đã thu.
- Không được giả định tài sản có doanh thu trong toàn bộ thời hạn chỉ vì có thông tin giá thuê.
- Khi hợp đồng kết thúc, hệ thống chỉ thay đổi Occupancy Timeline cấp tài sản nếu trạng thái vận hành tổng thể thực tế của tài sản thay đổi; không tự động mở `Vacancy` nếu tài sản vẫn có hợp đồng hoặc hoạt động cho thuê khác.
- Theo dõi theo phòng, tầng, diện tích hoặc phạm vi con thuộc backlog [Rental Unit/Leasable Space](CARE-SPEC-BACKLOG.md#4-rental-unitleasable-space) và không được ngầm suy ra từ mô tả phạm vi thuê dạng văn bản.

### 6.1. Expected Cashflow và thành phần khoản thu

Expected Cashflow được sinh từ:

- Hợp đồng.
- Lịch giá.
- Payment Schedule và chu kỳ thanh toán.
- Các loại phí đã gắn từ `Setting > Danh mục phí`.
- Điều khoản hợp đồng và các Adjustment hợp lệ.
- Lịch sử sở hữu có hiệu lực trong kỳ doanh thu.

Occupancy Timeline không nằm trong nguồn sinh Expected. Dữ liệu này chỉ được dùng cho KPI, báo cáo và cảnh báo vận hành; mọi thay đổi nghĩa vụ phải có nguồn tài chính/hợp đồng hợp lệ và audit tương ứng.

Mỗi kỳ thanh toán có một bản ghi `expected_period` và một hoặc nhiều `expected_component`:

```text
Expected Period
  |- Expected Rent
  |- Expected Service Fee
  |- Expected Parking Fee
  `- Expected Other Fee
```

`expected_period` lưu tối thiểu `contract_id`, `period_from`, `period_to`, `due_date`, `currency`, `status` và `total_expected_amount`.

Mỗi `expected_component` lưu tối thiểu:

- `expected_period_id`.
- `component_type = rent | service_fee | other_fee`.
- `fee_category_id`, để trống với thành phần tiền thuê.
- `source_contract_fee_id`, để truy ngược điều khoản phí trên hợp đồng.
- `original_amount`.
- `adjustment_amount`.
- `final_amount`.
- `included_in_rent`.
- `rent_schedule_id`, nếu là thành phần tiền thuê.
- `revenue_owner_id`, `ownership_period_id` và tỷ lệ hưởng doanh thu đã áp dụng.

```text
component_final_amount
  = component_original_amount + component_adjustments

period_total_expected
  = SUM(component_final_amount của các thành phần phải thu)
```

Thành phần có `included_in_rent = true` phải có số phải thu riêng bằng `0`, chỉ dùng thuyết minh và không được cộng lại vào `period_total_expected`.

Nếu kỳ thanh toán đi qua ngày đổi chủ, hệ thống phải tách thành phần Expected thành các phần tương ứng trước và sau ngày chuyển giao. Tiền thuê và từng loại phí phải giữ tham chiếu đến chủ sở hữu/kỳ sở hữu được áp dụng.

### 6.2. Actual Cashflow và phân bổ theo thành phần

Mỗi khoản thực thu là một giao dịch Actual độc lập và lưu tổng số tiền giao dịch. Luồng Actual không có gửi duyệt, người duyệt, từ chối hoặc yêu cầu người ghi nhận khác người tạo Nháp.

Phase hiện tại chỉ ghi nhận khoản thanh toán cho nghĩa vụ phải thu đã tồn tại và chỉ xác định `còn thiếu` hoặc `đã trả đủ`. Không triển khai sửa/đảo Actual `recorded`, hoàn tiền, ứng trước, trả thừa, credit balance hoặc chuyển khoản thừa sang kỳ khác. Các trường hợp này phải được đối chiếu và xử lý ngoài hệ thống trước khi người dùng ghi nhận Actual.

#### 6.2.1. Mô hình dữ liệu và trạng thái

Mỗi Actual lưu tối thiểu:

- `actual_id`.
- Ngày giao dịch, số tiền, tiền tệ, phương thức thanh toán và tài khoản nhận.
- Mã tham chiếu và ghi chú.
- `created_by`, `created_at`, `updated_by`, `updated_at`.
- `recorded_by`, `recorded_at` khi được ghi nhận.
- `record_status` và `allocation_status`.
- Idempotency key khi ghi nhận.

Trạng thái ghi nhận:

```text
draft     = Nháp
recorded  = Đã ghi nhận
```

Trạng thái phân bổ:

```text
unallocated         = Chưa phân bổ
partially_allocated = Phân bổ một phần
fully_allocated     = Đã phân bổ hết
```

Quy tắc trạng thái:

- `draft`: chưa ảnh hưởng công nợ, không được phân bổ; người có quyền Sửa của Hub đang thao tác được sửa hoặc xóa trong data scope.
- `recorded`: giao dịch thực thu đã được ghi nhận; không được sửa, xóa hoặc đảo trong phase hiện tại. Nếu dữ liệu chưa chính xác hoặc còn khoản ứng trước/trả thừa cần xử lý, người dùng phải sửa hoặc xóa khi Actual còn `draft`, không được chuyển sang `recorded`.
- `allocation_status` là chiều trạng thái độc lập và chỉ được tính cho Actual có `record_status = recorded`.
- Không sử dụng `unallocated` hoặc `partially_allocated` làm trạng thái ghi nhận của Actual.
- Không có trạng thái chờ duyệt, đã duyệt hoặc từ chối. `recorded_by/recorded_at` là người và thời điểm ghi nhận nghiệp vụ, không phải người phê duyệt.

Chứng từ thanh toán được lưu qua quan hệ một-nhiều `actual_payment_documents`; không lưu nội dung file trực tiếp trong `actual_cashflows` và không gắn lặp lại vào từng `payment_allocation`.

Mỗi `actual_payment_document` lưu tối thiểu `document_id`, `actual_id`, tên file gốc, MIME type, dung lượng, checksum, storage reference, trạng thái kiểm tra an toàn, người/thời điểm tải lên và trạng thái tài liệu.

#### 6.2.2. Quy tắc ghi nhận Actual

- Actual không được ghi đè Expected hoặc thành phần Expected.
- Actual chỉ được chuyển `draft -> recorded` khi dữ liệu bắt buộc hợp lệ, đã có chứng từ nếu cấu hình yêu cầu và không phát hiện giao dịch trùng.
- Trước khi chuyển `recorded`, số tiền Actual phải là khoản đã được đối chiếu cho nghĩa vụ hiện có và không được vượt tổng outstanding hợp lệ trong phạm vi thanh toán đã xác định. Không ghi nhận Actual cho tiền ứng trước, tiền trả thừa hoặc khoản đang chờ hoàn.
- Người có quyền Sửa của Hub đang thao tác được tạo/sửa/xóa Actual Nháp và tự ghi nhận Actual trong data scope; không có quyền xác nhận/duyệt riêng hoặc quy tắc four-eyes.
- Việc ghi nhận Actual cùng metadata chứng từ phải chạy trong một transaction và dùng idempotency key để không tạo trùng Actual/document khi retry hoặc bấm lặp.
- Audit phải lưu hành động tạo/sửa/xóa Nháp, ghi nhận Actual, bổ sung/loại bỏ chứng từ, trạng thái trước/sau, dữ liệu trước/sau, lý do nghi trùng nếu có, người thao tác, thời gian, request ID và idempotency key. Audit không lưu trạng thái phê duyệt.
- Tải file không thành công không được tạo Actual `recorded` nếu chứng từ là bắt buộc.
- Sau khi ghi nhận thành công, người có quyền Sửa của Hub đang thao tác được mở bước tạo Payment Allocation; bước này chạy trong transaction riêng và không yêu cầu quyền phân bổ riêng. Nếu phân bổ lỗi hoặc người dùng đóng bước phân bổ, Actual vẫn `recorded` với `allocation_status = unallocated` hoặc `partially_allocated`; không cộng tiền vào component bị lỗi.
- Quy tắc loại file, dung lượng, chống trùng, quyền truy cập và audit của chứng từ thanh toán áp dụng theo mục 2.2.3.5.

#### 6.2.3. Quy tắc Payment Allocation

- Một Actual có thể được phân bổ cho nhiều thành phần trong một hoặc nhiều kỳ; một thành phần Expected có thể nhận nhiều Actual.
- Mỗi `payment_allocation` bắt buộc tham chiếu `actual_id`, `expected_component_id` và `allocated_amount`; không chỉ tham chiếu kỳ Expected tổng.
- Chỉ Actual có `record_status = recorded` và còn số dư mới được phân bổ.
- Người nhập liệu bắt buộc chọn rõ kỳ, thành phần khoản thu và số tiền thanh toán cho thành phần đó. Hệ thống không tự suy đoán hoặc tự ưu tiên tiền thuê/phí.
- Tổng số tiền phân bổ hiệu lực không được vượt số tiền Actual đã ghi nhận.
- Số tiền phân bổ vào một thành phần không được vượt số còn phải thu của thành phần đó. Không có ngoại lệ cho ứng trước hoặc trả thừa trong phase hiện tại.
- Phần chưa phân bổ không làm giảm công nợ của bất kỳ thành phần nào.
- Thành phần có `included_in_rent = true` và số phải thu riêng bằng `0` không được chọn để phân bổ Actual.
- Chủ được ghi nhận doanh thu của allocation kế thừa từ thành phần Expected, không lấy theo chủ hiện tại tại ngày nhận tiền.
- Nếu một Actual được phân bổ cho các thành phần của nhiều chủ, hệ thống lưu allocation riêng theo từng thành phần/chủ sở hữu.
- Nếu phân bổ sai, phải dùng `Đảo phân bổ` có lý do và audit; không sửa hoặc xóa âm thầm. Đảo Payment Allocation không làm thay đổi `record_status` của Actual.

Hệ thống cập nhật `allocation_status` theo tổng Payment Allocation còn hiệu lực:

```text
allocated_amount
  = SUM(active_payment_allocation.amount theo actual_id)

allocation_status =
  unallocated          nếu allocated_amount = 0
  partially_allocated  nếu 0 < allocated_amount < actual_recorded_amount
  fully_allocated      nếu allocated_amount = actual_recorded_amount
```

#### 6.2.4. Công thức công nợ

```text
component_paid_amount
  = SUM(active_payment_allocation.amount theo expected_component_id)

component_outstanding
  = MAX(0, component_original_amount
      + component_adjustments
      - component_paid_amount)

period_paid_amount
  = SUM(component_paid_amount của kỳ)

period_outstanding
  = SUM(component_outstanding của kỳ)
```

Trạng thái thu tiền của kỳ:

- `unpaid`: chưa có thành phần nào được thanh toán.
- `partial`: đã có phân bổ nhưng kỳ vẫn còn ít nhất một thành phần phải thu chưa thanh toán đủ.
- `paid`: tất cả thành phần phải thu trong kỳ đã được thanh toán đủ.
- `overdue`: đã qua hạn và còn ít nhất một thành phần chưa thanh toán đủ.
- `cancelled`: kỳ đã hủy theo nghiệp vụ hợp lệ.

Không được đánh dấu kỳ là `paid` nếu còn bất kỳ thành phần bắt buộc nào có `component_outstanding > 0`.

Không có trạng thái `overpaid` hoặc `credit_to_resolve`. Nếu `component_paid_amount > component_final_amount`, dữ liệu không hợp lệ và thao tác tạo ra tình trạng đó phải bị chặn; hệ thống không lưu số dư thừa.

Kỳ có `total_confirmation_status = pending` không tham gia các công thức công nợ trên cho đến khi total và các thành phần được xác nhận. Sau khi xác nhận, hệ thống tính công nợ bình thường từ `confirmed_total_amount` và `expected_component` tương ứng. Trạng thái xác nhận total kỳ chưa trọn chu kỳ là nghiệp vụ riêng, không phải phê duyệt Actual.

### 6.3. Luồng Adjustment

Adjustment dùng để tăng, giảm hoặc phân loại lại một nghĩa vụ tài chính đã sinh mà không sửa đè Expected, Rent Schedule, Payment Schedule, Actual hoặc Payment Allocation lịch sử. Luồng được thiết kế đơn giản, không có gửi duyệt, người duyệt, cấp duyệt hoặc từ chối.

Mỗi Adjustment phải tham chiếu rõ bản ghi nguồn, giá trị trước/sau, lý do, ngày hiệu lực, ngày ghi nhận điều chỉnh, chứng từ nếu cần, người tạo và người áp dụng.

#### 6.3.1. Phân biệt Adjustment và nghiệp vụ liên quan

| Nghiệp vụ | Cách xử lý |
|---|---|
| Thay đổi điều khoản hợp đồng hoặc lịch giá cho kỳ tương lai | Phụ lục |
| Tăng/giảm một Expected Component đã sinh | Adjustment |
| Điều chỉnh kỳ đã có Actual | Adjustment; không sửa Actual hoặc Payment Allocation |
| Điều chỉnh component thuộc kỳ đã khóa | Phải mở khóa kỳ trước khi áp dụng Adjustment |
| Xác nhận lại total kỳ chưa trọn chu kỳ khi Expected đã tồn tại | Adjustment |
| Phân bổ Actual sai component | Đảo Payment Allocation, không dùng Adjustment |
| Sửa/đảo Actual `recorded`, hoàn tiền, ứng trước hoặc trả thừa | Ngoài phạm vi phase hiện tại; phải xử lý và đối chiếu ngoài hệ thống trước khi ghi nhận dữ liệu |
| Chuyển nghĩa vụ giữa các chủ sở hữu | Ownership Reallocation Adjustment |
| Hủy Expected chưa có Actual và chưa khóa | Quy trình hủy Expected hợp lệ, không tạo Adjustment giả |
| Sửa Adjustment đã áp dụng sai | Tạo Adjustment mới ngược chiều và liên kết Adjustment cũ |

Lý do Adjustment không được sử dụng để bỏ qua quy trình Phụ lục hoặc quy tắc khóa sổ.

#### 6.3.2. Loại, trạng thái và mô hình dữ liệu

Loại Adjustment tối thiểu:

```text
debit_adjustment
credit_adjustment
rent_adjustment
fee_adjustment
waiver
discount
late_fee
final_period_adjustment
ownership_reallocation
correction
other
```

`credit_adjustment` trong danh mục trên chỉ có nghĩa giảm nghĩa vụ phải thu; không đại diện cho credit balance, tiền trả thừa hoặc giao dịch hoàn tiền. Adjustment giảm không được làm `component_final_amount` thấp hơn `component_paid_amount`.

Chiều tác động:

```text
increase      = Tăng nghĩa vụ
decrease      = Giảm nghĩa vụ
reallocation  = Phân loại lại giữa component/chủ sở hữu
```

Chỉ có hai trạng thái:

```text
draft   = Nháp
applied = Đã áp dụng
```

Quy tắc trạng thái:

- `draft`: được sửa, xóa hoặc áp dụng; chưa ảnh hưởng Expected và công nợ.
- `applied`: đã cập nhật Adjustment của component; chỉ đọc, không sửa, xóa hoặc đổi trạng thái.
- Không có các trạng thái chờ duyệt, đã duyệt, từ chối, hủy hoặc đảo.

Mô hình dữ liệu:

```text
cashflow_adjustments
  |- cashflow_adjustment_lines
  |- adjustment_documents
  |- adjustment_audit_logs
```

`cashflow_adjustments` lưu tối thiểu:

| Trường | Bắt buộc | Quy tắc |
|---|---:|---|
| `adjustment_code` | Hệ thống | Mã duy nhất |
| `adjustment_type` | Có | Loại Adjustment |
| `direction` | Có | `increase`, `decrease` hoặc `reallocation` |
| `care_record_id` | Có | CARE nguồn |
| `contract_id` | Có | Hợp đồng nguồn |
| `expected_period_id` | Có | Kỳ bị ảnh hưởng |
| `effective_date` | Có | Ngày Adjustment tác động đến nghĩa vụ nghiệp vụ |
| `accounting_date` | Có điều kiện | Ngày ghi nhận Adjustment vào báo cáo/kỳ tài chính |
| `reason_code` | Có | Mã lý do từ danh mục |
| `reason` | Có | Giải trình chi tiết |
| `appendix_id` | Có điều kiện | Phụ lục nguồn nếu có |
| `related_adjustment_id` | Không | Adjustment liên quan khi tạo bản điều chỉnh ngược chiều để sửa sai |
| `status` | Có | `draft` hoặc `applied` |
| `created_by`, `created_at` | Hệ thống | Người và thời gian tạo |
| `updated_by`, `updated_at` | Hệ thống | Người và thời gian sửa Nháp gần nhất |
| `applied_by`, `applied_at` | Hệ thống | Người và thời gian áp dụng |
| `idempotency_key` | Có khi áp dụng | Chống áp dụng trùng |

Mỗi `cashflow_adjustment_line` lưu tối thiểu `adjustment_id`, `expected_component_id`, `direction`, `amount`, `currency`, `revenue_owner_id`, giá trị trước/sau và lý do dòng nếu khác lý do chung.

#### 6.3.3. Điểm bắt đầu và điều kiện truy cập

Người dùng có thể chọn `Tạo Adjustment` từ:

- Hub Hợp đồng.
- Hub CARE, Tab Dòng tiền hoặc Công nợ.
- Chi tiết Expected Period hoặc Expected Component.
- Luồng xác nhận total kỳ thanh toán chưa trọn chu kỳ.
- Luồng đổi chủ, dừng nghĩa vụ hoặc chấm dứt hợp đồng.
- Phụ lục đã có hiệu lực cần điều chỉnh kỳ đã sinh.

Màn hình tự gắn các ID đã xác định từ ngữ cảnh: `care_record_id`, `contract_id`, `expected_period_id`, `expected_component_id`, `appendix_id` hoặc `ownership_change_id`. Người dùng không được đổi sang CARE hoặc hợp đồng khác sau khi mở từ bản ghi nguồn.

Điều kiện:

- Người dùng có quyền Sửa của Hub nơi khởi tạo Adjustment: `care.update` tại Hub CARE hoặc `care_contract.update` tại Hub Hợp đồng.
- `Ownership Reallocation Adjustment` do system actor tự tạo trong transaction đổi chủ tại mục 2.3.5 không yêu cầu quyền nghiệp vụ riêng ngoài quyền Sửa của luồng đổi chủ.
- Dữ liệu nằm trong data scope.
- Component nguồn tồn tại, không bị hủy và có currency hợp lệ.
- API phải kiểm tra quyền và data scope; không chỉ dựa vào việc frontend hiển thị nút.

#### 6.3.4. Màn Danh sách Adjustment

Danh sách có thể mở độc lập hoặc dưới dạng tab/section tại Hub Hợp đồng và Hub CARE. Mỗi dòng tương ứng một `cashflow_adjustment`, không phải một Adjustment Line.

Phần tổng hợp:

- Tổng Adjustment tăng đã áp dụng.
- Tổng Adjustment giảm đã áp dụng.
- Số Adjustment Nháp.

Bộ lọc:

- Mã Adjustment.
- CARE, Hợp đồng, Expected Period hoặc Component.
- Loại và chiều Adjustment.
- Trạng thái `draft` hoặc `applied`.
- Người tạo/người áp dụng.
- Khoảng ngày hiệu lực.
- Khoảng Ngày ghi nhận điều chỉnh.
- Có/không có chứng từ.

Các cột tối thiểu:

| Cột | Nội dung |
|---|---|
| Adjustment | Mã, loại và chiều tác động |
| Nguồn | CARE, hợp đồng, kỳ và component |
| Số tiền | Tổng tăng, giảm hoặc giá trị phân loại lại |
| Ngày hiệu lực | Ngày tác động nghĩa vụ |
| Ngày ghi nhận điều chỉnh | Ngày ghi nhận vào báo cáo/kỳ tài chính |
| Lý do | Mã và mô tả rút gọn |
| Trạng thái | Nháp hoặc Đã áp dụng |
| Người thực hiện | Người tạo/người áp dụng và thời gian tương ứng |
| Thao tác | Hành động theo trạng thái và quyền |

Thao tác:

- `draft`: `Xem`, `Sửa`, `Xóa` hoặc `Áp dụng`.
- `applied`: chỉ `Xem`.
- Xóa Nháp phải yêu cầu xác nhận; không tạo trạng thái `cancelled`.

#### 6.3.5. Màn Tạo/Sửa Adjustment Nháp

Phần đầu hiển thị:

- Breadcrumb theo CARE/Hợp đồng nguồn.
- Mã Adjustment dự kiến.
- Badge `Nháp chưa ảnh hưởng công nợ`.
- Quan hệ `CARE -> Hợp đồng -> Kỳ -> Người thuê`.

##### 6.3.5.1. Đối tượng điều chỉnh

Thông tin chỉ đọc:

- CARE.
- Hợp đồng.
- Kỳ Expected.
- Chủ sở hữu doanh thu.
- Người thuê.

Field lựa chọn:

- `Kỳ Expected`: chỉ hiển thị kỳ thuộc hợp đồng nguồn.
- `Expected Component`: bắt buộc chọn component cụ thể.

Sau khi chọn component, hiển thị:

- Component type và mã component.
- Expected gốc.
- Adjustment đã áp dụng.
- Expected hiện hành.
- Actual đã phân bổ.
- Số còn phải thu.
- Trạng thái khóa/đối soát.
- Chủ sở hữu doanh thu và nguồn Rent Schedule/Contract Fee.

Không cho tạo Adjustment tổng ở cấp kỳ mà không xác định component.

##### 6.3.5.2. Nội dung Adjustment

| Field hiển thị | Trường dữ liệu | Bắt buộc | Quy tắc |
|---|---|---:|---|
| Chiều Adjustment | `direction` | Có | Tăng, Giảm hoặc Phân loại lại |
| Loại Adjustment | `adjustment_type` | Có | Danh mục theo mục 6.3.2 |
| Số tiền | `amount` | Có | Lớn hơn `0`; không nhập số âm |
| Tiền tệ | `currency` | Có | Chỉ đọc, kế thừa component nguồn |
| Ngày hiệu lực | `effective_date` | Có | Ngày tác động đến nghĩa vụ nghiệp vụ |
| Ngày ghi nhận điều chỉnh | `accounting_date` | Có điều kiện | Ngày ghi nhận vào báo cáo/kỳ tài chính |
| Mã lý do | `reason_code` | Có | Chọn từ danh mục |
| Lý do chi tiết | `reason` | Có | Giải trình rõ căn cứ và mục đích |
| Chứng từ/căn cứ | `document_ids` | Có điều kiện | Bắt buộc với hồi tố, component có Actual hoặc theo cấu hình |
| Adjustment liên quan | `related_adjustment_id` | Không | Chọn Adjustment đã áp dụng nếu Adjustment mới dùng để sửa sai bản ghi đó |

Nhãn `Ngày ghi nhận điều chỉnh` có tooltip:

> Ngày Adjustment được ghi nhận vào báo cáo hoặc kỳ tài chính. Trường này không cho phép bỏ qua quy tắc khóa kỳ; kỳ nguồn và kỳ chứa Ngày ghi nhận điều chỉnh phải được mở khóa trước khi áp dụng.

Quy tắc ngày:

- Mặc định `accounting_date` bằng `effective_date`. Nếu cấu hình nghiệp vụ yêu cầu dùng ngày hiện tại, ngày đó cũng phải thuộc kỳ chưa khóa.
- Không được chọn `accounting_date` khác `effective_date` với mục đích tránh mở khóa kỳ nguồn.
- Không cho chọn ngày thuộc kỳ kế toán đã khóa.
- Nếu `accounting_date` khác `effective_date`, bắt buộc nêu lý do.
- Nếu phase hiện tại chưa quản lý kỳ kế toán, hệ thống tự xác định `accounting_date` và không hiển thị thuật ngữ `Ngày kế toán`.

Khu vực tóm tắt trên form cập nhật theo dữ liệu nhập:

| Nội dung | Trước | Adjustment | Sau |
|---|---:|---:|---:|
| Expected Component | Giá trị hiện tại | Tăng/giảm | Giá trị dự kiến |
| Actual đã phân bổ | Giá trị hiện tại | Không đổi | Giá trị hiện tại |
| Công nợ | Giá trị hiện tại | Tăng/giảm | Công nợ dự kiến |
| Trạng thái thu tiền | Trạng thái hiện tại | — | Trạng thái dự kiến |

Khu vực này chỉ giúp người dùng kiểm tra khi nhập, không phải một màn preview riêng và không ghi dữ liệu.

Hành động:

- `Hủy`: đóng màn; nếu form đã thay đổi thì yêu cầu xác nhận mất dữ liệu.
- `Lưu nháp`: lưu `draft`, không cập nhật Expected hoặc công nợ.
- `Áp dụng`: validate và mở modal `Xác nhận áp dụng Adjustment`.

#### 6.3.6. Modal Xác nhận áp dụng Adjustment

Modal hiển thị ngắn gọn:

- Mã Adjustment, hợp đồng, kỳ và component.
- Expected trước/sau.
- Công nợ trước/sau.
- Actual và Payment Allocation hiện có; các giá trị này không bị sửa.
- Ngày hiệu lực và Ngày ghi nhận điều chỉnh.
- Lý do và chứng từ.
- Cảnh báo kỳ khóa, hồi tố, dữ liệu thay đổi hoặc thay đổi dự kiến làm nghĩa vụ thấp hơn số đã phân bổ; trường hợp cuối là lỗi chặn.

Hành động:

- `Quay lại`: đóng modal, giữ nguyên form.
- `Xác nhận áp dụng`: áp dụng Adjustment ngay.

Quy tắc:

- Nút xác nhận bị khóa trong thời gian xử lý.
- Request phải dùng idempotency key; retry không tạo hoặc áp dụng trùng.
- Hệ thống phải tính lại giá trị trước/sau từ dữ liệu mới nhất ngay trước khi áp dụng. Nếu dữ liệu nguồn đã thay đổi, chặn áp dụng, đóng trạng thái xử lý và yêu cầu người dùng kiểm tra lại form.
- Không có gửi duyệt, cấp duyệt, người duyệt, four-eyes hoặc từ chối.

#### 6.3.7. Màn Chi tiết Adjustment

Màn chi tiết hiển thị:

- Mã, loại, chiều và trạng thái.
- CARE, hợp đồng, kỳ và component nguồn.
- Expected/Actual/công nợ trước và sau.
- Các Adjustment Line.
- Ngày hiệu lực và Ngày ghi nhận điều chỉnh.
- Lý do và chứng từ.
- Người tạo, người áp dụng và thời gian.
- Adjustment liên quan hoặc Phụ lục liên quan.
- Audit timeline.

Hành động:

- `draft`: `Sửa`, `Xóa` hoặc `Áp dụng`.
- `applied`: chỉ xem.

#### 6.3.8. Xử lý áp dụng Adjustment

Khi áp dụng, hệ thống phải:

1. Khóa Adjustment và đọc phiên bản mới nhất của component nguồn.
2. Kiểm tra quyền Sửa của Hub đang thao tác, trạng thái `draft`, data scope, kỳ khóa và Adjustment xung đột.
3. Chạy toàn bộ validation từ dữ liệu mới nhất.
4. Tạo các Adjustment Line bất biến.
5. Cập nhật tổng Adjustment tính toán của component.
6. Tính lại Expected sau Adjustment.
7. Giữ nguyên Actual và Payment Allocation.
8. Tính lại công nợ và trạng thái kỳ.
9. Chuyển Adjustment sang `applied`, lưu `applied_by`, `applied_at`.
10. Ghi audit, tạo lịch sử chỉnh sửa nếu có và làm mới các màn liên quan.

```text
component_final_amount
  = component_original_amount
  + SUM(applied adjustment increase)
  - SUM(applied adjustment decrease)

component_outstanding
  = MAX(0, component_final_amount - component_paid_amount)
```

Việc áp dụng phải nằm trong một transaction. Nếu bất kỳ bước nào thất bại, toàn bộ thao tác rollback và Adjustment giữ `draft`.

Nếu giá trị dự kiến làm `component_paid_amount > component_final_amount`, hệ thống phải chặn áp dụng Adjustment trước khi tạo Adjustment Line hoặc cập nhật dữ liệu. Actual và Payment Allocation giữ nguyên; người dùng được thông báo rằng phase hiện tại không hỗ trợ hoàn tiền, ứng trước hoặc trả thừa và phải xử lý chênh lệch ngoài hệ thống trước khi nhập lại dữ liệu hợp lệ.

#### 6.3.9. Sửa sai Adjustment đã áp dụng

Adjustment `applied` không được sửa, xóa hoặc đổi trạng thái.

Nếu nhập sai, người dùng tạo Adjustment mới qua cùng form thông thường:

- Chọn chiều ngược với Adjustment sai.
- Nhập số tiền cần điều chỉnh.
- Chọn `related_adjustment_id` là Adjustment sai.
- Nhập lý do sửa sai.
- Kiểm tra tóm tắt và áp dụng như Adjustment bình thường.

Hệ thống không tự điền, không tự áp dụng và không cung cấp nút hoặc màn `Đảo Adjustment`. Adjustment cũ và mới đều giữ trạng thái `applied` và được liên kết để truy vết.

#### 6.3.10. Adjustment nhiều component và phân loại lại

Một Adjustment có thể có nhiều dòng nhưng mỗi dòng bắt buộc tham chiếu một `expected_component_id`.

Quy tắc:

- Tổng tăng, tổng giảm và chênh lệch ròng hiển thị riêng.
- `ownership_reallocation` phải tạo dòng giảm ở chủ cũ và dòng tăng ở chủ mới.
- Tổng giảm của chủ cũ phải bằng tổng tăng của chủ mới.
- Không phân bổ Adjustment vào component có `included_in_rent = true` và nghĩa vụ riêng bằng `0`.
- Khu vực tóm tắt phải nhóm theo kỳ, component và chủ sở hữu.

#### 6.3.11. Validation chung

Hệ thống phải chặn lưu Nháp khi thiếu dữ liệu tối thiểu để nhận diện bản ghi nguồn; phải chặn áp dụng khi:

- Không xác định component nguồn.
- Số tiền bằng hoặc nhỏ hơn `0`.
- Currency khác component nguồn.
- Ngày hiệu lực hoặc Ngày ghi nhận điều chỉnh không hợp lệ.
- Giảm nghĩa vụ làm Expected sau Adjustment nhỏ hơn `0`.
- Adjustment trùng nguồn, loại, số tiền và ngày hiệu lực.
- Chứng từ bắt buộc chưa có hoặc không hợp lệ.
- Component thuộc kỳ khóa; phải mở khóa kỳ trước.
- Phụ lục nguồn chưa có hiệu lực.
- Ownership Reallocation không cân bằng.
- Có Adjustment Nháp khác đang được áp dụng đồng thời trên cùng component.
- Người dùng không còn quyền hoặc bản ghi nằm ngoài data scope.

Chặn áp dụng Adjustment giảm nếu `component_paid_amount > component_final_amount` dự kiến. Không có quyền xác nhận ngoại lệ, không tự sửa Allocation và không tạo credit/hoàn tiền trong hệ thống.

#### 6.3.12. Phân quyền

Adjustment không có quyền nghiệp vụ riêng. Quyền Xem/Sửa được lấy từ Hub nơi người dùng mở hoặc khởi tạo Adjustment.

Quy tắc:

- Người có quyền Sửa của Hub đang thao tác và nằm trong data scope được tạo, sửa/xóa Nháp và áp dụng Adjustment do mình hoặc người khác tạo trong cùng scope.
- Người chỉ có quyền Xem của Hub được xem Adjustment thuộc scope ở chế độ chỉ đọc.
- Không có quyền gửi duyệt, duyệt, từ chối, áp dụng riêng hoặc đảo Adjustment.
- Kỳ đã khóa phải được mở khóa bằng luồng khóa kỳ hiện có trước khi áp dụng; quyền Sửa không bỏ qua trạng thái khóa.

#### 6.3.13. Audit và lịch sử thay đổi

Audit tối thiểu gồm:

- Adjustment, kỳ và component nguồn.
- Giá trị trước/sau.
- Loại, chiều và số tiền.
- Ngày hiệu lực và Ngày ghi nhận điều chỉnh.
- Lý do, chứng từ.
- Người tạo, người sửa Nháp và người áp dụng.
- Thời gian từng hành động.
- Phiên bản dữ liệu nguồn.
- Request ID và idempotency key.
- `related_adjustment_id` nếu Adjustment dùng để sửa sai bản ghi trước.

Audit là dữ liệu bất biến. Adjustment làm thay đổi dữ liệu hợp đồng hoặc cấu hình hợp đồng phải xuất hiện trong Tab `Lịch sử chỉnh sửa Hợp đồng` với nguồn `Adjustment` và liên kết về chi tiết Adjustment.

Mỗi lần áp dụng tạo một phiên bản lịch sử gồm lý do, người áp dụng, thời gian, giá trị trước/sau và các field/component bị ảnh hưởng. Adjustment, audit và lịch sử thay đổi phải được lưu trong cùng transaction; nếu không lưu được lịch sử thì toàn bộ thao tác áp dụng rollback.

Sau khi Adjustment áp dụng thành công, hệ thống làm mới:

- Chi tiết Expected Period/Component.
- Tab Dòng tiền và Công nợ tại Hub Hợp đồng.
- Tab Dòng tiền và Công nợ tại Hub CARE.
- Các tổng hợp theo Chủ nhà/Khách hàng.
- Dashboard và báo cáo nằm trong phạm vi phase hiện tại.

### 6.4. Màn chi tiết Dòng tiền và tính năng Phân bổ tiền

#### 6.4.1. Điểm vào và phạm vi hiển thị

Màn chi tiết Dòng tiền là màn con của từng kỳ thanh toán trong một CARE, không phải một Hub độc lập.

```text
Chi tiết CARE
  -> Tab Dòng tiền
  -> Chọn kỳ thanh toán
  -> Chi tiết dòng tiền của kỳ
```

- Tab Dòng tiền tại CARE hiển thị danh sách kỳ, hạn thu, Expected hiện hành, Actual đã phân bổ, còn phải thu, trạng thái và hành động.
- `Chi tiết` mở kỳ đã chọn và giữ ngữ cảnh CARE, tài sản, hợp đồng, người thuê và đồng tiền.
- `Chi tiết & phân bổ` mở màn chi tiết và chọn sẵn tab `Actual & phân bổ`.
- Màn chi tiết gồm các tab: `Thành phần Expected`, `Actual & phân bổ`, `Adjustment`, `Lịch sử giao dịch`, `Đối soát & khóa`.
- Header hiển thị mã CARE, hợp đồng, người thuê, kỳ, hạn thu, đồng tiền, trạng thái thu, trạng thái đối soát và trạng thái khóa.
- KPI gồm Expected hiện hành, Actual đã phân bổ và còn phải thu. Actual chưa phân bổ không được tính là đã thu của kỳ.

#### 6.4.2. Tab Thành phần Expected

Mỗi `expected_component` hiển thị loại thành phần, căn cứ sinh, Expected gốc, Adjustment đã áp dụng, Expected hiện hành, Actual đã phân bổ, còn phải thu và trạng thái.

Expected gốc không được sửa từ màn này. Thay đổi nghĩa vụ đã sinh phải đi qua Adjustment theo mục 6.3.

#### 6.4.3. Tab Actual và Payment Allocation

Danh sách Actual hiển thị tối thiểu:

- Mã Actual, ngày nhận, số tiền, tiền tệ, phương thức, tài khoản nhận và mã tham chiếu.
- Tổng đã phân bổ, số chưa phân bổ, trạng thái ghi nhận và trạng thái phân bổ của Actual.
- Chứng từ ảnh/PDF, người nhập, người ghi nhận và thời gian ghi nhận.
- `Xem phân bổ` yêu cầu quyền Xem; `Phân bổ` yêu cầu quyền Sửa của Hub đang thao tác và trạng thái hợp lệ.

Danh sách Payment Allocation hiển thị mã allocation, Actual nguồn, CARE/hợp đồng/kỳ/component đích, số tiền, người và thời gian thực hiện, trạng thái hiệu lực/đã đảo, bản ghi đảo và lý do đảo.

Một Actual có thể phân bổ cho nhiều Expected Component trong một hoặc nhiều kỳ; một Expected Component có thể nhận nhiều Actual.

##### 6.4.3.1. Modal Xem phân bổ

Khi người dùng nhấp `Xem phân bổ` trên một dòng Actual, hệ thống mở modal chỉ đọc trên màn hình hiện tại và tải dữ liệu mới nhất của đúng `actual_id`.

Phần đầu modal hiển thị:

- Mã Actual, ngày nhận tiền, tổng số tiền và đồng tiền.
- Hợp đồng/CARE nguồn nếu Actual được ghi nhận từ một ngữ cảnh cụ thể.
- Tổng đã phân bổ và số tiền chưa phân bổ.
- Trạng thái ghi nhận và trạng thái phân bổ của Actual.

Nội dung phân bổ:

- Nếu Actual được phân bổ cho nhiều kỳ hoặc nhiều hợp đồng, dữ liệu được nhóm theo `contract_id` và `expected_period_id`; mỗi nhóm hiển thị mã hợp đồng, kỳ, khoảng tính tiền và ngày đến hạn.
- Trong mỗi nhóm, hệ thống luôn hiển thị đầy đủ các loại khoản thu đang áp dụng: `Tiền thuê` và từng loại chi phí/phí hàng tháng được cấu hình trên hợp đồng trong kỳ đó.
- Loại có Payment Allocation hiệu lực hiển thị tổng số tiền từ Actual hiện tại đã phân bổ vào loại đó.
- Loại chưa nhận Payment Allocation từ Actual hiện tại vẫn phải xuất hiện và hiển thị số tiền đã phân bổ là `0`; không được ẩn dòng.
- Loại phí có `included_in_rent = true` vẫn hiển thị để người dùng nhận biết cơ cấu nhưng số phân bổ là `0` và có nhãn `Đã bao gồm trong tiền thuê`; không cho hiểu đây là khoản phải thu riêng.

Bảng chi tiết tối thiểu gồm:

| Cột | Nội dung |
|---|---|
| `Loại khoản thu/chi phí` | Tiền thuê hoặc tên loại phí snapshot trên hợp đồng |
| `Expected của loại` | Expected hiện hành của component trong kỳ; loại đã bao gồm trong tiền thuê hiển thị `0` |
| `Đã phân bổ từ Actual này` | Tổng Payment Allocation hiệu lực từ Actual đang xem vào đúng component; chưa phân bổ hiển thị `0` |
| `Tổng đã phân bổ` | Tổng từ mọi Actual vào component để đối chiếu |
| `Còn phải thu` | Expected hiện hành trừ tổng đã phân bổ hiệu lực |
| `Trạng thái` | Chưa phân bổ, phân bổ một phần, đã phân bổ đủ hoặc đã bao gồm trong tiền thuê |

Quy tắc tính và hiển thị:

```text
allocated_from_current_actual
  = SUM(active_payment_allocation.amount
        WHERE actual_id = actual đang xem
        AND expected_component_id = component của dòng)
```

- Chỉ tính Payment Allocation còn hiệu lực; allocation đã đảo không được cộng vào số đã phân bổ.
- Tổng `Đã phân bổ từ Actual này` của tất cả nhóm phải bằng tổng đã phân bổ của Actual.
- `Số tiền chưa phân bổ = Số tiền Actual đã ghi nhận - Tổng Payment Allocation còn hiệu lực của Actual`.
- Không cộng các đồng tiền khác nhau. Nếu dữ liệu có nhiều đồng tiền do import hoặc dữ liệu lịch sử, hiển thị thành nhóm riêng.
- Modal không cho sửa số tiền, tạo phân bổ hoặc đảo phân bổ. Hành động duy nhất là `Đóng`; người có quyền Sửa của Hub đang thao tác muốn thay đổi phải đóng modal và dùng luồng `Phân bổ` hoặc `Đảo phân bổ` riêng.
- Khi không có Allocation, modal vẫn hiển thị các loại khoản thu/chi phí của kỳ hoặc hợp đồng nguồn với số phân bổ `0` và toàn bộ số tiền Actual ở trạng thái chưa phân bổ.
- Nếu không xác định được kỳ/hợp đồng nguồn và Actual chưa có Allocation, hiển thị empty state giải thích chưa có phạm vi để liệt kê loại chi phí; không tự suy đoán hợp đồng đích.

#### 6.4.4. Nút Phân bổ tiền

Điểm hiển thị:

- Header chi tiết kỳ: `Phân bổ tiền`.
- Trên Actual còn số dư: `Phân bổ`.
- Tại kỳ còn công nợ: `Chi tiết & phân bổ`.

| Điều kiện | Xử lý |
|---|---|
| Có quyền, kỳ chưa khóa, có Actual `recorded` còn số dư | Cho phép thao tác |
| Không có Actual khả dụng | Hướng dẫn `Ghi nhận thanh toán` trước |
| Actual chưa ghi nhận hoặc hết số dư | Không cho phân bổ |
| Kỳ đã khóa | Disable; tooltip yêu cầu mở khóa kỳ |
| Không có quyền | Ẩn hoặc disable theo chuẩn phân quyền |

Mở từ Actual phải chọn sẵn Actual đó. Mở từ kỳ phải chọn sẵn kỳ và ưu tiên các Expected Component còn phải thu của kỳ.

#### 6.4.5. Modal Phân bổ tiền

Modal gồm ba vùng:

1. **Khoản tiền thực nhận**
   - Chỉ liệt kê Actual có `record_status = recorded` còn số dư.
   - Hiển thị mã, ngày nhận, tổng tiền, đã phân bổ, còn khả dụng, phương thức, mã tham chiếu và chứng từ.
   - Một Actual hợp lệ thì chọn sẵn; nhiều Actual thì bắt buộc người dùng chọn.
2. **Khoản phải thu**
   - Kỳ, hạn thanh toán, Expected Component, Expected hiện hành, đã phân bổ, còn phải thu, số tiền phân bổ và ghi chú theo dòng.
   - Mở từ một kỳ thì mặc định chỉ hiển thị kỳ đó; `Hiển thị các kỳ khác` khả dụng khi Actual còn dư và các kỳ đích nằm trong data scope.
3. **Tổng hợp**

```text
actual_available_amount
  = actual_recorded_amount - SUM(active_allocation_amount)

remaining_unallocated_amount
  = actual_available_amount - tổng tiền đang phân bổ trong modal
```

Nếu còn dư sau khi lưu, modal cảnh báo phần tiền này tiếp tục ở trạng thái chưa phân bổ và không làm giảm công nợ.

#### 6.4.6. Phân bổ thủ công và Tự động phân bổ

Phân bổ thủ công bắt buộc chọn rõ Expected Component và nhập số tiền từng dòng.

`Tự động phân bổ` chỉ tính và điền đề xuất sau khi người dùng chủ động bấm; hệ thống không tự lưu. Người dùng phải xem, được sửa và xác nhận trước khi lưu. Quy tắc này không mâu thuẫn với yêu cầu hệ thống không tự suy đoán thành phần đã thanh toán khi người dùng chưa yêu cầu.

Thứ tự đề xuất mặc định:

1. Khoản quá hạn lâu nhất.
2. Hạn thanh toán sớm nhất.
3. Kỳ cũ trước kỳ mới.
4. Theo thứ tự component cấu hình; mặc định tiền thuê, phí quản lý, phí dịch vụ, khoản khác.
5. Dừng khi hết số dư Actual hoặc không còn Expected hợp lệ.

Không tự phân bổ vào Expected đang tranh chấp, bị giữ, đã thu đủ, có nghĩa vụ riêng bằng `0` hoặc thuộc kỳ đã khóa. Thứ tự component phải cấu hình được, không hard-code.

#### 6.4.7. Validation

Không cho lưu khi:

- Chưa chọn Actual hoặc không có dòng phân bổ lớn hơn `0`.
- Số tiền bằng `0`, âm hoặc sai độ chính xác tiền tệ.
- Tổng phân bổ vượt số dư Actual khả dụng.
- Một dòng vượt số còn phải thu của component; không có quy trình ngoại lệ cho ứng trước/trả thừa trong phase hiện tại.
- Actual không còn `record_status = recorded` hoặc dữ liệu đã thay đổi.
- Expected đã thay đổi, đã thu đủ, đang bị giữ hoặc kỳ đã khóa.
- Đồng tiền Actual khác Expected. Phase hiện tại không tự quy đổi tiền tệ khi chưa có một quy tắc quy đổi hợp lệ được cấu hình.
- Người dùng không còn quyền hoặc ngoài data scope.

Lỗi phải chỉ rõ dòng, giá trị mới nhất và nguyên nhân. Dữ liệu thay đổi đồng thời yêu cầu tải lại trước khi tiếp tục.

#### 6.4.8. Xử lý Lưu phân bổ

Lưu nhiều dòng phải nguyên tử trong một transaction:

1. Kiểm tra lại quyền Sửa của Hub đang thao tác, data scope và khóa kỳ.
2. Khóa logic Actual và Expected Component liên quan.
3. Tính lại số dư Actual và công nợ mới nhất.
4. Chạy toàn bộ validation.
5. Tạo từng Payment Allocation.
6. Tính lại tổng đã phân bổ, số chưa phân bổ, `allocation_status` của Actual, công nợ và trạng thái component/kỳ.
7. Ghi audit và phát sự kiện cập nhật các màn liên quan.

Một dòng lỗi thì không lưu dòng nào. Request phải có idempotency key để retry hoặc bấm lặp không tạo allocation trùng.

Sau khi lưu, cập nhật tab Dòng tiền, Công nợ, KPI CARE và báo cáo; thông báo tổng tiền, số dòng đích và số Actual còn dư.

#### 6.4.9. Công thức và trạng thái

```text
actual_unallocated_amount
  = actual_recorded_amount - SUM(active_payment_allocation.amount)

component_paid_amount
  = SUM(active_payment_allocation.amount theo expected_component_id)

component_outstanding
  = MAX(0, component_final_amount - component_paid_amount)

period_outstanding
  = SUM(component_outstanding của kỳ)
```

- `unpaid`: chưa có allocation hợp lệ.
- `partial`: đã có allocation nhưng còn phải thu.
- `paid`: allocation bằng Expected hiện hành.
- `paid_early`: có allocation trước hạn; mức thu một phần/đủ vẫn xác định theo số tiền.
- Không cho áp dụng Adjustment làm Expected thấp hơn số đã phân bổ. Hệ thống không tạo `credit_to_resolve`, không tự chuyển tiền và không lưu khoản thừa.

#### 6.4.10. Đảo Payment Allocation

Không sửa hoặc xóa Payment Allocation còn hiệu lực. `Đảo phân bổ` mở modal hiển thị Actual nguồn, Expected Component đích, số tiền và bắt buộc nhập lý do; chứng từ bổ sung không bắt buộc.

Khi xác nhận, hệ thống:

1. Tạo bản ghi đảo liên kết allocation gốc.
2. Hoàn số tiền về số dư chưa phân bổ của Actual.
3. Tăng lại công nợ của Expected Component.
4. Tính lại `allocation_status` của Actual, trạng thái component và kỳ.
5. Audit người thực hiện, thời gian, lý do và giá trị trước/sau.

Kỳ đã khóa phải được người có quyền Sửa của Hub đang thao tác mở khóa trước khi đảo.

#### 6.4.11. Lịch sử giao dịch

Timeline hợp nhất gồm tạo/ghi nhận Actual, tạo/đảo Payment Allocation, tạo/lưu nháp/áp dụng Adjustment và đối soát/khóa/mở khóa kỳ. Mỗi sự kiện hiển thị loại, bản ghi nguồn, số tiền, giá trị trước/sau, lý do, người thực hiện, thời gian và liên kết chi tiết.

#### 6.4.12. Đối soát, khóa và mở khóa

Đối soát xác nhận số liệu đã được kiểm tra nhưng không đồng nghĩa đã thu đủ.

Chỉ cho khóa khi Actual liên quan đã ghi nhận, không còn khoản tiền chưa phân bổ đang được xác định dành cho kỳ, không còn Adjustment chờ xử lý, không có allocation lỗi/tranh chấp và người dùng có quyền Sửa của Hub đang thao tác.

Kỳ khóa không cho tạo/đảo allocation, tạo hoặc áp dụng bất kỳ Adjustment nào, xác nhận lại total hoặc sửa dữ liệu tài chính trực tiếp. Mở khóa bắt buộc nhập lý do, yêu cầu quyền Sửa của Hub đang thao tác và được audit; không có quyền mở khóa riêng.

#### 6.4.13. Phân quyền

Không có quyền nghiệp vụ riêng cho Actual, Payment Allocation, tự động phân bổ, đảo phân bổ, đối soát hoặc khóa/mở khóa.

- Tại Hub CARE, `care.view` cho phép xem và `care.update` cho phép thực hiện các hành động hợp lệ trong tab.
- Tại Hub Hợp đồng, `care_contract.view` cho phép xem và `care_contract.update` cho phép thực hiện các hành động hợp lệ trong tab.
- Quyền Sửa không bỏ qua data scope, trạng thái khóa, tính bất biến của Actual `recorded` hoặc validation nghiệp vụ.

Mặc định chỉ phân bổ vào Expected thuộc cùng CARE. Phân bổ sang hợp đồng hoặc CARE khác không yêu cầu quyền riêng nhưng mọi record nguồn/đích phải nằm trong data scope của quyền Sửa đang dùng; hệ thống hiển thị cảnh báo xác nhận và audit nguồn/đích.

#### 6.4.14. Quy tắc bất biến và Acceptance Criteria

- Actual chưa phân bổ không làm giảm công nợ.
- Một Actual có thể phân bổ vào nhiều Expected; một Expected có thể nhận nhiều Actual.
- Tổng allocation hiệu lực không vượt Actual đã ghi nhận.
- Allocation không được vượt số còn phải thu của component; phase hiện tại không có quy trình ngoại lệ.
- Không phân bổ hoặc đảo phân bổ trong kỳ đã khóa.
- Tự động phân bổ chỉ tạo đề xuất, không tự lưu.
- Lưu nhiều dòng nguyên tử và chống tạo trùng.
- Actual có `record_status = recorded` không được sửa, xóa hoặc đảo trong phase hiện tại. Payment Allocation còn hiệu lực không bị sửa/xóa; phân bổ sai được xử lý bằng `Đảo phân bổ` có lý do.
- Sau phân bổ hoặc đảo phân bổ, Actual, Expected, công nợ, trạng thái kỳ, KPI và lịch sử phải đồng nhất.
- Expected gốc, Adjustment, Actual và Payment Allocation là các lớp riêng, không ghi đè lẫn nhau.

## 7. Thông tin đối tác trên hợp đồng

### 7.1. Nguyên tắc

- Đối tác là thông tin tham chiếu phục vụ lưu trữ và tra cứu bên liên quan của hợp đồng.
- Đối tác phải được chọn từ `List khách hàng` dùng chung; CARE không tạo danh mục đối tác riêng.
- Cho phép chọn bất kỳ hồ sơ khách hàng đang hoạt động nào, không yêu cầu hồ sơ phải có vai trò hoặc phân loại `partner`.
- Việc chọn khách hàng làm đối tác không làm thay đổi hoặc bổ sung vai trò trên hồ sơ khách hàng.
- Hệ thống lưu `partner_id` tham chiếu đến `customer_id`; không nhập tên đối tác dưới dạng text tự do.
- Hệ thống không yêu cầu, lưu hoặc sử dụng mã số thuế trong thông tin đối tác.
- Một hợp đồng có thể không có đối tác hoặc có nhiều đối tác. Mỗi đối tác được lưu thành một dòng quan hệ riêng.
- Đối tác không mặc định là chủ nhà, người thuê, người thụ hưởng hoặc bên nhận thanh toán.
- Thông tin đối tác không làm phát sinh quyền truy cập hệ thống hoặc quyền tài chính.

### 7.2. Mô hình dữ liệu `contract_partner`

| Trường | Kiểu | Bắt buộc | Quy tắc |
|---|---|---:|---|
| `id` | ID | Có | Định danh quan hệ |
| `contract_id` | ID | Có | Hợp đồng liên quan |
| `partner_id` | ID | Có | Tham chiếu `customer_id` từ List khách hàng |
| `partner_role` | Enum | Không | `source`, `operator`, `referral`, `coordinator`, `other` |
| `effective_from` | Date | Không | Ngày bắt đầu tham gia |
| `effective_to` | Date | Không | Không được trước `effective_from` |
| `reference_code` | String | Không | Mã tham chiếu của đối tác nếu có |
| `agreement_document_id` | ID | Không | Tài liệu hoặc thỏa thuận liên quan |
| `note` | Text | Không | Ghi chú nội bộ |
| `status` | Enum | Có | `active`, `inactive` |
| `created_by`, `created_at` | ID/Datetime | Có | Người và thời gian tạo |
| `updated_by`, `updated_at` | ID/Datetime | Có | Người và thời gian cập nhật |

Vai trò đối tác chỉ phục vụ phân loại và tra cứu, không làm phát sinh quyền tài chính. `partner_role = source` thay cho việc lưu riêng `source_partner_id` trên hợp đồng.

### 7.3. Hiển thị trên Hợp đồng

Form tạo/sửa hợp đồng phải có section `Thông tin đối tác`:

- Tìm và chọn đối tác từ List khách hàng theo tên hoặc mã khách hàng.
- Chỉ cho chọn hồ sơ khách hàng đang hoạt động khi tạo quan hệ mới.
- Cho phép nhập vai trò, thời gian tham gia, mã tham chiếu, tài liệu và ghi chú.
- Cho phép thêm nhiều đối tác hoặc ngừng hiệu lực một quan hệ đối tác.
- Không hiển thị trường tỷ lệ chia, số tiền chia, cơ sở tính lợi nhuận, công nợ đối tác hoặc kỳ đối soát tài chính.

Người có `care_contract.view` được xem tên, mã khách hàng, vai trò, thời gian tham gia, trạng thái, mã tham chiếu, tài liệu và ghi chú đối tác trong data scope. Tên đối tác là hyperlink mở Hub Khách hàng bằng `partner_id` nếu người dùng có quyền xem Hub Khách hàng.

### 7.4. Hiển thị trên CARE

Hub CARE tổng hợp thông tin đối tác từ các hợp đồng thuộc CARE, gồm:

- Đối tác liên quan.
- Hợp đồng mà đối tác tham gia.
- Vai trò trên từng hợp đồng.
- Thời gian tham gia và trạng thái quan hệ.
- Tài liệu hoặc ghi chú liên quan được hiển thị bằng `care.view` trong data scope.

Không tạo quan hệ đối tác cấp CARE độc lập trong phase hiện tại. Hub CARE chỉ tổng hợp từ `contract_partner`.

### 7.5. Quy tắc dữ liệu

- Không cho lưu `partner_id` không tồn tại trong List khách hàng.
- Không cho chọn hồ sơ khách hàng đã ngừng hoạt động khi tạo quan hệ mới.
- Nếu khách hàng ngừng hoạt động sau khi đã được chọn, dữ liệu lịch sử vẫn được giữ nguyên.
- Không xóa cứng quan hệ đối tác trên hợp đồng đã kích hoạt hoặc đã kết thúc; sử dụng `inactive` hoặc `effective_to`.
- Không cho các khoảng hiệu lực của cùng một đối tác, cùng vai trò và cùng hợp đồng bị trùng nhau.
- Mọi thao tác thêm, sửa hoặc ngừng quan hệ đối tác phải lưu audit trước và sau thay đổi.

### 7.6. Ngoài phạm vi

Trong phase hiện tại, CARE không:

- Cấu hình tỷ lệ phần trăm hoặc số tiền cố định phải chia cho đối tác.
- Tính doanh thu hoặc lợi nhuận làm cơ sở chia.
- Tính số phải trả, đã trả, còn phải trả hoặc công nợ đối tác.
- Sinh hoặc quản lý kỳ đối soát tài chính với đối tác.
- Tạo bút toán hoặc Adjustment liên quan đến phân chia đối tác.
- Dùng thông tin đối tác làm người thụ hưởng thanh toán.
- Dùng thông tin đối tác để cấp quyền truy cập dữ liệu.

## 8. Phạm vi sử dụng thông tin đối tác

- Phase hiện tại chỉ lưu và hiển thị thông tin đối tác cho người dùng nội bộ có `care.view` tại Hub CARE hoặc `care_contract.view` tại Hub Hợp đồng, trong data scope.
- Không xây dựng Partner Portal, Integration/Data Exchange Layer, API riêng, tài khoản hoặc nhóm quyền dành cho đối tác.
- Đối tác không truy cập trực tiếp CRM, CARE, database hoặc API nội bộ.
- Việc tích hợp hoặc trao đổi dữ liệu tự động với hệ thống đối tác, nếu phát sinh, phải được đặc tả và phê duyệt như một phạm vi riêng.

## 9. Phân quyền

| Hành động | Sale | Kế toán nội bộ | Admin |
|---|---:|---:|---:|
| Tạo/cập nhật deal trước khi chốt | Có | Xem | Có |
| Bàn giao deal | Có | Tiếp nhận | Có |
| Truy cập CRM chính | Theo quyền Sale | Theo phạm vi CARE | Có |
| Nhập hợp đồng thuê | Không | Có | Có |
| Kích hoạt hợp đồng | Không | Có khi có `care_contract.update` và đúng data scope | Có |
| Thiết lập lịch giá | Không | Có | Có |
| Quản lý Actual | Không | Có khi có quyền Sửa của Hub đang thao tác và đúng data scope | Có khi được cấp quyền Sửa tương ứng |
| Xem công nợ | Hạn chế | Có | Có |
| Lập lịch/hủy lịch chuyển mục đích tài sản | Không | Có khi có `care.update` và đúng data scope | Có |
| Tạo/sửa lịch sử bán tài sản | Không | Có khi có `care.update` và đúng data scope | Có khi được cấp `care.update` |
| Xem lịch sử bán tài sản | Có khi có `care.view` | Có khi có `care.view` | Có khi được cấp `care.view` |
| Quản lý thông tin đối tác trên hợp đồng | Đề xuất | Có khi có `care_contract.update` và đúng data scope | Có khi được cấp `care_contract.update` |
| Xem audit log | Không | Có khi có quyền Xem của Hub tương ứng và đúng data scope | Có khi được cấp quyền Xem tương ứng |
Bảng vai trò trên chỉ là gợi ý cấu hình. Mọi người dùng, kể cả Admin, phải được cấp quyền CRUD tương ứng trong Setting; vai trò không tự tạo quyền hoặc bỏ qua data scope/validation.

Các thao tác tài chính quan trọng phải lưu người thực hiện, thời gian, dữ liệu trước/sau và trạng thái nghiệp vụ của bản ghi; không sử dụng một trạng thái phê duyệt chung.

### 9.1. Nguyên tắc kiểm soát kế toán

- Kế toán nội bộ là chủ thể kiểm soát dữ liệu tài chính chính thức trên CARE.
- Phase hiện tại không cho phép tài khoản đối tác nhập, xem hoặc thao tác dữ liệu CARE.
- Thông tin đối tác trên hợp đồng không làm phát sinh quyền truy cập hoặc quyền thao tác tài chính.
- Các thay đổi ảnh hưởng doanh thu, công nợ hoặc dữ liệu tài chính được thực hiện trực tiếp khi người dùng có đúng quyền, đúng data scope, bản ghi ở trạng thái cho phép và vượt qua validation nghiệp vụ. Hệ thống dùng modal xác nhận ngắn và audit; không có bước gửi duyệt/phê duyệt nội bộ chung.
- Audit lưu trạng thái nghiệp vụ theo đúng loại bản ghi: Actual `draft/recorded`, Payment Allocation `active/reversed`, Adjustment `draft/applied`, Phụ lục `draft/applied`, hồ sơ đổi chủ `draft/scheduled/effective/cancelled` và kỳ thanh toán `unreconciled/reconciled/locked`.

### 9.2. Mở rộng module Phân quyền hiện có cho CARE

Module `Phân quyền` đang có trong hệ thống chỉ bổ sung hai nhóm quyền mới với tổng cộng tám quyền CRUD: `Xem`, `Tạo`, `Sửa`, `Xóa` cho CARE và `Xem`, `Tạo`, `Sửa`, `Xóa` cho Hợp đồng. Đây là nguồn quyết định quyền thực tế; không bổ sung quyền nghiệp vụ riêng cho Actual, Payment Allocation, Adjustment, xác nhận total, đối soát, khóa/mở khóa, tài liệu, audit hoặc dữ liệu tài chính.

#### 9.2.1. Danh sách quyền

Nhóm `CARE`:

| Mã quyền | Tên hiển thị | Phạm vi hành động |
|---|---|---|
| `care.view` | Xem CARE | Xem menu, Danh sách CARE, Hub CARE và dữ liệu CARE trong phạm vi được cấp |
| `care.create` | Tạo CARE | Tạo CARE từ Hub Hàng hóa, trực tiếp, Lead, Deal hoặc luồng hợp đồng |
| `care.update` | Sửa CARE | Sửa CARE và thêm/thao tác các record thuộc các tab trong Hub CARE theo trạng thái, data scope và validation nghiệp vụ |
| `care.delete` | Xóa CARE | Thực hiện xóa CARE khi đồng thời thỏa mãn toàn bộ điều kiện xóa nghiệp vụ |

Nhóm `Hợp đồng`:

| Mã quyền | Tên hiển thị | Phạm vi hành động |
|---|---|---|
| `care_contract.view` | Xem Hợp đồng | Xem Danh sách Hợp đồng, Hub Hợp đồng và dữ liệu hợp đồng trong phạm vi được cấp |
| `care_contract.create` | Tạo Hợp đồng | Tạo hợp đồng Nháp từ Deal, trực tiếp, từ Hub CARE hoặc hợp đồng thay thế |
| `care_contract.update` | Sửa Hợp đồng | Sửa Hợp đồng và thêm/thao tác các record thuộc các tab trong Hub Hợp đồng theo trạng thái, data scope và validation nghiệp vụ |
| `care_contract.delete` | Xóa Hợp đồng | Xóa hợp đồng Nháp khi thỏa mãn điều kiện xóa; không xóa cứng hợp đồng đã kích hoạt |

#### 9.2.2. Giao diện setting phân quyền

Giao diện phải tái sử dụng đúng pattern của module Phân quyền hiện có trong hệ thống, không sử dụng checkbox và không tạo màn cấu hình riêng cho CARE.

Cấu trúc hiển thị:

- Thêm hai nhóm accordion/collapse trong danh sách phân quyền hiện tại: `CARE` và `Hợp đồng`.
- Tiêu đề nhóm hiển thị tên module và icon mũi tên mở/thu gọn giống các nhóm quyền đang có.
- Khi mở nhóm, mỗi quyền được hiển thị trong một permission card riêng: nhãn quyền ở bên trái và toggle switch ở bên phải.
- Desktop hiển thị tối đa hai permission card trên một hàng theo grid hiện tại; màn hình hẹp chuyển về một card trên một hàng.
- Toggle bật sử dụng trạng thái active/màu primary của hệ thống; toggle tắt sử dụng trạng thái inactive hiện có.
- Không thay đổi cơ chế lưu, thông báo thành công/thất bại hoặc điều hướng của module Phân quyền hiện tại.

Nhóm accordion `CARE` gồm bốn permission card:

| Nhãn hiển thị | Mã quyền |
|---|---|
| `Xem CARE` | `care.view` |
| `Tạo CARE` | `care.create` |
| `Sửa CARE` | `care.update` |
| `Xóa CARE` | `care.delete` |

Nhóm accordion `Hợp đồng` gồm bốn permission card:

| Nhãn hiển thị | Mã quyền |
|---|---|
| `Xem hợp đồng` | `care_contract.view` |
| `Tạo hợp đồng` | `care_contract.create` |
| `Sửa hợp đồng` | `care_contract.update` |
| `Xóa hợp đồng` | `care_contract.delete` |

Hành vi toggle:

- Mỗi toggle phản ánh trực tiếp trạng thái được cấp/chưa được cấp của mã quyền tương ứng.
- Admin có thể bật/tắt quyền cho vai trò và override cho tài khoản nếu module Phân quyền hiện tại hỗ trợ override.
- Khi bật toggle `Tạo`, hệ thống bắt buộc tự bật toggle `Xem` trong cùng nhóm nếu quyền Xem đang tắt.
- Khi bật toggle `Sửa`, hệ thống bắt buộc tự bật toggle `Xem` trong cùng nhóm nếu quyền Xem đang tắt.
- Khi bật toggle `Xóa`, hệ thống bắt buộc tự bật toggle `Xem` trong cùng nhóm nếu quyền Xem đang tắt.
- Các quyền `Tạo`, `Sửa` và `Xóa` độc lập với nhau: bật/tắt một quyền không tự bật, tắt hoặc yêu cầu hai quyền còn lại.
- Khi tắt toggle `Xem` trong lúc một hoặc nhiều quyền phụ thuộc đang bật, hệ thống phải cảnh báo và chỉ tắt đồng thời `Xem` cùng các toggle `Tạo`, `Sửa` hoặc `Xóa` đang bật sau khi người cấu hình xác nhận.
- Trong thời gian đang lưu, các toggle của nhóm bị khóa để tránh gửi nhiều yêu cầu; nếu lưu lỗi, giao diện hoàn nguyên về trạng thái quyền gần nhất đã lưu và hiển thị lỗi theo pattern hiện tại.
- Mọi thay đổi phải lưu người thực hiện, thời điểm, vai trò/tài khoản bị thay đổi và giá trị trước/sau trong audit.
- Thay đổi quyền có hiệu lực ngay sau khi lưu hoặc từ lần refresh token/session kế tiếp theo cơ chế xác thực hiện có; tài khoản bị thu hồi quyền không được tiếp tục thao tác bằng màn đã mở trước đó.
- Khi `care.view` thay đổi, Hub Hàng hóa và Hub Khách hàng đang mở phải đánh giá lại quyền ở lần gọi API/refresh kế tiếp; dữ liệu CARE đã cache trên client phải được xóa khi quyền bị thu hồi.

#### 9.2.3. Quy tắc áp dụng quyền CARE

- Không có `care.view`: ẩn menu CARE, Danh sách CARE, link mở Hub CARE, toàn bộ Section CARE tại Hub Hàng hóa và ba tab `CARE`, `Doanh thu thuê`, `Công nợ` tại Hub Khách hàng; truy cập URL/API trực tiếp phải trả lỗi không đủ quyền.
- Khi không có `care.view`, hệ thống không được trả hoặc làm lộ trạng thái có/chưa có CARE, mã CARE, cảnh báo, badge, số hợp đồng, doanh thu, công nợ hoặc số lượng record liên quan trên các Hub nhúng.
- Có `care.view`: được xem Hub CARE và dữ liệu trong các tab của Hub, bao gồm số tiền, tài liệu và audit thuộc data scope; không mặc nhiên có quyền tạo, sửa hoặc xóa.
- Có `care.view` nhưng record/tài sản/khách hàng nằm ngoài data scope: CARE surface tương ứng phải bị ẩn, không hiển thị empty state giả hoặc số `0`.
- Quyền xem CARE không ảnh hưởng quyền xem master data nền của Hub Hàng hóa và Hub Khách hàng; chỉ điều khiển các section, tab, link, badge và dữ liệu phát sinh từ CARE.
- Không có `care.create`: ẩn/vô hiệu hóa `Tạo CARE` tại module CARE, Hub Hàng hóa, Lead và Deal. CARE tự động sinh từ luồng tạo hợp đồng chỉ được thực hiện khi người dùng đồng thời có `care_contract.create` và `care.create`; nếu thiếu quyền, hệ thống phải chặn và thông báo cần người có quyền tạo/liên kết CARE trước.
- Không có `care.update`: ẩn/vô hiệu hóa `Sửa CARE` và mọi hành động thêm hoặc làm thay đổi record trong các tab của Hub CARE; API phải chặn thao tác tương ứng.
- Không có `care.delete`: ẩn/vô hiệu hóa `Xóa CARE`; không cho gửi API xóa.
- Có `care.delete` không bỏ qua điều kiện xóa tại mục 2.2.2. CARE đã có dữ liệu nghiệp vụ vẫn không được xóa cứng.
- Có `care.update`: được sửa CARE và thêm/thao tác các record thuộc tab trong Hub CARE, gồm các hành động nghiệp vụ như ghi nhận Actual, phân bổ/đảo phân bổ, tạo/áp dụng Adjustment, xác nhận total, đối soát hoặc khóa/mở khóa khi các hành động này được thực hiện từ Hub CARE. Quyền này không bỏ qua trạng thái bất biến, điều kiện khóa, data scope hoặc validation nghiệp vụ.
- `care.create` và `care.delete` chỉ điều khiển việc tạo/xóa hồ sơ CARE gốc; không được dùng làm điều kiện tạo hoặc xóa record con trong tab.

#### 9.2.4. Quy tắc áp dụng quyền Hợp đồng

- Không có `care_contract.view`: ẩn menu/danh sách hợp đồng, link mở Hub Hợp đồng và tab Hợp đồng trong Hub CARE; mã hợp đồng tại màn khác chỉ hiển thị dạng văn bản nếu người dùng có quyền xem bản ghi cha.
- Có `care_contract.view`: được xem Hub Hợp đồng và dữ liệu trong các tab của Hub, bao gồm số tiền, tài liệu và audit thuộc data scope; không mặc nhiên có quyền tạo, sửa hoặc xóa.
- Không có `care_contract.create`: ẩn/vô hiệu hóa mọi hành động `Tạo hợp đồng`, `Tạo từ Deal`, `Tạo trực tiếp` và `Tạo hợp đồng thay thế`.
- Không có `care_contract.update`: ẩn/vô hiệu hóa `Sửa`, `Kiểm tra & kích hoạt` và mọi hành động thêm hoặc làm thay đổi record trong các tab của Hub Hợp đồng, gồm Actual, Payment Allocation, Adjustment, Phụ lục, total kỳ chưa trọn, đối soát và khóa/mở khóa; API phải chặn thao tác tương ứng.
- Không có `care_contract.delete`: ẩn/vô hiệu hóa `Xóa` hợp đồng Nháp.
- Có `care_contract.update`: được sửa, kiểm tra và kích hoạt/chuyển `pending_start` cho hợp đồng Nháp; đồng thời được thêm/thao tác các record thuộc tab trong Hub Hợp đồng theo trạng thái và data scope. Quyền này không cho sửa đè trường đã khóa của hợp đồng đã kích hoạt và không bỏ qua luồng Adjustment/Phụ lục hoặc validation nghiệp vụ.
- Có `care_contract.delete` không cho xóa hợp đồng đã kích hoạt hoặc hợp đồng Nháp đã phát sinh dữ liệu bị khóa theo mục 12.2.1.
- `care_contract.create` và `care_contract.delete` chỉ điều khiển việc tạo/xóa hồ sơ Hợp đồng gốc; không được dùng làm điều kiện tạo hoặc xóa record con trong tab.

#### 9.2.5. Kết hợp quyền hành động và phạm vi dữ liệu

Ràng buộc hợp lệ của cấu hình quyền:

```text
care.create = true  -> care.view = true
care.update = true  -> care.view = true
care.delete = true  -> care.view = true

care_contract.create = true -> care_contract.view = true
care_contract.update = true -> care_contract.view = true
care_contract.delete = true -> care_contract.view = true
```

- Backend/API lưu cấu hình quyền phải validate các ràng buộc trên, không chỉ dựa vào hành vi tự bật toggle của frontend.
- Không tồn tại dependency giữa `create`, `update` và `delete` trong cùng nhóm. Mọi tổ hợp như chỉ `view + create`, chỉ `view + update`, chỉ `view + delete` hoặc `view + create + delete` đều hợp lệ.
- Ràng buộc cần thêm `care.create` khi tạo hợp đồng trên tài sản chưa có CARE là điều kiện của nghiệp vụ cụ thể, không phải dependency tự động giữa các toggle CRUD của hai nhóm.

Một thao tác chỉ được phép khi đồng thời thỏa mãn:

```text
authorized
  = action_permission
  AND data_scope_permission
  AND record_state_allows_action
  AND business_validation_allows_action
```

- Quyền hành động không tự mở rộng phạm vi dữ liệu. Người dùng có quyền sửa nhưng không nằm trong scope của CARE/hợp đồng vẫn không được xem hoặc sửa record đó.
- `internal_manager_id`, phạm vi tổ chức và phạm vi tài sản/hợp đồng tiếp tục được áp dụng sau kiểm tra quyền CRUD.
- Hệ thống không kiểm tra quyền nghiệp vụ chuyên biệt ngoài tám quyền CRUD trên. Các hành động tạo/sửa/xóa hoặc chuyển trạng thái record con dùng quyền `update` của Hub nơi người dùng thực hiện thao tác, kết hợp data scope, trạng thái và validation.
- Nếu cùng một loại record được hiển thị ở cả Hub CARE và Hub Hợp đồng, thao tác từ Hub CARE dùng `care.update`, thao tác từ Hub Hợp đồng dùng `care_contract.update`. API phải nhận và kiểm tra ngữ cảnh Hub hợp lệ; không cho giả mạo ngữ cảnh để vượt data scope.
- Riêng đổi chủ không có quyền phê duyệt riêng; hành động yêu cầu đồng thời `care.update`, `care_contract.update`, phạm vi dữ liệu và trạng thái bản ghi phù hợp.
- Frontend phải ẩn/vô hiệu hóa hành động không có quyền; backend/API bắt buộc kiểm tra độc lập, không tin vào trạng thái nút trên giao diện.
- Danh sách, tổng số, badge và kết quả tìm kiếm chỉ được tính từ các record người dùng có quyền xem; không làm lộ số lượng dữ liệu ngoài scope.

## 10. Báo cáo

### 10.1. Bản chất báo cáo CARE

```text
CARE Reporting = Tài sản + Dòng tiền + Vận hành + Rủi ro
```

Báo cáo CARE không chỉ là báo cáo kế toán. Mục tiêu là cung cấp một góc nhìn hợp nhất để chủ nhà, Finance/Rental và người quản lý biết:

- Tài sản đang tạo ra bao nhiêu tiền thực tế.
- Tài sản đang vận hành có hiệu quả không.
- Tài sản đang được thuê, đang trống hay tạm dừng.
- Có vấn đề nào cần xử lý ngay.

Dashboard CARE phải có bốn trụ cột chính.

Dashboard phase hiện tại sử dụng sáu khoản chi phí tổng hợp tại tab `Chi phí vận hành` để tính `net_rental_revenue`. Báo cáo chi tiết theo kỳ chi, nhà cung cấp hoặc Actual/Expected Expense vẫn thuộc backlog.


### 10.2. Dòng tiền - Cashflow

Câu hỏi cần trả lời:

> Tiền thực tế đang vào, đang ra và hiện còn lại bao nhiêu?

Chỉ số tối thiểu:

- Thu nhập dự kiến theo hợp đồng - Expected Income.
- Thu nhập thực nhận - Actual Income.
- Công nợ phải thu.

Công thức tham chiếu:

```text
actual_income = SUM(Actual Income đã xác nhận)
receivable = SUM(MAX(0, Expected Income + Adjustment - Actual Income đã phân bổ))
```

Báo cáo phải tách Expected và Actual, không được ghi nhận Expected như tiền đã thực thu.

### 10.3. Hiệu suất tài sản - Performance

Câu hỏi cần trả lời:

> Tài sản này có đáng tiếp tục nắm giữ hoặc khai thác không?

Chỉ số tối thiểu:

- Yield theo kỳ.
- Tổng thu theo thời gian.
- Giá trị tài sản hiện tại hoặc giá trị cơ sở dùng để tính.
- Tỷ lệ vận hành cấp tài sản (`Occupancy Rate`).
- Số ngày trống.
- `estimated_property_vacancy_loss` ở cấp tài sản nếu có đủ cơ sở tính; không tính theo rental unit trong phase hiện tại.
- Giá thuê trung bình thực tế.
- So sánh hiệu suất giữa các tài sản.

Công thức tham chiếu:

```text
gross_yield = doanh thu thuê năm / giá trị tài sản
occupancy_rate = occupied_property_days / available_property_days
estimated_property_vacancy_loss = doanh thu tiềm năng ước tính cấp tài sản trong thời gian Vacancy
```

Mỗi tỷ lệ phải hiển thị rõ:

- Khoảng thời gian tính.
- Giá trị tài sản được sử dụng.
- Dữ liệu Expected hay Actual.

Chức năng so sánh tài sản phải sử dụng cùng khoảng thời gian và cùng công thức để tránh so sánh sai lệch.

### 10.4. Trạng thái vận hành - Operation

Câu hỏi cần trả lời:

> Tài sản đang vận hành có ổn định không?

Thông tin tối thiểu:

- Trạng thái hiện tại: `Occupied`, `Vacancy` hoặc `Pause`.
- Người thuê và hợp đồng hiện tại.
- Ngày bắt đầu trạng thái hiện tại.
- Số ngày ở trạng thái hiện tại.
- Ngày hết hạn hợp đồng.
- Kỳ thu/chi tiếp theo.
- Tác vụ vận hành đang mở.
- Lịch sử thay đổi trạng thái.

Trạng thái phải được lấy từ Occupancy Timeline, không suy ra duy nhất từ trường trạng thái hiện tại hoặc ngày hợp đồng.

### 10.5. Rủi ro và cảnh báo - Risk

Câu hỏi cần trả lời:

> Có vấn đề gì cần xử lý ngay và ai chịu trách nhiệm xử lý?

Các nhóm cảnh báo tối thiểu:

- Khách thuê nợ tiền.
- Khoản thu quá hạn.
- Tài sản trống lâu.
- Hợp đồng sắp hết hạn.
- Hợp đồng đã hết hạn nhưng trạng thái vận hành chưa được cập nhật.
- Giá thuê chưa có lịch giá hợp lệ cho kỳ tiếp theo.
- Rent Schedule bị chồng lấn hoặc có khoảng trống.
- Occupancy Timeline bị chồng lấn hoặc thiếu thời gian.
- Actual chưa được phân bổ vào Expected.

- Tác vụ CARE quá hạn.

Mỗi cảnh báo cần có:

- Mức độ: thấp, trung bình, cao hoặc nghiêm trọng.
- Tài sản/hợp đồng/kỳ liên quan.
- Nội dung và nguyên nhân.
- Ngày phát hiện.
- Người/đơn vị chịu trách nhiệm.
- Hạn xử lý.
- Next Action.
- Trạng thái xử lý.
- Lịch sử cập nhật và đóng cảnh báo.

Ngưỡng cảnh báo phải có khả năng cấu hình, ví dụ:

- Nợ quá hạn trên X ngày.
- Vacancy kéo dài trên Y ngày.
- Hợp đồng còn Z ngày sẽ hết hạn.

### 10.6. Cấu trúc Dashboard CARE

Dashboard nên tổ chức theo thứ tự ưu tiên:

1. **Risk:** việc cần xử lý ngay.
2. **Cashflow:** tiền vào, tiền ra, lợi nhuận và công nợ.
3. **Operation:** tài sản đang thuê, trống hoặc tạm dừng.
4. **Performance:** hiệu quả và so sánh tài sản.

Dashboard tổng hợp phải cho phép drill-down theo chuỗi:

```text
Toàn hệ thống
  -> Chủ nhà
      -> Tài sản/CARE record
          -> Hợp đồng
              -> Kỳ Expected/Actual hoặc chi phí
```

Mọi chỉ số tổng hợp phải có khả năng truy ngược về bản ghi nguồn.

### 10.7. Góc nhìn theo vai trò

#### Chủ nhà

- Thu nhập thực nhận.
- Công nợ khách thuê.
- Trạng thái tài sản.
- Hiệu suất và cảnh báo liên quan tới tài sản của mình.

#### Finance/Rental nội bộ

- Expected, Actual và công nợ chi tiết.
- Dòng tiền chưa phân bổ.
- Dữ liệu chờ kiểm tra hoặc xử lý nghiệp vụ.
- Thông tin đối tác liên quan đến hợp đồng.
- Sai lệch dữ liệu hoặc chứng từ.

#### Admin/Quản lý

- Tổng quan toàn hệ thống.
- So sánh tài sản và chủ nhà.
- Danh sách hợp đồng và CARE theo đối tác.
- Danh sách rủi ro và việc quá hạn.
- Audit và chất lượng dữ liệu.

### 10.8. Yêu cầu về dữ liệu báo cáo

- Báo cáo Cashflow phải ưu tiên dữ liệu Actual đã ghi nhận.
- Báo cáo kế hoạch phải ghi rõ sử dụng Expected.
- Performance phải lấy thời gian thuê/trống từ Occupancy Timeline.
- Giá dùng để sinh doanh thu dự kiến phải lấy từ Rent Schedule.
- Kỳ đã khóa sổ phải giữ nguyên kết quả lịch sử. Nếu cần thay đổi nghĩa vụ, người dùng phải có quyền Sửa của Hub đang thao tác, mở khóa và ghi audit trước, sau đó xử lý bằng Adjustment/Phụ lục hợp lệ; không suy ra luồng sửa/đảo Actual `recorded`.
- Mọi chỉ số phải ghi nhận thời điểm dữ liệu được cập nhật gần nhất.

CARE cần hỗ trợ tối thiểu:

- Doanh thu dự kiến và thực nhận.
- Công nợ theo kỳ, hợp đồng, tài sản và chủ nhà.
- Tỷ lệ vận hành cấp tài sản, số ngày trống và `estimated_property_vacancy_loss`; không tính tỷ lệ lấp đầy theo rental unit trong phase hiện tại.
- ROI/Yield theo tài sản.
- Danh sách đối tác liên quan theo hợp đồng và CARE.



## 11. Yêu cầu phi chức năng

- Không cho phép đối tác truy cập trực tiếp CRM, CARE, database hoặc API nội bộ.
- Mọi dữ liệu tài chính phải có audit trail.
- Các bản ghi đã đối soát hoặc đã phát sinh Actual không được sửa/xóa trực tiếp.
- Thay đổi phải thực hiện qua Adjustment hợp lệ hoặc quy trình hủy/điều chỉnh tương ứng; không sửa/xóa trực tiếp dữ liệu tài chính đã phát sinh.
- Hệ thống phải hỗ trợ phân quyền đến hành động và phạm vi dữ liệu.
- Quan hệ đối tác phải tham chiếu List khách hàng và không tạo bản sao master data khách hàng.

## 12. Quản lý hợp đồng thuê theo ba cấp độ

### 12.1. Phân loại hợp đồng

CARE phải hỗ trợ ba loại hợp đồng thuê. Loại hợp đồng quyết định bộ trường, quy tắc kiểm tra và mẫu màn hình, nhưng không làm thay đổi các nguyên tắc chung về master data, Rent Schedule, Payment Schedule, Expected/Actual Cashflow và audit. Sáu khoản chi phí tổng hợp áp dụng ở cấp CARE; điều khoản chi phí chi tiết theo hợp đồng chưa áp dụng trong phase hiện tại.

| Loại hợp đồng | Phạm vi sử dụng | Đặc điểm nghiệp vụ chính |
|---|---|---|
| `residential` - Hợp đồng nhà ở | Căn hộ, nhà phố, biệt thự cho cá nhân/hộ gia đình thuê để ở | Thông tin người ở, tạm trú, bàn giao nội thất, điện nước/phí dịch vụ, đặt cọc và chu kỳ thanh toán đơn giản |
| `business` - Hợp đồng kinh doanh | Mặt bằng bán lẻ, văn phòng, trường học, nhà hàng, trạm viễn thông hoặc diện tích khai thác thương mại | Phạm vi/diện tích thuê, thời gian miễn tiền thuê, cải tạo, biển hiệu, giấy phép, phí quản lý, CPI hoặc biên độ điều chỉnh giá |
| `enterprise` - Hợp đồng doanh nghiệp | Hợp đồng có pháp nhân lớn, quy trình chứng từ và điều kiện thanh toán phức tạp | Hồ sơ pháp nhân, hóa đơn/chứng từ bắt buộc, SLA thanh toán, miễn/giảm tiền thuê, phạt vi phạm, dịch vụ và nhiều phụ lục |

Loại hợp đồng được chọn khi tạo mới. Sau khi hợp đồng đã kích hoạt, không được đổi trực tiếp loại hợp đồng; người dùng phải tạo hợp đồng thay thế và lưu đầy đủ liên kết/audit, không dùng phê duyệt để đổi loại tại chỗ.

### 12.2. Màn quản lý hợp đồng thuê

Module hợp đồng thuê thuộc CARE/Finance-Rental và tối thiểu có:

- Danh sách hợp đồng: tìm kiếm, lọc theo loại, trạng thái, tài sản, chủ nhà, người thuê, ngày hết hạn và tình trạng công nợ.
- Tạo hợp đồng: hỗ trợ tạo từ Deal đã chốt hoặc tạo trực tiếp.
- Sửa hợp đồng nháp: cho phép cập nhật toàn bộ dữ liệu chưa kích hoạt.
- Xem hợp đồng: hiển thị quan hệ Chủ nhà - Tài sản - Người thuê, mô tả phạm vi thuê nếu có, lịch giá, kỳ thanh toán, cọc, công nợ, tài liệu và lịch sử.
- Điều chỉnh hợp đồng đang hiệu lực: không sửa đè dữ liệu đã sinh dòng tiền; phải tạo Adjustment/Phụ lục có ngày hiệu lực.
- Gia hạn, chấm dứt và tạo hợp đồng thay thế.
- Lập lịch chuyển mục đích sử dụng tài sản, xem các hợp đồng bị tác động và thời điểm ngừng tính dòng tiền.
- Quản lý phiên bản file hợp đồng, phụ lục, biên bản bàn giao, hóa đơn/chứng từ và tài liệu pháp lý.

#### 12.2.1. Màn Danh sách Hợp đồng

Màn Danh sách Hợp đồng hiển thị mỗi hợp đồng trên một dòng và là điểm truy cập tập trung đến Hub Hợp đồng, màn Edit Hợp đồng và các luồng nghiệp vụ theo trạng thái. Màn này không phải Hub Hợp đồng; Hub Hợp đồng là màn chi tiết của một hợp đồng cụ thể.

Phần đầu màn hình:

- Chỉ số số hợp đồng đang hiệu lực và tổng số hợp đồng.
- Số hợp đồng sắp hết hạn theo ngưỡng cảnh báo.
- Tổng công nợ quá hạn và số hợp đồng đang có nợ quá hạn.
- Hành động `Tạo hợp đồng`.

Tìm kiếm phải hỗ trợ tối thiểu:

- Mã hợp đồng.
- `product_code`.
- Tên chủ nhà.
- Tên người thuê/pháp nhân thuê.
- Mã CARE.

Bộ lọc:

- Loại hợp đồng: Nhà ở, Kinh doanh hoặc Doanh nghiệp.
- Trạng thái hợp đồng.
- Hàng hóa.
- Chủ nhà.
- Người thuê.
- CARE record.
- Nhân viên Finance/Rental phụ trách.
- Nguồn tạo: Deal hoặc trực tiếp.
- Khoảng ngày bắt đầu/kết thúc.
- Hợp đồng sắp hết hạn trong X ngày.
- Tình trạng công nợ.
- Người dùng có thể xóa toàn bộ điều kiện lọc để trở về danh sách mặc định.

Các cột mặc định:

| Cột | Nội dung và quy tắc |
|---|---|
| `Hợp đồng` | Hiển thị mã hợp đồng, loại hợp đồng và mã CARE. Mã hợp đồng là hyperlink mở Hub Hợp đồng trong tab mới. |
| `Hàng hóa` | Hiển thị `product_code`, không hiển thị `product_id`. `product_code` là hyperlink mở Hub Hàng hóa trong tab mới. |
| `Chủ nhà` | Hiển thị chủ nhà có hiệu lực đối với hợp đồng; tên là hyperlink mở Hub Khách hàng trong tab mới. |
| `Người thuê` | Hiển thị cá nhân/pháp nhân thuê; tên là hyperlink mở Hub Khách hàng trong tab mới. |
| `Thời hạn & giá` | Hiển thị ngày bắt đầu, ngày kết thúc và giá đang có hiệu lực từ Rent Schedule. Không lấy một trường giá cố định trên hợp đồng để thay thế Rent Schedule. |
| `Trạng thái` | Hiển thị trạng thái hợp đồng và thông tin bổ sung phù hợp như số ngày còn lại, ngày bắt đầu dự kiến hoặc trạng thái đối soát. |
| `Công nợ` | Hiển thị tổng số còn phải thu của hợp đồng; số quá hạn phải được làm rõ. Hợp đồng Nháp/chưa sinh Expected hiển thị `—`. |
| `Thao tác` | Hiển thị hành động phù hợp với trạng thái hợp đồng và quyền người dùng. |

Quy tắc hyperlink:

- Mã CARE hiển thị cùng hợp đồng phải mở Hub CARE tương ứng trong tab mới.
- Mã hợp đồng, Hàng hóa, Chủ nhà, Người thuê và CARE phải liên kết bằng ID master tương ứng, không liên kết bằng tên hoặc mã hiển thị.
- Nhấp hyperlink không được đồng thời kích hoạt hành động của dòng.
- Nếu bản ghi liên quan không tồn tại hoặc người dùng không có quyền xem, hiển thị giá trị dạng văn bản thường hoặc `—`.

Thao tác theo trạng thái:

- Hợp đồng `Nháp`: `Hub`, `Sửa`, `Xóa` và `Kiểm tra & kích hoạt`; thao tác kích hoạt yêu cầu `care_contract.update` và đúng data scope.
- Hợp đồng `Chờ bắt đầu`: `Hub`; cho phép mở Sửa để hoàn thiện dữ liệu nhưng không đổi ngày bắt đầu nối tiếp nếu việc đổi làm chồng lấn hợp đồng cũ.
- Hợp đồng `Đang hiệu lực`: `Hub` dùng `care_contract.view`; `Sửa`, `Tạo phụ lục/Adjustment` dùng `care_contract.update`; `Tạo hợp đồng thay thế` dùng `care_contract.create`. `Gia hạn` chỉ hiển thị khi có `care_contract.update` và còn không quá một tháng đến ngày kết thúc.
- Hợp đồng `Sắp hết hạn`: ưu tiên hành động `Gia hạn` nếu chưa có hợp đồng gia hạn con.
- Hợp đồng `Hết hạn`/`Đã chấm dứt`: `Hub`, xem lịch sử và `Tạo hợp đồng thay thế`; không cho sửa dữ liệu nghiệp vụ hoặc xóa cứng. Công nợ, cọc, tài liệu và audit còn lại tiếp tục được theo dõi trên chính hợp đồng.
- Các hành động có thể được đặt trong menu mở rộng nhưng tên hành động và ảnh hưởng phải rõ ràng.

Quy tắc xóa hợp đồng Nháp:

- Nút `Xóa` chỉ xuất hiện khi hợp đồng ở trạng thái Nháp và người dùng có `care_contract.delete`.
- Khi nhấp `Xóa`, hệ thống phải mở modal xác nhận; không xóa ngay.
- Modal hiển thị mã hợp đồng, Hàng hóa và cảnh báo ảnh hưởng; có hai hành động `Hủy` và `Xác nhận xóa`.
- Chỉ cho xóa khi hợp đồng chưa phát sinh Expected/Actual, công nợ, Adjustment/Phụ lục, tài liệu đã xác minh hoặc tác vụ hệ thống đang xử lý.
- Xóa hợp đồng Nháp không được xóa CARE record hoặc các hợp đồng khác của cùng Hàng hóa.
- Hợp đồng đã kích hoạt không được xóa cứng; phải sử dụng quy trình hủy, chấm dứt hoặc thay thế.
- Thao tác xóa phải lưu audit người thực hiện, thời điểm và lý do nếu được yêu cầu.

Hiển thị danh sách:

- Hỗ trợ sắp xếp theo mã hợp đồng, ngày bắt đầu, ngày kết thúc, trạng thái, công nợ và thời điểm cập nhật.
- Hỗ trợ phân trang và hiển thị tổng số bản ghi phù hợp với điều kiện lọc.
- Khi không có kết quả, hiển thị trạng thái rỗng và cho phép xóa điều kiện lọc.
- Các cột phụ như Kỳ thu tiếp theo, CARE và Nhân viên phụ trách có thể được cấu hình ẩn/hiện.
- Mọi số liệu công nợ và giá hiện tại phải truy ngược được về Expected/Actual và Rent Schedule nguồn.

#### 12.2.1.1. Màn Hub Hợp đồng

Hub Hợp đồng là màn chi tiết của một hợp đồng thuê cụ thể. Màn hình tổng hợp quan hệ các bên, điều khoản, Rent Schedule, Payment Schedule, Expected/Actual Cashflow, công nợ, tiền đặt cọc, tài liệu, tác vụ và audit theo phạm vi `contract_id`; không thay thế Hub CARE hoặc các master Hub liên quan.

##### 12.2.1.1.1. Điều kiện truy cập và phạm vi dữ liệu

- Người dùng phải có `care_contract.view` và hợp đồng phải thuộc data scope được cấp.
- `care_contract.view` cho phép xem số tiền, tài liệu, Actual, công nợ và audit của hợp đồng trong data scope; không kiểm tra quyền xem riêng cho từng tab hoặc loại dữ liệu.
- API từng tab phải kiểm tra quyền trước khi trả dữ liệu; frontend không được tải toàn bộ dữ liệu rồi chỉ ẩn tab hoặc cột.
- Mọi tổng hợp trên Hub chỉ lấy dữ liệu thuộc hợp đồng hiện tại. Dữ liệu tổng toàn tài sản hoặc toàn CARE phải mở tại Hub CARE.
- Hợp đồng Nháp vẫn có Hub để xem và hoàn thiện dữ liệu nhưng các tab chưa phát sinh nghiệp vụ phải hiển thị trạng thái rỗng phù hợp, không hiển thị số `0` gây hiểu nhầm.

##### 12.2.1.1.2. Phần đầu màn hình và quan hệ hợp đồng

Phần đầu hiển thị tối thiểu:

- Breadcrumb `Danh sách Hợp đồng / {contract_code}`.
- Mã hợp đồng, loại hợp đồng, trạng thái và nguồn tạo.
- Ngày bắt đầu, ngày kết thúc và số ngày còn lại khi sắp hết hạn.
- Người phụ trách chính.
- Badge cảnh báo nếu hợp đồng có công nợ quá hạn, thiếu tài liệu hoặc đang chờ xử lý.

Dải quan hệ hiển thị:

```text
Chủ nhà -> Hàng hóa -> Người thuê -> CARE record
```

- Tên Chủ nhà và Người thuê là hyperlink mở Hub Khách hàng bằng ID master tương ứng.
- `product_code` là hyperlink mở Hub Hàng hóa bằng `product_id`.
- Mã CARE là hyperlink mở Hub CARE bằng `care_record_id`.
- Hyperlink mở trong tab mới và chỉ hoạt động nếu người dùng có quyền xem bản ghi đích.
- Nếu hợp đồng có nhiều bên ký hoặc đối tác, dải quan hệ hiển thị các bên chính; danh sách đầy đủ được mở từ chi tiết hợp đồng.
- Không dùng tên snapshot hoặc chuỗi hiển thị để xác định liên kết.

##### 12.2.1.1.3. Hành động đầu màn hình

Các hành động chính theo trạng thái và quyền:

- `Tạo phụ lục`: mở Modal Tạo phụ lục theo mục 12.2.3.
- `Gia hạn`: chỉ hiển thị khi còn không quá một tháng đến hạn; mở form Tạo Hợp đồng mới theo quy tắc tại mục 5.7.11.
- `Tạo tác vụ`: mở form/modal tạo tác vụ và tự gắn `contract_id`, `care_record_id`, `product_id`.
- Menu mở rộng có thể gồm `Chỉnh sửa`, `Tạo hợp đồng thay thế` hoặc `Xóa Nháp` theo trạng thái và quyền. Chấm dứt hợp đồng chỉ thực hiện từ màn Sửa Hợp đồng; Hub Hợp đồng không có hành động `Tải xuống` riêng.

Quy tắc:

- Hợp đồng Nháp được sửa trực tiếp; không tạo phụ lục để sửa dữ liệu Nháp.
- Hợp đồng đã kích hoạt không cho sửa đè điều khoản đã sinh dữ liệu; thay đổi phải qua Adjustment/Phụ lục có ngày hiệu lực.
- Hợp đồng đã hết hạn, chấm dứt hoặc hủy chỉ đọc, trừ hành động bổ sung tài liệu, tạo bản thay thế hoặc Adjustment kế toán được phép.
- Hành động nguy hiểm phải yêu cầu xác nhận, nêu ảnh hưởng và chống gửi lặp.

##### 12.2.1.1.4. Chỉ số nhanh

Phần chỉ số đầu Hub hiển thị tối thiểu:

- `Giá hiện tại`: lấy từ dòng Rent Schedule `applied` có hiệu lực tại ngày xem, kèm ngày bắt đầu áp dụng.
- `Công nợ`: tổng số còn phải thu của các Expected Component thuộc hợp đồng; làm rõ số quá hạn và tuổi nợ lớn nhất.
- `Kỳ thu tiếp theo`: Expected Period gần nhất chưa hoàn tất, kèm ngày đến hạn.

Quy tắc:

- Không lấy một trường giá cố định trên hợp đồng thay cho Rent Schedule.
- Không tính Actual chưa phân bổ vào số đã thu hoặc công nợ.
- Nếu không có dữ liệu hợp lệ, hiển thị `—` và trạng thái giải thích, không mặc định `0`.
- Nhấp chỉ số mở đúng tab và giữ bộ lọc liên quan.

##### 12.2.1.1.5. Danh sách tab

Hub Hợp đồng gồm các tab:

1. `Tổng quan`.
2. `Lịch giá`.
3. `Lịch thanh toán`.
4. `Dòng tiền`.
5. `Công nợ`.
6. `Đặt cọc`.
7. `Chi phí & trách nhiệm`.
8. `Tài liệu`.
9. `Tác vụ`.
10. `Lịch sử chỉnh sửa`.
11. `Lịch sử & Audit`.

Tab đang chọn phải được giữ khi làm mới dữ liệu hoặc quay lại từ một bản ghi con. `care_contract.view` cho phép xem toàn bộ tab của Hub Hợp đồng trong data scope; không có quyền xem riêng theo tab.

##### 12.2.1.1.6. Tab Tổng quan

Tab Tổng quan hiển thị các khối:

`Thông tin hợp đồng`:

- Ngày ký, thời hạn, ngày bắt đầu tính tiền.
- Chu kỳ và thời điểm thanh toán.
- Phạm vi thuê dạng mô tả.
- Loại hợp đồng, nguồn tạo và người phụ trách.
- Trạng thái hợp đồng, người kích hoạt và thời gian kích hoạt.

`Thu tiền kỳ hiện tại`:

- Kỳ được chọn theo ngày hiện tại hoặc kỳ gần nhất còn nghĩa vụ.
- Expected sau Adjustment.
- Actual đã phân bổ.
- Số còn lại, tỷ lệ đã thu và số ngày quá hạn.
- Liên kết mở chi tiết kỳ hoặc tab Công nợ.

`Tiền đặt cọc`:

- Nghĩa vụ phải nộp.
- Tổng đã nhận và đã hoàn.
- Bên đang giữ cọc.
- Số dư và trạng thái hiện tại.

`Cần chú ý`:

- Công nợ quá hạn.
- Hợp đồng sắp hết hạn.
- Thiếu tài liệu/chứng từ bắt buộc.
- Kỳ cần nhập total hoặc Adjustment cần xử lý.
- Tác vụ quá hạn và cảnh báo chưa đóng.

Mỗi cảnh báo phải có hành động mở đúng đối tượng nguồn; việc đóng cảnh báo không được tự sửa số liệu nghiệp vụ.

##### 12.2.1.1.7. Tab Lịch giá

Tab Lịch giá hiển thị Rent Schedule của hợp đồng dưới dạng timeline và bảng chi tiết.

Các cột tối thiểu:

- Khoảng hiệu lực từ ngày - đến ngày.
- Giá thuê và đơn vị tính.
- Loại điều chỉnh hoặc tỷ lệ thay đổi.
- Nguồn: hợp đồng gốc hoặc Phụ lục, kèm liên kết bản ghi nguồn. Adjustment chỉ hiển thị tại Expected, không phải nguồn của Rent Schedule.
- Trạng thái dữ liệu: `Nháp` hoặc `Đã áp dụng`.
- Trạng thái thời gian: `Tương lai`, `Đang áp dụng` hoặc `Đã kết thúc`.

Quy tắc:

- Các khoảng Rent Schedule không được chồng lấn và phải nằm trong thời hạn hợp đồng hợp lệ.
- Dòng Rent Schedule `applied` không được sửa/xóa trực tiếp; thay đổi giá phải qua Phụ lục.
- `Tạo phụ lục giá` mở Modal Tạo phụ lục với loại điều chỉnh giá được chọn sẵn.
- Timeline chỉ là cách trình bày; bảng dữ liệu và tham chiếu nguồn là căn cứ nghiệp vụ.

##### 12.2.1.1.8. Tab Lịch thanh toán

Tab Lịch thanh toán hiển thị điều khoản Payment Schedule và các kỳ đã/dự kiến sinh.

Thông tin điều khoản:

- Chu kỳ thanh toán.
- Thời điểm thanh toán đầu kỳ/cuối kỳ.
- Quy tắc ngày đến hạn.
- Quy tắc prorata.
- Điều kiện chứng từ và SLA nếu áp dụng.

Bảng kỳ tối thiểu gồm:

- Mã kỳ.
- Khoảng tính tiền.
- Ngày đến hạn.
- Số tiền dự kiến.
- Rent Schedule/điều khoản nguồn.
- Trạng thái sinh Expected.

Mọi thay đổi Payment Schedule sau kích hoạt phải qua phụ lục/Adjustment và xử lý record đã có Actual theo quy tắc khóa.

##### 12.2.1.1.9. Tab Dòng tiền

Tab Dòng tiền hiển thị Expected và Actual theo kỳ của hợp đồng, có bộ lọc năm, trạng thái và loại thành phần.

Các chỉ số tổng hợp:

- Tổng Expected sau Adjustment.
- Tổng Actual đã ghi nhận và phân bổ.
- Tổng còn phải thu.
- Tỷ lệ đã thu.

Bảng kỳ tối thiểu gồm:

- Kỳ.
- Expected sau Adjustment.
- Actual đã phân bổ.
- Số còn lại.
- Trạng thái.
- `Chi tiết` yêu cầu `care_contract.view`; `Phân bổ` yêu cầu `care_contract.update` và trạng thái hợp lệ.

Quy tắc:

- Có thể drill-down đến Expected Period, từng Expected Component, Actual và Payment Allocation.
- Không cộng Actual chưa phân bổ vào số đã thu của hợp đồng.
- Một Actual phân bổ cho nhiều hợp đồng chỉ tính phần Allocation thuộc Expected Component của hợp đồng hiện tại.
- Không sửa Expected hoặc Rent Schedule trực tiếp từ tab này.

##### 12.2.1.1.10. Tab Công nợ

Tab Công nợ tập trung các khoản còn phải thu của hợp đồng.

Bảng tối thiểu gồm:

- Kỳ và ngày đến hạn.
- Số phải thu sau Adjustment.
- Số Actual đã phân bổ.
- Số còn lại.
- Tuổi nợ và trạng thái.
- Người phụ trách xử lý.
- Hành động xem/xử lý.

Hành động:

- `Ghi nhận thanh toán`: tạo Actual và chuyển sang phân bổ; không sửa trực tiếp số đã thu trên dòng công nợ.
- `Tạo tác vụ`: mở modal Tạo tác vụ, tự gắn hợp đồng và kỳ công nợ nguồn; nội dung nhắc nợ được nhập trong tên, mô tả và Next Action của tác vụ. Việc tạo hoặc hoàn thành tác vụ không làm thay đổi số liệu tài chính.
- `Phân bổ`: gán Actual hiện có vào Expected Component cụ thể.
- `Xem`: mở chi tiết kỳ, thành phần và lịch sử phân bổ.

Tab phải hiển thị lịch sử xử lý thu hồi gồm loại liên hệ, nội dung/kết quả, người thực hiện và thời điểm. Cam kết thanh toán hoặc tác vụ có nội dung nhắc nợ không được tính là Actual.

##### 12.2.1.1.11. Tab Đặt cọc

Tab Đặt cọc theo dõi nghĩa vụ và giao dịch cọc riêng với doanh thu thuê.

Phần tổng hợp:

- Số phải nộp.
- Số đã nhận.
- Số đã hoàn.
- Số dư đang giữ.
- Bên giữ cọc.

Bảng giao dịch gồm ngày, loại giao dịch, số tiền, phương thức, chứng từ, trạng thái và người xác nhận.

Quy tắc:

- Chỉ hỗ trợ hai loại giao dịch cọc: `Thu cọc` và `Hoàn cọc`; mỗi giao dịch phải có chứng từ và audit.
- Tiền cọc không cộng vào doanh thu thuê và không được dùng làm Actual hoặc Payment Allocation cho tiền thuê hay chi phí hàng tháng. Không cung cấp nghiệp vụ khấu trừ cọc trong phase hiện tại.
- `Tạo giao dịch cọc` chỉ hiển thị khi có `care_contract.update`, đúng data scope và trạng thái hợp đồng cho phép.

##### 12.2.1.1.12. Tab Chi phí & trách nhiệm

Trong phase hiện tại, tab này chỉ hiển thị điều khoản về loại chi phí và trách nhiệm thanh toán lấy từ hợp đồng/Setting, gồm:

- Loại chi phí.
- Bên chịu trách nhiệm.
- Cách thu/chi.
- Có nằm trong giá thuê hay không.
- Ngày hiệu lực.
- Ghi chú và căn cứ.

Tab không tạo kỳ chi phí thực tế, Actual Expense, công nợ nhà cung cấp hoặc lợi nhuận sau chi phí trong phase hiện tại. Thay đổi điều khoản đã kích hoạt phải qua phụ lục/Adjustment.

##### 12.2.1.1.13. Tab Tài liệu

Tab Tài liệu quản lý file hợp đồng, phụ lục, bàn giao và tài liệu pháp lý theo phiên bản.

Bảng tối thiểu gồm:

- Tên tài liệu.
- Loại tài liệu.
- Phiên bản.
- Ngày hiệu lực.
- Người và thời điểm tải lên.
- Trạng thái `pending` hoặc `verified`.
- Xem/tải yêu cầu `care_contract.view`; tải phiên bản mới hoặc xác minh yêu cầu `care_contract.update`.

Quy tắc:

- `Tải tài liệu lên` và thao tác nhiều dòng áp dụng component dùng chung tại mục 2.2.3.11.1; mỗi dòng tự gắn `care_record_id` và `contract_id` hiện tại.
- Không ghi đè file cũ; phiên bản mới phải giữ checksum, nguồn, người và thời điểm.
- Tài liệu từ phụ lục phải liên kết được với phụ lục nguồn.
- Chứng từ thanh toán thuộc Actual phải xem từ Actual liên quan; không sao chép thành file hợp đồng nếu không có mục đích nghiệp vụ riêng.
- Người dùng có `care_contract.view` được xem/tải; xác minh hoặc thay đổi tài liệu yêu cầu `care_contract.update`. Mọi thao tác phải đúng data scope.

##### 12.2.1.1.14. Tab Tác vụ

Tab Tác vụ hiển thị task và cảnh báo gắn trực tiếp với hợp đồng.

Các cột tối thiểu:

- Tiêu đề tác vụ.
- Loại tác vụ.
- Người phụ trách.
- Hạn xử lý.
- Ưu tiên.
- Trạng thái.
- Hành động mở chi tiết.

`Tạo tác vụ` phải tự gắn hợp đồng, CARE và tài sản hiện tại. Hoàn thành tác vụ không tự thay đổi hợp đồng, công nợ hoặc cảnh báo nguồn nếu không có hành động nghiệp vụ tương ứng.

##### 12.2.1.1.15. Tab Lịch sử & Audit

Tab Lịch sử & Audit hiển thị theo trình tự thời gian:

- Tạo, sửa, kích hoạt tự động/thủ công và thay đổi trạng thái hợp đồng.
- Thay đổi Rent Schedule hoặc Payment Schedule.
- Tạo/áp dụng phụ lục và Adjustment.
- Giao dịch cọc.
- Thêm/xác minh tài liệu.
- Các hành động chấm dứt, gia hạn hoặc thay thế.

Mỗi sự kiện hiển thị loại thao tác, dữ liệu trước/sau phù hợp, căn cứ, người thực hiện và thời điểm. Dữ liệu audit chỉ đọc, không cho sửa hoặc xóa từ Hub.

##### 12.2.1.1.16. Đồng bộ, trạng thái rỗng và lỗi

- Sau thao tác thành công, chỉ làm mới các chỉ số/tab bị ảnh hưởng nhưng phải đảm bảo số tổng hợp nhất quán.
- Khi không có dữ liệu, mỗi tab hiển thị trạng thái rỗng giải thích điều kiện phát sinh và hành động hợp lệ tiếp theo.
- Nếu một API tab lỗi, các tab khác vẫn sử dụng được; hiển thị lỗi cục bộ và hành động thử lại.
- Mọi thao tác ghi phải hỗ trợ chống gửi lặp và ghi audit.
- Dữ liệu tiền tệ phải hiển thị cùng currency của hợp đồng; không cộng hoặc tự quy đổi các currency khác nhau khi chưa có quy tắc quy đổi hợp lệ được cấu hình.
- Hub phải hỗ trợ responsive; dải tab và bảng có thể cuộn ngang nhưng không được làm mất hành động hoặc che dữ liệu quan trọng.
#### 12.2.1.2. Màn Sửa Hợp đồng

Màn Sửa Hợp đồng dùng để cập nhật thông tin của một hợp đồng đã tồn tại. Phạm vi trường được sửa phụ thuộc trạng thái hợp đồng, quyền người dùng và việc dữ liệu đã được sử dụng để sinh Rent Schedule, Payment Schedule, Expected, Actual hoặc công nợ hay chưa.

Mọi lần lưu có thay đổi dữ liệu đều bắt buộc nhập lý do chỉnh sửa. Hệ thống phải lưu đầy đủ giá trị cũ, giá trị mới, lý do, người sửa và thời gian sửa.

##### 12.2.1.2.1. Điều kiện mở màn

Người dùng chỉ được mở màn khi:

- Có `care_contract.update`; quyền này đã phụ thuộc `care_contract.view` theo mục 9.2.5.
- Hợp đồng thuộc data scope của người dùng.
- Hợp đồng vẫn tồn tại.
- Hợp đồng không bị khóa bởi quy trình thay thế, chuyển chủ hoặc tác vụ hệ thống đang xử lý.
- Người dùng có quyền xem các master data liên quan.

API phải kiểm tra lại quyền, data scope, trạng thái hợp đồng và phiên bản dữ liệu; không chỉ dựa vào việc frontend hiển thị nút `Sửa`.

##### 12.2.1.2.2. Phần đầu màn hình

Hiển thị:

- Breadcrumb `Danh sách Hợp đồng / {contract_code} / Chỉnh sửa`.
- Mã và loại hợp đồng.
- Trạng thái hiện tại.
- Hàng hóa, CARE, Chủ nhà và Người thuê.
- Người cập nhật và thời gian cập nhật gần nhất.
- Cảnh báo nếu hợp đồng đã phát sinh dữ liệu tài chính.
- Hành động `Hủy` và `Lưu thay đổi`.

Nếu hợp đồng đã kích hoạt hoặc đã sinh Expected/Actual, hiển thị thông báo:

> Hợp đồng đã phát sinh dữ liệu nghiệp vụ. Các điều khoản tài chính và trường nguồn đã bị khóa; thay đổi phải thực hiện bằng Phụ lục hoặc Adjustment.

##### 12.2.1.2.3. Quyền sửa theo trạng thái

| Trạng thái | Khả năng sửa |
|---|---|
| `draft` | Cho phép sửa toàn bộ trường chưa bị khóa bởi dữ liệu nguồn hoặc quy trình khác |
| `pending_start` | Cho phép sửa dữ liệu của hợp đồng mới; lưu Nháp chuyển về `draft`, còn hợp đồng đủ điều kiện giữ `pending_start` |
| `active` | Chỉ sửa trường quản trị không ảnh hưởng nghĩa vụ; điều khoản nghiệp vụ phải qua Phụ lục/Adjustment |
| `expiring` | Áp dụng như hợp đồng đang hiệu lực; thay đổi thời hạn phải qua Gia hạn/Phụ lục |
| `expired` | Chỉ đọc; có thể bổ sung tài liệu hoặc tạo hợp đồng thay thế |
| `terminated`, `cancelled`, `replaced` | Chỉ đọc; bổ sung tài liệu hoặc tác vụ chỉ khi trạng thái cho phép và có `care_contract.update` |

##### 12.2.1.2.4. Phân loại trường

| Nhóm trường | Hợp đồng Nháp | Hợp đồng đã kích hoạt |
|---|---|---|
| Mã hợp đồng | Có điều kiện | Không sửa |
| Loại hợp đồng | Có điều kiện | Không sửa trực tiếp |
| Nguồn tạo, Lead/Deal nguồn | Không sửa | Không sửa |
| Tài sản và CARE | Có điều kiện | Không sửa |
| Chủ nhà | Có điều kiện | Thay đổi qua lịch sử sở hữu/hợp đồng thay thế |
| Người thuê | Có điều kiện | Qua phụ lục hoặc hợp đồng thay thế |
| Ngày ký | Có | Có điều kiện theo trạng thái và `care_contract.update` |
| Ngày bắt đầu/kết thúc | Có | Qua phụ lục/gia hạn/chấm dứt |
| Phạm vi thuê | Có | Qua phụ lục hoặc hợp đồng thay thế |
| Rent Schedule | Có | Qua phụ lục/Adjustment |
| Payment Schedule | Có | Qua phụ lục/Adjustment |
| Tiền đặt cọc | Có | Qua phụ lục/giao dịch cọc |
| Phí phải thu | Có | Qua phụ lục/Adjustment |
| Người phụ trách | Có | Có |
| Ghi chú nội bộ | Có | Có |
| Tài liệu | Có | Cho phép bổ sung phiên bản mới |
| Trạng thái hợp đồng | Cho phép chọn trạng thái hợp lệ | Hợp đồng `active`/`expiring` chỉ cho chuyển trực tiếp sang `terminated` từ màn Sửa; các trạng thái khác theo job hoặc hành động nghiệp vụ |

Không cho frontend gửi giá trị mới đối với trường bị khóa. API phải từ chối nếu request cố thay đổi trường không được phép.

##### 12.2.1.2.5. Phát hiện thay đổi

Hệ thống phải so sánh dữ liệu đang hiển thị với dữ liệu người dùng gửi lên. Một thay đổi phải được ghi nhận khi:

- Giá trị field hoặc quan hệ master data thay đổi.
- Một dòng dữ liệu con được thêm, sửa hoặc loại bỏ.
- Thứ tự hoặc khoảng hiệu lực của Rent Schedule thay đổi.
- Payment Schedule hoặc điều kiện thanh toán thay đổi.
- Phí, đặt cọc hoặc trách nhiệm thanh toán thay đổi.
- Tài liệu hoặc tham chiếu tài liệu được thêm, thay phiên bản hoặc yêu cầu loại bỏ.

Việc thay đổi cách trình bày, khoảng trắng không có ý nghĩa hoặc định dạng hiển thị không được tạo lịch sử giả.

Nếu người dùng bấm `Lưu thay đổi` nhưng không có dữ liệu thay đổi:

- Không mở modal nhập lý do.
- Không tạo bản ghi lịch sử.
- Hiển thị thông báo `Không có thay đổi để lưu`.

##### 12.2.1.2.6. Modal Lý do chỉnh sửa

Khi người dùng bấm `Lưu thay đổi` và hệ thống phát hiện ít nhất một thay đổi dữ liệu, phải mở modal `Xác nhận chỉnh sửa hợp đồng`.

Modal hiển thị:

- Mã hợp đồng.
- Số lượng trường/dòng dữ liệu đã thay đổi.
- Danh sách tóm tắt thay đổi.
- Giá trị cũ và giá trị mới của từng thay đổi.
- Cảnh báo ảnh hưởng tới dữ liệu liên quan nếu có.
- Field `Lý do chỉnh sửa`.
- Hành động `Quay lại` và `Xác nhận lưu`.

Field `Lý do chỉnh sửa`:

| Thuộc tính | Quy tắc |
|---|---|
| Bắt buộc | Có |
| Kiểu dữ liệu | Textarea |
| Giá trị mặc định | Để trống |
| Độ dài tối thiểu | 10 ký tự có nghĩa |
| Độ dài tối đa | 1.000 ký tự |
| Kiểm tra | Không chấp nhận nội dung chỉ gồm khoảng trắng hoặc ký tự lặp vô nghĩa |
| Audit | Lưu nguyên văn cùng phiên bản thay đổi |

Quy tắc:

- Nút `Xác nhận lưu` bị vô hiệu hóa khi chưa nhập lý do hợp lệ.
- Không sử dụng lý do mặc định như `Cập nhật` hoặc `Sửa dữ liệu` để bỏ qua yêu cầu giải trình.
- Không ghi nhớ hoặc tự điền lại lý do của lần sửa trước.
- Chọn `Quay lại` hoặc đóng modal phải giữ nguyên dữ liệu đang nhập trên form.
- Không được lưu dữ liệu trước rồi mới yêu cầu nhập lý do.
- Frontend và API đều phải bắt buộc `edit_reason`.

##### 12.2.1.2.7. Xem trước ảnh hưởng

Modal phải cảnh báo khi thay đổi có thể ảnh hưởng Rent Schedule, Payment Schedule, Expected, công nợ, Actual/Payment Allocation, tiền đặt cọc, chủ sở hữu doanh thu, trạng thái hợp đồng hoặc tài liệu.

Nếu thay đổi thuộc trường bị khóa, modal không cho xác nhận lưu mà cung cấp hành động phù hợp:

- `Tạo phụ lục`.
- `Tạo Adjustment`.
- `Gia hạn hợp đồng`.
- `Tạo hợp đồng thay thế`.
- `Thay đổi chủ nhà`.
- `Chấm dứt hợp đồng`.

Lý do chỉnh sửa không được dùng để bỏ qua quy tắc khóa dữ liệu.

##### 12.2.1.2.8. Xử lý lưu

Sau khi người dùng nhập lý do và chọn `Xác nhận lưu`, hệ thống phải:

1. Kiểm tra lại `care_contract.update` và data scope.
2. Đọc phiên bản mới nhất của hợp đồng.
3. Kiểm tra optimistic locking.
4. Tính lại danh sách thay đổi phía server.
5. Validate tất cả field và dữ liệu con.
6. Kiểm tra các trường bị khóa.
7. Lưu thay đổi hợp lệ.
8. Tạo phiên bản lịch sử chỉnh sửa.
9. Lưu chi tiết từng field thay đổi.
10. Ghi audit.
11. Trả về phiên bản hợp đồng mới.
12. Làm mới Hub Hợp đồng và các tab bị ảnh hưởng.

Dữ liệu hợp đồng, lý do chỉnh sửa và lịch sử từng field phải được lưu trong cùng một transaction. Nếu không lưu được lịch sử hoặc lý do, toàn bộ thay đổi phải rollback.

##### 12.2.1.2.9. Cập nhật đồng thời

Hợp đồng phải sử dụng optimistic locking bằng `version` hoặc `updated_at`.

Nếu hợp đồng đã được người khác sửa sau khi người dùng mở màn:

- Không ghi đè dữ liệu mới.
- Không tái sử dụng lý do đã nhập để tự động lưu.
- Hiển thị người và thời gian cập nhật gần nhất.
- Hiển thị các field xung đột.
- Cho phép tải dữ liệu mới nhất.
- Yêu cầu người dùng kiểm tra lại và nhập/xác nhận lý do cho lần lưu mới.

#### 12.2.1.3. Tab Lịch sử chỉnh sửa Hợp đồng

Hub Hợp đồng phải có tab `Lịch sử chỉnh sửa` riêng, dùng để truy vết các lần thay đổi dữ liệu hợp đồng.

Tab này khác với `Lịch sử & Audit`:

- `Lịch sử chỉnh sửa` tập trung vào các field hợp đồng đã thay đổi.
- `Lịch sử & Audit` ghi nhận toàn bộ sự kiện nghiệp vụ, thay đổi trạng thái, xác nhận, áp dụng, kích hoạt, hệ thống và bảo mật.

##### 12.2.1.3.1. Phân quyền

- Người dùng phải có `care_contract.view`.
- Lịch sử chỉnh sửa được xem bằng `care_contract.view` trong data scope; không có quyền xem lịch sử riêng.
- Người có `care_contract.view` được xem field trong data scope; không có quyền field riêng.
- Không trả dữ liệu lịch sử ngoài data scope.
- Tab chỉ đọc; không cho sửa hoặc xóa lịch sử.

##### 12.2.1.3.2. Phần tổng hợp và bộ lọc

Phần tổng hợp hiển thị tổng số lần chỉnh sửa, lần sửa gần nhất, người sửa gần nhất, số field đã thay đổi trong lần gần nhất và badge nếu có thay đổi thuộc nhóm tài chính, pháp lý hoặc master data.

Cho phép lọc theo:

- Khoảng thời gian.
- Người sửa.
- Nhóm thông tin hoặc tên field.
- Loại thay đổi: thêm, sửa hoặc loại bỏ.
- Nguồn thay đổi: màn Sửa, Phụ lục, Adjustment, import, API hoặc hệ thống.
- Từ khóa trong lý do sửa.

##### 12.2.1.3.3. Danh sách lần chỉnh sửa

Mỗi lần người dùng xác nhận lưu tạo một `contract_edit_version`. Một lần bấm lưu chỉ tạo một phiên bản chỉnh sửa, dù có nhiều field thay đổi.

| Cột | Nội dung |
|---|---|
| Phiên bản | Số phiên bản sau khi lưu |
| Nội dung sửa | Tóm tắt các trường đã thay đổi |
| Lý do sửa | Lý do bắt buộc người dùng đã nhập |
| Người sửa | Tên và ID người thực hiện |
| Thời gian sửa | Thời gian theo múi giờ hệ thống |
| Nguồn | Màn Sửa, Phụ lục, Adjustment, API, import hoặc hệ thống |
| Thao tác | `Xem chi tiết` |

##### 12.2.1.3.4. Chi tiết lần chỉnh sửa

Khi chọn `Xem chi tiết`, hệ thống hiển thị:

- Mã hợp đồng.
- Phiên bản trước và sau.
- Lý do chỉnh sửa.
- Người sửa và thời gian sửa.
- Nguồn thao tác.
- Thiết bị/IP nếu chính sách audit cho phép.
- Danh sách từng field hoặc dòng dữ liệu đã thay đổi.

| Trường thông tin | Nội dung cũ | Nội dung mới | Loại thay đổi |
|---|---|---|---|
| Tên field hoặc đường dẫn field | Giá trị trước khi sửa | Giá trị sau khi sửa | Thêm, sửa hoặc loại bỏ |

Đường dẫn field phải xác định được record con, ví dụ:

```text
contract.end_date
payment_schedule.due_rule
rent_schedules[RS-002].monthly_rent
contract_fees[CF-003].amount
contract_parties[tenant].customer_id
```

##### 12.2.1.3.5. Quy tắc hiển thị giá trị

- ID master phải hiển thị thêm tên/mã dễ hiểu tại thời điểm sửa.
- Ngày giờ hiển thị theo múi giờ hệ thống; số tiền hiển thị cùng currency.
- Giá trị dài có thể thu gọn nhưng phải mở xem đầy đủ.
- Giá trị `null` hiển thị `Trống`.
- File hiển thị tên, phiên bản và checksum; không ghi nội dung file vào lịch sử.
- Dữ liệu trong lịch sử được hiển thị cho người có `care_contract.view` và đúng data scope; không có quyền field riêng.
- Giá trị cũ lấy từ snapshot lịch sử, không truy vấn master hiện tại để thay thế.

##### 12.2.1.3.6. Mô hình và lưu trữ lịch sử

```text
contract_edit_versions
  id
  contract_id
  version_before
  version_after
  edit_reason
  edited_by
  edited_at
  edit_source
  request_id
  idempotency_key

contract_edit_changes
  id
  edit_version_id
  field_path
  field_label
  change_type
  old_value
  new_value
  value_type
```

Quy tắc:

- Lịch sử là dữ liệu bất biến; không cập nhật hoặc xóa khi hợp đồng hết hạn, chấm dứt hoặc được thay thế.
- Retry cùng idempotency key không tạo thêm phiên bản chỉnh sửa.
- Không lưu mật khẩu, token, nội dung file hoặc dữ liệu bí mật không cần thiết.
- Import và thay đổi từ API cũng phải tạo lịch sử với nguồn tương ứng.
- Thay đổi tự động phải ghi nguồn `system` và lý do từ mã nghiệp vụ; không giả danh lý do người dùng.

##### 12.2.1.3.7. Quan hệ với Phụ lục và Adjustment

Thay đổi qua Phụ lục hoặc Adjustment cũng xuất hiện trong tab Lịch sử chỉnh sửa nếu làm thay đổi dữ liệu hợp đồng hoặc cấu hình của hợp đồng.

Bản ghi phải liên kết đến `appendix_id`, `adjustment_id` hoặc hợp đồng thay thế nếu có. Với Phụ lục và Adjustment, lưu người áp dụng, thời gian áp dụng, lý do và giá trị trước/sau.

##### 12.2.1.3.8. Không hoàn tác trực tiếp

Tab Lịch sử chỉnh sửa không cung cấp nút `Khôi phục phiên bản` trực tiếp.

Nếu cần khôi phục dữ liệu:

- Hợp đồng Nháp: tạo một lần sửa mới với lý do bắt buộc.
- Hợp đồng đã kích hoạt: tạo Phụ lục hoặc Adjustment phù hợp.
- Mọi lần khôi phục phải tạo phiên bản lịch sử mới; không xóa hoặc sửa lịch sử cũ.
#### 12.2.2. Modal chọn loại hợp đồng

Khi người dùng nhấp `Tạo hợp đồng` từ Danh sách Hợp đồng, Hub CARE hoặc màn liên quan, hệ thống phải hiển thị modal chọn loại hợp đồng trước khi mở màn tạo.

Modal có ba lựa chọn:

1. `Hợp đồng nhà ở`: dành cho cá nhân/hộ gia đình; tập trung vào cư trú, nội thất, điện nước và bàn giao.
2. `Hợp đồng kinh doanh`: dành cho mặt bằng thương mại; tập trung vào diện tích, cải tạo, miễn tiền thuê, điều chỉnh giá và giấy phép vận hành.
3. `Hợp đồng doanh nghiệp`: dành cho pháp nhân có hồ sơ phức tạp; tập trung vào hồ sơ pháp nhân, hóa đơn, SLA thanh toán, chứng từ và validation đầy đủ, không tạo luồng phê duyệt nhiều cấp.

Quy tắc:

- Mỗi lựa chọn phải hiển thị tên và mô tả ngắn để người dùng hiểu sự khác biệt.
- Sau khi chọn, hệ thống mở đúng màn tạo tương ứng và lưu `contract_type` là `residential`, `business` hoặc `enterprise`.
- Chọn `Hủy` đóng modal và không tạo bản ghi hợp đồng.
- Nếu mở từ Hub CARE, hệ thống phải giữ `care_record_id` và `product_id` hiện tại sau khi chọn loại.
- Nếu mở từ Deal đã chốt, hệ thống giữ `source_deal_id` và có thể đề xuất loại phù hợp nhưng người dùng vẫn phải xác nhận.
- Người dùng có thể đổi loại khi hợp đồng còn Nháp. Trước khi đổi, hệ thống phải cảnh báo rằng các trường riêng của loại cũ có thể bị xóa hoặc đặt lại và yêu cầu xác nhận.
- Khi đổi loại ở trạng thái Nháp, dữ liệu dùng chung được giữ lại; dữ liệu chỉ thuộc loại cũ không được tự ánh xạ sang loại mới nếu không tương thích.
- Sau khi hợp đồng đã kích hoạt, không cho đổi trực tiếp loại hợp đồng; phải tạo hợp đồng thay thế và lưu đầy đủ liên kết/audit.
- Khi có `care_contract.create`, người dùng được chọn mọi loại hợp đồng đang được cấu hình hoạt động; không phân quyền theo loại hợp đồng.

#### 12.2.3. Modal Tạo phụ lục

Từ Hub Hợp đồng, người dùng nhấp `Tạo phụ lục` để mở modal trên màn hình hiện tại. Luồng được thiết kế đơn giản, không có gửi duyệt, người duyệt, cấp duyệt hoặc từ chối.

Phụ lục chỉ có hai trạng thái:

```text
draft   = Nháp
applied = Đã áp dụng
```

- `draft`: được sửa, xóa hoặc áp dụng; chưa thay đổi hợp đồng, lịch giá, lịch thanh toán, Expected hoặc công nợ.
- `applied`: đã áp dụng vào hợp đồng; chỉ đọc, không sửa, xóa hoặc chuyển lại Nháp.

##### 12.2.3.1. Điều kiện hiển thị và quyền

- Nút `Tạo phụ lục` hiển thị khi hợp đồng `Đang hiệu lực`, `Sắp hết hạn` hoặc trạng thái khác được phép điều chỉnh theo cấu hình nghiệp vụ.
- Hợp đồng Nháp phải được sửa trực tiếp, không tạo phụ lục.
- Hợp đồng đã chấm dứt hoặc đã hủy chỉ được tạo phụ lục bổ sung hồ sơ; phụ lục này không được làm phát sinh nghĩa vụ tài chính mới.
- Người dùng phải có `care_contract.update` và hợp đồng phải thuộc data scope.
- Người có quyền xem nhưng không có `care_contract.update` chỉ được xem phụ lục đã áp dụng.
- Không có quyền tạo, gửi duyệt, duyệt hoặc áp dụng phụ lục riêng.

##### 12.2.3.2. Thông tin và trường nhập

Phần đầu modal hiển thị dạng chỉ đọc:

- Mã hợp đồng và loại hợp đồng.
- `product_code`.
- Chủ nhà và người thuê.
- Thời hạn hợp đồng hiện tại.
- Trạng thái hợp đồng.

Các trường nhập:

| Trường | Bắt buộc | Quy tắc |
|---|---:|---|
| `appendix_type` - Loại phụ lục | Có | Điều chỉnh giá, Điều chỉnh kỳ thanh toán, Gia hạn/thay đổi thời hạn, Điều chỉnh tiền cọc, Điều chỉnh chi phí và trách nhiệm, Thay đổi/bổ sung điều khoản, Chuyển giao quyền và nghĩa vụ hoặc Khác |
| `appendix_number` - Số phụ lục | Có | Không được trùng trong cùng hợp đồng |
| `signed_date` - Ngày ký | Có | Không được sau ngày hiệu lực nếu quy tắc nghiệp vụ không cho phép hồi tố |
| `effective_date` - Ngày hiệu lực | Có | Phải phù hợp thời hạn hợp đồng hoặc loại gia hạn/chuyển giao |
| `title` - Tiêu đề | Có | Mô tả ngắn nội dung phụ lục |
| `change_summary` - Nội dung thay đổi | Có | Nêu điều khoản cũ, điều khoản mới và lý do; được dùng làm lý do lịch sử khi áp dụng |
| `document_file` - File phụ lục | Có khi áp dụng | Cho phép bỏ trống khi lưu Nháp; bắt buộc tải file hợp lệ trước khi áp dụng |
| `related_appendix_id` - Phụ lục liên quan | Không | Chọn phụ lục đã áp dụng nếu phụ lục mới dùng để thay thế/sửa sai phụ lục đó |
| `note` - Ghi chú nội bộ | Không | Không thay thế nội dung pháp lý trong file phụ lục |

Modal tự gắn `contract_id`, `care_record_id` và `product_id`; người dùng không được chọn lại hợp đồng.

Sau khi chọn `appendix_type`, hiển thị thêm:

- `Điều chỉnh giá`: giá mới, đơn vị tính, ngày bắt đầu/kết thúc nếu có, loại/công thức điều chỉnh và giai đoạn giá nguồn.
- `Điều chỉnh kỳ thanh toán`: chu kỳ, ngày đến hạn, số ngày báo trước, cách tính kỳ đầu/kỳ cuối và kỳ bắt đầu áp dụng.
- `Gia hạn/thay đổi thời hạn`: ngày kết thúc hiện tại, ngày kết thúc mới, thời hạn báo trước và điều kiện gia hạn.
- `Điều chỉnh tiền cọc`: số tiền cọc hiện tại, số tiền mới, hạn bổ sung/hoàn cọc và cách xử lý chênh lệch; không tạo nghiệp vụ khấu trừ cọc.
- `Điều chỉnh chi phí và trách nhiệm`: loại chi phí, bên chịu chi phí, cách thu/chi, trạng thái đã bao gồm trong giá và ngày bắt đầu áp dụng.
- `Chuyển giao quyền và nghĩa vụ`: bên chuyển giao, bên nhận, phạm vi và ngày hiệu lực. Nếu chuyển chủ nhà, điều hướng sang quy trình đổi chủ tại mục 12.2.4.
- `Thay đổi/bổ sung điều khoản` hoặc `Khác`: nội dung chi tiết và đối tượng bị ảnh hưởng.

##### 12.2.3.3. Khu vực tóm tắt ảnh hưởng

Khu vực tóm tắt cập nhật theo dữ liệu nhập và hiển thị:

- Rent Schedule trước/sau nếu phụ lục ảnh hưởng giá.
- Payment Schedule trước/sau và các kỳ Expected có thể bị ảnh hưởng.
- Chênh lệch tiền cọc nếu điều chỉnh điều khoản cọc.
- Expected, Actual đã phân bổ và công nợ trước/sau.
- Cảnh báo khoảng giá chồng lấn, khoảng trống hoặc ngày hiệu lực mâu thuẫn.
- Cảnh báo kỳ đã khóa, đã đối soát hoặc có Actual.

Khu vực này chỉ hỗ trợ kiểm tra khi nhập, không phải một màn preview hoặc bước duyệt riêng và không ghi dữ liệu.

##### 12.2.3.4. Hành động trong modal

- `Hủy`: đóng modal; nếu form đã thay đổi thì yêu cầu xác nhận mất dữ liệu.
- `Lưu nháp`: tạo/cập nhật phụ lục `draft`, chưa thay đổi dữ liệu nghiệp vụ. Nếu là Phụ lục giá, hệ thống tạo/cập nhật các dòng Rent Schedule `draft` liên kết `appendix_id`; các dòng này chưa được dùng để sinh Expected.
- `Áp dụng`: validate và mở modal `Xác nhận áp dụng phụ lục`.

`Lưu nháp` cho phép chưa có file. `Áp dụng` chỉ bật khi tất cả trường bắt buộc hợp lệ và file phụ lục đã tải lên thành công, vượt qua kiểm tra định dạng, dung lượng, checksum và an toàn.

##### 12.2.3.5. Modal Xác nhận áp dụng phụ lục

Modal hiển thị ngắn gọn:

- Số, tiêu đề và loại phụ lục.
- Hợp đồng nguồn.
- Ngày ký và ngày hiệu lực.
- Nội dung thay đổi.
- File phụ lục.
- Giá trị trước/sau.
- Rent Schedule, Payment Schedule và các kỳ Expected bị ảnh hưởng.
- Actual, công nợ và số dư cọc liên quan.
- Cảnh báo dữ liệu thay đổi, kỳ khóa hoặc giá trị mới dự kiến thấp hơn Actual đã phân bổ; các trường hợp này phải được xử lý trước khi áp dụng.

Hành động:

- `Quay lại`: đóng modal, giữ nguyên dữ liệu form.
- `Xác nhận áp dụng`: áp dụng phụ lục ngay.

Quy tắc:

- Không yêu cầu nhập thêm lý do; `change_summary` là lý do bắt buộc của thay đổi.
- Nút xác nhận bị khóa trong thời gian xử lý.
- Request dùng idempotency key để không áp dụng trùng.
- Hệ thống tính lại ảnh hưởng từ dữ liệu mới nhất trước khi áp dụng. Nếu dữ liệu nguồn thay đổi, chặn áp dụng và yêu cầu người dùng kiểm tra lại.
- Không có gửi duyệt, người/cấp duyệt, four-eyes, yêu cầu bổ sung hoặc từ chối.

##### 12.2.3.6. Xử lý áp dụng

Toàn bộ thao tác phải nằm trong một transaction:

1. Kiểm tra `care_contract.update`, data scope và trạng thái `draft`.
2. Kiểm tra file, trường bắt buộc, ngày hiệu lực và dữ liệu xung đột.
3. Tính lại giá trị trước/sau từ dữ liệu mới nhất.
4. Tạo dữ liệu mới có ngày hiệu lực; không sửa đè lịch sử.
5. Với Phụ lục giá, validate và chuyển các dòng Rent Schedule liên kết từ `draft -> applied`; với loại khác, tạo Payment Schedule hoặc điều khoản mới tương ứng.
6. Với Expected chưa có Actual và chưa khóa, tính lại theo điều khoản mới.
7. Với Expected đã có Actual, tạo Adjustment `applied` cho phần chênh lệch; không sửa Actual hoặc Payment Allocation. Chặn toàn bộ thao tác nếu Adjustment dự kiến làm `component_final_amount < component_paid_amount`.
8. Tính lại Expected, công nợ và các tổng hợp liên quan.
9. Chuyển phụ lục sang `applied`, lưu `applied_by`, `applied_at`.
10. Ghi audit, tạo lịch sử chỉnh sửa hợp đồng và làm mới các tab bị ảnh hưởng.

Kỳ đã khóa không được áp dụng phụ lục có ảnh hưởng tài chính. Người dùng phải mở khóa kỳ bằng luồng hiện có rồi áp dụng lại; không có quyền hoặc cấp duyệt để bỏ qua.

Nếu một bước thất bại, toàn bộ thao tác rollback, phụ lục giữ `draft`, modal giữ dữ liệu và hiển thị lỗi tại khu vực liên quan.

##### 12.2.3.7. Phụ lục đã áp dụng và sửa sai

Phụ lục `applied`:

- Chỉ đọc, không sửa hoặc xóa.
- Không chuyển lại Nháp.
- Giữ nguyên file, checksum, phiên bản, người tải lên và thời điểm tải lên.
- Phụ lục ảnh hưởng giá phải liên kết `appendix_id` với Rent Schedule mới; khi Phụ lục `applied`, dòng giá tương ứng cũng phải ở `record_status = applied`.

Nếu phụ lục đã áp dụng bị sai, người dùng tạo phụ lục mới qua cùng modal:

- Chọn `related_appendix_id` là phụ lục sai.
- Ghi rõ nội dung thay thế trong `change_summary`.
- Tải file phụ lục mới.
- Áp dụng theo luồng thông thường.

Không có nút hoặc màn `Đảo phụ lục`. Phụ lục cũ và mới đều giữ `applied` và liên kết với nhau để truy vết.

##### 12.2.3.8. Audit và lịch sử chỉnh sửa

Audit tối thiểu gồm:

- Phụ lục và hợp đồng nguồn.
- Loại, số, ngày ký và ngày hiệu lực.
- Nội dung/lý do thay đổi.
- Giá trị trước/sau.
- File, phiên bản và checksum.
- Người tạo, người sửa Nháp và người áp dụng.
- Thời gian từng hành động.
- `related_appendix_id` nếu có.
- Request ID và idempotency key.

Khi áp dụng, hệ thống tạo một phiên bản trong Tab `Lịch sử chỉnh sửa Hợp đồng` với nguồn `Phụ lục` và liên kết bằng `appendix_id`. Phụ lục, dữ liệu hợp đồng, Adjustment phát sinh, audit và lịch sử chỉnh sửa phải được lưu trong cùng transaction; nếu không lưu được lịch sử thì toàn bộ thao tác rollback.

Sau khi áp dụng thành công, làm mới Tab `Tổng quan`, `Lịch giá`, `Lịch thanh toán`, `Dòng tiền`, `Công nợ`, `Tài liệu`, `Lịch sử chỉnh sửa` và `Lịch sử & Audit` theo phạm vi bị ảnh hưởng.

#### 12.2.4. Modal đổi chủ và tạo hợp đồng thay thế

Từ Hub CARE hoặc Lịch sử sở hữu, hành động `Thay đổi chủ sở hữu` mở modal đơn giản, không có gửi duyệt/phê duyệt.

Thông tin người dùng nhập:

- Chủ nhà hiện tại: chỉ đọc.
- Chủ nhà mới: bắt buộc và phải khác chủ hiện tại.
- Ngày hiệu lực: bắt buộc, chỉ chọn hôm nay hoặc tương lai.
- Lý do thay đổi: bắt buộc khi xác nhận.
- Ghi chú và tài liệu chuyển giao: không bắt buộc.
- Trạng thái chuyển giao cọc: `Chưa chuyển giao cọc` hoặc `Đã chuyển giao ngoài hệ thống`.

Ngày bắt đầu tính lại dòng tiền tự động bằng ngày hiệu lực và không hiển thị field riêng. Phương pháp phân bổ cố định là `Prorata theo ngày`, chỉ hiển thị dưới dạng thông tin; người dùng không được chọn toàn bộ cho một chủ hoặc tùy chỉnh.

Khi chủ mới và ngày hiệu lực hợp lệ, hệ thống tự tạo/đồng bộ một bản Nháp hợp đồng thay thế cho từng hợp đồng bị ảnh hưởng theo mục 2.3.3. Modal hiển thị từng cặp hợp đồng cũ - mới với:

- Mã, trạng thái và thời hạn hợp đồng cũ.
- Mã, trạng thái, ngày bắt đầu/kết thúc của hợp đồng thay thế.
- Chủ mới, người thụ hưởng, tài khoản nhận tiền.
- Số Rent Schedule, Payment Schedule và loại chi phí được kế thừa.
- Trạng thái đủ dữ liệu hoặc lỗi cần xử lý.
- Hành động `Mở hợp đồng thay thế` để người dùng hoàn thiện dữ liệu.

Phần `Ảnh hưởng dự kiến` hiển thị trực tiếp trong modal, không cần nút xem trước riêng:

- Số hợp đồng cũ và hợp đồng thay thế.
- Số Expected Period/Expected Component giữ nguyên, chuyển hoặc tách prorata.
- Số Actual giữ nguyên.
- Số Payment Allocation phải đảo trước khi xác nhận.
- Kỳ khóa/đối soát đang chặn.
- Công nợ của hợp đồng cũ vẫn được giữ lại.
- Trạng thái chuyển giao cọc.

Mỗi khi người dùng đổi chủ mới, ngày hiệu lực hoặc dữ liệu hợp đồng thay thế, hệ thống tính lại phần ảnh hưởng. Nếu dữ liệu nguồn thay đổi trong lúc modal đang mở, hiển thị cảnh báo và bắt buộc tải lại trước khi xác nhận.

Modal có các hành động:

- `Hủy`: đóng modal; nếu có thay đổi chưa lưu phải xác nhận mất dữ liệu.
- `Lưu nháp`: lưu hồ sơ đổi chủ và các hợp đồng thay thế ở trạng thái `draft`; chỉ yêu cầu chủ mới và ngày hiệu lực hợp lệ.
- `Xác nhận đổi chủ`: mở modal xác nhận ngắn, hiển thị chủ cũ, chủ mới, ngày hiệu lực và số hợp đồng thay thế. Nếu ngày hiệu lực ở tương lai, nhãn nút xác nhận cuối là `Xác nhận & lập lịch`; nếu là hôm nay, nhãn là `Xác nhận & áp dụng`.

Nút xác nhận bị khóa khi còn điều kiện chặn tại mục 2.3.7 và trong lúc xử lý để chống gửi lặp. Hệ thống hiển thị lỗi tại đúng dòng hợp đồng/kỳ/phân bổ, đồng thời cung cấp liên kết xử lý thay vì yêu cầu người dùng tìm thủ công.

Không cung cấp phương án tiếp tục hợp đồng cũ với chủ mới và không dùng Phụ lục để đổi bên chủ nhà. Nếu hồ sơ bị hủy trước ngày hiệu lực, hợp đồng cũ và lịch sử sở hữu hiện tại giữ nguyên; các hợp đồng thay thế do hồ sơ tạo được xử lý theo mục 2.3.8.

### 12.3. Cấu trúc màn tạo dùng chung

Ba màn tạo là ba biến thể giao diện riêng theo `contract_type` nhưng phải sử dụng cùng khung thao tác và cùng mô hình dữ liệu nền.

Phần đầu màn hình:

- Breadcrumb `Danh sách Hợp đồng / Tạo hợp đồng`.
- Tên màn hình và badge loại hợp đồng đã chọn.
- Hành động `Đổi loại hợp đồng` chỉ khả dụng khi hợp đồng còn Nháp và phải tuân theo quy tắc tại mục 12.2.2.
- Hành động `Lưu nháp`.
- Hành động `Kiểm tra & kích hoạt` để chạy validation trước khi kích hoạt hoặc chuyển `Chờ bắt đầu` đối với hợp đồng tạo mới có ngày bắt đầu tương lai, hợp đồng gia hạn hoặc hợp đồng thay thế do đổi chủ.

Màn hình có khu vực tóm tắt luôn hiển thị tối thiểu loại hợp đồng, mã hợp đồng, `product_code`, người thuê, giá hiện tại, tiền đặt cọc, ngày kết thúc và trạng thái Nháp. Giá và tiền đặt cọc phải cập nhật theo dữ liệu người dùng nhập nhưng chỉ mang tính xem trước cho tới khi hợp đồng được lưu và kiểm tra hợp lệ.

Ba mẫu màn tạo phải sử dụng cùng khung thao tác:

1. `Loại & nguồn hợp đồng`
   - Loại hợp đồng.
   - Tạo từ Deal hoặc tạo trực tiếp.
   - Deal nguồn hoặc nguồn trực tiếp/lý do/người bàn giao.
   - Mã hợp đồng, ngày ký, trạng thái nháp.
2. `Liên kết master data`
   - Tài sản và CARE record.
   - Chủ nhà/người thụ hưởng.
   - Người thuê/pháp nhân thuê.
   - Mô tả phạm vi thuê nếu hợp đồng có quy định; đây là thông tin tham khảo, không dùng để kiểm tra số phòng hoặc giới hạn số hợp đồng.
3. `Thời hạn & vận hành`
   - Ngày bàn giao.
   - Ngày bắt đầu thuê.
   - Ngày bắt đầu tính tiền.
   - Ngày kết thúc.
   - Thời gian miễn tiền thuê.
   - Điều kiện gia hạn và thời hạn báo trước.
4. `Lịch giá - Rent Schedule`
   - Nhiều dòng từ ngày/đến ngày.
   - Mức giá và đơn vị tính.
   - Loại điều chỉnh, tỷ lệ/công thức và căn cứ.
   - Không cho phép chồng lấn; phải bao phủ các khoảng cần tính Expected.
5. `Lịch thanh toán - Payment Schedule`
   - Chu kỳ.
   - Thời điểm thanh toán đầu kỳ/cuối kỳ.
   - Ngày đến hạn hoặc số ngày so với đầu kỳ.
   - Cách tính kỳ đầu/kỳ cuối theo ngày thực tế.
   - Điều kiện chứng từ.
6. `Đặt cọc`
   - Số tháng/số tiền.
   - Ngày phải nộp, người giữ cọc.
   - Điều kiện và thời hạn hoàn trả cọc.
   - Tiền cọc là khoản giữ hộ/nợ phải trả, không ghi nhận là doanh thu thuê.
7. `Khoản thu/phí và trách nhiệm`
   - Lấy các khoản thu ngoài tiền thuê từ `Setting > Danh mục phí`.
   - Cho phép thêm nhiều loại phí vào hợp đồng; mỗi dòng nhập mức phí theo kỳ và chọn `Đã bao gồm trong giá thuê` hoặc `Thu thêm ngoài tiền thuê`.
   - Loại phí kế thừa ngày hiệu lực, chu kỳ và ngày đến hạn từ hợp đồng/Payment Schedule.
   - Phí chưa bao gồm trong giá thuê phải sinh thành phần Expected riêng; phí đã bao gồm chỉ thuyết minh cơ cấu giá và không cộng hoặc phân bổ Actual lần thứ hai.
   - Cho phép Adjustment theo phạm vi `Chỉ kỳ này` hoặc `Từ kỳ này trở đi`.
   - Điều khoản chi phí vận hành phải trả nhà cung cấp được quản lý riêng và vẫn thuộc `Backlog phase sau`.
8. `Tài liệu`
   - File hợp đồng.
   - Phụ lục.
   - Biên bản bàn giao/danh mục tài sản.
   - Hồ sơ pháp lý và chứng từ liên quan.
9. `Kiểm tra & kích hoạt`
   - Kiểm tra trùng số hợp đồng; đồng thời hiển thị số lượng và danh sách hợp đồng đã có trên tài sản để tham khảo.
   - Xem trước Rent Schedule và Expected Cashflow.
   - `Lưu nháp` hoặc `Kiểm tra & kích hoạt`; bước kích hoạt/chuyển `Chờ bắt đầu` yêu cầu `care_contract.update`, đúng data scope và validation hợp lệ.

### 12.4. Mẫu tạo Hợp đồng nhà ở

Ngoài trường dùng chung, màn nhà ở cần:

- Danh sách người cư trú và người đại diện.
- Thông tin giấy tờ và yêu cầu đăng ký tạm trú.
- Mục đích thuê để ở; số người/số phương tiện nếu cần.
- Danh mục nội thất, số lượng và tình trạng bàn giao.
- Chỉ số điện/nước tại thời điểm bàn giao.
- Phân bổ điện, nước, Internet, phí dịch vụ và gửi xe.
- Quy định sửa chữa nhỏ, hư hỏng và hoàn trả hiện trạng.
- Ngày báo trước, mất/hoàn cọc và phí vệ sinh/sửa chữa khi trả nhà.

Màn nhà ở ưu tiên luồng nhập nhanh; các cấu hình nâng cao được thu gọn nhưng vẫn cho phép mở rộng lịch giá nhiều giai đoạn.

### 12.5. Mẫu tạo Hợp đồng kinh doanh

Ngoài trường dùng chung, màn kinh doanh cần:

- Ngành nghề/mục đích kinh doanh.
- Phạm vi thuê, diện tích tính tiền và đơn giá theo tháng hoặc theo m².
- Thời gian bàn giao để cải tạo và thời gian miễn tiền thuê.
- Phí dịch vụ/phí quản lý riêng với tiền thuê.
- Điều kiện CPI, biên độ tăng/giảm hoặc thỏa thuận định kỳ.
- Quyền cải tạo, lắp biển hiệu, điều hòa, PCCC và sử dụng khu vực chung.
- Giấy phép/chấp thuận phải có trước khi vận hành hoặc thanh toán.
- Nghĩa vụ hoàn trả mặt bằng và cách tính khấu hao chi phí cải tạo khi chấm dứt.
- Mô tả khu vực thuê nếu có; tài sản được phép có nhiều hợp đồng đồng thời mà không cần khai báo số phòng.

### 12.6. Mẫu tạo Hợp đồng doanh nghiệp

Ngoài trường dùng chung và trường kinh doanh, màn doanh nghiệp cần:

- Hồ sơ pháp nhân đầy đủ, chi nhánh, người đại diện và thông tin xuất hóa đơn.
- Nhiều tài khoản thanh toán/người thụ hưởng có thời gian hiệu lực.
- Bộ chứng từ bắt buộc trước mỗi lần thanh toán.
- SLA thanh toán: số ngày làm việc sau khi nhận đủ chứng từ và quy tắc ngày nghỉ.
- Cách tính prorata cho kỳ đầu/kỳ cuối.
- Tiền thuê, phí dịch vụ và các khoản thu khác tách riêng.
- Cơ chế miễn/giảm tiền thuê khi bất khả kháng hoặc hoạt động kinh doanh bị ảnh hưởng.
- Lãi chậm thanh toán, phạt vi phạm, mức bồi thường và thời gian khắc phục vi phạm.
- Trạng thái đầy đủ/hợp lệ của tài liệu và chứng từ; không tạo quy trình phê duyệt nhiều lớp trong phase hiện tại.
- Phụ lục sơ đồ, hiện trạng, thiết bị, dịch vụ và điều kiện kỹ thuật.

### 12.7. Logic tính chi phí và dòng tiền từ hợp đồng

#### 12.7.1. Nguồn sinh Expected

```text
Expected Rent Component
  = Rent Schedule `applied` có hiệu lực
  x số lượng đơn vị tính (tháng, ngày hoặc m²)
  - miễn/giảm tiền thuê hợp lệ
  + Adjustment tiền thuê đã áp dụng

Expected Fee Component
  = mức phí theo kỳ trên contract_fee
  + Adjustment phí đã áp dụng
  nếu included_in_rent = false

Expected Fee Component
  = 0
  nếu included_in_rent = true

Expected Receivable của kỳ
  = Expected Rent Component
  + SUM(Expected Fee Components phải thu)
  + thuế/khoản thu hộ hợp lệ
```
Khoản giảm nghĩa vụ như `credit_adjustment`, `waiver` hoặc `discount` phải được tạo dưới dạng Adjustment `applied` và gắn vào Expected Component cụ thể. Giá trị này đã nằm trong `component_final_amount`/Expected Rent hoặc Expected Fee nên không được trừ thêm lần nữa ở tổng kỳ. Chặn áp dụng nếu khoản giảm làm `component_final_amount < component_paid_amount`.

Phase hiện tại không có đối tượng, trạng thái hoặc luồng duyệt `Credit note` riêng. Nếu có chứng từ credit note từ nghiệp vụ thực tế, file chỉ được đính kèm vào Adjustment làm căn cứ; tài liệu không tự thay đổi công nợ và không tạo luồng hoàn tiền/credit balance.

- Loại phí lấy từ `Setting > Danh mục phí`; mức tiền, trạng thái bao gồm trong giá thuê và điều khoản áp dụng được lưu trên hợp đồng.
- Các loại phí sử dụng cùng kỳ, ngày hiệu lực và ngày đến hạn của hợp đồng/Payment Schedule.
- Ngày ký, ngày bàn giao, ngày bắt đầu thuê và ngày bắt đầu tính tiền là các mốc độc lập.
- Thời gian miễn tiền thuê không tự động miễn phí. Miễn/giảm tiền thuê hoặc từng loại phí phải được xác định riêng theo điều khoản hoặc Adjustment.
- Kỳ đầu và kỳ cuối phải hỗ trợ prorata theo số ngày thực tế đối với thành phần có cấu hình áp dụng prorata.
- Người dùng được điều chỉnh từng thành phần theo phạm vi `Chỉ kỳ này` hoặc `Từ kỳ này trở đi`; kỳ đã có Actual không được sửa số gốc.
- Occupancy `Occupied`, `Vacancy` hoặc `Pause` không tham gia công thức Expected và không tự sinh, xóa, tăng hoặc giảm nghĩa vụ hợp đồng. Việc dừng/giảm từng thành phần Expected phải có căn cứ hợp đồng, ngày dừng nghĩa vụ, Phụ lục hoặc Adjustment hợp lệ.
- Actual phải được phân bổ vào `expected_component_id` cụ thể; hệ thống không tự động quyết định tiền đã trả cho tiền thuê hay loại phí nào.

#### 12.7.2. Chi phí CARE

Phase hiện tại chỉ áp dụng sáu khoản chi phí tổng hợp và công thức `net_rental_revenue` tại mục `2.2.3.6`. Công thức chi tiết theo kỳ chi, Expected/Actual Expense, lợi nhuận, ROI và phân chia vẫn thuộc backlog phase sau.

### 12.8. Quy tắc tạo, sửa và xem hợp đồng

- `Nháp`: được sửa dữ liệu trực tiếp; chưa sinh Expected chính thức.
- `Chờ bắt đầu`: chưa sinh kỳ chính thức; tự chuyển `Đang hiệu lực` tại ngày bắt đầu nếu hợp đồng tạo mới, gia hạn hoặc thay thế do đổi chủ đã hoàn tất validation và vẫn hợp lệ.
- Job kích hoạt phân biệt nguồn: hợp đồng mới không có `replacement_reason` chạy logic kích hoạt/sinh kỳ thông thường; `renewal` chạy logic nối kỳ; `owner_transfer` chạy logic thay chủ. Mọi nhánh phải idempotent và không sinh Expected trùng.
- `Đang hiệu lực`: mọi thay đổi ảnh hưởng giá, kỳ, mô tả phạm vi thuê hoặc thời hạn phải đi qua Adjustment/Phụ lục.
- `Tạm dừng`: giữ lịch sử và xử lý Expected theo điều khoản tạm dừng hợp lệ.
- `Đã hết hạn`, `Đã chấm dứt`: không cho sửa dữ liệu nghiệp vụ; vẫn cho bổ sung chứng từ và tiếp tục xử lý công nợ/cọc trên chính hợp đồng.

Màn xem hợp đồng phải hiển thị tối thiểu:

- Tổng quan và trạng thái.
- Quan hệ chủ nhà - tài sản - người thuê và mô tả phạm vi thuê nếu có.
- Timeline ngày ký/bàn giao/bắt đầu tính tiền/hết hạn.
- Rent Schedule và lịch sử điều chỉnh.
- Payment Schedule, Expected, Actual và công nợ.
- Tiền cọc.
- Tài liệu/phụ lục.
- Cảnh báo, tác vụ và audit log.

## 13. Module Thuế - Backlog phase sau

Module Thuế tại Hub Khách hàng/Chủ nhà không triển khai trong phase hiện tại. Yêu cầu chi tiết được quản lý tại [CARE-SPEC-BACKLOG.md](CARE-SPEC-BACKLOG.md#3-module-thuế-tại-hub-khách-hàngchủ-nhà).
