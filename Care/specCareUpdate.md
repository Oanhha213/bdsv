# CARE - Functional and Data Specification

## 1. Phạm vi module

CARE là module độc lập phục vụ quản lý tài sản cho thuê, hợp đồng thuê, kế toán và vận hành sau khi giao dịch được chốt. CARE không thuộc chức năng của Sale và không cho phép đối tác thứ ba truy cập trực tiếp dữ liệu CRM.

Module CARE bao gồm:

- Quản lý hồ sơ vận hành của tài sản cho thuê.
- Quản lý hợp đồng thuê và file hợp đồng.
- Quản lý lịch giá và kỳ thanh toán.
- Quản lý dòng tiền dự kiến, dòng tiền thực tế và công nợ.
- Ghi nhận chi phí chung của tài sản theo từng CARE.
- Theo dõi hiệu quả tài sản.
- Lưu trữ và tra cứu thông tin đối tác liên quan đến hợp đồng.
- Báo cáo kế toán và báo cáo vận hành cho thuê.

### 1.1. Phạm vi phase hiện tại

Phase hiện tại triển khai tab `Chi phí` theo cây phân loại cố định ba tầng `Nhóm chi phí -> Loại chi phí -> Danh mục chi phí` và nhiều bản ghi phát sinh/phiên bản theo thời gian trên từng nút lá. Mỗi CARE chỉ quản lý chi phí chung của chính tài sản gắn với CARE đó; seed danh mục gồm bảy nhóm cấp 1 và dữ liệu cấp 2/cấp 3 được chuẩn hóa từ file `nhom-loai-chi-phi.xlsx`. Mỗi phát sinh lưu kỳ chi phí, ngày bắt đầu tính thực tế, thời điểm nhập hệ thống, loại phát sinh, chứng từ và trạng thái khấu trừ thuế; lịch sử không bị ghi đè khi chi phí thay đổi theo tháng. Tổng các phát sinh đủ điều kiện được dùng cùng dòng tiền để tính doanh thu thuần. Chức năng cho người dùng tự quản trị cây danh mục, nhà cung cấp, tự sinh kỳ phải trả, vòng đời hóa đơn/thanh toán, phân bổ bên chịu chi phí và Actual/Expected Expense vẫn thuộc [CARE-SPEC-BACKLOG.md](CARE-SPEC-BACKLOG.md#2-quản-lý-chi-phí-vận-hành).

Module Thuế tại Hub Khách hàng phần lớn vẫn thuộc backlog phase sau (xem §13) — riêng một
bản dựng khởi đầu (tab `Thuế`, dữ liệu mock, chưa nối DB thật) đã được thêm vào `care-demo`
ngoài phạm vi chuẩn của phase này. Checkbox `Được khấu trừ thuế` tại bản ghi chi phí (tab
`Chi phí`) chỉ là metadata gắn với hóa đơn của chính bản ghi đó, không tự xác định điều
kiện hợp lệ và không liên kết với tab Thuế.

Trong phase hiện tại:


- Không tự sinh kỳ phải trả/đến hạn từ dịch vụ định kỳ và không theo dõi trạng thái đã đóng/chưa đóng/quá hạn; `expense_period` trong phase hiện tại chỉ là kỳ tham chiếu của bản ghi chi phí nhập thủ công.
- Không yêu cầu cấu hình nhà cung cấp, mã khách hàng dịch vụ hoặc người chịu chi phí.
- Chỉ dùng tổng các bản ghi chi phí đủ điều kiện thuộc bảy nhóm cố định trong cây danh mục ba tầng để tính doanh thu thuần của tài sản; chưa tính ROI, công nợ chi phí hoặc phân chia lợi nhuận.
- Không tính tỷ lệ, số tiền phân chia, lợi nhuận, công nợ hoặc kỳ đối soát tài chính với đối tác; thông tin đối tác chỉ phục vụ lưu trữ và tra cứu.
- Không dùng dữ liệu tab `Chi phí` làm điều kiện tạo, kiểm tra hoặc kích hoạt hợp đồng; loại chi phí chưa có phát sinh hợp lệ trong kỳ được tính là `0`.
- Phí dịch vụ hoặc khoản thu khác được ghi rõ trong hợp đồng vẫn có thể được quản lý như một khoản phải thu; không đồng nghĩa với một bản ghi chi phí của tài sản.

Khi có mâu thuẫn giữa nội dung chi phí hoặc thuế ở các phần dưới và mục này, phạm vi phase hiện tại tại mục 1.1 được ưu tiên áp dụng.

## 2. Nguyên tắc tổ chức dữ liệu

### 2.0. Chính sách xóa mềm toàn hệ thống

- Mọi đối tượng dữ liệu nghiệp vụ đã được lưu trong hệ thống luôn áp dụng xóa mềm. Không có thao tác xóa vật lý record qua UI, API, job, import hoặc công cụ quản trị.
- Xóa mềm chỉ đánh dấu record không còn hoạt động; dữ liệu vật lý, khóa định danh, quan hệ tham chiếu, phiên bản, tài liệu và audit liên quan phải được giữ lại.
- Tombstone tối thiểu gồm `deleted_at`, `deleted_by`, `delete_reason`, `delete_source` và `delete_request_id`; `deleted_by = system` và lý do/mã nghiệp vụ tương ứng khi thao tác do job thực hiện.
- Sau khi xóa mềm, record bị loại khỏi danh sách, tìm kiếm, KPI, báo cáo và phép tính nghiệp vụ mặc định. Chỉ API hoặc màn hình lịch sử/audit có quyền phù hợp mới được yêu cầu bao gồm record đã xóa.
- Request xóa phải idempotent. Gửi lại cùng request hoặc xóa một record đã xóa mềm không được tạo thêm tombstone/audit trùng hoặc làm mất dữ liệu.
- Xóa mềm không bỏ qua điều kiện xóa của từng loại đối tượng. Record không đủ điều kiện xóa vẫn phải bị chặn hoặc chuyển qua trạng thái ngừng hoạt động, hủy, voided, inactive hay quy trình đóng tương ứng.
- Record đã xóa mềm vẫn tham gia kiểm tra uniqueness theo khóa nghiệp vụ trừ khi spec của đối tượng quy định rõ luồng khôi phục hoặc tái sử dụng. Riêng CARE, `product_id` vẫn được xem là đã có CARE và không được tạo CARE record thứ hai.
- Audit và lịch sử là dữ liệu bất biến, không cung cấp hành động xóa cho người dùng nghiệp vụ. Nếu có yêu cầu loại khỏi hiển thị theo chính sách quản trị dữ liệu, bản ghi vẫn phải được giữ dưới dạng tombstone và audit.
- Dòng nháp chưa từng được lưu ở frontend và file tạm chưa tạo document nghiệp vụ không được xem là đối tượng dữ liệu nghiệp vụ; hệ thống được phép dọn dữ liệu tạm theo chính sách lưu trữ.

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
- Hệ thống phải tra cứu CARE theo `product_id` trước khi tạo. Nếu tài sản đã có CARE record, không tạo thêm record. Đối với API tạo CARE, hệ thống trả kết quả lỗi duplicate theo mục 2.2.2.1.7; đối với luồng chỉ cần liên kết như tạo hợp đồng, hệ thống liên kết tới CARE hiện có.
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
                       |- Chi phí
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

Thông báo khi không thể xóa CARE:

- Người không có `care.delete` không nhìn thấy nút `Xóa`. Nếu gọi API trực tiếp, API trả thông báo chung `Bạn không có quyền thực hiện thao tác này.` và không trả danh sách dependency.
- CARE nằm ngoài data scope không hiển thị nút `Xóa`. Nếu gọi API trực tiếp, API trả `Bạn không có quyền thao tác trên hồ sơ CARE này.` và không làm lộ record hoặc dependency ngoài scope.
- Khi người dùng có quyền nhưng CARE không đủ điều kiện xóa, modal có tiêu đề `Không thể xóa CARE` và mô tả `Hồ sơ CARE này chưa đủ điều kiện xóa vì còn dữ liệu liên quan:`.
- Modal phải hiển thị đồng thời tất cả nguyên nhân đang chặn, không chỉ nguyên nhân đầu tiên. Mỗi nguyên nhân hiển thị số lượng khi có thể và hành động mở đúng dữ liệu liên quan.
- Khi còn blocker, modal không hiển thị `Xác nhận xóa`; chỉ hiển thị `Đóng` và các hành động mở dữ liệu liên quan.

| Mã blocker | Trường hợp | Thông báo hiển thị |
|---|---|---|
| `HAS_CONTRACTS` | Còn hợp đồng, kể cả Nháp | `Không thể xóa CARE vì vẫn còn {n} hợp đồng liên kết, bao gồm cả hợp đồng Nháp.` |
| `HAS_SCHEDULES` | Còn Rent Schedule hoặc Payment Schedule | `Không thể xóa CARE vì vẫn còn lịch giá hoặc lịch thanh toán liên quan.` |
| `HAS_EXPECTED_CASHFLOW` | Có Expected Cashflow | `Không thể xóa CARE vì đã phát sinh khoản phải thu dự kiến.` |
| `HAS_ACTUAL_CASHFLOW` | Có Actual Cashflow | `Không thể xóa CARE vì đã phát sinh giao dịch thực thu.` |
| `HAS_PAYMENT_ALLOCATIONS` | Có Payment Allocation | `Không thể xóa CARE vì đã có dữ liệu phân bổ thanh toán.` |
| `HAS_RECEIVABLES` | Có công nợ | `Không thể xóa CARE vì vẫn còn dữ liệu công nợ liên quan.` |
| `HAS_OCCUPANCY_HISTORY` | Có Occupancy Timeline | `Không thể xóa CARE vì đã có lịch sử trạng thái vận hành.` |
| `HAS_OWNERSHIP_HISTORY` | Có lịch sử sở hữu hoặc hồ sơ đổi chủ | `Không thể xóa CARE vì đã có lịch sử sở hữu hoặc hồ sơ thay đổi chủ sở hữu.` |
| `HAS_EXPENSES` | Có bản ghi chi phí | `Không thể xóa CARE vì đã có bản ghi chi phí liên quan.` |
| `HAS_TASKS` | Có tác vụ hoặc lịch sử xử lý | `Không thể xóa CARE vì vẫn còn tác vụ hoặc lịch sử xử lý liên quan.` |
| `HAS_SALE_HISTORY` | Có lịch sử bán | `Không thể xóa CARE vì đã có dữ liệu lịch sử bán tài sản.` |
| `HAS_DOCUMENTS` | Có tài liệu cần bảo toàn | `Không thể xóa CARE vì vẫn còn tài liệu liên quan cần được bảo toàn.` |
| `HAS_OTHER_BUSINESS_DATA` | Có dữ liệu nghiệp vụ khác | `Không thể xóa CARE vì hồ sơ đã phát sinh dữ liệu nghiệp vụ cần được bảo toàn.` |

Quy tắc phản hồi API:

- Khi bị chặn bởi dữ liệu liên quan, API trả `code = CARE_DELETE_BLOCKED`, message chung `Không thể xóa CARE vì hồ sơ còn dữ liệu liên quan.` và mảng `blockers` gồm `code`, `count` nếu có, `message` và định danh/phạm vi điều hướng được phép trả theo data scope.
- Nếu dữ liệu thay đổi trong khi modal đang mở và CARE không còn đủ điều kiện xóa, API trả `CARE_DELETE_STALE_DATA` với thông báo `Không thể xóa CARE vì dữ liệu hồ sơ đã thay đổi. Vui lòng tải lại và kiểm tra lại.`; frontend phải tải lại danh sách blocker.
- Nếu CARE đã được xóa mềm trước đó, request lặp xử lý idempotent, không tạo thêm tombstone/audit và hiển thị `Hồ sơ CARE này đã được xóa trước đó.`.
- Sự tồn tại của audit hoặc tombstone không phải blocker độc lập vì chính sách xóa mềm tại mục 2.0 luôn bảo toàn các dữ liệu này.

Quy tắc xóa CARE:

- Chỉ người có `care.delete` và record nằm trong data scope mới được thực hiện hành động này.
- Tại thời điểm xóa, CARE record không được còn liên kết với bất kỳ hợp đồng nào, bao gồm cả hợp đồng Nháp, và không được có Rent/Payment Schedule, Expected/Actual Cashflow, Payment Allocation, công nợ, lịch sử vận hành, lịch sử sở hữu/đổi chủ, chi phí, tác vụ, lịch sử bán, tài liệu hoặc dữ liệu nghiệp vụ khác cần bảo toàn.
- Hợp đồng Nháp được xem là một liên kết đang tồn tại để kiểm tra điều kiện cho phép xóa CARE record. Hợp đồng Nháp không được cộng vào tổng số hợp đồng, doanh thu, công nợ hoặc KPI nghiệp vụ.
- Xóa hoặc hủy bản Nháp cuối cùng không tự động xóa CARE. Sau đó, người có `care.delete` có thể yêu cầu xóa mềm CARE nếu record đáp ứng toàn bộ điều kiện xóa tại thời điểm kiểm tra.
- CARE record đã phát sinh dữ liệu nghiệp vụ không được thực hiện hành động xóa. Người dùng phải chuyển hồ sơ sang trạng thái ngừng hoạt động hoặc thực hiện quy trình đóng phù hợp để bảo toàn lịch sử.
- Việc xóa CARE thành công chỉ đánh dấu xóa mềm, không xóa vật lý record; phải lưu tombstone theo mục 2.0 và audit người thực hiện, thời điểm, lý do.
- CARE đã xóa mềm bị loại khỏi các truy vấn nghiệp vụ mặc định nhưng vẫn giữ `product_id` và tiếp tục chặn tạo CARE thứ hai cho cùng tài sản.

#### 2.2.2.1. Màn Tạo CARE

Màn Tạo CARE dùng để đưa một tài sản đã tồn tại trong List Hàng hóa vào quản lý vận hành cho thuê. Màn hình có ba biến thể theo điểm bắt đầu: tạo trực tiếp từ module CARE, tạo từ Hub Hàng hóa và tạo từ Lead/Deal. Cả ba biến thể sử dụng cùng một API và cùng quy tắc duy nhất CARE theo `product_id`, nhưng khác nhau ở dữ liệu ngữ cảnh được điền sẵn.

##### 2.2.2.1.1. Điều kiện mở màn

- Người dùng phải có `care.create` và quyền xem dữ liệu nguồn liên quan.
- Tài sản, Lead hoặc Deal phải thuộc data scope của người dùng.
- Trước khi mở màn và trước khi tạo, hệ thống phải tra cứu CARE theo `product_id` nếu đã xác định được tài sản.
- Nếu tài sản đã có CARE, không mở hoặc không tiếp tục màn tạo; hiển thị thông báo lỗi `Care cho tài sản này đã có trong hệ thống` và hành động `Mở Hub CARE` khi người dùng vẫn có quyền xem record hiện có.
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
- Khi API tạo CARE phát hiện `product_id` đã có record tại bước kiểm tra trước khi tạo hoặc nhận lỗi unique constraint do request đồng thời, API phải trả kết quả lỗi duplicate, không trả thành công và không tạo thêm CARE hoặc Occupancy Timeline.
- Phản hồi duplicate trả `care_record_id` và `care_code` của CARE hiện có khi record đó vẫn nằm trong data scope của người dùng, để frontend có thể cung cấp hành động `Mở Hub CARE`; không trả dữ liệu nhận diện record nếu người dùng không còn quyền xem hoặc record nằm ngoài data scope.
- Frontend phải hiển thị đúng thông báo lỗi `Care cho tài sản này đã có trong hệ thống`. Thông báo áp dụng thống nhất cho tạo trực tiếp, tạo từ Hub Hàng hóa, Lead hoặc Deal.
- Nếu hai người đồng thời tạo CARE cho cùng tài sản, chỉ một yêu cầu được tạo thành công; yêu cầu còn lại nhận phản hồi duplicate nêu trên.
- Quy tắc phản hồi lỗi duplicate chỉ áp dụng cho yêu cầu tạo CARE mới. Luồng tạo hợp đồng tra cứu thấy CARE đã tồn tại vẫn liên kết hợp đồng vào CARE hiện có và không coi đây là lỗi tạo hợp đồng.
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
- Số đã thu của kỳ hiện tại từ Payment Allocation `active`.
- Công nợ còn phải thu và phần đã quá hạn.
- Số hợp đồng đang hiệu lực.
- Số cảnh báo chưa xử lý.
- Mọi chỉ số phải cho phép truy ngược về kỳ, hợp đồng hoặc bản ghi nguồn.

Hub CARE gồm các tab:

1. `Tổng quan`.
2. `Hợp đồng`.
3. `Dòng tiền`.
4. `Công nợ`.
5. `Chi phí` — chỉ tổng hợp read-only, xem mục 2.2.3.6.
6. `Luồng chi phí` — nơi duy nhất nhập/điều chỉnh/hủy bản ghi chi phí, xem mục 2.2.3.12.
7. `Timeline vận hành`.
8. `Lịch sử sở hữu`.
9. `Lịch sử bán`.
10. `Tác vụ`.
11. `Tài liệu`.

Thứ tự hiển thị tab theo danh sách trên. Riêng `Luồng chi phí` được đánh số mục 2.2.3.12 vì bổ sung sau, không phải theo thứ tự hiển thị.

##### 2.2.3.2. Tab Tổng quan

Tab Tổng quan cung cấp các thông tin cần xử lý nhanh, không thay thế các tab chi tiết.

Nội dung tối thiểu:

- Hợp đồng hiện tại: mã hợp đồng, người thuê, loại hợp đồng, thời hạn, giá đang áp dụng, chu kỳ thanh toán và trạng thái.
- Nếu có nhiều hợp đồng đang hiệu lực, hiển thị số lượng và danh sách rút gọn; không giả định CARE chỉ có một hợp đồng hiện tại.
- Dòng tiền kỳ hiện tại: Expected, số đã thu từ Payment Allocation `active`, số còn phải thu và tỷ lệ đã thu.
- Thanh tiến độ thu tiền sử dụng `period_collection_rate` theo mục 6.2.4.
- Chi phí kỳ hiện tại: tổng chi phí đủ điều kiện của tài sản trong kỳ hiện tại, lấy cùng cách tính `TỔNG CHI PHÍ` của tab Chi phí (mục 2.2.3.6); có liên kết mở tab Chi phí.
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

- Lọc theo năm, khoảng thời gian, hợp đồng, `payment_period.status`, `collection_status` và `due_status`.
- Tổng hợp Expected, số đã thu từ Payment Allocation `active` và chênh lệch trong phạm vi lọc.
- Hiển thị tỷ lệ thu tiền nhưng không dùng tỷ lệ này để thay đổi trạng thái Expected.
- Hỗ trợ `Xuất Excel` theo phạm vi lọc hiện tại.
- Các chỉ số Expected, số đã thu, chênh lệch, công nợ và tỷ lệ thu chỉ lấy Expected Component chính thức, Adjustment `applied` và Payment Allocation `active` từ Actual `recorded`; loại toàn bộ hợp đồng/kỳ/Actual/Adjustment Nháp, dữ liệu `pending`, `suggested_total` và dòng nháp chưa lưu.

Danh sách kỳ dòng tiền tối thiểu có:

- Kỳ doanh thu.
- Hợp đồng nguồn.
- Ngày đến hạn.
- Tổng Expected gốc của kỳ.
- Danh sách thành phần: tiền thuê và từng loại phí.
- Adjustment tăng/giảm theo từng thành phần.
- Expected sau Adjustment của từng thành phần và toàn kỳ.
- Payment Allocation `active` theo từng thành phần.
- Chênh lệch còn lại của từng thành phần và toàn kỳ.
- `payment_period.status`, `collection_status`, `due_status` và badge suy ra.
- Hành động xem chi tiết và lịch sử phân bổ.

Quy tắc:

- Actual không được sửa hoặc ghi đè Expected.
- Một Actual có thể được phân bổ cho nhiều thành phần Expected trong một hoặc nhiều kỳ; một thành phần Expected có thể nhận nhiều Actual.
- Người nhập liệu bắt buộc chọn rõ kỳ, thành phần khoản thu và số tiền phân bổ; hệ thống không tự suy đoán thành phần được thanh toán.
- Kỳ và màn chi tiết phải hiển thị riêng tiền thuê, từng loại phí, Adjustment, Payment Allocation `active` và số còn lại của từng thành phần.
- Kỳ đi qua nhiều Rent Schedule phải giữ tham chiếu đến dòng giá nguồn.
- Các kỳ đã khóa phải chỉ đọc. Muốn điều chỉnh, người dùng phải có quyền Sửa của Hub đang thao tác, mở khóa kỳ với lý do và audit trước, sau đó mới được tạo và áp dụng Adjustment.
- Nút `Xuất Excel` hiển thị cho người có `care.view` khi tab có dữ liệu trong scope. Xuất file không yêu cầu quyền Sửa riêng và không làm thay đổi dữ liệu.
- File export phải phản ánh đúng bộ lọc hiện tại của tab tại thời điểm người dùng bấm xuất, bao gồm năm, khoảng thời gian, hợp đồng, `payment_period.status`, `collection_status` và `due_status`.
- Dữ liệu export chỉ bao gồm Expected Component chính thức, Adjustment `applied` và Payment Allocation `active` từ Actual `recorded`; loại toàn bộ hợp đồng/kỳ/Actual/Adjustment Nháp, dữ liệu `pending`, `suggested_total`, dòng nháp chưa lưu và dữ liệu ngoài scope.
- File Excel tối thiểu gồm hai sheet: `Tong_hop` và `Chi_tiet_ky`.
- Sheet `Tong_hop` hiển thị bộ lọc đã áp dụng, mã CARE, tài sản, kỳ dữ liệu, tổng Expected, tổng đã thu, tổng chênh lệch, tổng còn phải thu và tỷ lệ thu.
- Sheet `Chi_tiet_ky` hiển thị tối thiểu: kỳ doanh thu, hợp đồng nguồn, ngày đến hạn, `payment_period.status`, `collection_status`, `due_status`, tổng Expected gốc, tổng Adjustment, tổng Expected sau Adjustment, tổng Payment Allocation `active`, số còn lại và danh sách thành phần tiền thuê/phí theo từng kỳ.
- Nếu số cột thành phần vượt giới hạn hiển thị hợp lý, hệ thống được phép tách chi tiết thành nhiều dòng theo `expected_component` trong cùng sheet `Chi_tiet_ky`, nhưng tổng số liệu ở mức kỳ phải khớp với màn hình và sheet `Tong_hop`.
- Tên file nên theo mẫu `CARE_Cashflow_{care_code}_{yyyyMMdd_HHmm}.xlsx`.
- Khi không có dữ liệu trong phạm vi lọc, hệ thống không tạo file rỗng; hiển thị thông báo `Không có dữ liệu để xuất Excel`.
- Export phải ghi audit tối thiểu gồm người xuất, thời điểm, CARE record, bộ lọc áp dụng và số dòng được xuất.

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
- Số đã thu từ Payment Allocation `active`.
- Số còn lại.
- Số ngày quá hạn.
- `collection_status`: `Chưa thu`, `Thu một phần` hoặc `Đã thu đủ`.
- `due_status`: `Chưa quá hạn`, `Đến hạn hôm nay` hoặc `Quá hạn`.
- Badge suy ra nếu có: `Thanh toán sớm`, `Trong thời gian ân hạn`.
- Người phụ trách xử lý.
- Next Action và hạn xử lý.

Hành động:

- `Ghi nhận thanh toán`: tạo Actual và chuyển đến bước phân bổ, không cập nhật trực tiếp số đã thu trên dòng công nợ.
- `Phân bổ thanh toán`: gán Actual hiện có vào một hoặc nhiều thành phần Expected; người nhập bắt buộc chỉ rõ số tiền thanh toán cho từng thành phần.
- `Tạo tác vụ`: mở modal Tạo tác vụ, tự gắn kỳ công nợ và hợp đồng nguồn; người dùng nhập nội dung nhắc nợ trong tên, mô tả và Next Action của tác vụ. Không có nút hoặc loại bản ghi `Tạo nhắc nợ` riêng.
- `Xem chi tiết`: mở kỳ Expected, các thành phần tiền thuê/phí, Payment Allocation `active`, số còn lại và Adjustment liên quan.

Luồng `Ghi nhận thanh toán`:

1. Người dùng nhập ngày giao dịch, số tiền, phương thức thanh toán, tài khoản nhận, mã tham chiếu và ghi chú.
2. Người dùng có thể đính kèm một hoặc nhiều ảnh chụp hoặc file PDF của chứng từ thanh toán.
3. Hệ thống tải file lên vùng tạm, kiểm tra định dạng, dung lượng, checksum và kết quả quét an toàn trước khi cho lưu.
4. Khi lưu Nháp, hệ thống tạo Actual ở trạng thái `draft`; Actual chưa làm giảm công nợ.
5. Người dùng có quyền Sửa của Hub đang thao tác được dùng `Ghi nhận` hoặc `Ghi nhận & phân bổ`; đây là hai lựa chọn của cùng luồng, không dùng hai quyền riêng. Nếu bước phân bổ được mở nhưng chưa hoàn tất, Actual vẫn giữ `record_status = recorded` và có `allocation_status = unallocated` hoặc `partially_allocated`.
6. Chỉ Payment Allocation có `status = active` từ Actual `recorded` mới cập nhật số đã thu và số còn lại của từng thành phần Expected.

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

##### 2.2.3.6. Tab Chi phí

Tab `Chi phí` là màn **tổng hợp, chỉ xem (read-only)** chi phí chung của một tài sản đang được CARE quản lý — hiển thị lại theo cây phân loại và tổng các bản ghi đã được nhập tại tab [`Luồng chi phí`](CARE-SPEC-UPDATE-LUONG-CHI-PHI.md). Toàn bộ hành động tạo mới, điều chỉnh, hủy bản ghi, upload/gỡ chứng từ và các field mới `scope`/`contract_id`/`cost_bearer` (phân biệt chung/riêng, chủ chịu/khách chịu) được đặc tả tại `CARE-SPEC-UPDATE-LUONG-CHI-PHI.md`; tab `Chi phí` không còn thực hiện các hành động này. Mỗi tab thuộc đúng một `care_record_id` và `product_id`; toàn bộ nhóm, loại, danh mục chi phí, phát sinh, phiên bản và chứng từ hiển thị phải thuộc chính tài sản đó, không gộp dữ liệu của CARE hoặc tài sản khác.

Mô hình phase hiện tại gồm cây phân loại ba tầng và bản ghi phát sinh (dùng chung giữa hai tab, xem thêm quy tắc tạo/điều chỉnh/hủy tại `CARE-SPEC-UPDATE-LUONG-CHI-PHI.md`):

- **Tầng 1 - Nhóm chi phí**: bảy nhóm cố định, là cấp tổng hợp lớn nhất.
- **Tầng 2 - Loại chi phí**: luôn thuộc đúng một nhóm chi phí.
- **Tầng 3 - Danh mục chi phí**: nếu có thì luôn thuộc đúng một loại chi phí. Theo seed hiện tại, tầng này chỉ có dữ liệu dưới nhóm `Chi phí vận hành`; loại chi phí có ô `Danh mục chi phí` trống trong file nguồn là nút lá và không được tự sinh một danh mục giả.
- **Dòng chi phí**: cấu hình/hiển thị tổng hợp tại nút lá sâu nhất. Nếu loại có danh mục, mỗi danh mục là một dòng; nếu loại không có danh mục, chính loại đó là một dòng.
- **Bản ghi chi phí**: một phát sinh theo kỳ, một khoản một lần hoặc một mức chi phí cố định có hiệu lực theo thời gian, luôn liên kết với đúng một dòng chi phí. Sửa dữ liệu đã lưu phải bảo toàn phiên bản/lịch sử, không ghi đè mất dữ liệu cũ.

Đây chưa phải module quản lý giao dịch thanh toán chi phí, công nợ phải trả, nhà cung cấp hoặc vòng đời hóa đơn.

Quyền và trạng thái màn hình:

- Người có `care.view` và đúng data scope được xem nhóm, loại, danh mục, dòng tổng hợp, bản ghi chi phí, lịch sử, chứng từ và các chỉ số tổng hợp.
- Tab `Chi phí` không có hành động ghi (thêm/điều chỉnh/hủy bản ghi, upload/gỡ chứng từ) dù người dùng có `care.update`; các hành động này chỉ tồn tại tại tab `Luồng chi phí`.
- `created_at`, `created_by` và lịch sử phiên bản luôn chỉ đọc tại UI.

Bố cục tối thiểu:

- Bộ lọc `Kỳ chi phí đang xem` dùng input tháng (`YYYY-MM`), mặc định là tháng dương lịch hiện tại.
- Khu vực `Chi phí` hiển thị bảy nhóm cấp 1 cố định theo thứ tự seed. Mỗi nhóm được thu gọn/mở rộng và hiển thị subtotal của kỳ đang chọn.
- Khi mở một nhóm, UI hiển thị các loại chi phí cấp 2 theo thứ tự seed; loại có danh mục được thu gọn/mở rộng và có subtotal riêng.
- Khi mở một loại có danh mục, UI hiển thị các danh mục cấp 3 thành các dòng chi phí. Với loại không có danh mục, chính loại đó hiển thị thành dòng chi phí; UI không hiển thị một dòng cấp 3 rỗng.
- Người dùng chưa được thêm/xóa/đổi tên, đổi thứ tự, chuyển cha của nhóm/loại/danh mục hoặc thay đổi `recording_mode` tại Hub CARE.
- Mỗi dòng tổng hợp ở nút lá hiển thị tối thiểu: đường dẫn `Nhóm / Loại / Danh mục` (bỏ phần Danh mục khi không có), cách ghi nhận, tổng tiền của kỳ, ngày bắt đầu tính của bản ghi gần nhất/đại diện, thời điểm nhập gần nhất, loại phát sinh, số chứng từ, trạng thái khấu trừ thuế và hành động `Lịch sử`.
- `Lịch sử` luôn hiển thị toàn bộ kỳ và phiên bản của dòng chi phí tại đúng nút lá, không phụ thuộc bộ lọc tháng hiện tại.
- Khu vực `Tổng hợp` hiển thị tối thiểu `Tổng chi phí`, `Doanh thu thuê đã phân bổ`, `Doanh thu thuần`; có thể hiển thị thêm tổng `Chủ phải chi`, `Thu của khách` và tổng các khoản được đánh dấu khấu trừ thuế.
- Subtotal loại, subtotal nhóm và các chỉ số tổng hợp dùng cùng kỳ tháng. Không có dữ liệu đủ điều kiện thì hiển thị `0`.

Seed cây phân loại chi phí cố định:

- Nguồn nghiệp vụ là `nhom-loai-chi-phi.xlsx`, sheet `Sheet1`, vùng `A2:C75` theo thứ tự `Nhóm chi phí -> Loại chi phí -> Danh mục chi phí`.
- Seed sau chuẩn hóa có 7 nhóm, 41 loại, 38 danh mục và 73 dòng chi phí tại nút lá.
- Chuẩn hóa khoảng trắng đầu/cuối và Unicode trước khi so khớp. Giá trị `khác`/`Khác` trong cùng một cấp được chuẩn hóa thành nhãn hiển thị `Khác`.
- Đường dẫn lặp `Chi phí vận hành -> Sửa chữa -> Khác` trong file nguồn chỉ tạo một danh mục và một dòng chi phí.
- Thứ tự nhóm, loại và danh mục phải giữ theo lần xuất hiện đầu tiên trong file nguồn.

| Mã nhóm | Nhóm chi phí | Loại chi phí thuộc nhóm theo thứ tự seed |
|---|---|---|
| `initial_investment` | Chi phí đầu tư ban đầu | Chi phí cải tạo; Chi phí hoàn thiện nội thất; Mua thiết bị; Trang bị ban đầu; Chi phí thiết kế; Chi phí pháp lý ban đầu; Khác |
| `operating` | Chi phí vận hành | Chi phí quản lý; Điện nước - tiện ích; Vệ sinh; Bảo trì; Sửa chữa; Thay thế tài sản |
| `leasing` | Chi phí cho thuê | Hoa hồng môi giới; Marketing; Media; Đăng tin; Chi phí dẫn khách; Khác |
| `financial` | Chi phí tài chính | Lãi vay ngân hàng; Phí trả nợ trước hạn; Phí chuyển khoản; Phí ngân hàng; Khác |
| `tax_and_financial_obligation` | Thuế và nghĩa vụ tài chính | Thuế GTGT; Thuế TNCN; Thuế TNDN; Thuế môn bài; Lệ phí trước bạ; Tiền thuê đất; Các khoản nghĩa vụ khác |
| `legal` | Chi phí pháp lý | Công chứng; Luật sư; Hồ sơ; Giấy phép; Khác |
| `other` | Chi phí khác | Tiếp khách; Quà tặng; Hỗ trợ khách; Đền bù; Chi phí phát sinh |

Các loại thuộc mọi nhóm ngoài `Chi phí vận hành` có `Danh mục chi phí` trống trong file nguồn và chính loại là nút lá. Danh mục cấp 3 của nhóm `Chi phí vận hành`:

| Loại chi phí | Danh mục chi phí thuộc loại theo thứ tự seed |
|---|---|
| Chi phí quản lý | Phí quản lý tòa nhà; Phí quản lý khu đô thị; Phí quản lý tài sản; Phí dịch vụ của BĐS; Khác |
| Điện nước - tiện ích | Điện; Nước; Internet; Truyền hình; Gas; Rác; Gửi xe; Khác |
| Vệ sinh | Dọn dẹp; Giặt rèm; Giặt sofa; Khử mùi; Vệ sinh định kỳ; Khác |
| Bảo trì | Điều hòa; Bình nóng lạnh; Điện; Nước; Thiết bị; Khác |
| Sửa chữa | Sơn; Trần; Sàn; Cửa; Nội thất; Khác; Thiết bị |
| Thay thế tài sản | Tủ lạnh; Máy giặt; Điều hòa; Sofa; Giường; Khác |

Mỗi node seed phải có mã kỹ thuật ổn định và bất biến. `expense_group_code` dùng mã nhóm trong bảng trên; `expense_type_code` là duy nhất trong một nhóm; `expense_category_code` là duy nhất trong một loại. Backend/migration quản lý mapping mã với tên hiển thị; frontend không tự sinh mã từ nhãn tiếng Việt. API phải từ chối tổ hợp cha-con không có trong seed.

Tiêu chí nghiệm thu cây phân loại:

- UI hiển thị đúng 7 nhóm, 41 loại, 38 danh mục và đúng thứ tự seed sau chuẩn hóa.
- Nhóm chỉ chứa loại thuộc nhóm đó; danh mục chỉ xuất hiện dưới loại cha tương ứng.
- Loại có danh mục không được nhận bản ghi chi phí trực tiếp; hành động thêm phát sinh chỉ xuất hiện tại từng danh mục cấp 3.
- Loại không có danh mục là nút lá, nhận bản ghi trực tiếp và không hiển thị node cấp 3 rỗng hoặc node giả.
- Mỗi bản ghi liên kết đúng một `care_expense_line` tại nút lá; API từ chối ID dòng không thuộc CARE/tài sản hiện tại hoặc không còn khớp cây seed.
- Subtotal loại và nhóm phải đối chiếu được về các bản ghi tại nút lá; việc mở/đóng cây không làm thay đổi kết quả tính.
- Hai dòng nguồn trùng đường dẫn `Chi phí vận hành -> Sửa chữa -> Khác` không được tạo hai node hoặc làm cộng trùng số tiền.

Cách ghi nhận của dòng chi phí tại nút lá:

| `recording_mode` | Nhãn UI | Quy tắc |
|---|---|---|
| `recurring_fixed` | Cố định định kỳ | Một mức tiền áp dụng từ `effective_date` cho đến khi có mức mới hoặc `effective_to`; dùng cho Internet, phí quản lý, gửi xe hoặc khoản cố định tương tự |
| `periodic_actual` | Biến đổi theo kỳ | Mỗi kỳ tạo bản ghi thực tế mới; không sửa giá trị kỳ trước để nhập kỳ mới; dùng cho Điện, Nước và khoản thay đổi theo tháng/kỳ |
| `one_time` | Một lần | Mỗi lần phát sinh tạo một bản ghi riêng và chỉ tính trong `expense_period` của bản ghi |

File `nhom-loai-chi-phi.xlsx` chỉ xác định cây phân loại và tên hiển thị, không xác định `recording_mode` hoặc `cycle`. Hai field này là seed/config riêng của dòng chi phí tại nút lá, chỉ đọc tại Hub CARE và phải được khai báo tường minh trong migration; không được suy diễn tại runtime từ tên tiếng Việt. Mapping có thể được cập nhật sau nhưng không được làm đổi đường dẫn snapshot hoặc lịch sử bản ghi đã lưu.

Dòng chi phí tại nút lá lưu tối thiểu:

| Field | Bắt buộc | Quy tắc |
|---|---:|---|
| `care_expense_line_id` | Có | ID dòng tổng hợp tại nút lá thuộc đúng `care_record_id`, `product_id` |
| `expense_group_code`, `expense_group_name_snapshot` | Có | Một trong bảy nhóm seed; tên snapshot dùng để bảo toàn lịch sử hiển thị |
| `expense_type_code`, `expense_type_name_snapshot` | Có | Loại chi phí thuộc đúng `expense_group_code` |
| `expense_category_code`, `expense_category_name_snapshot` | Có điều kiện | Bắt buộc khi loại có danh mục cấp 3; phải để `null` khi loại là nút lá theo seed |
| `leaf_level` | Có | `expense_type` nếu loại là nút lá; `expense_category` nếu dòng nằm tại danh mục cấp 3 |
| `recording_mode` | Có | `recurring_fixed`, `periodic_actual` hoặc `one_time` |
| `cycle` | Có | `one_time`, `monthly`, `quarterly`, `yearly`; dùng để hiển thị và tính lần đến kỳ của `recurring_fixed` |
| `version` | Có | Kiểm soát cập nhật cấu hình đồng thời |

Trong một CARE, tổ hợp `(expense_group_code, expense_type_code, expense_category_code)` chỉ có tối đa một `care_expense_line` còn hiệu lực; với dòng cấp loại, `expense_category_code = null`. Bản ghi và revision lịch sử phải giữ snapshot đầy đủ của đường dẫn phân loại tại thời điểm tạo. Thay đổi seed hoặc ngừng sử dụng node không được tự động đổi đường dẫn lịch sử; dữ liệu cũ chỉ được chuyển mapping bằng migration có audit. Khi chuyển từ seed sáu nhóm cũ, release phải có bảng mapping được duyệt từ từng dòng cũ sang nút lá mới; dòng không ánh xạ được phải làm migration thất bại, không được bỏ qua, gộp theo tên gần giống hoặc làm mất bản ghi lịch sử.

Mỗi bản ghi chi phí lưu tối thiểu:

| Field | Bắt buộc | Quy tắc |
|---|---:|---|
| `care_expense_entry_id` | Có | ID duy nhất của phát sinh/mức chi phí |
| `care_expense_line_id` | Có | Liên kết đúng dòng chi phí tại nút lá |
| `expense_period` | Có điều kiện | `YYYY-MM`; bắt buộc với `periodic_actual` và `one_time`, không bắt buộc với `recurring_fixed` |
| `amount` | Có | Integer lớn hơn `0`; là số tiền thực tế do người dùng ghi nhận cho bản ghi |
| `effective_date` | Có | Date, nhập bằng input `type=date`; ngày chi phí bắt đầu được tính theo thực tế |
| `effective_to` | Không | Date; chỉ dùng để đóng khoảng hiệu lực của mức `recurring_fixed`; phải `>= effective_date` |
| `payment_group` | Có | Label `Loại phát sinh`; chọn `rental_group` (Chủ phải chi), `leasing_group` (Thu của khách) hoặc `tenant_direct_group` (Khách chi) |
| `is_tax_deductible` | Có | Boolean, mặc định `false` |
| `document_ids` | Không | Chứng từ gắn trực tiếp với bản ghi, không gắn chung cho mọi kỳ của dòng chi phí |
| `record_status` | Có | `active` hoặc `voided`; bản ghi `voided` không tham gia tính toán |
| `created_at`, `created_by` | Có | Server tự ghi khi thêm vào hệ thống; bất biến và chỉ đọc |
| `updated_at`, `updated_by` | Không | Server ghi khi có điều chỉnh |
| `version` | Có | Optimistic locking cho bản ghi |

Quy tắc thời gian và lịch sử:

- `created_at` là thời điểm nhập liệu do server cấp, không cho người dùng sửa và không quyết định kỳ được tính.
- `effective_date` là ngày nghiệp vụ bắt đầu tính chi phí. Với `periodic_actual` và `one_time`, ngày này phải nằm trong `expense_period` đã chọn.
- Với chi phí biến đổi như Điện/Nước, mỗi tháng hoặc kỳ tạo một `care_expense_entry` mới. Bản ghi tháng mới không cập nhật `amount`, chứng từ hoặc `created_at` của tháng cũ.
- Một dòng `periodic_actual` được phép có nhiều phát sinh trong cùng kỳ, ví dụ nhiều công tơ/hóa đơn; subtotal là tổng các bản ghi đủ điều kiện.
- Với `recurring_fixed`, thay đổi mức tiền tạo một bản ghi mức mới có `effective_date`; hệ thống đóng mức cũ bằng `effective_to = effective_date mới - 1 ngày`. Các khoảng hiệu lực không được chồng lấn.
- Điều chỉnh một bản ghi đã lưu yêu cầu `change_reason`, tạo revision lưu snapshot trước thay đổi, số phiên bản, người/thời điểm thay đổi và giá trị trước/sau. `created_at` gốc không đổi.
- Không xóa cứng bản ghi hoặc revision. Hủy bản ghi chuyển `record_status = voided`, yêu cầu lý do và ghi audit.
- Màn lịch sử hiển thị tối thiểu: kỳ/khoảng hiệu lực, amount, payment group, trạng thái thuế, chứng từ, `created_at/by`, `updated_at/by`, revision và lý do thay đổi.

Quy tắc loại phát sinh:

- Mỗi bản ghi chi phí bắt buộc chọn đúng một trong `Chủ phải chi`, `Thu của khách` hoặc `Khách chi`; không cho giá trị ngoài enum.
- `Khách chi` (`tenant_direct_group`): khách thuê tự thanh toán trực tiếp cho bên thứ ba (nhà cung cấp điện/nước/internet...), tiền không qua CARE/công ty thu hộ — khác với `Thu của khách` (`leasing_group`) là công ty đứng ra thu tiền từ khách.
- `payment_group` là field kỹ thuật của `Loại phát sinh` và chỉ là metadata phân loại; không tự xác định người phải trả, không tự sinh khoản phải thu/phải trả và không tự liên kết hợp đồng. Việc một bản ghi có tự sinh Expected Component cho khách thuê hay không chỉ do `cost_bearer`/`scope`/`contract_id` quyết định (mục 5, `CARE-SPEC-UPDATE-LUONG-CHI-PHI.md`), độc lập với `payment_group`.

Chứng từ và ghi chú:

- Hành động upload nằm trong form thêm/điều chỉnh bản ghi và gắn file với đúng `care_expense_entry_id`.
- Mỗi file bắt buộc chọn `document_kind`: `invoice` hoặc `supporting_document`; `document_note` không bắt buộc, tối đa 1.000 ký tự.
- Chấp nhận `JPG`, `JPEG`, `PNG`, `PDF`; kiểm tra extension, MIME, chữ ký nội dung, checksum và quét an toàn. Mỗi file tối đa 10 MB, tối đa 10 file và tổng tối đa 30 MB cho một bản ghi.
- Danh sách hiển thị tên, loại, ghi chú, người tải và thời điểm. File trùng checksum trong cùng bản ghi không tạo bản sao.
- Gỡ chứng từ đã lưu yêu cầu lý do, ghi revision/audit và không xóa cứng metadata/lịch sử file.

Quy tắc khấu trừ thuế:

- Checkbox `Được khấu trừ thuế` thuộc từng bản ghi, mặc định `false` và chỉ được lưu `true` khi chính bản ghi đó có ít nhất một `invoice` còn hiệu lực.
- Nếu gỡ hóa đơn cuối cùng của bản ghi đang được đánh dấu, hệ thống chặn lưu cho đến khi có hóa đơn khác hoặc bỏ chọn checkbox.
- Checkbox chỉ là metadata người dùng khai báo; không tự xác minh hóa đơn, tính số thuế hoặc tạo hồ sơ kê khai/nộp thuế.

Quy tắc tính toán:

- UI/API không chấp nhận `amount` âm, bằng `0`, số thập phân, `NaN`, `Infinity` hoặc chuỗi không phải số nguyên hợp lệ.
- Với `periodic_actual` và `one_time`, tổng kỳ bằng tổng `amount` của các bản ghi `active` có `expense_period` bằng kỳ đang xem.
- Với `recurring_fixed`, server xác định các lần đến chu kỳ trong tháng từ `effective_date` và `cycle`, dùng mức có hiệu lực tại ngày đến chu kỳ; không tạo record kỳ phải trả và không prorate theo số ngày.
- Nếu thay đổi mức cố định giữa một kỳ, chỉ mức có hiệu lực tại ngày đến chu kỳ được dùng; người dùng tạo phát sinh bổ sung riêng nếu cần phản ánh phần chênh lệch trong kỳ.
- `created_at` và thời điểm điều chỉnh không ảnh hưởng kỳ tính.
- Subtotal loại bằng tổng các dòng/nút lá đủ điều kiện thuộc loại; subtotal nhóm bằng tổng subtotal loại thuộc nhóm; `total_care_cost` bằng tổng subtotal của bảy nhóm và là trường tính phía server.
- `payment_group`, chứng từ, ghi chú và `is_tax_deductible` không tự làm đổi `amount` hoặc công thức.

```text
allocated_rental_revenue_of_care
  = SUM(payment_allocations.amount
        WHERE payment_allocation.status = active
        AND actual.record_status = recorded
        AND expected_component là bản ghi chính thức thuộc kỳ đủ điều kiện tính
        AND expected_component thuộc CARE và loại doanh thu thuê của chỉ số)

net_rental_revenue
  = allocated_rental_revenue_of_care - total_care_cost
```

- Actual `recorded` chưa có Allocation `active` không được cộng vào doanh thu thuê đã phân bổ hoặc doanh thu thuần.
- Không cộng/tự quy đổi nhiều currency khi chưa có quy tắc hợp lệ; phải tách chỉ số theo currency.

Quy tắc lưu (thực hiện tại tab `Luồng chi phí`, xem `CARE-SPEC-UPDATE-LUONG-CHI-PHI.md`):

- Tạo/điều chỉnh/hủy một bản ghi, liên kết chứng từ, checkbox thuế và revision liên quan phải được validate và lưu atomically.
- API chống gửi lặp và kiểm tra `version`. Conflict không được ghi đè; UI yêu cầu tải bản mới nhất và xem lại thay đổi.
- Sau khi lưu, server trả bản ghi cùng timestamp/audit chính thức và tính lại dòng tổng hợp, subtotal loại, subtotal nhóm và các chỉ số của kỳ đang xem.
- Audit ghi create/update/void, giá trị trước/sau, `expense_period`, amount, ngày hiệu lực, loại phát sinh, thuế, chứng từ, lý do, người và thời điểm.
- Nếu lưu thất bại, UI giữ dữ liệu đang nhập/file tạm hợp lệ, hiển thị lỗi đúng field và không cập nhật chỉ số bằng dữ liệu chưa lưu.
- Phase hiện tại không quản lý nhà cung cấp, tự sinh kỳ phải trả, ngày đến hạn, giao dịch chi, trạng thái thanh toán hoặc đối soát hóa đơn. Việc gắn nhãn chung/riêng và chủ/khách chịu chi phí (`scope`, `cost_bearer`) và tự sinh 1 Expected Component khi gắn đúng 1 hợp đồng là ngoại lệ giới hạn, đặc tả tại `CARE-SPEC-UPDATE-LUONG-CHI-PHI.md`; không có công thức phân bổ % nhiều bên hoặc tính lợi nhuận chủ/khách đầy đủ (vẫn thuộc Backlog).
Validation message:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Đường dẫn nhóm/loại/danh mục không thuộc seed hoặc sai quan hệ cha-con | `EXPENSE_HIERARCHY_INVALID` | `Nhóm, loại hoặc danh mục chi phí không hợp lệ` | Tại dòng chi phí hoặc form đang mở |
| Thiếu danh mục đối với loại có cấp 3 | `EXPENSE_CATEGORY_REQUIRED` | `Vui lòng chọn danh mục chi phí` | Dưới field Danh mục chi phí |
| Chưa nhập số tiền | `EXPENSE_AMOUNT_REQUIRED` | `Vui lòng nhập số tiền chi phí` | Dưới field Số tiền |
| Số tiền không phải số hợp lệ | `EXPENSE_AMOUNT_INVALID` | `Số tiền chi phí không hợp lệ` | Dưới field Số tiền |
| Số tiền bằng `0` hoặc âm | `EXPENSE_AMOUNT_NOT_POSITIVE` | `Số tiền chi phí phải lớn hơn 0` | Dưới field Số tiền |
| Số tiền có phần thập phân | `EXPENSE_AMOUNT_PRECISION_INVALID` | `Số tiền chi phí phải là số nguyên` | Dưới field Số tiền |
| Chưa chọn kỳ chi phí trong trường hợp bắt buộc | `EXPENSE_PERIOD_REQUIRED` | `Vui lòng chọn kỳ áp dụng chi phí` | Dưới field Kỳ chi phí |
| Kỳ chi phí không phù hợp loại chi phí | `EXPENSE_PERIOD_INVALID` | `Kỳ áp dụng không phù hợp với loại chi phí đã chọn` | Dưới field Kỳ chi phí |
| Ngày hiệu lực nằm ngoài kỳ | `EXPENSE_EFFECTIVE_DATE_OUT_OF_PERIOD` | `Ngày hiệu lực phải nằm trong kỳ chi phí đã chọn` | Dưới field Ngày hiệu lực |
| Khoảng hiệu lực không hợp lệ | `EXPENSE_EFFECTIVE_RANGE_INVALID` | `Ngày bắt đầu hiệu lực không được sau ngày kết thúc` | Dưới nhóm ngày hiệu lực |
| Khoảng hiệu lực bị chồng lấn | `EXPENSE_EFFECTIVE_RANGE_OVERLAP` | `Khoảng hiệu lực bị trùng với một mức chi phí định kỳ đã tồn tại` | Dưới nhóm ngày hiệu lực |
| Chưa chọn loại phát sinh | `PAYMENT_GROUP_REQUIRED` | `Vui lòng chọn loại phát sinh` | Dưới field Loại phát sinh |
| Loại phát sinh nằm ngoài enum hỗ trợ | `PAYMENT_GROUP_INVALID` | `Loại phát sinh không hợp lệ. Vui lòng chọn Chủ phải chi, Thu của khách hoặc Khách chi` | Dưới field Loại phát sinh |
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

Quy tắc áp dụng theo mục `2.5. Tab Lịch sử bán tài sản`. Bản ghi lịch sử bán không tự động đổi chủ, ngừng CARE hoặc sinh dòng tiền bán.

##### 2.2.3.10. Tab Tác vụ

Tab Tác vụ tập hợp các tác vụ và cảnh báo cần xử lý của CARE record. Phần tổng hợp gồm số tác vụ đang mở, quá hạn, sắp đến hạn và đã hoàn thành trong phạm vi thời gian.

Tác vụ tại tab này (`Hub task`) là bản ghi khác với `queue task` ở màn `Danh sách nhắc việc CARE` tại mục `2.2.4`: `Hub task` được tạo tay qua modal `Tạo tác vụ` để gom đầu việc xử lý trong Hub, không đi qua queue engine và không có `source_generation_type`; `queue task` là nhắc việc quản lý theo queue toàn cục, do engine sinh (`auto`) hoặc người dùng tạo thủ công (`manual`) theo mục `2.2.4.10`. Hai loại record không đồng nhất và không thay thế nhau, nhưng một `Hub task` có thể liên kết với tối đa mười `queue task` tự động theo mục dưới đây.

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
| `Nhắc việc liên kết` | Số `queue task` tự động đang liên kết theo dạng `{n}/10`; `0/10` khi chưa liên kết. |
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

Khu vực `Nhắc việc liên kết` là block riêng, luôn hiển thị trên modal `Chi tiết tác vụ`:

- Hiển thị danh sách các `queue task` tự động đang liên kết: mã nhắc việc, tên, trạng thái, hạn xử lý; có hyperlink mở `Chi tiết nhắc việc` khi người dùng có quyền xem `queue task` đó theo mục `2.2.4`.
- Hiển thị số lượng đang liên kết theo dạng `{n}/10`.
- Hành động `Thêm nhắc việc liên kết` mở popup/drawer chọn `queue task` tự động còn khả năng nhận thêm liên kết, có ô tìm kiếm; chỉ hiển thị `queue task` mà người dùng có quyền xem và chưa liên kết với tác vụ Hub khác.
- Hành động `Gỡ liên kết` tại mỗi dòng; gỡ liên kết không xóa `queue task`, không xóa tác vụ Hub và không làm mất lịch sử xử lý, chỉ xóa quan hệ liên kết hiện hành và ghi audit.
- Chỉ `queue task` có `source_generation_type = auto` mới được phép thêm vào tác vụ Hub; không được liên kết trùng; không được vượt giới hạn mười; một `queue task` chỉ được liên kết với tối đa một tác vụ Hub tại một thời điểm.
- Liên kết hoặc gỡ liên kết tại đây không tự động đổi trạng thái `queue task` và không tự động đổi trạng thái tác vụ Hub.

Màn `Chi tiết tác vụ` chỉ có một hành động chỉnh sửa trực tiếp là nút `Chỉnh sửa tác vụ`. Nút này chỉ hiển thị khi người dùng có quyền Sửa của Hub đang mở và tác vụ còn cho phép chỉnh sửa theo trạng thái hiện tại. Khi người dùng nhấp nút, modal không đóng và không mở thêm popup mới; cùng modal hiện tại chuyển sang giao diện `Chỉnh sửa tác vụ` với dữ liệu mới nhất của đúng tác vụ.

###### 2.2.3.10.3. Modal Chỉnh sửa tác vụ

Modal tham khảo UI đính kèm: tiêu đề `Chỉnh sửa tác vụ`, nút đóng; các trường `Tên tác vụ`, `Nội dung tác vụ`, `Ngày bắt đầu` và `Ngày kết thúc` cùng hàng, `Người chịu trách nhiệm`, `Trạng thái`; cuối modal có `Hủy`, `Lưu`. Giao diện chỉnh sửa được render ngay trong chính modal chi tiết hiện có thay vì mở một modal thứ hai chồng lên trên.

- Tên bắt buộc tối đa 100 ký tự; nội dung bắt buộc tối đa 1.000 ký tự; có bộ đếm.
- Ngày bắt buộc, hỗ trợ ngày/giờ; ngày kết thúc không trước ngày bắt đầu.
- Cho phép phân công lại cho người hợp lệ; lưu người cũ/mới, thông báo người mới, không đổi người tạo.
- Trạng thái chỉ hiển thị đích hợp lệ; sửa loại, ưu tiên, Next Action, nhắc việc, người theo dõi hoặc đính kèm yêu cầu quyền Sửa của Hub đang mở.
- Tải dữ liệu mới nhất theo `task_id`; API kiểm tra quyền, data scope, trạng thái, phiên bản.
- `Hủy` không lưu; có thay đổi chưa lưu thì xác nhận khi đóng bằng `Hủy`, `X`, `Esc` hoặc nhấp ngoài.
- `Lưu` chỉ bật khi hợp lệ và có thay đổi, khóa lúc gửi. Không sửa trực tiếp `Đã đóng`/`Đã hủy`.
- Xung đột phiên bản không ghi đè âm thầm; lỗi giữ dữ liệu đã nhập.
- Thành công lưu thay đổi thì modal vẫn ở cùng ngữ cảnh hiện tại, chuyển trở lại chế độ `Chi tiết tác vụ` với dữ liệu mới nhất; đồng thời làm mới dòng và bộ đếm liên quan trên danh sách phía sau.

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
###### 2.2.3.10.5. Validation message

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

- Bên trái hiển thị `Tổng số {n} tài liệu`, chỉ tính document record đã lưu; dòng nháp chưa lưu không được cộng vào tổng.
- Bên phải hiển thị số lượng theo trạng thái: `Đã lưu: {n}` với chỉ báo màu xanh và `Bản nháp chưa lưu: {n}` với chỉ báo màu cam.
- Số lượng phải cập nhật ngay khi thêm dòng, lưu thành công hoặc xóa dòng.

Điều hướng và cảnh báo chưa lưu:

- Nếu còn dòng nháp hoặc thay đổi chưa lưu, khi đóng tab, chuyển trang hoặc rời Hub phải hiển thị xác nhận mất dữ liệu.
- Chọn ở lại phải giữ nguyên toàn bộ dòng, tên/ghi chú và file đang chờ lưu.
- Component phải hỗ trợ thao tác bàn phím, nhãn trợ năng cho vùng tải file và tooltip cho icon xóa.

###### 2.2.3.11.2. Validation message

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

##### 2.2.3.12. Tab Luồng chi phí

Tab `Luồng chi phí` hiển thị ngay sau tab `Chi phí` và là **nơi duy nhất** thêm, điều chỉnh, hủy bản ghi chi phí cũng như quản lý chứng từ. Tab `Chi phí` tại mục 2.2.3.6 chỉ còn là màn tổng hợp read-only của chính dữ liệu do tab này tạo ra.

Toàn bộ cây phân loại chi phí ba tầng (Nhóm/Loại/Danh mục), mô hình `dòng chi phí`/`bản ghi chi phí`, `recording_mode`, `cycle`, quy tắc chứng từ, khấu trừ thuế và các công thức `total_care_cost`/`net_rental_revenue` dùng chung với mục 2.2.3.6, không lặp lại ở đây.

Chi tiết đầy đủ, bao gồm lịch sử quyết định và các ràng buộc phụ, xem [CARE-SPEC-UPDATE-LUONG-CHI-PHI.md](CARE-SPEC-UPDATE-LUONG-CHI-PHI.md).

###### 2.2.3.12.1. Quyền truy cập

- Người có `care.view` và đúng data scope được xem bảng bản ghi.
- Người có thêm `care.update` được thêm, điều chỉnh, gỡ chứng từ và hủy bản ghi khi CARE không bị khóa.
- Khi thiếu `care.update`, ngoài data scope hoặc CARE bị khóa: UI ẩn hành động ghi; API vẫn phải kiểm tra quyền, scope, trạng thái khóa và `version`.

###### 2.2.3.12.2. Field bổ sung trên bản ghi chi phí

Bổ sung vào bảng "Mỗi bản ghi chi phí lưu tối thiểu" tại mục 2.2.3.6:

| Field | Bắt buộc | Quy tắc |
|---|---:|---|
| `scope` | Có | `chung` hoặc `rieng`. `chung` = chi phí toàn tài sản, không gắn hợp đồng cụ thể; `rieng` = gắn với đúng 1 hợp đồng |
| `contract_id` | Có điều kiện | Bắt buộc và khác `null` khi `scope = rieng`; bắt buộc `null` khi `scope = chung`. Hợp đồng phải thuộc cùng `care_record_id` và đang `Hiệu lực` hoặc `Sắp hết hạn` tại thời điểm lưu |
| `cost_bearer` | Có | `chu_chiu` (chủ nhà tự chi) hoặc `khach_chiu` (khách thuê phải trả). Độc lập với `payment_group`; `payment_group` vẫn chỉ là metadata `Loại phát sinh` theo mục 2.2.3.6, không dùng để suy ra bên chịu chi phí |
| `generated_component_id` | Không | Server set khi đã tự sinh Expected Component liên kết; dùng để tránh sinh trùng, đồng bộ khi sửa `amount` và gỡ đúng component khi hủy |
| `generated_reminder_id` | Không | Server set khi đã tự sinh nhắc việc `TENANT_PAID_OWNER_COST` theo mục 2.2.4.11 |

`scope`, `contract_id` và `cost_bearer` là metadata phân loại: **không** tự làm đổi `amount` hay các công thức `total_care_cost`/`net_rental_revenue`/subtotal loại/nhóm. Khác biệt duy nhất là quy tắc tự sinh tại mục 2.2.3.12.3.

Một bản ghi chi phí chỉ gắn được tối đa 1 hợp đồng. Muốn ghi nhận phần chi phí của từng hợp đồng thì tạo nhiều bản ghi riêng biệt. Không có công thức tự động phân bổ % một khoản chi phí chung xuống nhiều hợp đồng con; việc này vẫn thuộc Backlog.

###### 2.2.3.12.3. Quy tắc tự sinh Expected Component

Áp dụng khi tạo mới hoặc điều chỉnh một bản ghi chi phí đang `active`:

1. Nếu `cost_bearer = khach_chiu` và `scope = rieng` (đã có `contract_id` hợp lệ):
   - Xác định các kỳ dòng tiền của `contract_id` đó chưa bị khóa và khớp kỳ áp dụng:
     - `recording_mode = periodic_actual` hoặc `one_time`: chỉ kỳ có `period` trùng `expense_period` của bản ghi.
     - `recording_mode = recurring_fixed`: mọi kỳ chưa khóa từ `effective_date` trở đi.
   - Với mỗi kỳ khớp, tạo một `expected_component` mới: `component_type = other_fee`, `original_amount = amount` của bản ghi, nhãn gồm tên dòng chi phí kèm chú thích nguồn gốc `từ Luồng chi phí`, và lưu `source_care_expense_entry_id` trỏ về bản ghi chi phí (song song với `source_contract_fee_id` của khoản phí khai trên hợp đồng — hai nguồn không loại trừ nhau).
   - Ghi `generated_component_id`. Nếu không kỳ nào khớp/còn mở thì không sinh gì, UI hiển thị `Chưa sinh` và không chặn lưu.
2. Nếu `cost_bearer = khach_chiu` nhưng `scope = chung`: không tự sinh. UI cảnh báo tại chỗ, không chặn lưu.
3. Nếu `cost_bearer = chu_chiu`: không tự sinh dù `scope` là gì.
4. **Điều chỉnh bản ghi đã có `generated_component_id`**: nếu `amount` thay đổi, cập nhật `original_amount`/`final_amount` của đúng component đó ở các kỳ **chưa khóa và chưa có `payment_allocation` đang `active`**; kỳ đã khóa hoặc đã có Allocation active giữ nguyên. Nếu `scope`/`contract_id`/`cost_bearer` đổi khiến điều kiện bước 1 không còn thỏa, gỡ component khỏi các kỳ đủ điều kiện gỡ rồi tái sinh theo bộ giá trị mới nếu vẫn thỏa.
5. **Hủy bản ghi** (`record_status = voided`): gỡ component đã sinh khỏi các kỳ chưa khóa và chưa có Allocation active; kỳ đã khóa/đã có Allocation giữ nguyên lịch sử. Xóa `generated_component_id` sau khi gỡ.
6. Expected Component sinh ra đi theo đúng vòng đời chung: chỉ tính vào doanh thu/công nợ/KPI khi thuộc kỳ `total_confirmation_status = confirmed`, có Actual `record_status = recorded` và `payment_allocation status = active` trỏ đúng nó. Sửa số tiền sau khi đã có Allocation phải qua Adjustment.

**Trường hợp ngược chiều.** Khi bản ghi có `payment_group = tenant_direct_group` (`Khách chi`) **và** `cost_bearer = chu_chiu` (`Chủ chịu`), khách thuê đã ứng tiền cho nghĩa vụ của chủ nhà. Tổ hợp này không sinh Expected Component mà sinh nhắc việc `auto` loại `TENANT_PAID_OWNER_COST` theo mục 2.2.4.11.

###### 2.2.3.12.4. Bố cục màn hình

Bảng theo từng bản ghi (không phải cây gộp như tab `Chi phí`) cho `Kỳ chi phí đang xem`:

- Cột tối thiểu: `Mã bản ghi`, `Dòng chi phí` (Nhóm/Loại), `Số tiền`, `Phạm vi`, `Bên chịu`, `Khoản phải thu`, `Chứng từ/Thuế`, hành động `Sửa`/`Hủy`.
  - `Mã bản ghi` là cột đầu tiên, hiển thị `care_expense_entry_id` kèm `version` hiện tại, chỉ đọc.
  - `Phạm vi`: `Chung` hoặc `Riêng` kèm mã hợp đồng; bản ghi `Chung` thỏa điều kiện mục 2.2.3.12.5 hiển thị thêm badge `Chi phí chung chưa xử lý`.
  - `Khoản phải thu`: `Đã sinh`, `Chưa sinh`, hoặc `—` khi không áp dụng (`cost_bearer = chu_chiu`).
- Form thêm/sửa dùng lại field tại mục 2.2.3.6, bổ sung theo thứ tự: `Bên chịu chi phí` **trước**, rồi `Phạm vi`, rồi `Hợp đồng áp dụng` (chỉ hiện khi chọn `Riêng`).
- **Chọn `Khách chịu` phải dẫn thẳng tới việc chọn hợp đồng**: nếu `scope` đang là `chung` khi bấm `Khách chịu`, hệ thống tự chuyển sang `rieng` để ô `Hợp đồng áp dụng` hiện ngay; người dùng không phải bấm thêm bước chọn `Phạm vi`. Nếu `scope` đã là `rieng` thì giữ nguyên.
- **Khoảng thời gian tính phí** (`recording_mode = periodic_actual` hoặc `one_time`): `effective_date` tách thành 2 input `Từ ngày`/`Đến ngày`, ánh xạ `effective_date` và `effective_to`. Cả hai bắt buộc, `effective_to >= effective_date`. Khác quy tắc gốc tại mục 2.2.3.6, tab này **không** ràng buộc hai ngày phải nằm trong tháng dương lịch của `expense_period` — `expense_period` chỉ dùng để xác định kỳ tổng hợp hiển thị, phản ánh đúng chu kỳ chốt số hóa đơn thực tế (ví dụ điện/nước chốt kỳ 25 tháng trước — 24 tháng này). Với `recurring_fixed`, giữ 1 input `Ngày bắt đầu mức mới` như cũ.
- Không có `Lịch sử` riêng tại tab này; xem lịch sử đầy đủ theo dòng chi phí tại tab `Chi phí`.

###### 2.2.3.12.5. Badge `Chi phí chung chưa xử lý`

Badge cảnh báo tại cột `Phạm vi`, nhắc chuyên viên phụ trách CARE rằng bản ghi còn treo ở cấp tài sản và cần chia lại số tiền xuống từng hợp đồng hoặc tạo Adjustment tương ứng.

Chỉ hiện khi `scope = chung`, `record_status = active`, **và** bên chịu lệch với bên đã thực trả — tức đang tồn tại nghĩa vụ tiền giữa chủ và khách nhưng chưa gắn hợp đồng để xử lý:

| `cost_bearer` | `payment_group` | Hiện badge | Diễn giải |
|---|---|---|---|
| `khach_chiu` | `rental_group` / `leasing_group` | **Có** | Công ty/chủ đã trả, cần thu lại của khách nhưng chưa biết hợp đồng nào |
| `chu_chiu` | `tenant_direct_group` | **Có** | Khách đã tự trả thẳng cho nhà cung cấp, chủ nợ lại khách nhưng chưa biết hợp đồng nào |
| `chu_chiu` | `rental_group` / `leasing_group` | Không | Chi phí vận hành chủ tự chi — trạng thái bình thường |
| `khach_chiu` | `tenant_direct_group` | Không | Khách chịu và chính khách đã trả — không bên nào nợ bên nào |

Cố ý **không** badge mọi bản ghi `Chung`: phần lớn chi phí vận hành là `Chung` + `Chủ chịu` và không cần xử lý thêm; badge tất cả sẽ mất tác dụng nhắc việc.

Badge tự biến mất khi bản ghi không còn thỏa điều kiện, tức khi người dùng đã chuyển sang `scope = rieng` gắn đúng hợp đồng, tách thành nhiều bản ghi riêng, hoặc sửa lại `cost_bearer`/`payment_group` cho đúng thực tế. Badge là chỉ báo suy ra từ dữ liệu hiện tại, **không** phải field trạng thái lưu trên bản ghi và không có thao tác "đánh dấu đã xử lý" thủ công.

###### 2.2.3.12.6. Badge `Quá hạn thu · hợp đồng đã kết thúc`

Khi hợp đồng gắn với một bản ghi `Riêng` chuyển sang `Đã kết thúc`, khoản khách chịu của bản ghi đó có nguy cơ không thu được. Badge hiển thị tại cột `Phạm vi`, cạnh mã hợp đồng.

Điều kiện — đúng đồng thời: `record_status = active`, `scope = rieng` có `contract_id`, `cost_bearer = khach_chiu`, hợp đồng `Đã kết thúc`, **và chưa thu đủ**.

"Đã thu đủ" xác định bằng cách so Allocation với Expected của đúng component do bản ghi sinh ra (`generated_component_id`), cộng trên mọi kỳ thanh toán chứa component đó:

```text
expected_cua_ban_ghi  = SUM(expected của component đó ở từng kỳ)
allocated_cua_ban_ghi = SUM(payment_allocation status = active trỏ tới component đó ở từng kỳ)
đã thu đủ  ⇔  expected_cua_ban_ghi > 0  VÀ  allocated_cua_ban_ghi >= expected_cua_ban_ghi
```

- Đã thu đủ → **không cảnh báo gì**, kể cả khi hợp đồng đã kết thúc.
- Bản ghi chưa từng sinh được component nào cũng tính là chưa thu đủ.
- Chỉ tính Allocation `active`; Allocation đã đảo không tính là đã thu.
- Không áp dụng cho `cost_bearer = chu_chiu` (không có khoản phải thu từ khách).

Hợp đồng chuyển `Đã kết thúc` **sau khi** bản ghi đã lưu không làm bản ghi thành không hợp lệ và không chặn sửa các field khác; chỉ cảnh báo bằng badge này.

###### 2.2.3.12.7. Xuất Excel

Tab có hành động `Xuất Excel`, xuất đúng phạm vi lọc hiện tại (bản ghi đủ điều kiện của `Kỳ chi phí đang xem`, đúng thứ tự hiển thị).

- Hiển thị cho người có `care.view` và đúng data scope; không yêu cầu `care.update` và không thay đổi dữ liệu.
- Không có dữ liệu trong phạm vi lọc thì không tạo file rỗng; hiển thị `Không có dữ liệu để xuất Excel`.
- Mỗi dòng xuất tối thiểu: mã bản ghi, version, nhóm chi phí, dòng chi phí, cách ghi nhận, số tiền, loại phát sinh, phạm vi, hợp đồng áp dụng, bên chịu, trạng thái khoản phải thu, cờ `Chi phí chung chưa xử lý`, cờ `Quá hạn thu`, số chứng từ còn hiệu lực, trạng thái khấu trừ thuế.
- File chỉ chứa dữ liệu trong data scope của người xuất.

###### 2.2.3.12.8. Validation và error code cho field mới

Bổ sung vào bảng validation tại mục 2.2.3.6; các mã cũ giữ nguyên.

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Chưa chọn bên chịu chi phí | `EXPENSE_COST_BEARER_REQUIRED` | `Bắt buộc chọn Chủ chịu hoặc Khách chịu` | Dưới nhóm Bên chịu chi phí |
| Bên chịu ngoài enum hỗ trợ | `EXPENSE_COST_BEARER_INVALID` | `Bên chịu chi phí không hợp lệ. Vui lòng chọn Chủ chịu hoặc Khách chịu` | Dưới nhóm Bên chịu chi phí |
| Chưa chọn phạm vi | `EXPENSE_SCOPE_REQUIRED` | `Vui lòng chọn phạm vi chi phí` | Dưới nhóm Phạm vi |
| Phạm vi ngoài enum hỗ trợ | `EXPENSE_SCOPE_INVALID` | `Phạm vi chi phí không hợp lệ. Vui lòng chọn Chung hoặc Riêng` | Dưới nhóm Phạm vi |
| Phạm vi `Riêng` chưa chọn hợp đồng | `EXPENSE_CONTRACT_REQUIRED` | `Phạm vi Riêng bắt buộc chọn 1 hợp đồng áp dụng` | Dưới field Hợp đồng áp dụng |
| Hợp đồng không thuộc CARE hoặc không còn hiệu lực | `EXPENSE_CONTRACT_INVALID` | `Hợp đồng đã chọn không còn hiệu lực trên CARE này` | Dưới field Hợp đồng áp dụng |
| Phạm vi `Chung` nhưng vẫn gửi `contract_id` | `EXPENSE_CONTRACT_NOT_ALLOWED` | `Phạm vi Chung không được gắn hợp đồng` | Dưới field Hợp đồng áp dụng |

`EXPENSE_CONTRACT_INVALID` phải kiểm tra lại **tại thời điểm lưu**, không chỉ khi mở form, vì hợp đồng có thể đổi trạng thái trong lúc người dùng đang nhập.

###### 2.2.3.12.9. Ảnh hưởng tới tab `Chi phí` và tab `Khoản thu/phí`

**Tab `Chi phí` (mục 2.2.3.6).** Ba field nhập tại modal của tab này trở thành ba chiều phân loại của khối chỉ số:

| Nhóm | Các chỉ số |
|---|---|
| `Theo bên chịu` | `Chủ phải chịu`, `Khách phải chịu` |
| `Theo phạm vi` | `Chung · toàn tài sản`, `Riêng · gắn hợp đồng` |
| `Theo loại phát sinh` | `Chủ phải chi`, `Thu của khách`, `Khách chi` |
| `Thuế` | `Đánh dấu khấu trừ + có hóa đơn` |

Ba nhóm đầu chia đúng **cùng một tổng chi phí của kỳ theo ba chiều khác nhau**; tổng mỗi nhóm bằng nhau và bằng tổng chi phí kỳ, không được cộng dồn với nhau. Giao diện phải nêu rõ điều này. Chỉ số `Thuế` là lát cắt độc lập. Các chỉ số này không làm đổi `total_care_cost` hay `net_rental_revenue`.

Tại dòng tổng hợp nút lá, cột `Phân loại` hiển thị bên chịu (`Chủ chịu`/`Khách chịu`, hoặc `Nhiều bên chịu` khi lẫn) kèm dòng phụ nêu phạm vi (`Chung`, `Riêng`, hoặc `Chung và Riêng`) — thay cho `loại phát sinh` như đặc tả gốc tại mục 2.2.3.6.

**Tab `Khoản thu/phí` của Hub Hợp đồng.** Tab này phải cho thấy đầy đủ những gì khách thuê phải trả ngoài tiền thuê, gồm hai bảng tách biệt:

| Bảng | Nguồn dữ liệu | Thao tác |
|---|---|---|
| `Khoản thu/phí ngoài tiền thuê` | `contract_fee` khai trên hợp đồng | Thêm/Ngừng thu tại chỗ |
| `Khoản khách chịu từ Luồng chi phí` | Bản ghi `active` + `scope = rieng` + `cost_bearer = khach_chiu` + `contract_id` trùng hợp đồng | **Chỉ xem**; sửa phải về tab `Luồng chi phí` |

Cột tối thiểu bảng thứ hai: `Mã bản ghi` (kèm `version`), `Dòng chi phí` (kèm loại phát sinh), `Kỳ chi phí`, `Số tiền`, `Khoản phải thu`, `Đã thu` (đã thu đủ hoặc số còn lại, theo công thức mục 2.2.3.12.6).

Hai nguồn **không loại trừ nhau**: cả hai đều sinh Expected Component riêng và cùng cộng vào công nợ của kỳ; giao diện phải nói rõ để không hiểu nhầm là trùng khoản. Bộ đếm trên nhãn tab tính tổng cả hai bảng. Bảng thứ hai chỉ đọc kể cả với người có `care_contract.update`, tránh hai nơi cùng ghi một loại dữ liệu.

###### 2.2.3.12.10. Hiển thị nguồn gốc Expected Component tại tab `Dòng tiền`

Một kỳ dòng tiền có thể chứa Expected Component đến từ ba nguồn khác nhau. Tab con `Thành phần Expected` phải cho biết mỗi component đến từ đâu, để người dùng đối chiếu ngược về bản ghi gốc mà không phải suy đoán theo nhãn.

| Nguồn | Tiền tố `component_id` | Hiển thị |
|---|---|---|
| Điều khoản gốc của hợp đồng (tiền thuê, phí dịch vụ) | không có tiền tố | Không hiển thị dòng nguồn |
| Khoản phí khai trên hợp đồng (`contract_fee`) | `fee-` | `Nguồn: Khoản thu/phí hợp đồng · {mã contract_fee}` |
| Bản ghi tab `Luồng chi phí` | `expflow-` | `Nguồn: Luồng chi phí · {mã bản ghi chi phí}` |

- Dòng nguồn hiển thị ngay dưới nhãn component, cạnh dòng `Gốc {số tiền}`; không thay thế nhãn.
- Component từ `Luồng chi phí` dùng icon riêng (`⇄`, trùng icon của chính tab đó) để phân biệt nhanh với component gốc của hợp đồng và component từ khoản phí.
- Nhãn component vẫn giữ chú thích `(từ Luồng chi phí)` theo quy tắc sinh tại mục 2.2.3.12.3; dòng nguồn bổ sung thêm **mã bản ghi** — thứ mà nhãn không có.
- Đây là thông tin hiển thị suy từ `component_id`, không phải field mới và không ảnh hưởng cách tính Expected, Allocation hay công nợ.

#### 2.2.4. Màn Danh sách nhắc việc CARE

`Danh sách nhắc việc CARE`, còn gọi là `CARE Work Queue`, là màn hình riêng dùng để theo dõi và xử lý các nhắc việc do hệ thống CARE tự động sinh từ công nợ, vòng đời hợp đồng, tiền đặt cọc, Actual chưa phân bổ và các workflow đổi chủ/đổi khách/phụ lục, cộng thêm các nhắc việc do người dùng chủ động tạo thủ công theo mục `2.2.4.10`. Màn này không phải tab `Tác vụ` trong Hub CARE hoặc Hub Hợp đồng.

Mỗi dòng trong danh sách đại diện cho đúng một `queue task`, được engine chuẩn hóa và chống trùng đối với nhắc việc tự động, hoặc do người dùng tạo trực tiếp đối với nhắc việc thủ công. Một `queue task` có thể chưa liên kết hoặc đã liên kết với đúng một tác vụ trong Hub. Một tác vụ Hub được liên kết tối đa mười `queue task` tự động. `queue task` vẫn là record riêng, không đồng nhất với `task` của tab `Tác vụ` trong Hub CARE/Hub Hợp đồng (`Hub task`); hai loại record không thay thế nhau, xem phân biệt chi tiết tại mục `2.2.3.10`.

Mỗi nhắc việc lưu `source_generation_type` với hai giá trị:

| Giá trị | Ý nghĩa | Người tạo |
|---|---|---|
| `auto` | Do engine CARE tự động sinh từ công nợ, vòng đời hợp đồng, tiền đặt cọc, Actual chưa phân bổ, workflow đổi chủ/đổi khách/phụ lục | `system` |
| `manual` | Do người dùng chủ động tạo để theo dõi một việc cần xử lý ngoài các rule tự động, theo luồng tại mục `2.2.4.10` | Người dùng có quyền Sửa đúng ngữ cảnh |

Nhắc việc `auto` và `manual` lưu chung một bảng dữ liệu, dùng chung bộ trạng thái, chung cơ chế liên kết tác vụ Hub tại mục `2.2.4.5`; chỉ khác nguồn tạo và quyền chỉnh sửa trường theo mục `2.2.4.7.4`. `source_generation_type` là bất biến sau khi tạo; không có thao tác chuyển một nhắc việc `manual` thành `auto` hoặc ngược lại.

##### 2.2.4.1. Điều kiện truy cập và phạm vi dữ liệu

- Người dùng được mở màn khi có ít nhất một trong hai quyền `care.view` hoặc `care_contract.view` và có dữ liệu nằm trong data scope.
- `queue task` cấp CARE áp dụng data scope CARE; `queue task` cấp Hợp đồng áp dụng data scope Hợp đồng; `queue task` cấp bản ghi con như `expected_period`, `actual`, `deposit`, `ownership_change` hoặc `appendix` phải được kiểm tra theo record cha lẫn record nguồn.
- Người dùng chỉ nhìn thấy các dòng, bộ đếm, badge, giá trị filter suggestion và kết quả export thuộc scope của mình; màn không được làm lộ số lượng record ngoài scope.
- Người dùng không có quyền mở CARE, Hợp đồng hoặc bản ghi nguồn đích vẫn có thể thấy dòng nhắc việc nếu có quyền xem queue task đó, nhưng hyperlink tới bản ghi đích phải bị ẩn hoặc vô hiệu hóa.
- Hành động cập nhật trạng thái, ghi nhận next action hoặc đổi người phụ trách trên `queue task` dùng quyền Sửa của context nguồn tương ứng: `care.update` cho dòng phát sinh từ ngữ cảnh CARE và `care_contract.update` cho dòng phát sinh từ ngữ cảnh Hợp đồng.
- Hành động liên kết hoặc gỡ liên kết với tác vụ Hub yêu cầu đồng thời quyền xem `queue task` nguồn và quyền Sửa của tác vụ Hub đích theo Hub đang chứa tác vụ đó.
- Tạo nhắc việc thủ công và sửa các trường được phép của nhắc việc dùng cùng quyền Sửa của đúng ngữ cảnh nêu trên (`care.update`/`care_contract.update`). Không có permission key riêng cho `queue task`.

##### 2.2.4.2. Phần đầu màn hình và chỉ số nhanh

Phần đầu màn hình hiển thị:

- Breadcrumb `CARE / Nhắc việc`.
- Tiêu đề `Danh sách nhắc việc`.
- Ô tìm kiếm nhanh.
- Bộ lọc nhanh theo preset.
- Hành động `Tạo nhắc việc`, mở modal `Tạo nhắc việc` tại chỗ theo mục `2.2.4.10`, đặt cạnh hành động `Làm mới`/`Xuất dữ liệu`.
- Hành động `Làm mới`.
- Hành động `Xuất dữ liệu` nếu phase triển khai export; export chỉ bao gồm dòng trong scope và bộ lọc hiện hành.

Khối chỉ số nhanh đầu màn tối thiểu gồm:

1. `Đang mở`: đếm các dòng ở trạng thái `Mới`, `Đang thực hiện` hoặc `Chờ phản hồi`.
2. `Quá hạn`: đếm các dòng có `due_at` nhỏ hơn thời điểm hiện tại và chưa `Hoàn thành/Đã đóng/Đã hủy`.
3. `Đến hạn hôm nay`: đếm các dòng có `due_at` trong ngày hiện tại và chưa đóng.
4. `Chờ phản hồi`: đếm các dòng ở trạng thái `Chờ phản hồi`.
5. `Chưa liên kết tác vụ Hub`: đếm các `queue task` tự động chưa liên kết với tác vụ Hub nào.

Quy tắc:

- Mọi bộ đếm được tính sau khi áp dụng quyền và data scope.
- Nhấp vào một card chỉ số phải áp dụng bộ lọc tương ứng cho danh sách.
- Các bộ đếm phải cập nhật ngay sau khi trạng thái dòng thay đổi, khi liên kết/gỡ liên kết tác vụ Hub hoặc khi người dùng bấm `Làm mới`.

##### 2.2.4.3. Bộ lọc, tìm kiếm và sắp xếp

Preset filter tối thiểu:

- `Tất cả`.
- `Việc của tôi`.
- `Quá hạn`.
- `Đến hạn hôm nay`.
- `7 ngày tới`.
- `Chờ phản hồi`.
- `Chưa liên kết tác vụ Hub`.
- `Đã liên kết tác vụ Hub`.

Bộ lọc nâng cao tối thiểu:

| Bộ lọc | Nội dung và quy tắc |
|---|---|
| `Từ khóa` | Tìm theo `queue_task_code`, tiêu đề, mã CARE, mã Hợp đồng, `product_code`, tên khách hàng liên quan hoặc mã bản ghi nguồn. |
| `Nhóm nghiệp vụ` | `Thu tiền & Công nợ`, `Vòng đời Hợp đồng`, `Thay đổi cấu trúc`, `Tiền đặt cọc`. |
| `Loại nhắc việc` | Nhắc kỳ thu, nhắc nợ, allocation, gia hạn, bàn giao, đối chiếu cọc, khấu trừ cọc, kiểm tra đổi chủ, kiểm tra phụ lục hoặc loại khác do engine hỗ trợ. |
| `Trạng thái` | `Mới`, `Đang thực hiện`, `Chờ phản hồi`, `Hoàn thành`, `Đã đóng`, `Đã hủy`. |
| `Mức ưu tiên` | `Bình thường`, `Trung bình`, `Cao`, `Khẩn cấp`. |
| `Người phụ trách` | Chọn một hoặc nhiều người trong scope. |
| `CARE` | Chọn theo mã CARE hoặc tên tài sản liên quan. |
| `Hợp đồng` | Chọn theo mã hợp đồng. |
| `Bất động sản` | Chọn theo `product_code`. |
| `Khách hàng liên quan` | Chủ nhà, người thuê hoặc khách hàng workflow liên quan. |
| `Hạn xử lý` | Khoảng ngày/giờ theo `due_at`. |
| `Escalation` | Có/không có escalation hoặc lọc theo cấp escalation. |
| `Liên kết tác vụ Hub` | `Chưa liên kết`, `Đã liên kết`. |
| `Tác vụ Hub liên kết` | Chọn đích cụ thể khi người dùng có quyền xem tác vụ Hub. |
| `Nguồn sinh` | `Tự động`, `Thủ công`, tương ứng `source_generation_type = auto`/`manual`. |

Quy tắc:

- Giao diện phải giữ trạng thái filter, sort và phân trang khi người dùng mở chi tiết dòng rồi quay lại danh sách.
- Suggestion trong autocomplete chỉ trả kết quả trong scope.
- Mặc định danh sách sắp xếp theo `priority` giảm dần, `is_overdue` lên đầu, `due_at` tăng dần rồi `updated_at` giảm dần.
- Người dùng được đổi sắp xếp theo `due_at`, `priority`, `status`, `assignee`, `updated_at` và trạng thái liên kết Hub.

##### 2.2.4.4. Bảng danh sách nhắc việc

Danh sách tối thiểu có:

| Cột | Nội dung và hành vi |
|---|---|
| `Mã nhắc việc` | Mã định danh duy nhất của `queue task`; hỗ trợ copy nhanh. |
| `Tên nhắc việc` | Tiêu đề do engine hoặc người dùng nhập; nhấp mở modal `Chi tiết nhắc việc`. |
| `Nhóm nghiệp vụ` | Badge thể hiện nhóm nguồn như công nợ, hợp đồng, cấu trúc hoặc cọc. |
| `Nguồn kích hoạt` | Đối với `auto`: mô tả lý do engine sinh việc, ví dụ `7 ngày trước hạn`, `quá hạn 3 ngày`, `Actual recorded chưa phân bổ`, `đổi chủ draft`. Đối với `manual`: `Tạo thủ công bởi {tên người dùng}`. |
| `CARE` | Mã CARE; mở Hub CARE khi người dùng có quyền. |
| `Hợp đồng` | Mã Hợp đồng; mở Hub Hợp đồng khi người dùng có quyền. |
| `Bất động sản` | `product_code`; mở Hub Hàng hóa trong tab mới khi người dùng có quyền. |
| `Khách hàng liên quan` | Tên chủ nhà, người thuê hoặc khách hàng workflow chính; có hyperlink khi người dùng có quyền mở Hub Khách hàng. |
| `Bản ghi nguồn` | `expected_period`, `actual`, hồ sơ đổi chủ, phụ lục, khoản cọc hoặc record liên quan; có hyperlink khi có quyền. |
| `Người phụ trách` | Người hiện đang xử lý `queue task`. |
| `Ngày bắt đầu` | `start_at`. |
| `Hạn xử lý` | `due_at`; dòng quá hạn phải hiển thị badge `Quá hạn`. Nếu `due_at` của nhắc việc `auto` đã bị sửa thủ công theo mục `2.2.4.7.10`, hiển thị thêm badge `Hạn xử lý đã điều chỉnh thủ công`. |
| `Mức ưu tiên` | `Bình thường`, `Trung bình`, `Cao`, `Khẩn cấp`. |
| `Trạng thái` | `Mới`, `Đang thực hiện`, `Chờ phản hồi`, `Hoàn thành`, `Đã đóng`, `Đã hủy`. |
| `Next Action` | Bước xử lý kế tiếp nếu có; hỗ trợ rút gọn một dòng và tooltip xem đầy đủ. |
| `Liên kết tác vụ Hub` | Hiển thị trạng thái liên kết với tác vụ Hub theo mục 2.2.4.5. |
| `Cập nhật gần nhất` | `updated_at`. |
| `Thao tác` | `Xem chi tiết` mở modal `Chi tiết nhắc việc` ở chế độ xem; `Sửa` mở thẳng cùng modal ở chế độ sửa theo mục `2.2.4.7.10`, tách biệt với `Xem chi tiết` nhưng dùng chung một modal, không tạo modal riêng; `Bắt đầu xử lý`, `Liên kết tác vụ Hub`, `Gỡ liên kết`, `Mở nguồn` hoặc các hành động hợp lệ khác theo trạng thái và quyền. |

Hành vi danh sách:

- Nhấp `Tên nhắc việc` hoặc vùng không phải control của dòng mở modal `Chi tiết nhắc việc` ở chế độ xem.
- Hyperlink nguồn, checkbox chọn dòng và các action button không được đồng thời kích hoạt sự kiện mở chi tiết dòng.
- Dòng `Quá hạn` phải có màu nhấn hoặc badge rõ ràng; dòng có escalation phải hiển thị cấp escalation hiện hành.
- Các dòng `Đã đóng` và `Đã hủy` không được trộn vào nhóm `Đang mở` của default view; vẫn xuất hiện khi người dùng lọc tương ứng.
- Sau khi cập nhật trạng thái, đổi người phụ trách hoặc liên kết/gỡ liên kết Hub task, danh sách phải làm mới nhất quán dòng đang sửa, bộ đếm đầu màn và modal chi tiết nếu đang mở.

##### 2.2.4.5. Liên kết với tác vụ Hub

Mỗi `queue task` tự động có thể:

- Chưa liên kết với tác vụ Hub nào.
- Hoặc đã liên kết với đúng một tác vụ Hub.

Mỗi tác vụ Hub được liên kết tối đa mười `queue task` tự động.

Quy tắc cột `Liên kết tác vụ Hub`:

- Nếu chưa liên kết, hiển thị `Chưa liên kết`.
- Nếu đã liên kết, hiển thị tối thiểu mã tác vụ Hub và tên rút gọn; có thể hiển thị thêm trạng thái tác vụ Hub khi đủ không gian.
- Nếu người dùng có quyền xem tác vụ Hub đích, giá trị là hyperlink mở đúng tác vụ Hub.
- Nếu không có quyền xem tác vụ Hub đích, chỉ hiển thị dạng văn bản thường; không làm lộ dữ liệu ngoài scope.

Hành động `Liên kết tác vụ Hub`:

- Chỉ áp dụng cho `queue task` có `source_generation_type = auto`.
- Mở popup/drawer chọn tác vụ Hub với ô tìm kiếm và danh sách gợi ý các tác vụ Hub còn khả năng nhận thêm liên kết.
- Mỗi tác vụ Hub trong danh sách gợi ý phải hiển thị số lượng liên kết hiện có theo dạng `{n}/10`.
- Danh sách gợi ý chỉ hiển thị tác vụ Hub mà người dùng có quyền Sửa và vẫn cho phép cập nhật theo trạng thái.

Kiểm tra khi xác nhận liên kết:

1. Kiểm tra người dùng có quyền xem `queue task` nguồn và quyền Sửa tác vụ Hub đích.
2. Kiểm tra `queue task` nguồn vẫn tồn tại và vẫn là `auto task`.
3. Kiểm tra `queue task` chưa liên kết với tác vụ Hub khác hoặc nếu có thì người dùng phải đi qua luồng `Đổi tác vụ Hub liên kết`.
4. Kiểm tra tác vụ Hub đích chưa đạt giới hạn mười `queue task`.
5. Kiểm tra liên kết chưa tồn tại trùng.
6. Lưu liên kết, ghi audit và làm mới lại danh sách.

Quy tắc nghiệp vụ:

- Liên kết không được tự động đổi trạng thái `queue task`.
- Liên kết không được tự động đổi trạng thái tác vụ Hub.
- Gỡ liên kết không xóa `queue task`, không xóa tác vụ Hub và không làm mất lịch sử xử lý; chỉ xóa quan hệ liên kết hiện hành và ghi audit.
- `queue task` đã liên kết với tác vụ Hub vẫn tiếp tục tuân theo rule auto-close của chính nó; việc tác vụ Hub hoàn thành hoặc đóng cũng không tự động đóng `queue task` nếu không có rule riêng.

##### 2.2.4.6. Hành động hàng loạt

Màn danh sách hỗ trợ chọn nhiều dòng khi người dùng có quyền phù hợp. Các batch action tối thiểu:

- `Bắt đầu xử lý`.
- `Chuyển người phụ trách` nếu phase cho phép cập nhật assignee hàng loạt.
- `Liên kết với tác vụ Hub`.

Quy tắc:

- Batch action chỉ áp dụng cho các dòng mà người dùng có đủ quyền trên toàn bộ tập chọn; nếu có dòng không đủ quyền, hệ thống phải chặn toàn bộ hoặc tách rõ danh sách không hợp lệ trước khi cho xác nhận.
- Batch action `Liên kết với tác vụ Hub` chỉ áp dụng cho `auto task`.
- Khi liên kết hàng loạt, hệ thống phải tính giới hạn mười liên kết của tác vụ Hub đích theo số liên kết hiện có cộng với số dòng hợp lệ đang chọn; nếu vượt giới hạn, chặn thao tác và hiển thị thông báo rõ ràng.
- Batch action không được cho phép tạo liên kết trùng hoặc ghi đè âm thầm liên kết hiện có của `queue task`.
- `Chuyển người phụ trách` là thao tác phân công theo lô, áp dụng cho cả nhắc việc `auto` và `manual`; đây là ngoại lệ duy nhất cho phép đổi `assignee_id` của nhắc việc `auto`, không mâu thuẫn với giới hạn sửa trực tiếp tại mục `2.2.4.7.4`. Không bổ sung batch action sửa `due_at` hàng loạt trong phase này; sửa `due_at` của nhắc việc `auto` chỉ thực hiện từng dòng tại modal `Chi tiết nhắc việc` theo mục `2.2.4.7.10`.

##### 2.2.4.7. Modal Chi tiết nhắc việc

Từ danh sách, người dùng mở `Chi tiết nhắc việc` dưới dạng modal mà không làm mất bộ lọc/trạng thái màn phía sau. Với nhắc việc, chỉ dùng modal; không cung cấp lựa chọn hiển thị dạng drawer.

##### 2.2.4.7.1. Điều kiện mở màn và dữ liệu nạp ban đầu

- Mở từ nhấp vào `Tên nhắc việc`, hành động `Xem chi tiết` hoặc điều hướng sâu từ thông báo hệ thống — cả ba đều mở modal ở **chế độ xem** (mặc định) theo mục `2.2.4.7.10`.
- Hành động `Sửa` riêng tại cột `Thao tác` của danh sách mở thẳng cùng modal `Chi tiết nhắc việc` nhưng ở **chế độ sửa**, bỏ qua bước xem trước; không mở modal riêng cho việc sửa.
- Khi mở, frontend phải tải dữ liệu mới nhất của `queue task` theo `queue_task_id`; không sử dụng dữ liệu rút gọn ở dòng list làm nguồn duy nhất cho màn chi tiết.
- API chi tiết phải kiểm tra lại quyền xem, data scope, trạng thái record và khả năng truy cập các bản ghi liên quan.
- Nếu `queue task` không còn tồn tại hoặc người dùng mất quyền trong lúc màn đang mở, hiển thị lỗi tương ứng và cung cấp hành động quay lại danh sách.

##### 2.2.4.7.2. Bố cục tổng thể

Màn chi tiết dùng modal toàn chiều cao, gồm bốn khu vực chính:

1. `Header`.
2. `Thông tin tổng quan`.
3. `Chi tiết nguồn và xử lý`.
4. `Lịch sử & audit`.

Nguyên tắc giao diện:

- Header luôn cố định khi cuộn.
- Khu vực nội dung cuộn dọc độc lập, không làm mất bộ lọc/trạng thái màn danh sách phía sau.
- Màn hình rộng có thể chia hai cột `Nội dung chính` và `Thông tin phụ`; màn hình hẹp chuyển về một cột.
- Khi modal đóng, trạng thái sort, filter, phân trang và các dòng đang chọn ở màn danh sách phải được giữ nguyên.

##### 2.2.4.7.3. Header màn chi tiết

Header hiển thị tối thiểu:

- `Mã nhắc việc`.
- `Tên nhắc việc`.
- Badge `Trạng thái`.
- Badge `Mức ưu tiên`.
- Badge `Quá hạn` hoặc `Escalated` nếu có.
- Badge `Hạn xử lý đã điều chỉnh thủ công` nếu `due_at` của nhắc việc `auto` đã bị sửa theo mục `2.2.4.7.10`.
- Nút đóng ở góc phải.

Header action tối thiểu, chỉ áp dụng ở **chế độ xem** theo mục `2.2.4.7.10`:

- Các hành động chuyển trạng thái hợp lệ theo trạng thái hiện tại: `Bắt đầu xử lý`, `Chuyển chờ phản hồi`, `Hoàn thành`, `Đóng`, `Mở lại`, `Hủy` — chỉ hiển thị hành động khớp với trạng thái hiện tại của nhắc việc theo state machine tại mục `2.2.4.7.8`.
- `Sửa` — hành động chỉnh sửa trực tiếp duy nhất trên nhắc việc; hiển thị cho cả nhắc việc `auto` và `manual` khi người dùng có quyền Sửa đúng ngữ cảnh (`care.update`/`care_contract.update`); ẩn hoặc vô hiệu hóa nếu thiếu quyền hoặc ngoài data scope. Nhấp `Sửa`: modal không đóng, không mở popup mới; cùng modal chuyển sang chế độ sửa theo mục `2.2.4.7.10`.
- Menu `Khác` chứa `Liên kết tác vụ Hub`, `Đổi tác vụ Hub liên kết`, `Gỡ liên kết`, `Mở CARE`, `Mở Hợp đồng`, `Mở bản ghi nguồn` khi phù hợp.

Quy tắc:

- Chỉ hiển thị action hợp lệ theo trạng thái hiện tại và quyền của người dùng.
- Trong lúc đang gửi yêu cầu, khóa đúng action đang xử lý để chống submit lặp nhưng không khóa toàn bộ màn nếu không cần thiết.
- Nếu một action làm thay đổi trạng thái, header badge phải chỉ cập nhật sau khi backend xác nhận thành công.
- Đổi trạng thái (`status`) không thực hiện trong chế độ sửa; luôn dùng các hành động chuyển trạng thái riêng tại header ở chế độ xem, kể cả khi modal đang mở từ hành động `Sửa`.

##### 2.2.4.7.4. Khu vực Thông tin tổng quan

Khu vực này hiển thị các thông tin cốt lõi để người xử lý nắm bối cảnh nhanh:

| Trường | Nội dung |
|---|---|
| `Nhóm nghiệp vụ` | Thu tiền & Công nợ, Vòng đời Hợp đồng, Thay đổi cấu trúc, Tiền đặt cọc hoặc Khác (đối với `manual`) |
| `Loại nhắc việc` | Loại việc cụ thể do engine sinh (`auto`) hoặc do người dùng chọn khi tạo, luôn có lựa chọn `Khác` (`manual`) |
| `Nguồn kích hoạt` | Đối với `auto`: lý do sinh việc, ví dụ `7 ngày trước hạn`, `quá hạn 7 ngày`, `Actual recorded chưa phân bổ`. Đối với `manual`: `Tạo thủ công bởi {tên người dùng}` |
| `Mô tả hệ thống` / `Mô tả, lý do tạo` | Đối với `auto`: diễn giải đầy đủ tại sao engine tạo hoặc nâng cấp nhắc việc này. Đối với `manual`: mô tả/lý do tạo do người dùng nhập, đóng vai trò tương đương `Mô tả hệ thống` |
| `Người phụ trách` | Assignee hiện tại |
| `Người tạo` | `system` (`auto`) hoặc người dùng đã tạo (`manual`) |
| `Thời điểm tạo` | `created_at` |
| `Cập nhật gần nhất` | `updated_at` |
| `SLA xử lý` | SLA theo priority hoặc rule nguồn |
| `Ngày bắt đầu` | `start_at` |
| `Hạn xử lý` | `due_at`; hiển thị badge `Hạn xử lý đã điều chỉnh thủ công` nếu nhắc việc `auto` đã bị sửa `due_at` theo mục `2.2.4.7.10` |
| `Next Action` | Hành động tiếp theo đã hẹn |
| `Ngày hẹn tiếp theo` | `next_action_at` nếu có |

Quy tắc chỉnh sửa trường, phân biệt theo `source_generation_type`:

- Nhắc việc `manual`: người có quyền Sửa đúng ngữ cảnh (`care.update`/`care_contract.update`) được sửa toàn bộ trường tạo tại mục `2.2.4.10.3`, trừ `queue_task_id`, `source_generation_type`, `created_by`, `created_at`, thông qua chế độ sửa tại mục `2.2.4.7.10`.
- Nhắc việc `auto`: chỉ hai trường `Hạn xử lý` (`due_at`) và `Trạng thái` được sửa trực tiếp, theo mục `2.2.4.7.10`. Toàn bộ trường còn lại — `title`, `business_group`, `task_type`, `Mô tả hệ thống`, `care_record_id`, `contract_id`, `source_type`, `source_id`, `assignee_id`, `priority`, `start_at`, `next_action`, `next_action_at`, `watcher_ids` — hiển thị chỉ đọc kèm ghi chú `Do hệ thống tự sinh`, không ẩn hoàn toàn để người dùng vẫn nắm đủ ngữ cảnh khi xử lý. Ngoại lệ duy nhất: `assignee_id` có thể đổi qua batch action `Chuyển người phụ trách` tại mục `2.2.4.6`, không qua form sửa trực tiếp của từng dòng.
- `Mô tả hệ thống`/`Mô tả, lý do tạo` của nhắc việc `auto` là dữ liệu chỉ đọc, phản ánh logic sinh việc và không bị thay thế bởi ghi chú thao tác của người dùng.
- Nếu `due_at` đã qua mà trạng thái chưa đóng, phải hiển thị số ngày/giờ quá hạn tương đối bên cạnh hạn xử lý.

##### 2.2.4.7.5. Khu vực Liên quan nghiệp vụ và bản ghi nguồn

Khu vực `Liên quan nghiệp vụ` hiển thị:

- CARE: mã CARE, trạng thái CARE.
- Hợp đồng: mã hợp đồng, trạng thái hợp đồng nếu có.
- Bất động sản: `product_code`, tên tài sản.
- Khách hàng liên quan: chủ nhà, người thuê hoặc bên workflow chính.
- Bản ghi nguồn: `expected_period`, `actual`, hồ sơ đổi chủ, khoản cọc, phụ lục hoặc record phát sinh nguồn.

Quy tắc:

- Mọi record liên quan có hyperlink khi người dùng có quyền mở bản ghi đích.
- Nếu không có quyền mở, hiển thị văn bản thường; không hiển thị lỗi kỹ thuật hoặc gợi ý về dữ liệu ngoài scope.
- Nếu record nguồn không còn tồn tại nhưng `queue task` vẫn còn để phục vụ audit/lịch sử, màn chi tiết phải hiển thị trạng thái `Bản ghi nguồn không còn truy cập được`.

##### 2.2.4.7.6. Khu vực Liên kết tác vụ Hub

Khu vực `Liên kết tác vụ Hub` là block riêng, luôn hiển thị trên màn chi tiết.

Nội dung tối thiểu:

- Trạng thái liên kết: `Chưa liên kết` hoặc `Đã liên kết`.
- Mã và tên tác vụ Hub đích nếu đã liên kết.
- Trạng thái tác vụ Hub.
- Người phụ trách tác vụ Hub nếu người dùng có quyền xem.
- Số lượng `queue task` đang liên kết trên tác vụ Hub theo dạng `{n}/10`.

Hành động:

- `Liên kết tác vụ Hub` khi `queue task` chưa liên kết.
- `Đổi tác vụ Hub liên kết` khi đã liên kết và người dùng có quyền phù hợp.
- `Gỡ liên kết` khi đã liên kết và người dùng có quyền phù hợp.
- `Mở tác vụ Hub` khi người dùng có quyền xem tác vụ Hub đích.

Quy tắc:

- Chỉ `queue task` có `source_generation_type = auto` mới hiển thị hành động liên kết.
- Nếu `queue task` không phải task tự động, block vẫn hiển thị nhưng trạng thái phải nêu rõ `Không áp dụng liên kết tác vụ Hub cho nhắc việc không tự động`.
- Đổi liên kết phải đi qua cùng các kiểm tra như tạo liên kết mới, bao gồm quyền, scope, giới hạn 10 và optimistic locking.
- Gỡ liên kết phải yêu cầu xác nhận, không xóa bất kỳ record nguồn nào và phải lưu audit đầy đủ.

##### 2.2.4.7.7. Khu vực Lịch sử xử lý, escalation và audit

Khu vực này hiển thị timeline theo thứ tự thời gian giảm dần, tối thiểu gồm:

- Sự kiện tạo nhắc việc tự động.
- Các lần escalation.
- Các lần đổi trạng thái.
- Các lần đổi người phụ trách.
- Các lần cập nhật `Next Action` hoặc `next_action_at`.
- Các lần liên kết, đổi liên kết hoặc gỡ liên kết tác vụ Hub.
- Các lần auto-close hoặc auto-cancel do hệ thống.

Mỗi item timeline hiển thị:

- Thời điểm.
- Actor: `system` hoặc người dùng.
- Loại sự kiện.
- Giá trị trước/sau nếu có.
- Ghi chú hoặc lý do thao tác.

Quy tắc:

- Timeline phải cho phép phân biệt rõ sự kiện hệ thống và sự kiện do người dùng thao tác.
- `Auto-close`, `auto-cancel`, escalation và relink phải hiển thị rõ rule hoặc trigger nguồn nếu có.
- Nếu số lượng sự kiện lớn, hỗ trợ `Tải thêm` hoặc phân trang trong timeline.
- Lỗi tải timeline không được làm mất dữ liệu tổng quan của màn chi tiết; chỉ hiển thị empty/error state cục bộ cho block lịch sử.

##### 2.2.4.7.8. Hành động cập nhật trên màn chi tiết

Các action cập nhật tối thiểu:

- `Bắt đầu xử lý`: chuyển `Mới -> Đang thực hiện`.
- `Chuyển chờ phản hồi`: chuyển `Đang thực hiện -> Chờ phản hồi`.
- `Hoàn thành`: chuyển `Đang thực hiện/Chờ phản hồi -> Hoàn thành`.
- `Đóng`: chuyển `Hoàn thành -> Đã đóng`.
- `Mở lại`: chuyển `Hoàn thành/Đã đóng -> Đang thực hiện`.
- `Hủy`: chuyển `Mới/Đang thực hiện/Chờ phản hồi -> Đã hủy`.

Quy tắc:

- `Hoàn thành` bắt buộc nhập kết quả xử lý; phần đính kèm bằng chứng áp dụng nếu loại nhắc việc được cấu hình yêu cầu.
- `Đóng` chỉ áp dụng khi nhắc việc đã `Hoàn thành`, trừ trường hợp auto-close do hệ thống.
- `Mở lại` bắt buộc nhập lý do.
- `Hủy` bắt buộc nhập lý do và không được xóa dữ liệu lịch sử.
- Nếu thao tác bị chặn bởi thay đổi đồng thời, giữ màn chi tiết mở và yêu cầu người dùng tải lại dữ liệu.

##### 2.2.4.7.9. Đồng bộ với màn danh sách

- Sau khi thao tác thành công ở màn chi tiết, dòng tương ứng trong danh sách phải cập nhật ngay các field thay đổi như trạng thái, priority, due date, assignee, next action và liên kết tác vụ Hub.
- Nếu người dùng đang chọn nhiều dòng ở danh sách, việc cập nhật một dòng trong chi tiết không được làm mất trạng thái chọn của các dòng khác.
- Khi `queue task` bị auto-close hoặc bị cập nhật từ một phiên khác trong lúc màn chi tiết đang mở, frontend được phép hiển thị banner `Dữ liệu đã thay đổi` và yêu cầu tải lại; không ghi đè âm thầm form hoặc action state đang hiển thị.

##### 2.2.4.7.10. Chế độ xem và chế độ sửa

Modal `Chi tiết nhắc việc` có hai chế độ, chuyển đổi trong cùng một modal — không mở modal/popup thứ hai, theo cùng nguyên tắc đã áp dụng cho modal `Chi tiết tác vụ` tại mục `2.2.3.10.2`.

**Chế độ xem (mặc định)**

Toàn bộ trường hiển thị chỉ đọc theo mục `2.2.4.7.4`. Hành động tối thiểu:

- `Đóng`.
- Các hành động chuyển trạng thái hợp lệ theo trạng thái hiện tại (`Bắt đầu xử lý`, `Chuyển chờ phản hồi`, `Hoàn thành`, `Đóng`, `Mở lại`, `Hủy`) tại header theo mục `2.2.4.7.3` và `2.2.4.7.8` — chỉ hiển thị hành động khớp với trạng thái hiện tại của nhắc việc.
- `Liên kết tác vụ Hub` / `Đổi tác vụ Hub liên kết` / `Gỡ liên kết` theo mục `2.2.4.7.6`.
- `Mở CARE`, `Mở Hợp đồng`, `Mở bản ghi nguồn`.
- `Sửa` — hành động chỉnh sửa trực tiếp duy nhất; hiển thị cho cả nhắc việc `auto` và `manual` khi người dùng có quyền Sửa đúng ngữ cảnh (`care.update`/`care_contract.update`); ẩn hoặc vô hiệu hóa nếu thiếu quyền hoặc ngoài data scope.

Nhấp `Sửa`: modal không đóng, không mở popup mới; cùng modal chuyển sang chế độ sửa với dữ liệu hiện tại của đúng nhắc việc.

**Chế độ sửa**

- Trường được phép sửa theo đúng giới hạn tại mục `2.2.4.7.4`: nhắc việc `manual` sửa toàn bộ trường tạo tại mục `2.2.4.10.3` trừ `queue_task_id`, `source_generation_type`, `created_by`, `created_at`; nhắc việc `auto` chỉ sửa `Hạn xử lý` và bắt buộc nhập `due_date_change_reason`. Các trường còn lại tiếp tục hiển thị chỉ đọc trong chính chế độ sửa.
- Sửa `due_at` của nhắc việc `auto`: giá trị mới phải là ngày/giờ hợp lệ, không bắt buộc phải muộn hơn giá trị cũ; yêu cầu quyền Sửa đúng ngữ cảnh và CARE/Hợp đồng thuộc data scope. Sau khi lưu, hệ thống lưu `due_at_overridden = true`, `due_at_overridden_by`, `due_at_overridden_at`; hiển thị badge `Hạn xử lý đã điều chỉnh thủ công` cạnh `due_at` tại cả màn danh sách và Chi tiết nhắc việc. Engine không được tự động ghi đè lại `due_at` đã điều chỉnh khi tính lại nhắc việc theo chu kỳ thông thường; engine chỉ thay thế `due_at` khi chính bản ghi nguồn phát sinh nhắc việc thay đổi đến mức nhắc việc cũ bị đóng/hủy tự động và một nhắc việc mới được sinh ra thay thế. Ghi audit đầy đủ: giá trị trước/sau, lý do, người thực hiện, thời điểm.
- Hành động: `Hủy` (thoát về chế độ xem, không lưu thay đổi, khôi phục lại giá trị đang hiển thị trước khi vào chế độ sửa) và `Lưu` (lưu toàn bộ thay đổi hợp lệ của chế độ sửa hiện tại; nhãn nút dùng chung `Lưu` cho cả hai loại nhắc việc, không đặt tên riêng theo từng trường).
- Sau khi `Lưu` thành công: modal quay lại chế độ xem với dữ liệu mới nhất; danh sách phía sau và các badge/bộ đếm liên quan được đồng bộ lại theo mục `2.2.4.7.9`.
- Đổi trạng thái (`status`) không thực hiện trong chế độ sửa; tiếp tục dùng các hành động chuyển trạng thái riêng tại chế độ xem.
- Lỗi validate giữ modal ở chế độ sửa, giữ nguyên dữ liệu người dùng đã nhập, hiển thị lỗi tại đúng field.

##### 2.2.4.8. Trạng thái rỗng, làm mới và đồng bộ dữ liệu

Trạng thái rỗng:

- Không có dữ liệu trong scope: `Hiện chưa có nhắc việc nào trong phạm vi dữ liệu của bạn`.
- Không có kết quả theo filter: `Không tìm thấy nhắc việc phù hợp với bộ lọc hiện tại`.
- Filter `Chưa liên kết tác vụ Hub` không có kết quả: `Tất cả nhắc việc trong phạm vi hiện tại đã được liên kết với tác vụ Hub`.

Hành động tại empty state:

- `Xóa bộ lọc`.
- `Chỉ xem việc của tôi` nếu phù hợp với ngữ cảnh.

Làm mới dữ liệu:

- Nút `Làm mới` tải lại danh sách, bộ đếm và dữ liệu gợi ý filter theo scope hiện tại.
- Khi có thay đổi realtime từ hệ thống như escalation, auto-close hoặc thay đổi liên kết từ màn khác, frontend được phép hiển thị banner `Có dữ liệu mới` và cho người dùng chủ động tải lại; không ghi đè âm thầm các chỉnh sửa đang nhập dở trong modal.

##### 2.2.4.9. Validation message

Liên kết với tác vụ Hub:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Tác vụ Hub đã đạt tối đa 10 liên kết | `QUEUE_TASK_LINK_LIMIT_EXCEEDED` | `Tác vụ Hub đã đạt giới hạn tối đa 10 nhắc việc liên kết` | Modal hoặc toast |
| Nhắc việc đã liên kết với tác vụ Hub khác | `QUEUE_TASK_ALREADY_LINKED` | `Nhắc việc này đã được liên kết với một tác vụ Hub khác` | Modal hoặc toast |
| Liên kết đã tồn tại | `QUEUE_TASK_LINK_DUPLICATE` | `Nhắc việc này đã được liên kết với tác vụ Hub đã chọn` | Modal hoặc toast |
| Nhắc việc không phải task tự động | `QUEUE_TASK_LINK_MANUAL_NOT_ALLOWED` | `Chỉ nhắc việc được sinh tự động mới có thể liên kết với tác vụ Hub` | Modal hoặc toast |
| Không có quyền liên kết | `QUEUE_TASK_HUB_FORBIDDEN` | `Bạn không có quyền liên kết nhắc việc với tác vụ Hub này` | Modal hoặc toast |

Quyền, nguồn và trạng thái:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Không còn quyền thao tác trên nhắc việc | `QUEUE_TASK_OUT_OF_SCOPE` | `Bạn không có quyền thao tác trên nhắc việc này` | Modal hoặc toast |
| Bản ghi nguồn không còn truy cập được | `QUEUE_TASK_SOURCE_UNAVAILABLE` | `Bản ghi nguồn không còn tồn tại hoặc bạn không còn quyền truy cập` | Banner hoặc modal |
| Chuyển trạng thái không hợp lệ | `QUEUE_TASK_STATUS_TRANSITION_INVALID` | `Không thể chuyển nhắc việc từ trạng thái {current_status} sang {target_status}` | Modal hoặc toast |
| Đóng khi chưa hoàn thành | `QUEUE_TASK_NOT_COMPLETED` | `Chỉ có thể đóng nhắc việc đã hoàn thành` | Modal hoặc toast |
| Thiếu lý do mở lại | `QUEUE_TASK_REOPEN_REASON_REQUIRED` | `Vui lòng nhập lý do mở lại nhắc việc` | Dưới field Lý do |
| Thiếu lý do hủy | `QUEUE_TASK_CANCEL_REASON_REQUIRED` | `Vui lòng nhập lý do hủy nhắc việc` | Dưới field Lý do |

Đồng thời và lưu dữ liệu:

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Nhắc việc đã được người khác cập nhật | `QUEUE_TASK_VERSION_CONFLICT` | `Nhắc việc đã được người khác cập nhật. Vui lòng tải lại dữ liệu` | Banner hoặc modal |
| Trạng thái nhắc việc đã thay đổi | `QUEUE_TASK_STATUS_CHANGED` | `Trạng thái nhắc việc đã thay đổi. Vui lòng tải lại dữ liệu` | Modal |
| Nhắc việc không còn tồn tại | `QUEUE_TASK_NOT_FOUND` | `Nhắc việc không tồn tại hoặc đã bị xóa` | Modal, sau đó làm mới danh sách |
| Lưu thất bại | `QUEUE_TASK_SAVE_FAILED` | `Không thể lưu nhắc việc. Vui lòng kiểm tra dữ liệu và thử lại` | Toast |

Tạo nhắc việc thủ công (mục `2.2.4.10`):

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Chưa nhập tên nhắc việc | `QUEUE_TASK_TITLE_REQUIRED` | `Vui lòng nhập tên nhắc việc` | Dưới field Tên nhắc việc |
| Tên vượt quá 100 ký tự | `QUEUE_TASK_TITLE_MAX_LENGTH` | `Tên nhắc việc không được vượt quá 100 ký tự` | Dưới field Tên nhắc việc |
| Chưa chọn nhóm nghiệp vụ | `QUEUE_TASK_GROUP_REQUIRED` | `Vui lòng chọn nhóm nghiệp vụ` | Dưới field Nhóm nghiệp vụ |
| Chưa chọn loại nhắc việc | `QUEUE_TASK_TYPE_REQUIRED` | `Vui lòng chọn loại nhắc việc` | Dưới field Loại nhắc việc |
| Chưa nhập mô tả/lý do tạo | `QUEUE_TASK_DESCRIPTION_REQUIRED` | `Vui lòng nhập mô tả hoặc lý do tạo nhắc việc` | Dưới field Mô tả |
| Chưa chọn CARE | `QUEUE_TASK_CARE_REQUIRED` | `Vui lòng chọn CARE liên quan` | Dưới field CARE |
| Hợp đồng không thuộc CARE đã chọn | `QUEUE_TASK_CONTRACT_MISMATCH` | `Hợp đồng đã chọn không thuộc CARE hiện tại` | Dưới field Hợp đồng |
| Chưa chọn người phụ trách | `QUEUE_TASK_ASSIGNEE_REQUIRED` | `Vui lòng chọn người phụ trách` | Dưới field Người phụ trách |
| Người phụ trách ngoài data scope | `QUEUE_TASK_ASSIGNEE_OUT_OF_SCOPE` | `Người phụ trách không có quyền truy cập CARE/Hợp đồng này` | Dưới field Người phụ trách |
| Ngày bắt đầu sau hạn xử lý | `QUEUE_TASK_DATE_RANGE_INVALID` | `Ngày bắt đầu không được sau hạn xử lý` | Dưới nhóm ngày |
| Ngày hẹn tiếp theo sau hạn xử lý | `QUEUE_TASK_NEXT_ACTION_AFTER_DUE` | `Ngày hẹn tiếp theo phải trước hoặc bằng hạn xử lý` | Dưới field Ngày hẹn tiếp theo |
| Lưu thất bại khi tạo | `QUEUE_TASK_CREATE_FAILED` | `Không thể tạo nhắc việc. Vui lòng kiểm tra dữ liệu và thử lại` | Toast |

Sửa trực tiếp nhắc việc `auto` (mục `2.2.4.7.10`):

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Sửa trường không được phép trên nhắc việc auto | `QUEUE_TASK_FIELD_READONLY_AUTO` | `Trường này do hệ thống tự sinh và không thể chỉnh sửa trực tiếp trên nhắc việc tự động` | Tại field tương ứng |
| Chưa nhập lý do đổi hạn xử lý | `QUEUE_TASK_DUE_DATE_REASON_REQUIRED` | `Vui lòng nhập lý do điều chỉnh hạn xử lý` | Dưới field Lý do |
| Giá trị hạn xử lý không hợp lệ | `QUEUE_TASK_DUE_DATE_INVALID` | `Hạn xử lý không hợp lệ. Vui lòng chọn lại` | Dưới field Hạn xử lý |

Quy ước hiển thị validation:

- Lỗi phải gắn đúng với modal hoặc batch action đang thao tác; không chỉ hiển thị một toast chung khi có đủ vị trí cụ thể hơn.
- Lỗi xung đột phiên bản hoặc thay đổi trạng thái phải giữ modal mở và không cập nhật UI sang trạng thái chưa được backend xác nhận.
- Frontend phải hiển thị đúng message theo `error_code`; backend kiểm tra cuối cùng đối với quyền, data scope, trạng thái, giới hạn mười liên kết, tính tự động của task, idempotency key và `version`.

##### 2.2.4.10. Tạo nhắc việc thủ công

###### 2.2.4.10.1. Điểm mở luồng

- Nút `Tạo nhắc việc` tại phần đầu màn `Danh sách nhắc việc CARE`, cạnh hành động `Làm mới`/`Xuất dữ liệu` theo mục `2.2.4.2`.
- Hành động `Tạo nhắc việc` tại Hub CARE, tự gắn sẵn `care_record_id` hiện tại.
- Hành động `Tạo nhắc việc` tại Hub Hợp đồng, tự gắn sẵn `care_record_id` và `contract_id` hiện tại.
- Hành động tạo nhanh tại dòng công nợ, cảnh báo, kỳ thanh toán, tài liệu hoặc bản ghi liên quan khác, theo cùng pattern mở-tại-chỗ với modal `Tạo tác vụ` của Tab Tác vụ tại mục `2.2.3.10.1`; tự gắn `source_type`, `source_id` của bản ghi nguồn.
- Modal `Tạo nhắc việc` mở tại chỗ, không rời màn hiện tại và không tạo màn/route riêng. Dữ liệu ngữ cảnh (CARE, hợp đồng, bản ghi nguồn) do điểm mở quyết định và hiển thị dạng chỉ đọc.

###### 2.2.4.10.2. Điều kiện mở

- Người dùng phải có quyền Sửa của đúng ngữ cảnh: `care.update` khi tạo gắn với CARE, `care_contract.update` khi tạo gắn với Hợp đồng.
- CARE, Hợp đồng và bản ghi nguồn liên quan phải thuộc data scope của người dùng.
- Nếu mở từ màn `Danh sách nhắc việc CARE` mà chưa có ngữ cảnh sẵn, người dùng bắt buộc chọn CARE trước; các trường phụ thuộc (Hợp đồng, bản ghi nguồn) chỉ hiển thị lựa chọn thuộc đúng CARE đã chọn.

###### 2.2.4.10.3. Trường dữ liệu

| Trường | Bắt buộc | Quy tắc |
|---|---:|---|
| `title` - Tên nhắc việc | Có | Tối đa 100 ký tự, có bộ đếm |
| `business_group` - Nhóm nghiệp vụ | Có | `Thu tiền & Công nợ`, `Vòng đời Hợp đồng`, `Thay đổi cấu trúc`, `Tiền đặt cọc` hoặc `Khác` |
| `task_type` - Loại nhắc việc | Có | Danh mục phụ thuộc `business_group` đã chọn; luôn có lựa chọn `Khác` |
| `description` - Mô tả/lý do tạo | Có | Tối đa 1.000 ký tự; đóng vai trò tương đương `Mô tả hệ thống` của nhắc việc `auto` |
| `care_record_id` | Có | Tự gắn theo điểm mở hoặc người dùng chọn tại màn danh sách |
| `contract_id` | Không | Chỉ hiển thị hợp đồng thuộc đúng `care_record_id` đã chọn |
| `source_type` / `source_id` | Không | Tự gắn khi mở từ dòng công nợ, cảnh báo, kỳ thanh toán hoặc bản ghi liên quan cụ thể; để trống nếu tạo từ màn danh sách hoặc Hub mà không gắn bản ghi nguồn |
| `assignee_id` - Người phụ trách | Có | Người đang hoạt động, đúng data scope của CARE/Hợp đồng liên quan |
| `priority` - Mức ưu tiên | Có | `Bình thường`, `Trung bình`, `Cao`, `Khẩn cấp`; mặc định `Bình thường` |
| `start_at` - Ngày bắt đầu | Có | Không sau `due_at` |
| `due_at` - Hạn xử lý | Có | Bằng hoặc sau `start_at` |
| `next_action` - Hành động tiếp theo | Không | Tối đa 500 ký tự |
| `next_action_at` - Ngày hẹn tiếp theo | Không | Trước hoặc bằng `due_at` |
| `watcher_ids` - Người theo dõi | Không | Chọn nhiều người có quyền xem đúng data scope |

Hệ thống tự gán, không cho người dùng nhập hoặc chọn: `queue_task_id`, `queue_task_code`, `source_generation_type = manual`, `status = Mới`, `created_by`, `created_at`, `version`.

###### 2.2.4.10.4. Kiểm tra và lưu

Khi người dùng xác nhận `Tạo nhắc việc`:

1. Kiểm tra lại quyền Sửa đúng ngữ cảnh, data scope và sự tồn tại của CARE/Hợp đồng/bản ghi nguồn đã chọn.
2. Validate toàn bộ trường bắt buộc theo bảng mục `2.2.4.10.3`.
3. Tạo bản ghi `queue task` với `status = Mới`, `source_generation_type = manual`.
4. Ghi audit gồm điểm mở (màn danh sách, Hub CARE, Hub Hợp đồng hoặc bản ghi nguồn cụ thể), toàn bộ giá trị đã nhập, người thực hiện và thời điểm.
5. Đóng modal, làm mới danh sách, các chỉ số nhanh và badge liên quan tại mục `2.2.4.2`.

Nút `Tạo nhắc việc` khóa trong lúc xử lý để chống gửi lặp; API hỗ trợ idempotency key theo cùng nguyên tắc đã áp dụng cho modal `Tạo tác vụ` tại mục `2.2.3.10.1`.

Nếu lưu thất bại, giữ nguyên dữ liệu người dùng đã nhập, hiển thị lỗi tại đúng field hoặc toast, không đóng modal.

###### 2.2.4.10.5. Khác biệt với modal `Tạo tác vụ` (Hub task)

- `Tạo tác vụ` của Tab Tác vụ tại mục `2.2.3.10.1` tạo một `Hub task` trong Hub CARE/Hub Hợp đồng, không đi qua queue engine và không có `source_generation_type`.
- `Tạo nhắc việc` theo mục này tạo một `queue task` mới, xuất hiện tại màn `Danh sách nhắc việc CARE`, có đầy đủ vòng đời và có thể được liên kết với một `Hub task` theo cơ chế tại mục `2.2.4.5`/`2.2.4.7.6`, giống hệt cách nhắc việc `auto` được liên kết.
- Hai luồng tạo không thay thế nhau; người dùng chọn đúng loại bản ghi cần tạo theo mục đích sử dụng.

###### 2.2.4.10.6. Sửa nhắc việc thủ công (`manual`)

- Người có quyền Sửa đúng ngữ cảnh (`care.update`/`care_contract.update`) được sửa toàn bộ trường tại mục `2.2.4.10.3`, trừ `queue_task_id`, `source_generation_type`, `created_by`, `created_at`.
- Vào chế độ sửa qua nút `Sửa` trong modal `Chi tiết nhắc việc` ở chế độ xem, hoặc trực tiếp qua hành động `Sửa` riêng tại cột Thao tác của danh sách — cả hai đều mở cùng modal `Chi tiết nhắc việc`, chỉ khác chế độ ban đầu; không mở modal, màn hoặc route Sửa nhắc việc riêng. Áp dụng cùng cơ chế `version`/optimistic locking tại mục `2.2.4.7.9`.
- Nút lưu trong chế độ sửa có nhãn `Lưu`, dùng chung cho toàn bộ thay đổi của form (không tách riêng nút lưu theo từng trường).
- Đổi trạng thái vẫn phải theo đúng state machine tại mục `2.2.4.7.8` và thực hiện ở chế độ xem, không nằm trong chế độ sửa; không được đổi tuỳ ý ngoài các bước hợp lệ.
- Không có giới hạn nào khác ngoài các quy tắc đã có trong tài liệu này.

##### 2.2.4.11. Nhắc việc tự động từ Luồng chi phí: khách trả hộ chi phí chủ chịu

Bổ sung `Luồng chi phí` (mục 2.2.3.12) vào danh sách nguồn sinh nhắc việc `auto`.

**Bối cảnh.** Bản ghi chi phí có `payment_group = tenant_direct_group` (`Khách chi`) nghĩa là khách thuê đã tự thanh toán trực tiếp cho nhà cung cấp, tiền không đi qua CARE/công ty. Nếu chính khoản đó lại có `cost_bearer = chu_chiu` (`Chủ chịu`) thì khách đã ứng tiền cho nghĩa vụ thuộc về chủ nhà, phát sinh nghĩa vụ **ngược chiều**: chủ phải đối trừ hoặc hoàn trả cho khách.

Hệ thống **không** tự sinh Expected Component cho tổ hợp này (Expected chỉ dùng để thu của khách) và phase hiện tại chưa có công nợ phải trả, nên engine sinh nhắc việc `auto` để người phụ trách xử lý thủ công.

**Điều kiện sinh** — đúng đồng thời tại thời điểm lưu bản ghi chi phí:

| Điều kiện | Giá trị |
|---|---|
| `payment_group` | `tenant_direct_group` (Khách chi) |
| `cost_bearer` | `chu_chiu` (Chủ chịu) |
| `record_status` | `active` |

Áp dụng cho **cả** `scope = rieng` và `scope = chung`. Mọi tổ hợp khác không sinh; đặc biệt `tenant_direct_group` + `khach_chiu` không sinh vì khách trả đúng phần khách chịu.

**Thuộc tính nhắc việc:**

| Trường | Giá trị |
|---|---|
| `source_generation_type` | `auto` |
| `business_group` | `Thu tiền & Công nợ` |
| `task_type` | `TENANT_PAID_OWNER_COST` — `Khách đã trả hộ chi phí của chủ` |
| `source_type` / `source_id` | `care_expense_entry` / `care_expense_entry_id` |
| `care_record_id` | CARE chứa bản ghi chi phí |
| `contract_id` | Hợp đồng đã gắn khi `scope = rieng`; để trống khi `scope = chung` |
| `assignee_id` | Chuyên viên phụ trách chính của CARE — lấy `internal_manager_id` (`Phụ trách CARE`) của chính CARE record, cho cả `rieng` và `chung`. Không lấy theo `internal_manager_id` của hợp đồng. Đổi người phụ trách chỉ qua batch action |
| `priority` | `Trung bình`; nâng `Cao` khi `scope = rieng` và kỳ thu chưa khóa kế tiếp đến hạn trong `≤ 7` ngày |
| `due_at` | `scope = rieng`: hạn của kỳ thanh toán chưa khóa kế tiếp; không có kỳ nào thì `+7` ngày kể từ ngày sinh. `scope = chung`: `+7` ngày kể từ ngày sinh |

`title` và `description` do engine sinh, chỉ đọc theo mục `2.2.4.7`. `title`: `Khách đã trả hộ chi phí chủ chịu · {tên dòng chi phí}`. `description` **bắt buộc mở đầu bằng mã bản ghi chi phí trong dấu ngoặc vuông** để tra cứu/lọc nhanh theo mã:

```text
[{care_expense_entry_id}] {Tên dòng chi phí} kỳ {MM/YYYY} — khách thuê {tên khách}
tại hợp đồng {mã hợp đồng} đã tự thanh toán {số tiền} cho nhà cung cấp, nhưng khoản
này thuộc trách nhiệm chủ nhà. Cần đối trừ vào kỳ thu kế tiếp hoặc thỏa thuận hoàn trả.
```

Với `scope = chung` dùng mẫu nêu rõ chưa xác định được khách thuê và cần xác định hợp đồng áp dụng trước khi đối trừ.

**Hai biến thể theo `scope`:**

| `scope` | Next Action |
|---|---|
| `rieng` | Mở tab `Dòng tiền` của hợp đồng, tạo `Adjustment` giảm trên kỳ thu chưa khóa kế tiếp, và chọn lại đúng mã bản ghi chi phí ở field `Luồng chi phí liên quan` (mục 6.3.5.3) để khép vòng truy vết. Sau khi lưu, kiểm chứng tại cột `Luồng chi phí liên quan` của bảng Adjustment (mục 6.3.4): cột phải hiển thị đúng mã bản ghi ghi trong `description` của nhắc việc |
| `chung` | Xác định hợp đồng/khách đã thực trả, chuyển bản ghi sang `scope = rieng` gắn đúng hợp đồng, hoặc xử lý thỏa thuận ngoài hệ thống rồi đóng nhắc việc kèm lý do |

**Chống trùng và đồng bộ vòng đời.** Bản ghi chi phí lưu `generated_reminder_id` trỏ tới nhắc việc đã sinh.

- Mỗi bản ghi chi phí tại một thời điểm chỉ có tối đa **một** nhắc việc `TENANT_PAID_OWNER_COST` chưa kết thúc; lưu lại nhiều lần không sinh thêm.
- Sửa bản ghi mà điều kiện vẫn còn thỏa (đổi `amount`, dòng chi phí, kỳ, hợp đồng, hoặc đổi `scope` giữa `chung` và `rieng`): giữ nguyên nhắc việc và cập nhật `title`/`description`/`contract_id`/`due_at`; không hủy đi sinh mới. Riêng `due_at` không bị ghi đè nếu người dùng đã chỉnh tay.
- Sửa khiến điều kiện không còn thỏa: tự động `Hủy` nhắc việc chưa kết thúc kèm lý do hệ thống và xóa `generated_reminder_id`.
- Hủy bản ghi chi phí: tự động `Hủy` nhắc việc chưa kết thúc kèm lý do hệ thống.
- Nhắc việc đã kết thúc (`Hoàn thành`/`Đóng`/`Hủy`) giữ nguyên lịch sử, không bị engine sửa hoặc mở lại; nếu bản ghi sau đó lại thỏa điều kiện thì sinh nhắc việc mới thay thế.
- Là nhắc việc `auto` nên liên kết được với tác vụ Hub theo mục `2.2.4.5`.

**Giới hạn phạm vi.** Hệ thống **không** tự tạo `Adjustment`, không tự hoàn tiền, không tự sinh khoản phải trả cho khách, và không tự chuyển `scope` từ `chung` sang `rieng`. Nhắc việc chỉ nhắc và dẫn tới đúng nơi xử lý; mọi thay đổi số tiền vẫn phải qua `Adjustment` có lý do và audit.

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
- Với hợp đồng cũ đang `active/expiring`, hợp đồng thay thế có `lease_start_date = ownership_effective_date` và `charge_start_date = ownership_effective_date` để dòng nghĩa vụ được tách đúng từ ngày đổi chủ.
- Với hợp đồng cũ đang `pending_start` và có `lease_start_date` sau ngày đổi chủ, hợp đồng thay thế kế thừa riêng `lease_start_date` và `charge_start_date` của hợp đồng cũ; không gộp hai mốc thành một field.
- Với hợp đồng cũ đang `active/expiring`, Rent Schedule, ưu đãi và `rent_free` đi qua `ownership_effective_date` phải được tách thành đoạn lịch sử và đoạn kế thừa. Đoạn trên hợp đồng thay thế bắt đầu từ `ownership_effective_date`, giữ liên kết nguồn và chỉ áp dụng một lần; đây là thao tác tách có audit của luồng đổi chủ, không phải việc âm thầm cắt ngày do validation. Hợp đồng cũ đang `pending_start` kế thừa nguyên các khoảng tương lai và vẫn phải thỏa `effective_from >= charge_start_date`.
- Giữ `lease_end_date` của hợp đồng cũ. Người dùng phải bổ sung hoặc sửa dữ liệu bắt buộc của chủ mới, người thụ hưởng, tài khoản nhận tiền và điều khoản kế thừa trước khi xác nhận.
- Không sao chép Actual, Payment Allocation hoặc audit lịch sử sang hợp đồng mới.

Khi `Lưu nháp`, hồ sơ đổi chủ và toàn bộ hợp đồng thay thế vẫn ở trạng thái `draft`. Khi xác nhận cho ngày tương lai, hồ sơ đổi chủ chuyển `scheduled` và các hợp đồng thay thế hợp lệ chuyển `pending_start`.

Tại ngày đổi chủ:

- Hợp đồng cũ chuyển `replaced`, giữ nguyên snapshot bên ký, dữ liệu lịch sử, Actual và chứng từ, đồng thời lưu `replaced_by_contract_id`.
- Hợp đồng thay thế cho hợp đồng đang `active/expiring` chuyển `active`.
- Hợp đồng thay thế có `lease_start_date` sau ngày đổi chủ tiếp tục ở `pending_start` và được kích hoạt bởi job bắt đầu hợp đồng vào đúng `lease_start_date`; Expected Rent chỉ bắt đầu tại `charge_start_date`.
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
4. Chuyển hợp đồng cũ sang `replaced`, kích hoạt các hợp đồng thay thế có `lease_start_date` đã đến và giữ hợp đồng có `lease_start_date` trong tương lai ở `pending_start`.
5. Cập nhật hồ sơ đổi chủ thành `effective`.
6. Ghi audit, lịch sử chỉnh sửa hợp đồng và làm mới dữ liệu CARE, Hợp đồng, Dòng tiền, Công nợ, Lịch sử sở hữu và Báo cáo.

Nếu một bước lỗi, toàn bộ transaction rollback. Với thao tác áp dụng ngay, hồ sơ và hợp đồng thay thế giữ trạng thái `draft`; với job đến ngày hiệu lực, hồ sơ giữ `scheduled` và hợp đồng thay thế giữ `pending_start`. Hệ thống ghi lỗi kỹ thuật, tạo tác vụ cho người phụ trách và cho phép retry an toàn mà không tạo trùng dữ liệu.

Người dùng được hủy hồ sơ `draft/scheduled` trước ngày hiệu lực, bắt buộc nhập lý do. Khi hủy hồ sơ `scheduled`, các hợp đồng thay thế do hồ sơ này tạo chuyển `cancelled`; hợp đồng cũ và lịch sử sở hữu hiện tại giữ nguyên.

Audit phải lưu tối thiểu trạng thái trước/sau, chủ cũ/chủ mới, ngày hiệu lực, lý do, tài liệu, từng cặp hợp đồng cũ - mới, dữ liệu Expected trước/sau, người thao tác, thời gian, request ID và idempotency key.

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
- Không tự động ngừng CARE hoặc thay đổi trạng thái hợp đồng thuê.
- Không sinh Expected/Actual, công nợ, doanh thu hoặc dòng tiền bán.
- Không sử dụng giá bán để tính ROI, Yield, lợi nhuận, thuế hoặc báo cáo hiệu quả trong phase hiện tại.
- Nếu cần đổi chủ, người dùng phải thực hiện riêng luồng `Lịch sử sở hữu`. Nếu cần ngừng cho thuê, người dùng phải xử lý hợp đồng và cập nhật trạng thái vận hành theo các luồng tương ứng.

### 2.6. Tích hợp CARE tại Hub Khách hàng và Danh sách khách hàng

> Ghi chú đổi cấu trúc (so với bản trước): mục 2.6 trước đây có 7 mục con (2.6.1–2.6.7) mô tả mô hình 3 tab `CARE`/`Doanh thu thuê`/`Công nợ` chỉ theo vai trò `Chủ nhà`. Từ bản này, mục 2.6 mở rộng thành 18 mục con (2.6.1–2.6.18) theo mô hình khối 9 tab CARE (bổ sung vai trò `Người thuê`, tab `Dòng tiền`, `Tổng chi`, `Tác vụ`, `Nhắc việc`, `Ghi chú`) cùng chế độ `CARE view` tại Danh sách khách hàng. Nội dung nghiệp vụ gốc của các mục 2.6.1–2.6.7 cũ được giữ lại và phân bổ vào các mục con tương ứng bên dưới; không mục nào bị xóa bỏ nội dung nghiệp vụ, chỉ tổ chức lại theo tab. Nội dung hợp nhất từ `CARE-SPEC-UPDATE-CUSTOMER-HUB-CARE-VIEW.md` và `CARE-SPEC-UPDATE-CUSTOMER-LIST-CARE-VIEW.md`; hai tài liệu update đó vẫn được giữ nguyên làm tài liệu tham khảo lịch sử.

Hub Khách hàng bổ sung một **khối tab CARE** tại vùng nội dung chính, cùng cấp với vùng timeline/ghi chú/trao đổi hiện có, để tổng hợp quan hệ CARE, hợp đồng, dòng tiền, chi phí, công nợ, tác vụ và nhắc việc của khách hàng theo vai trò `Chủ nhà` và/hoặc `Người thuê`; đồng thời tiếp tục có section `Đối tác CARE` để hiển thị các hợp đồng và CARE mà khách hàng được gắn làm đối tác. Danh sách khách hàng bổ sung một chế độ xem `CARE view` (toggle) để xem nhanh các chỉ số CARE tổng hợp của từng khách hàng trên cùng màn danh sách hiện có.

Khối tab CARE gồm 9 tab cố định, theo đúng thứ tự hiển thị: `Tổng hợp thông tin`, `CARE`, `Hợp đồng`, `Dòng tiền`, `Tổng chi`, `Công nợ`, `Tác vụ`, `Nhắc việc`, `Ghi chú`. Riêng khách hàng có vai trò `Chủ nhà` có thêm tab điều kiện `Thuế` chèn sau `Công nợ` — xem CARE-SPEC-BACKLOG.md §3.

Phần lớn Module Thuế (Tax Period/Tax Policy Version cấu hình được, xuất 4 mẫu kê khai, kết nối dữ liệu thật) vẫn thuộc backlog phase sau; xem [CARE-SPEC-BACKLOG.md](CARE-SPEC-BACKLOG.md#3-module-thuế-tại-hub-khách-hàngchủ-nhà) để biết chính xác phần đã có trong `care-demo`. Section `Đối tác CARE` (mục 2.6.17) độc lập với khối 9 tab và không yêu cầu khách hàng có vai trò `Chủ nhà`.

#### 2.6.1. Nguyên tắc chung

- Dữ liệu của khối tab CARE được tổng hợp theo `customer_id` và vai trò cụ thể của khách hàng trong từng CARE/hợp đồng liên quan (`Chủ nhà`, `Người thuê`, hoặc cả hai ở các CARE khác nhau). Với vai trò `Chủ nhà`, dữ liệu tiếp tục dùng `owner_id`, `ownership_period_id` và tỷ lệ hưởng doanh thu có hiệu lực theo mục 2.3. Không tổng hợp chỉ dựa trên tên khách hàng.
- Hub Khách hàng không sao chép hoặc cho sửa trực tiếp dữ liệu CARE, hợp đồng, Expected, Actual, Payment Allocation, chi phí, công nợ, Tác vụ hoặc Nhắc việc; các thao tác ghi tương ứng vẫn thực hiện tại Hub CARE, Hub Hợp đồng, Hub Task hoặc Hàng đợi nhắc việc CARE. Ngoại lệ duy nhất là tab `Ghi chú` (mục 2.6.11), cho phép tạo ghi chú chăm sóc trực tiếp tại Hub Khách hàng.
- Mọi số liệu phải cho phép drill-down đến Bất động sản/Hàng hóa, CARE, hợp đồng, kỳ, thành phần Expected/Actual, chi phí, tác vụ hoặc nhắc việc nguồn theo đúng quyền.
- Với vai trò `Chủ nhà`, chỉ tính phần doanh thu/công nợ thuộc quyền hưởng của khách hàng trong thời gian sở hữu; không lấy toàn bộ số liệu của tài sản nếu khách hàng chỉ sở hữu một phần hoặc trong một phần thời gian. Khi đổi chủ giữa kỳ, số liệu sử dụng kết quả phân bổ còn hiệu lực theo mục 2.3 và hợp đồng thay thế tương ứng.
- Kỳ `total_input_required` chưa xác nhận total không được cộng vào KPI hoặc số liệu chính thức của bất kỳ tab nào; hiển thị riêng cho người có `care.view` khi record nằm trong data scope.
- Các tab áp dụng `care.view` và phạm vi dữ liệu hiện có; không kiểm tra thêm quyền xem tài chính riêng.
- Actual `recorded` chưa có Payment Allocation `active` (phần `recorded_cash_received` chưa phân bổ) không được cộng vào bất kỳ KPI doanh thu/thực thu/lợi nhuận nào của khối tab CARE và không được dùng để giảm công nợ, theo đúng nguyên tắc `recorded_cash_received` so với `actual_income` tại mục 10.2.
- Không cộng dữ liệu Nháp hoặc dữ liệu ngoài data scope vào bất kỳ KPI hoặc danh sách nào của khối tab CARE.

#### 2.6.2. Bộ tab CARE và điều hướng

- Khối tab CARE nằm cùng cấp với timeline/ghi chú/trao đổi hiện có của Hub Khách hàng, không thay thế timeline; không tạo màn Hub Khách hàng mới, không tạo route mới.
- Người dùng chuyển giữa vùng timeline hiện tại và khối tab CARE trong cùng màn Hub Khách hàng; việc chuyển ngữ cảnh không rời màn, không mở route mới.
- 9 tab, theo đúng thứ tự hiển thị và mục mô tả chi tiết:

  1. `Tổng hợp thông tin` — mục 2.6.3, là tab mặc định khi mở khối tab CARE.
  2. `CARE` — mục 2.6.4.
  3. `Hợp đồng` — mục 2.6.5.
  4. `Dòng tiền` — mục 2.6.6.
  5. `Tổng chi` — mục 2.6.7.
  6. `Công nợ` — mục 2.6.8.
  7. `Tác vụ` — mục 2.6.9.
  8. `Nhắc việc` — mục 2.6.10.
  9. `Ghi chú` — mục 2.6.11.

- Bộ lọc chung cho 9 tab: mục 2.6.12. Drill-down: mục 2.6.13. Quyền, data scope, cập nhật dữ liệu và empty state: mục 2.6.14–2.6.16.
- Khi người dùng có quyền xem CARE trong scope dữ liệu, khối tab CARE hiển thị đầy đủ. Khi người dùng không có quyền CARE hoặc không có dữ liệu CARE trong scope, khối tab CARE hiển thị theo empty state/ẩn theo mục 2.6.14 và 2.6.16.

#### 2.6.3. Tab Tổng hợp thông tin

Mục tiêu: cho người dùng xem nhanh các chỉ số cốt lõi của khách hàng trong ngữ cảnh CARE, theo đúng bộ lọc chung đang áp dụng (mục 2.6.12), trước khi đi sâu vào từng tab chi tiết. Tab này chỉ hiển thị KPI tổng hợp, **không** hiển thị lại danh sách CARE dạng bảng — danh sách CARE đầy đủ đã có ở tab `CARE` (mục 2.6.4).

KPI tối thiểu:

- `Tổng số CARE` — số CARE trong scope hiện tại (vai trò `Chủ nhà` + `Người thuê`); bấm để chuyển sang tab `CARE`.
- `Tổng số hợp đồng` — tổng số hợp đồng của các CARE đang hiển thị; bấm để chuyển sang tab `Hợp đồng`.
- `Tổng thu` — **không** dùng tổng Actual `recorded` (`recorded_cash_received`). `Tổng thu` = tổng `allocated_amount` của Payment Allocation `status = active` trên Actual `recorded`, cộng dồn theo đúng thành phần Expected chính thức thuộc kỳ đủ điều kiện tính, theo định nghĩa `actual_income` tại mục 10.2. Đây là cùng nguồn dữ liệu với KPI `Đã phân bổ` của tab `Dòng tiền` (mục 2.6.6), **không phải** KPI `Thực thu`.
- `Tổng chi` — tổng chi phí hợp lệ, cùng nguồn dữ liệu với KPI `Tổng chi hợp lệ` của tab `Tổng chi` (mục 2.6.7).
- `Lợi nhuận` — `Tổng thu` (đã phân bổ) trừ `Tổng chi`; chỉ là số hiển thị phái sinh để tham khảo nhanh, không phải chỉ số phân chia lợi nhuận đối tác, không dùng cho ROI/thuế, và không tạo bản ghi tài chính mới.
- `Công nợ` — tổng Outstanding, cùng nguồn dữ liệu với KPI `Tổng công nợ` của tab `Công nợ` (mục 2.6.8), nhất quán với Công thức công nợ tại mục 6.2.4.

Quy tắc:

- Toàn bộ số liệu phải tính trên cùng tập dữ liệu đã áp dụng bộ lọc chung của khối tab CARE (mục 2.6.12): vai trò, CARE, hợp đồng, phụ trách CARE.
- Không cộng dữ liệu Nháp hoặc dữ liệu ngoài scope, theo đúng quy tắc đã áp dụng cho tab `Dòng tiền`/`Tổng chi`/`Công nợ`.
- `Lợi nhuận` không được dùng làm căn cứ tính ROI, thuế hoặc phân chia lợi nhuận đối tác; đây thuần là phép trừ hiển thị (`Tổng thu` − `Tổng chi`) phục vụ xem nhanh.
- Bấm vào từng KPI chuyển sang đúng tab tương ứng (mục 2.6.13), giữ nguyên toàn bộ bộ lọc đang áp dụng.

#### 2.6.4. Tab CARE

Mục tiêu: hiển thị danh sách CARE record mà khách hàng đang tham gia với vai trò `Chủ nhà` hoặc `Người thuê`.

Chỉ số tối thiểu:

- Tổng số CARE record liên quan.
- Số hợp đồng đang hiệu lực.
- Số hợp đồng sắp hết hạn.
- Số record kỳ thanh toán chưa trọn chu kỳ đang `total_input_required` trong data scope của người có `care.view`.

Danh sách tối thiểu:

| Cột | Nội dung |
|---|---|
| `Mã CARE` | Mã CARE và hyperlink mở Hub CARE |
| `Tài sản` | `product_code`, tên tài sản và hyperlink mở Hub Hàng hóa |
| `Vai trò` | Vai trò của khách hàng trong CARE: `Chủ nhà` hoặc `Người thuê` |
| `Trạng thái vận hành` | Occupied, Vacancy hoặc Pause từ Occupancy Timeline |
| `HĐ hiệu lực / Tổng HĐ` | Số hợp đồng đang hiệu lực trên tổng số hợp đồng của CARE |
| `Phụ trách CARE` | `internal_manager_id` của hợp đồng/CARE liên quan |
| `Thao tác` | Mở Hub CARE |

Quy tắc:

- Một khách hàng có thể xuất hiện đồng thời cả hai vai trò `Chủ nhà` và `Người thuê` ở các CARE khác nhau; mỗi dòng chỉ thể hiện một vai trò tại một CARE.
- Dữ liệu phải lọc theo đúng vai trò và data scope.
- Với vai trò `Chủ nhà`, dữ liệu tiếp tục dùng quan hệ sở hữu (`owner_id`, `ownership_period_id`, tỷ lệ hưởng) theo mục 2.3; mặc định chỉ hiển thị quan hệ sở hữu hiện tại, bộ lọc `Bao gồm lịch sử` cho phép xem CARE khách hàng từng sở hữu.

#### 2.6.5. Tab Hợp đồng

Mục tiêu: hiển thị danh sách hợp đồng thuộc các CARE mà khách hàng đang tham gia (vai trò `Chủ nhà` hoặc `Người thuê`).

KPI tối thiểu:

- Tổng hợp đồng.
- Hiệu lực.
- Sắp hết hạn.
- Nháp.

Danh sách tối thiểu:

| Cột | Nội dung |
|---|---|
| `Mã hợp đồng` | Mã hợp đồng và hyperlink mở Hub Hợp đồng |
| `CARE` | CARE liên quan |
| `Loại hợp đồng` | Loại hợp đồng |
| `Trạng thái` | Trạng thái hợp đồng |
| `Khách thuê` | Khách thuê |
| `Thời hạn hiệu lực` | Từ ngày – đến ngày |
| `Tiền thuê/kỳ` | Tiền thuê mỗi kỳ |
| `Đặt cọc` | Số tiền đặt cọc |
| `Thao tác` | Mở Hub Hợp đồng |

Quy tắc:

- Chỉ lấy hợp đồng thuộc CARE nằm trong scope khách hàng hiện tại.
- Bộ lọc `Hợp đồng` và `Khoảng thời gian` tại mục 2.6.12 áp dụng cho tab này; `Khoảng thời gian` lọc theo phần giao giữa thời hạn hiệu lực hợp đồng và khoảng `Từ ngày`–`Đến ngày`.
- Cho phép mở Hub Hợp đồng từ từng dòng danh sách khi người dùng có `care_contract.view`; nếu không có quyền, mã hợp đồng hiển thị dạng văn bản không tương tác.

#### 2.6.6. Tab Dòng tiền

> Ghi chú thay thế: tab `Dòng tiền` thay thế tab `Doanh thu thuê` (tổng hợp theo năm/Bất động sản, chỉ vai trò `Chủ nhà`) của mô hình 3 tab trước đây. Cùng một logic dữ liệu (Expected/Actual/Payment Allocation chính thức) nay được trình bày theo kỳ và theo CARE/hợp đồng, áp dụng cho cả vai trò `Chủ nhà` và `Người thuê`, thay vì chỉ tổng hợp theo năm cho vai trò `Chủ nhà`.

Mục tiêu: tổng hợp dòng tiền theo các CARE/Hợp đồng liên quan khách hàng.

KPI tối thiểu, theo đúng định nghĩa `expected_income`, `actual_income`, `recorded_cash_received` tại mục 10.2 và Payment Allocation tại mục 6.2:

- `Dự kiến thu` — tương ứng `expected_income` thuộc phần khách hàng.
- `Thực thu` — tương ứng `recorded_cash_received` thuộc phần khách hàng, chỉ phục vụ đối soát tiền vào.
- `Đã phân bổ` — tương ứng `actual_income` (Payment Allocation `active` từ Actual `recorded`) thuộc phần khách hàng; đây là số dùng cho KPI `Tổng thu` tại tab `Tổng hợp thông tin`.
- `Chưa phân bổ` — `Thực thu` trừ `Đã phân bổ`; không được dùng làm doanh thu hoặc giảm công nợ.

Danh sách tối thiểu:

| Cột | Nội dung |
|---|---|
| `CARE` | CARE liên quan, hyperlink Hub CARE |
| `Hợp đồng` | Hợp đồng liên quan, hyperlink Hub Hợp đồng |
| `Kỳ` | Kỳ dòng tiền |
| `Dự kiến thu` | `expected_income` của kỳ |
| `Actual` | `recorded_cash_received` của kỳ |
| `Đã phân bổ` | `actual_income` của kỳ |
| `Chưa phân bổ` | Phần Actual `recorded` chưa có Payment Allocation `active` |
| `Cập nhật gần nhất` | Thời điểm cập nhật gần nhất |

Quy tắc:

- Chỉ dùng dữ liệu hợp lệ theo trạng thái nghiệp vụ: loại Expected/Actual/kỳ Nháp, kỳ `total_confirmation_status = pending | draft | cancelled` và `suggested_total` theo mục 10.2 và 10.8.
- Không cộng dữ liệu Nháp và dữ liệu ngoài scope.
- Khi một thành phần được chia cho nhiều chủ hoặc nhiều giai đoạn sở hữu (vai trò `Chủ nhà`), chỉ tính phần allocation thuộc khách hàng đang xem.
- Doanh thu được ghi nhận vào kỳ của Expected nguồn, không theo ngày Actual được nhận; Actual thu muộn cho kỳ trước vẫn thuộc kỳ đó.

#### 2.6.7. Tab Tổng chi

Mục tiêu: tổng hợp chi phí liên quan CARE/Hợp đồng của khách hàng.

KPI tối thiểu:

- `Tổng chi hợp lệ`.
- Tổng chi theo kỳ đang chọn (nếu có filter thời gian).

Danh sách tối thiểu:

| Cột | Nội dung |
|---|---|
| `CARE` | CARE liên quan |
| `Hợp đồng` | Hợp đồng liên quan |
| `Nhóm chi phí` | Nhóm chi phí |
| `Kỳ chi phí` | Kỳ chi phí |
| `Số tiền` | Số tiền |
| `Trạng thái chi phí` | Trạng thái chi phí |
| `Chứng từ liên quan` | Chứng từ liên quan, nếu có quyền xem |

Quy tắc:

- Chỉ lấy các bản ghi chi phí đủ điều kiện tham gia chỉ số chính thức.
- Không cộng dữ liệu Nháp vào KPI chính.

#### 2.6.8. Tab Công nợ

Mục tiêu: theo dõi nghĩa vụ còn phải thu của khách hàng trong ngữ cảnh CARE (vai trò `Chủ nhà`), sử dụng công thức công nợ chuẩn tại mục 6.2.4:

```text
component_outstanding
  = MAX(0, component_original_amount
      + component_adjustments
      - component_paid_amount)

customer_outstanding
  = SUM(component_outstanding
        của các kỳ trong bộ lọc đang áp dụng
        và revenue_owner_id = customer_id)
```

- Công nợ bao gồm các thành phần phải thu từ người thuê thuộc quyền hưởng của chủ nhà: tiền thuê và các loại phí có `included_in_rent = false`.
- Công thức chỉ lấy Expected Component chính thức thuộc kỳ đủ điều kiện tính, Adjustment `applied` và Payment Allocation `active` từ Actual `recorded` — nhất quán với công thức công nợ đã chốt tại mục 6.2.4 và với tab `Doanh thu thuê`/`Công nợ` của mô hình 3 tab trước đây; chỉ khác về cách trình bày (theo kỳ/CARE/hợp đồng thay vì tổng hợp theo năm/Bất động sản).
- Tiền cọc, phí đã bao gồm trong tiền thuê, hợp đồng/kỳ/Expected/Adjustment Nháp, dữ liệu `pending`, `suggested_total` và record chưa xác nhận total không làm phát sinh nghĩa vụ và không được cộng vào tổng công nợ này. Actual Nháp hoặc Actual chưa phân bổ không được tính là đã thu và không làm giảm công nợ.
- Công nợ phải tính theo từng thành phần trước khi tổng hợp lên kỳ, hợp đồng và khách hàng.

KPI tối thiểu:

- `Tổng công nợ`.
- `Quá hạn`.
- `Chưa đến hạn`.
- `Số kỳ còn nợ`.

Danh sách tối thiểu:

| Cột | Nội dung |
|---|---|
| `CARE` | CARE liên quan |
| `Hợp đồng` | Hợp đồng liên quan |
| `Kỳ` | Kỳ công nợ |
| `Phải thu` | Tổng Expected sau Adjustment thuộc khách hàng |
| `Đã thu` | Tổng Payment Allocation `active` thuộc khách hàng |
| `Còn phải thu` | `component_outstanding` |
| `Số ngày quá hạn` | Số ngày quá hạn theo `due_status`/`collection_status` tại mục 6.2.4 |

Quy tắc:

- Cách tính công nợ phải nhất quán với logic công nợ đã chốt tại mục 6.2.4.
- Không dùng Actual chưa phân bổ để giảm công nợ.

#### 2.6.9. Tab Tác vụ

Mục tiêu: hiển thị danh sách Hub Task liên quan tới CARE/Hợp đồng của khách hàng.

Danh sách tối thiểu:

| Cột | Nội dung |
|---|---|
| `Mã tác vụ` | Mã tác vụ |
| `Tên tác vụ` | Tên tác vụ |
| `CARE/Hợp đồng liên quan` | CARE/Hợp đồng liên quan |
| `Người phụ trách` | Người phụ trách |
| `Mức ưu tiên` | Mức ưu tiên |
| `Trạng thái` | Trạng thái |
| `Hạn xử lý` | Hạn xử lý |
| `Next Action` | Hành động tiếp theo |

Quy tắc:

- Chỉ lấy task nằm trong scope CARE/Hợp đồng gắn với khách hàng hiện tại.
- Cho phép mở chi tiết tác vụ (Hub Task) từ dòng danh sách.

#### 2.6.10. Tab Nhắc việc

Mục tiêu: hiển thị queue task (Hàng đợi nhắc việc CARE) liên quan tới CARE/Hợp đồng của khách hàng.

Danh sách tối thiểu:

| Cột | Nội dung |
|---|---|
| `Mã nhắc việc` | Mã nhắc việc |
| `Loại nhắc việc` | Loại nhắc việc |
| `Trigger Type` | `Auto` hoặc `Manual` |
| `CARE/Hợp đồng liên quan` | CARE/Hợp đồng liên quan |
| `Người phụ trách` | Người phụ trách |
| `Trạng thái` | Trạng thái |
| `Hạn xử lý` | Hạn xử lý |
| `Queue mở / quá hạn` | Số lượng đang mở / đang quá hạn |

Quy tắc:

- Cho phép drill-down sang màn Hàng đợi nhắc việc CARE với filter customer hiện tại.
- Không hiển thị dữ liệu ngoài scope.
- Nút `Tạo nhắc việc` chỉ hiển thị khi đang mở tab `Nhắc việc`, không đặt ở vùng filter chung của khối tab CARE (vùng filter chung dùng cho cả 9 tab nên không đặt hành động ghi riêng của một tab tại đó).

#### 2.6.11. Tab Ghi chú

Mục tiêu: cho người phụ trách ghi nhận nhanh ghi chú gắn với khách hàng ngay trong khối tab CARE, và xem lại lịch sử các ghi chú đã tạo. Tab này chỉ phục vụ Ghi chú — không bao gồm Tác vụ hoặc Trao đổi.

Khu vực soạn ghi chú (phía trên):

- Tóm tắt (bắt buộc).
- Chi tiết (tùy chọn), hỗ trợ gợi ý tag CARE/Hợp đồng liên quan.
- Đính kèm ảnh (tùy chọn).
- Mức độ/nhóm nghiệp vụ của ghi chú (ví dụ: Chăm sóc, Vận hành, Tài chính).
- Nút `Gửi` để tạo ghi chú mới; ghi chú mới xuất hiện ngay đầu danh sách lịch sử, gắn `tác giả = người dùng hiện tại` và thời điểm tạo thực tế.

Khu vực lịch sử (phía dưới):

- Bộ lọc riêng của tab: từ khóa (tìm theo tóm tắt/chi tiết), người tạo, khoảng thời gian (từ ngày – đến ngày). Bộ lọc này tách biệt với bộ lọc chung tại mục 2.6.12, vì Ghi chú là hoạt động ở cấp khách hàng, không gắn với một CARE/Hợp đồng cụ thể như các tab còn lại.
- Danh sách hiển thị nhóm theo ngày, mỗi mục gồm: mức độ/nhóm nghiệp vụ, giờ tạo, tóm tắt, chi tiết (nếu có), tác giả.
- Sắp xếp mới nhất lên đầu.

Quy tắc:

- Ghi chú tạo từ tab này chỉ phục vụ ghi nhận hoạt động chăm sóc khách hàng; không tạo Task/Reminder chính thức trong Hub Task hoặc Hàng đợi nhắc việc CARE (khác với nút `Tạo nhắc việc` ở tab `Nhắc việc`).
- Không hiển thị dữ liệu ngoài scope khách hàng đang xem.
- Nội dung ghi chú tuân thủ quyền xem/tạo ghi chú đã chốt của hệ thống; không có quyền riêng cho việc đính kèm ảnh trong phase hiện tại.

#### 2.6.12. Bộ lọc chung cho khối tab CARE

Bộ lọc tối thiểu:

- Vai trò: `Chủ nhà` / `Người thuê` / Tất cả.
- CARE.
- Hợp đồng.
- Khoảng thời gian.
- Phụ trách CARE.
- Trạng thái theo từng tab.
- Chỉ hiển thị quá hạn (áp dụng cho `Công nợ`/`Tác vụ`/`Nhắc việc`).

Quy tắc:

- Bộ lọc áp dụng theo tab đang mở.
- Khi chuyển tab, có thể giữ lại các filter chung tương thích hoặc reset theo cấu hình sản phẩm.
- `Khoảng thời gian` gồm hai mốc `Từ ngày`/`Đến ngày`, áp dụng theo đúng dữ liệu ngày/kỳ của từng tab: lọc theo kỳ (`Dòng tiền`, `Tổng chi`, `Công nợ` đều có `period` dạng tháng — bản ghi được giữ nếu khoảng thời gian của kỳ giao với `Từ ngày`–`Đến ngày`), theo thời hạn hiệu lực (tab `Hợp đồng` dùng khoảng `start`–`end` của hợp đồng), hoặc theo hạn xử lý (`Tác vụ`, `Nhắc việc` dùng `due`). Tab `CARE` không có chiều thời gian riêng nên không bị lọc bởi bộ lọc này. Tab `Ghi chú` dùng bộ lọc thời gian riêng tại mục 2.6.11, không dùng chung bộ lọc này.
- Bỏ trống `Từ ngày` hoặc `Đến ngày` nghĩa là không giới hạn đầu/cuối khoảng.
- Nút `Đặt lại` xóa toàn bộ bộ lọc chung, gồm cả `Khoảng thời gian`.

#### 2.6.13. Drill-down và liên kết điều hướng

- Tab `Tổng hợp thông tin`: bấm vào từng KPI sẽ chuyển sang đúng tab tương ứng trong cùng khối tab CARE (`Tổng số CARE` → tab `CARE`, `Tổng số hợp đồng` → tab `Hợp đồng`, `Tổng thu`/`Lợi nhuận` → tab `Dòng tiền`, `Tổng chi` → tab `Tổng chi`, `Công nợ` → tab `Công nợ`), giữ nguyên toàn bộ bộ lọc đang áp dụng. Không rời Hub Khách hàng, không mở route mới.
- Tab `CARE`: mở Hub CARE từ từng record.
- Tab `Hợp đồng`: mở Hub Hợp đồng từ từng record.
- Tab `Dòng tiền`/`Công nợ`/`Tổng chi`: drill-down tới CARE, Hợp đồng, kỳ hoặc chứng từ nguồn theo quyền.
- Tab `Tác vụ`: mở chi tiết Hub Task.
- Tab `Nhắc việc`: mở chi tiết queue task hoặc mở Hàng đợi nhắc việc CARE đã filter theo khách hàng.

#### 2.6.14. Quyền và data scope

- Toàn bộ khối tab CARE phải tuân thủ quyền CARE và data scope hiện tại.
- Không có `care.view`: ẩn hoàn toàn khối 9 tab, bao gồm nhãn tab, badge, tổng số, nội dung, hyperlink và API dữ liệu tương ứng.
- Có `care.view` và khách hàng nằm trong data scope CARE: hiển thị khối tab CARE cùng toàn bộ số liệu thuộc scope.
- Có `care.view` nhưng khách hàng nằm ngoài data scope CARE: ẩn khối tab CARE; không hiển thị trạng thái rỗng hoặc số `0` làm lộ quan hệ CARE.
- `care.view` cho phép xem cả quan hệ CARE và số tiền trong các tab thuộc data scope; không có quyền tài chính riêng.
- Không có `care_contract.view`: dữ liệu tổng hợp vẫn có thể hiển thị theo `care.view`, nhưng mã/tên hợp đồng và hyperlink Hub Hợp đồng phải bị ẩn hoặc hiển thị dạng văn bản không tương tác theo scope.
- Việc ẩn khối tab CARE không ảnh hưởng các tab master data khác của Hub Khách hàng.
- API của từng tab phải kiểm tra quyền và scope trước khi query/tổng hợp; tổng số, badge, gợi ý filter, export và liên kết điều hướng không được bao gồm hoặc làm lộ record ngoài quyền xem.
- Chuyên viên phụ trách chính chỉ xem dữ liệu trong phạm vi hợp đồng/CARE được giao khi có `care.view`; vai trò Admin không tạo ngoại lệ quyền.
- Hyperlink chỉ hoạt động khi người dùng có quyền xem bản ghi đích.

#### 2.6.15. Cập nhật dữ liệu

Khối 9 tab và Section `Đối tác CARE` phải được làm mới theo dữ liệu liên quan khi có một trong các thay đổi:

- Tạo, kích hoạt, chấm dứt hoặc thay thế hợp đồng.
- Thay đổi chủ sở hữu hoặc tỷ lệ hưởng doanh thu.
- Tạo, xác nhận hoặc Adjustment Expected.
- Xác nhận total kỳ thanh toán chưa trọn chu kỳ.
- Ghi nhận hoặc phân bổ Actual.
- Thay đổi `collection_status`, `due_status` hoặc badge suy ra của công nợ.
- Ghi nhận hoặc cập nhật chi phí.
- Phát sinh, cập nhật hoặc đóng Tác vụ (Hub Task) hoặc Nhắc việc (queue task).
- Thêm hoặc chỉnh sửa Ghi chú tại tab `Ghi chú`.
- Thay đổi Chuyên viên phụ trách chính hoặc phụ trách CARE.
- Thêm, sửa hoặc ngừng hiệu lực quan hệ `contract_partner`.

Các tổng số là dữ liệu tính toán từ bản ghi nguồn, không cho nhập tay tại Hub Khách hàng (trừ nội dung ghi chú tạo trực tiếp tại tab `Ghi chú`).

#### 2.6.16. Empty state và trạng thái không dữ liệu

- Nếu khách hàng nằm trong scope nhưng thực sự chưa có quan hệ CARE, tab `CARE` hiển thị empty state `Khách hàng chưa có dữ liệu CARE`; các tab còn lại hiển thị rỗng nhất quán theo chuẩn UI.
- Không hiển thị số `0` gây hiểu nhầm khi dữ liệu thực tế bị chặn bởi quyền/scope, thay vì thực sự không có dữ liệu.

#### 2.6.17. Section Đối tác CARE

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

#### 2.6.18. CARE view tại Danh sách khách hàng

Không tạo màn `Danh sách khách hàng CARE` mới, không tạo menu hoặc route riêng. Màn `Danh sách khách hàng` hiện có được bổ sung một chế độ hiển thị `CARE view`; khi bật, màn hình vẫn giữ nguyên cấu trúc tổng thể, bộ lọc hiện có, cơ chế phân trang, tìm kiếm và sắp xếp — `CARE view` chỉ mở rộng ngữ cảnh dữ liệu và bộ cột hiển thị cho từng khách hàng.

**Cơ chế bật/tắt:**

- Bổ sung một nút `CARE` (toggle) tại khu vực bộ lọc hiện có của màn `Danh sách khách hàng`.
- Khi `CARE` chưa bật: màn hình hiển thị theo chế độ danh sách khách hàng mặc định hiện tại, dùng bộ cột hiện hành, không hiển thị cột bổ sung riêng cho CARE.
- Khi bật `CARE`: màn hình chuyển sang `CARE view`, hiển thị thêm các cột dữ liệu CARE; cột `Phụ trách` hiện tại đổi nhãn thành `Phụ trách sale`; bổ sung cột mới `Phụ trách CARE`. Dữ liệu vận hành CARE phải được nạp theo quyền và data scope của CARE (mục 2.6.14).
- Khi tắt lại `CARE`: màn hình quay về chế độ danh sách khách hàng mặc định, các cột riêng của CARE không còn hiển thị.

**Bộ cột khi bật CARE view**, theo thứ tự đề xuất:

```text
Mã | Khách hàng | Liên hệ | Nhóm khách | Phụ trách sale | Phụ trách CARE | Số CARE | HĐ hiệu lực / Tổng HĐ | Tổng doanh thu | Tổng chi | Công nợ | Tương tác gần nhất | Next Contact | Queue mở / Quá hạn | Ngày tạo | Thao tác
```

| Cột | Nội dung và quy tắc |
|---|---|
| `Mã`, `Khách hàng`, `Liên hệ`, `Ngày tạo`, `Thao tác` | Giữ nguyên như màn danh sách khách hàng hiện có. |
| `Nhóm khách` | Dùng luôn cột hiện có; tiếp tục phản ánh nhóm khách như `Chủ nhà`, `Người thuê`, `Người mua` hoặc nhóm khác theo dữ liệu master hiện hành. Không bổ sung cột riêng `Vai trò CARE`. |
| `Phụ trách sale` | Cột đổi tên từ `Phụ trách` hiện tại; thể hiện người phụ trách khách hàng trong ngữ cảnh CRM/sales hiện hành; không đổi logic dữ liệu gốc, chỉ đổi nhãn hiển thị. |
| `Phụ trách CARE` | Người phụ trách vận hành/chăm sóc CARE của khách hàng. Nếu khách hàng chỉ liên quan một CARE/một cụm CARE có cùng người phụ trách, hiển thị trực tiếp tên người đó. Nếu nhiều người phụ trách CARE khác nhau, hiển thị người phụ trách chính; hệ thống có thể hỗ trợ hiển thị bổ sung dạng `+n` hoặc tooltip nếu UI phase cho phép. |
| `Số CARE` | Số lượng CARE record liên quan đến khách hàng trong data scope được phép xem. Mặc định chỉ đếm CARE record đang hoạt động hoặc còn hiệu lực theo logic phase hiện tại; nếu về sau có bộ lọc `Bao gồm lịch sử`, số đếm tuân theo bộ lọc đó. |
| `HĐ hiệu lực / Tổng HĐ` | Dạng `x / y`: `x` là số hợp đồng `active` hoặc `pending_start` trong phạm vi CARE liên quan; `y` là tổng số hợp đồng CARE liên quan trong data scope hiện tại. |
| `Tổng doanh thu` | Tổng doanh thu thuê của khách hàng trong ngữ cảnh CARE, dùng cùng logic dữ liệu với KPI `Đã phân bổ`/`Tổng thu` của tab `Dòng tiền` và `Tổng hợp thông tin` tại Hub Khách hàng (mục 2.6.3, 2.6.6). Chỉ sử dụng dữ liệu phân bổ hợp lệ từ Actual đã ghi nhận và Payment Allocation `active`. Không cộng tiền cọc, Actual chưa phân bổ, dữ liệu Nháp hoặc dữ liệu không đủ điều kiện tính doanh thu chính thức. |
| `Tổng chi` | Tổng chi phí hợp lệ liên quan đến khách hàng trong phạm vi CARE theo data scope hiện tại, dùng cùng logic dữ liệu với tab `Tổng chi` (mục 2.6.7). Chỉ lấy bản ghi chi phí chính thức, hợp lệ theo trạng thái phase hiện tại; không cộng dữ liệu Nháp hoặc bản ghi chưa đủ điều kiện. |
| `Công nợ` | Tổng công nợ outstanding của khách hàng trong ngữ cảnh CARE, dùng cùng nguyên tắc tính công nợ với tab `Công nợ` tại Hub Khách hàng (mục 2.6.8) và công thức chuẩn tại mục 6.2.4. Không lấy dữ liệu Nháp, Actual chưa phân bổ, khoản chưa đủ điều kiện xác nhận hoặc dữ liệu ngoài data scope. |
| `Tương tác gần nhất` | Lần tương tác gần nhất với khách hàng trong ngữ cảnh CARE, lấy từ module interaction/timeline CRM dùng chung nếu có lịch sử tương tác liên quan CARE. Hiển thị tối thiểu ngày giờ tương tác gần nhất và loại tương tác ngắn gọn nếu hệ thống hỗ trợ. |
| `Next Contact` | Mốc liên hệ/chăm sóc tiếp theo gần nhất còn hiệu lực trong ngữ cảnh CARE; lấy từ reminder, follow-up hoặc lịch chăm sóc khách hàng dùng chung của CRM hiện tại. Cho phép hiển thị trống nếu chưa có lịch liên hệ tiếp theo; nếu đã quá hạn, hiển thị trạng thái nhấn mạnh. |
| `Queue mở / Quá hạn` | Dạng `x / y`: `x` là số lượng queue task CARE đang mở, `y` là số lượng queue task CARE đang quá hạn của khách hàng. Trạng thái mở tối thiểu gồm `Mới`, `Đang thực hiện` hoặc `Chờ phản hồi`. Số liệu chỉ tính trong data scope CARE mà người dùng được phép xem. |

**Quyền, data scope và dữ liệu trống:**

- Khi bật `CARE view`, toàn bộ dữ liệu CARE bổ sung trên từng dòng khách hàng phải được kiểm tra theo quyền CARE và data scope hiện hành (mục 2.6.14). Người dùng không có quyền xem CARE không được thấy dữ liệu CARE ngoài scope qua giá trị cột, badge, bộ đếm, suggestion hoặc export.
- Nếu một khách hàng không có dữ liệu CARE tương ứng cho một cột, cột đó hiển thị rỗng hoặc ký hiệu mặc định theo quy ước UI hiện hành; không suy diễn giá trị `0` hoặc `Không có` theo cách gây hiểu nhầm khi bản chất là người dùng không có quyền xem dữ liệu.
- Các chỉ số `Tổng doanh thu`, `Tổng chi`, `Công nợ` và dữ liệu CARE tại danh sách khách hàng phải tuân theo cùng logic dữ liệu với Hub Khách hàng (mục 2.6.3–2.6.8) và các báo cáo CARE cùng scope; không định nghĩa công thức riêng cho danh sách khách hàng nếu mâu thuẫn với logic đã chốt tại Hub Khách hàng hoặc báo cáo.

**Drill-down:**

- `Số CARE`: mở danh sách CARE hoặc điều hướng tới tập CARE record đã lọc theo khách hàng.
- `HĐ hiệu lực / Tổng HĐ`: mở danh sách hợp đồng CARE đã lọc theo khách hàng.
- `Công nợ`: mở danh sách/chi tiết công nợ hoặc CARE Work Queue theo filter liên quan nếu sản phẩm phase hiện tại ưu tiên luồng xử lý việc.
- `Queue mở / Quá hạn`: mở Hàng đợi nhắc việc CARE với filter theo khách hàng đang chọn và trạng thái mở hoặc quá hạn tương ứng.
- `Tương tác gần nhất`: nếu CRM hiện tại hỗ trợ, cho phép mở Hub Khách hàng hoặc khu vực Interaction/Timeline tương ứng.
- `Next Contact`: nếu CRM hiện tại hỗ trợ, cho phép mở reminder/follow-up tương ứng hoặc Hàng đợi nhắc việc CARE đã lọc theo khách hàng.
- Các cột có ý nghĩa tổng hợp chỉ hỗ trợ drill-down khi người dùng có quyền mở bản ghi đích; đích drill-down phải giữ đúng data scope và filter tương ứng.

**Tìm kiếm, lọc, sắp xếp và làm mới dữ liệu:**

- Khi bật `CARE`, màn hình vẫn giữ cơ chế tìm kiếm, lọc và sắp xếp hiện có. Các cột CARE mới có thể được hỗ trợ sắp xếp nếu phase triển khai cho phép. Việc bật/tắt `CARE` không được làm mất từ khóa tìm kiếm và các bộ lọc hiện có, trừ khi có quy tắc sản phẩm riêng được chốt bổ sung.
- Khi dữ liệu CARE của khách hàng thay đổi do thay đổi hợp đồng, thay đổi công nợ, ghi nhận doanh thu, cập nhật chi phí, phát sinh hoặc đóng queue task, hoặc cập nhật tương tác/next contact, danh sách khách hàng ở `CARE view` phải phản ánh lại dữ liệu sau lần tải lại hoặc refresh kế tiếp theo cơ chế chuẩn của hệ thống.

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
3. Tự động lấy chủ nhà có hiệu lực tại `lease_start_date` từ lịch sử sở hữu của tài sản và cho phép xác nhận lại.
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
  effective_from = charge_start_date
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
5. Người dùng chọn `Kích hoạt` nếu `lease_start_date` đã đến hoặc `Xác nhận & chuyển Chờ bắt đầu` nếu `lease_start_date` ở tương lai.

Trong cùng một transaction idempotent:

- Hợp đồng chuyển `active` hoặc `pending_start` theo `lease_start_date`; không dùng `signed_date` hoặc `charge_start_date` để quyết định trạng thái.
- Toàn bộ dòng Rent Schedule Nháp hợp lệ chuyển `applied`, lưu `applied_by`, `applied_at`.
- Hợp đồng `active` chỉ sinh Expected Rent cho khoảng từ `charge_start_date` trở đi. Hợp đồng `pending_start` chưa sinh Expected chính thức cho đến khi job kích hoạt tại `lease_start_date`; nếu sau khi kích hoạt mà `charge_start_date` vẫn ở tương lai thì chưa sinh Expected Rent trước mốc đó.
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

Báo cáo phải truy ngược được theo đúng lớp dữ liệu:

```text
Expected/công nợ
  -> Expected Component chính thức
  -> Rent Schedule applied/Hợp đồng/Phụ lục

Doanh thu thực nhận/số đã thu/Actual Yield
  -> Payment Allocation active
  -> Actual recorded
  -> Expected Component chính thức
  -> Rent Schedule applied/Hợp đồng/Phụ lục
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
- CARE phải tổng hợp được tổng số hợp đồng chính thức, số hợp đồng đang hiệu lực, sắp hết hạn, đã hết hạn/chấm dứt và cho phép mở danh sách chi tiết. Hợp đồng `draft` chỉ hiển thị trong danh sách/hàng đợi Nháp riêng, không cộng vào các tổng số này.
- Chi phí dùng chung vẫn có thể phân bổ cho nhiều hợp đồng theo quy tắc phân bổ được khai báo riêng.

#### 5.7.6. Thời hạn

| Trường | Kiểu | Bắt buộc | Ghi chú |
|---|---|---:|---|
| `signed_date` | Date | Có | Ngày ký pháp lý; chỉ ghi nhận mốc ký và không dùng để kích hoạt hợp đồng, Rent Schedule, Payment Schedule hoặc Expected |
| `effective_date` | Date | Có | Ngày có hiệu lực pháp lý |
| `lease_start_date` | Date | Có | Ngày bắt đầu thuê |
| `charge_start_date` | Date | Có | Ngày đầu tiên phát sinh nghĩa vụ tiền thuê; là nguồn xác định `actual_charge_from` của kỳ đầu |
| `lease_end_date` | Date | Có | Ngày kết thúc theo hợp đồng |
| `actual_handover_date` | Date | Không | Ngày bàn giao thực tế |
| `actual_move_in_date` | Date | Không | Ngày bắt đầu sử dụng thực tế |
| `actual_termination_date` | Date | Không | Ngày kết thúc thực tế |
| `notice_period_days` | Integer | Không | Số ngày báo trước |
| `renewal_type` | Enum | Có | `none`, `manual`, `automatic`, `negotiated` |
| `renewal_notice_date` | Date tính toán | Không | Ngày bắt đầu nhắc gia hạn |

Quy tắc phân biệt và quan hệ ngày:

- `signed_date` chỉ là ngày ký pháp lý. Việc đến hoặc qua `signed_date` không tự chuyển trạng thái hợp đồng, không áp dụng Rent Schedule, không sinh Payment Schedule hoặc Expected và không làm phát sinh công nợ.
- `effective_date` là ngày văn bản có hiệu lực pháp lý; không thay thế `lease_start_date` hoặc `charge_start_date` trong logic vận hành và tính tiền.
- `lease_start_date` là ngày bắt đầu thời hạn thuê và là mốc dùng để xác định `draft -> active` hay `draft -> pending_start`.
- `charge_start_date` là ngày đầu tiên nghĩa vụ tiền thuê bắt đầu phát sinh. Ngày này độc lập với `signed_date`, `effective_date`, ngày bàn giao và ngày bắt đầu sử dụng thực tế.
- Bắt buộc thỏa `lease_start_date <= charge_start_date <= lease_end_date`.
- Khoảng từ `lease_start_date` đến trước `charge_start_date` thuộc thời hạn thuê nhưng không phát sinh Expected Rent, doanh thu thuê hoặc công nợ tiền thuê.
- Rent Schedule phải nằm trong thời hạn thuê và bao phủ đầy đủ mọi khoảng có nghĩa vụ tiền thuê từ `charge_start_date` đến `lease_end_date`, trừ khoảng được điều chỉnh bằng Phụ lục/Adjustment hợp lệ.
- Mọi API, import, form tạo/sửa, gia hạn và hợp đồng thay thế phải lưu các field ngày theo đúng tên canonical trên; không chấp nhận alias chung `start_date` hoặc `end_date` cho ngày hợp đồng.
- Khi migrate dữ liệu legacy, `start_date` chỉ được ánh xạ sang `lease_start_date` và `end_date` chỉ được ánh xạ sang `lease_end_date`; tuyệt đối không dùng `start_date` legacy làm `charge_start_date`. `charge_start_date` phải được đối chiếu từ điều khoản, Rent Schedule và kỳ Expected đầu tiên; trường hợp không xác định duy nhất phải đưa vào danh sách cần người dùng xác nhận trước khi kích hoạt hoặc sinh thêm Expected.

##### 5.7.6.1. Validation mốc ngày hợp đồng

Frontend và API đều phải kiểm tra cùng bộ quy tắc; API là nơi quyết định cuối cùng. Lỗi field hiển thị ngay dưới field, lỗi quan hệ hiển thị dưới nhóm `Thời hạn & vận hành` và focus vào field đầu tiên không hợp lệ.

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Chưa nhập ngày ký | `CONTRACT_SIGNED_DATE_REQUIRED` | `Vui lòng chọn ngày ký hợp đồng` | Dưới field Ngày ký |
| Chưa nhập ngày hiệu lực pháp lý | `CONTRACT_EFFECTIVE_DATE_REQUIRED` | `Vui lòng chọn ngày hiệu lực hợp đồng` | Dưới field Ngày hiệu lực |
| Chưa nhập ngày bắt đầu thuê | `CONTRACT_LEASE_START_DATE_REQUIRED` | `Vui lòng chọn ngày bắt đầu thuê` | Dưới field Ngày bắt đầu thuê |
| Chưa nhập ngày bắt đầu tính tiền | `CONTRACT_CHARGE_START_DATE_REQUIRED` | `Vui lòng chọn ngày bắt đầu tính tiền thuê` | Dưới field Ngày bắt đầu tính tiền |
| Chưa nhập ngày kết thúc thuê | `CONTRACT_LEASE_END_DATE_REQUIRED` | `Vui lòng chọn ngày kết thúc thuê` | Dưới field Ngày kết thúc |
| Giá trị ngày không hợp lệ | `CONTRACT_DATE_INVALID` | `Ngày đã nhập không hợp lệ. Vui lòng kiểm tra lại` | Dưới field tương ứng |
| Ngày bắt đầu tính tiền nằm ngoài thời hạn thuê | `CONTRACT_CHARGE_START_OUT_OF_LEASE_TERM` | `Ngày bắt đầu tính tiền phải nằm trong thời hạn thuê` | Dưới field Ngày bắt đầu tính tiền |
| Quan hệ các mốc ngày không thỏa quy tắc | `CONTRACT_DATE_RELATION_INVALID` | `Ngày bắt đầu thuê, ngày bắt đầu tính tiền và ngày kết thúc không hợp lệ` | Dưới nhóm Thời hạn & vận hành |

Hợp đồng `draft` được phép tạm thiếu các ngày bắt buộc khi `Lưu nháp`, nhưng UI phải đánh dấu chưa hoàn thiện. Các lỗi `*_REQUIRED` chặn `Kiểm tra & kích hoạt`, chuyển `pending_start/active`, import chính thức và API tạo/cập nhật ở chế độ hoàn tất; giá trị ngày đã được gửi nhưng sai định dạng vẫn bị từ chối ở mọi chế độ.

Thứ tự ưu tiên trả lỗi: thiếu field -> giá trị Date không hợp lệ -> `lease_start_date > lease_end_date` bằng `CONTRACT_DATE_RELATION_INVALID` -> `charge_start_date` ngoài khoảng thuê bằng `CONTRACT_CHARGE_START_OUT_OF_LEASE_TERM`. API không trả đồng thời hai error code quan hệ cho cùng một nguyên nhân.

#### 5.7.7. Điều khoản thanh toán

| Trường | Kiểu | Bắt buộc | Ghi chú |
|---|---|---:|---|
| `billing_frequency` | Enum | Có | Tháng, quý, 6 tháng, năm hoặc tùy chỉnh |
| `billing_interval` | Integer | Có điều kiện | Khoảng cách giữa các kỳ tùy chỉnh |
| `payment_timing` | Enum | Có | `in_advance`, `in_arrears` |
| `due_day` | Integer | Có | Ngày đến hạn trong kỳ |
| `first_due_date` | Date | Có | Hạn kỳ đầu |
| `currency` | Enum | Có | Đồng tiền hợp đồng |
| `proration_method` | Enum | Có | Cố định `actual_calendar_days` cho kỳ chưa trọn chu kỳ trong phase hiện tại; không cho người dùng chọn mẫu số 30 ngày, không prorate hoặc công thức tùy chỉnh |
| `grace_period_days` | Integer | Không | Số ngày sau `due_date` được phép thanh toán mà chưa bị phân loại quá hạn; mặc định `0`, không được âm |
| `late_fee_type` | Enum | Không | Cố định, phần trăm, theo ngày hoặc không phạt |
| `late_fee_value` | Decimal | Có điều kiện | Giá trị phạt |
| `payment_method` | Enum/List | Không | Phương thức thanh toán |
| `collection_bank_account_id` | ID | Không | Tài khoản nhận tiền đã phê duyệt |
| `invoice_required` | Boolean | Có | Có xuất hóa đơn không |
| `tax_included` | Boolean | Không | Metadata điều khoản giá đã gồm thuế chưa; không dùng để tính thuế trong phase hiện tại |
| `service_fee_included` | Boolean | Có | Giá trị mặc định/legacy; khi có nhiều loại phí, `contract_fee.included_in_rent` của từng dòng là nguồn áp dụng |

Giá cụ thể không lưu tại đây; phải lấy từ Rent Schedule.

Payment Schedule xác định kỳ, khoảng áp dụng và ngày đến hạn dùng chung cho tiền thuê cùng các khoản phí thu theo hợp đồng. Mỗi kỳ có thể sinh nhiều thành phần Expected nhưng chỉ có một tổng phải thu của kỳ.

Quy tắc thời gian ân hạn:

```text
collection_due_date
  = due_date + COALESCE(grace_period_days, 0)

overdue_start_date
  = collection_due_date + 1 ngày
```

- `due_date` vẫn là ngày đến hạn theo hợp đồng và không bị ghi đè.
- `collection_due_date` là ngày cuối cùng chưa bị tính quá hạn. `overdue_start_date` là ngày đầu tiên dùng để phát cảnh báo quá hạn và là thời điểm sớm nhất có thể áp dụng phạt chậm trả.
- Khi có ân hạn, `due_status = due_today` được hiểu là hôm nay chính là `collection_due_date`; giao diện vẫn phải hiển thị riêng `due_date` theo hợp đồng.
- Ân hạn không thay đổi Expected, doanh thu, số công nợ, `collection_status` hoặc ngày ghi nhận Actual.
- Khi `grace_period_days > 0`, còn công nợ và `due_date < ngày đánh giá <= collection_due_date`, giao diện hiển thị badge suy ra `Trong thời gian ân hạn`; badge này không phải trạng thái.
- Nếu nghiệp vụ không có chính sách ân hạn, lưu `grace_period_days = 0`.
- Ví dụ: `due_date = 10/08`, ân hạn `3` ngày thì hết ngày `13/08` vẫn chưa bị tính quá hạn; từ `14/08` mới có `due_status = overdue`.
- Điều khoản phạt chậm trả không tự tạo nghĩa vụ tài chính. Số tiền phạt, nếu áp dụng, vẫn phải được tạo thành Expected Component/Adjustment chính thức theo đúng luồng.

##### 5.7.7.1. Trạng thái Lịch thanh toán

Lịch thanh toán thể hiện các kỳ dự kiến theo điều khoản hợp đồng. Mỗi kỳ phải phân biệt rõ `payment_period.status`, `collection_status` và `due_status`.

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
- `collection_status = unpaid | partial | paid` phản ánh mức đã thanh toán; `due_status = not_due | due_today | overdue` phản ánh chiều thời hạn. Hai chiều này được tính trên Expected/công nợ và không lưu thay cho `payment_period.status`.
- `paid_early` chỉ là badge suy ra khi kỳ đã `paid`, có `period_paid_amount > 0` và `fully_paid_at < due_date`; không phải giá trị thứ tư của `collection_status`.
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

- Kỳ đầu bắt buộc lấy `actual_charge_from = charge_start_date`; không được lấy từ `signed_date`, `effective_date`, `lease_start_date`, ngày bàn giao, ngày nhập hệ thống hoặc ngày kích hoạt.
- Kỳ đầu chỉ được sinh khi `charge_start_date` nằm trong khoảng kỳ chuẩn đầu tiên. Nếu `charge_start_date = nominal_period_from` thì kỳ đầu là kỳ trọn chu kỳ theo chiều bắt đầu; nếu `charge_start_date > nominal_period_from` thì kỳ đầu là kỳ chưa trọn chu kỳ với `partial_period_reason = charge_start`.
- Không tạo Expected Rent có `actual_charge_from < charge_start_date`; khoảng trước `charge_start_date` không được đưa vào `actual_charge_day_count`, doanh thu thuê hoặc công nợ tiền thuê.
- Kỳ cuối dùng ngày kết thúc có hiệu lực, gồm ngày kết thúc hợp đồng, chấm dứt sớm hoặc ngày dừng nghĩa vụ được duyệt.
- Kỳ chuyển tiếp được tạo khi thay đổi điều khoản làm khoảng tính nghĩa vụ ngắn hơn kỳ chuẩn ở giữa thời hạn hợp đồng.
- Không phải mọi kỳ đầu/kỳ cuối đều là kỳ chưa trọn; chỉ đánh dấu khi khoảng tính thực tế không bao phủ toàn bộ kỳ chuẩn.
- Mọi component phải thu trong cùng kỳ chưa trọn chu kỳ sử dụng cùng một tỷ lệ prorata theo ngày dương lịch thực tế. Component có `included_in_rent = true` tiếp tục có số phải thu riêng bằng `0` và không tham gia `full_period_total`.

Cách tính bắt buộc trong phase hiện tại:

```text
nominal_period_day_count
  = DATE_DIFF_IN_CALENDAR_DAYS(nominal_period_from, nominal_period_to) + 1

actual_charge_from của kỳ đầu
  = charge_start_date

actual_charge_day_count
  = DATE_DIFF_IN_CALENDAR_DAYS(actual_charge_from, actual_charge_to) + 1

proration_ratio
  = actual_charge_day_count / nominal_period_day_count

full_period_total
  = SUM(full_period_component_amount của các component phải thu)

unrounded_suggested_total
  = full_period_total * proration_ratio

suggested_total
  = ROUND_CURRENCY(unrounded_suggested_total)
```

Quy tắc áp dụng:

- `nominal_period_day_count` và `actual_charge_day_count` đều đếm bao gồm cả ngày bắt đầu và ngày kết thúc, dựa trên ngày dương lịch trong múi giờ của hợp đồng; không tính bằng chênh lệch timestamp.
- `full_period_component_amount` là số tiền của component nếu kỳ bao phủ đủ chu kỳ, sau miễn/giảm và Adjustment `applied` hợp lệ nhưng trước prorata. `full_period_total` gồm tiền thuê, phí thu thêm, thuế/khoản thu hộ hợp lệ; component `included_in_rent = true` đóng góp `0`.
- Công thức áp dụng giống nhau cho kỳ tháng, quý, 6 tháng, năm hoặc chu kỳ tùy chỉnh. Mẫu số luôn là số ngày dương lịch thực tế của chính kỳ chuẩn, không cố định 30 ngày.
- Hệ thống tính từng `suggested_component_amount` ở độ chính xác đầy đủ bằng `full_period_component_amount * proration_ratio`, sau đó làm tròn theo currency. Nếu tổng các component đã làm tròn lệch `suggested_total`, toàn bộ chênh lệch làm tròn được cộng vào component phải thu có `full_period_component_amount` lớn nhất; nếu bằng nhau, chọn component có ID nhỏ nhất. Sau xử lý, tổng `suggested_component_amount` bắt buộc bằng `suggested_total`.
- Ví dụ kỳ tháng chuẩn từ `01/07` đến `31/07` có `nominal_period_day_count = 31`, khoảng tính tiền thực tế từ `22/07` đến `31/07` có `actual_charge_day_count = 10`. Nếu `full_period_total = 31.000.000`, hệ thống tính `suggested_total = ROUND_CURRENCY(31.000.000 / 31 * 10) = 10.000.000`.
- Không hỗ trợ phương pháp mẫu số 30 ngày, không prorate hoặc công thức prorata tùy chỉnh cho kỳ chưa trọn trong phase hiện tại. Trường hợp hợp đồng có số tiền cố định khác kết quả gợi ý vẫn đi qua bước xác nhận total, phải chọn căn cứ phù hợp và giải trình chênh lệch.

Mọi kỳ chưa trọn chu kỳ chuyển sang `total_input_required`. `suggested_total`, dữ liệu `pending` và dữ liệu `draft` chỉ phục vụ nhập liệu/đối chiếu; không được dùng làm Expected, doanh thu, công nợ, tuổi nợ, tỷ lệ thu hoặc bất kỳ KPI/tổng hợp nghiệp vụ nào. Nghĩa vụ chỉ phát sinh khi người có quyền Sửa của Hub tương ứng xác nhận total thành công.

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
| Tổng phải thanh toán | Có | Hệ thống điền sẵn `suggested_total`; giá trị phải lớn hơn hoặc bằng `0`; khi lưu Nháp ghi vào `draft_total_amount`, chỉ khi xác nhận thành công mới ghi `confirmed_total_amount` |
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
manual_correction
other
```

Khu vực so sánh phải hiển thị từng component với các cột `Đầy đủ kỳ`, `Gợi ý`, `Xác nhận` và `Chênh lệch`. Chênh lệch khác `0` phải được làm nổi bật.

Quy tắc component:

- Người nhập phải phân bổ tổng đang nhập xuống từng component. Khi lưu Nháp, hệ thống chỉ lưu `draft_total_amount` và `partial_total_draft_lines`; khi xác nhận thành công mới ghi `confirmed_total_amount` và tạo/cập nhật `expected_component` chính thức.
- Tổng số xác nhận của component bắt buộc bằng total xác nhận.
- Thành phần có `included_in_rent = true` giữ số phải thu riêng bằng `0` và không dùng để cân total.
- Component có số xác nhận bằng `0` trong khi số kỳ đầy đủ lớn hơn `0` phải có căn cứ.
- Tiền thuê, từng loại phí thu thêm và các component phải thu khác sử dụng cùng `proration_ratio`; không cho đổi phương pháp riêng theo component. Số xác nhận khác số gợi ý chỉ được xử lý như ngoại lệ có căn cứ và giải trình.

Hành động:

- `Hủy`: đóng modal, không thay đổi record.
- `Lưu nháp`: lưu `draft_total_amount` và các dòng component Nháp; kỳ vẫn `total_input_required`, `confirmed_total_amount` giữ `null`, chưa tham gia bất kỳ tính toán nghiệp vụ nào và chưa cho phân bổ Actual.
- `Xác nhận total`: validate và trong cùng transaction ghi `confirmed_total_amount`, tạo/hoàn thiện Expected Component chính thức, chuyển `total_confirmation_status = confirmed` và kỳ sang `receivable_created`, sau đó mới tính công nợ/doanh thu dự kiến, ghi audit và cập nhật badge.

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

###### 5.7.7.2.3. Ma trận trạng thái và phạm vi tính toán

| `payment_period.status` | `total_confirmation_status` | Nguồn số tiền được phép dùng | Expected/doanh thu dự kiến/công nợ | Allocation, quá hạn và KPI tài chính |
|---|---|---|---|---|
| `planned` | `null` | Chưa có | Không tính | Không cho phân bổ; không tính quá hạn/KPI |
| `generation_paused` | `null` | Chưa có | Không tính | Không cho phân bổ; không tính quá hạn/KPI |
| `total_input_required` | `pending` | Chỉ có `suggested_total` | Không tính | Không cho phân bổ; không tính quá hạn/KPI |
| `total_input_required` | `draft` | `suggested_total`, `draft_total_amount` và component Nháp | Không tính | Không cho phân bổ; không tính quá hạn/KPI |
| `receivable_created` | `confirmed` | `confirmed_total_amount` và Expected Component chính thức | Được tính | Cho phân bổ khi thỏa validation; tính `due_status`/`days_overdue` theo `collection_due_date` |
| `adjustment_required` | `adjustment_required` | Chỉ dùng Expected Component chính thức và Adjustment `applied` gần nhất; đề xuất và Adjustment Nháp bị loại | Tiếp tục tính theo giá trị hiệu lực gần nhất | Allocation và quá hạn tiếp tục theo giá trị hiệu lực; chưa dùng giá trị Nháp |
| `not_applicable` | `cancelled` | Không có nghĩa vụ | Không tính | Không cho phân bổ; không tính quá hạn/KPI |
| `locked` | `confirmed` | Giá trị chính thức đã khóa | Được tính theo giá trị đã khóa | Tiếp tục báo cáo công nợ/quá hạn; không cho thao tác thay đổi trước khi mở khóa |

Quy tắc ma trận:

- Chỉ các tổ hợp trạng thái trong bảng là hợp lệ đối với kỳ chưa trọn chu kỳ; backend phải chặn tổ hợp khác.
- `confirmed_total_amount` bắt buộc là `null` khi `total_confirmation_status = pending | draft | cancelled`. Dữ liệu đang nhập phải lưu riêng ở `draft_total_amount` và các dòng component Nháp.
- Chuyển `pending | draft -> confirmed` phải nguyên tử với việc tạo Expected Component chính thức. Không được có thời điểm total đã `confirmed` nhưng Expected chưa hoàn tất hoặc ngược lại.
- Khi một kỳ đã có Expected chính thức chuyển sang `adjustment_required`, hệ thống giữ nguyên số đang có hiệu lực cho đến khi Adjustment được áp dụng. Adjustment Nháp và total đề xuất mới không được cộng/trừ vào bất kỳ chỉ số nào.
- Badge/hàng đợi `Cần nhập total` được phép đếm record `pending` hoặc `draft` như số lượng việc cần xử lý, nhưng phải tách khỏi mọi tổng số/KPI nghiệp vụ và không được hiển thị như doanh thu hoặc công nợ.
- Chỉ được chuyển sang `locked` từ dữ liệu đã `confirmed`; không khóa kỳ `pending`, `draft` hoặc `adjustment_required`.

Chuyển trạng thái hợp lệ:

```text
planned | generation_paused
  -> total_input_required / pending

total_input_required / pending
  -> total_input_required / draft
  -> receivable_created / confirmed
  -> not_applicable / cancelled

total_input_required / draft
  -> receivable_created / confirmed
  -> not_applicable / cancelled

receivable_created / confirmed
  -> adjustment_required / adjustment_required
  -> locked / confirmed

adjustment_required / adjustment_required
  -> receivable_created / confirmed sau khi Adjustment đã được áp dụng

locked / confirmed
  -> receivable_created / confirmed sau khi mở khóa
  -> adjustment_required / adjustment_required sau khi mở khóa
```

Trường bổ sung trên `expected_period`:

- `is_partial_period`.
- `partial_period_position = first | last | transitional`.
- `partial_period_reason`.
- `nominal_period_from`, `nominal_period_to`.
- `actual_charge_from`, `actual_charge_to`.
- `nominal_day_count`, `chargeable_day_count`.
- `requires_manual_total`.
- `suggested_total`.
- `draft_total_amount`.
- `confirmed_total_amount`.
- `total_confirmation_status = pending | draft | confirmed | cancelled | adjustment_required`.
- `total_confirmed_by`, `total_confirmed_at`.
- `confirmation_reason`, `confirmation_note`.
- `total_confirmation_idempotency_key`.

Dữ liệu component khi lưu Nháp phải nằm trong `partial_total_draft_lines` hoặc vùng lưu trữ Nháp tương đương, tách khỏi `expected_component` chính thức. Chỉ transaction xác nhận total mới được tạo/hoàn thiện `expected_component` tham gia công thức.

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

Quy tắc với `charge_start_date`:

- Khoảng trước `charge_start_date` không phát sinh nghĩa vụ tiền thuê theo định nghĩa thời hạn, vì vậy không được tạo một dòng `rent_free` để biểu diễn lại chính khoảng này.
- `rent_free.effective_from` phải `>= charge_start_date`; `rent_free.effective_to` phải `<= lease_end_date` và không được trước `effective_from`.
- API phải từ chối khoảng `rent_free` giao với thời gian trước `charge_start_date`; không tự cắt khoảng hoặc ngầm chuyển ngày để tránh sai lệch điều khoản nguồn.
- Khi sinh Expected Rent, hệ thống trước tiên xác định phần nghĩa vụ từ `charge_start_date`, sau đó mới áp dụng đúng một lần ưu đãi `rent_free`/miễn giảm hợp lệ nằm trong khoảng nghĩa vụ đó.
- Không được vừa loại khoảng trước `charge_start_date` khỏi `actual_charge_day_count` vừa tiếp tục trừ `rent_free` cho cùng khoảng thời gian.

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Khoảng miễn tiền bắt đầu trước ngày tính tiền | `CONTRACT_RENT_FREE_BEFORE_CHARGE_START` | `Thời gian miễn tiền thuê không được bắt đầu trước ngày bắt đầu tính tiền` | Dưới nhóm Thời gian miễn tiền thuê |
| Khoảng miễn tiền nằm ngoài thời hạn thuê | `CONTRACT_RENT_FREE_OUT_OF_LEASE_TERM` | `Thời gian miễn tiền thuê phải nằm trong thời hạn thuê` | Dưới nhóm Thời gian miễn tiền thuê |
| Ngày kết thúc miễn tiền trước ngày bắt đầu | `CONTRACT_RENT_FREE_RANGE_INVALID` | `Khoảng thời gian miễn tiền thuê không hợp lệ` | Dưới nhóm Thời gian miễn tiền thuê |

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

- Các khoản thu ngoài tiền thuê phải lấy `fee_category_id` từ chính cây phân loại chi phí ba tầng (nhóm/loại/danh mục) đã đặc tả tại mục 2.2.3.6 và dùng chung với tab Luồng chi phí — không có danh mục phí riêng cho màn hợp đồng, không nhập tự do hoặc hard-code danh sách phí. Người dùng chọn ở cấp `loại chi phí` (`expense_type_code`), nhóm theo bảy nhóm cố định để dễ tìm; toàn bộ loại chi phí trong cây (kể cả nhóm sửa chữa/cải tạo mang tính một lần) đều hiển thị để chọn, hệ thống không tự lọc theo nhóm.
- Mỗi loại phí được thêm vào hợp đồng thành một dòng `contract_fee` và lưu tối thiểu:
  - `id`, `contract_id`.
  - `fee_category_id`: `expense_type_code` của loại chi phí đã chọn trong cây phân loại chi phí.
  - `fee_name_snapshot`: tên loại chi phí tại thời điểm thêm vào hợp đồng.
  - `is_fixed_amount`: Boolean, bắt buộc — phí có mức mặc định cố định theo tháng hay số phải thu biến động từng tháng.
  - `amount`: mức phí áp dụng cho mỗi kỳ thanh toán; chỉ bắt buộc và chỉ được sử dụng khi `is_fixed_amount = true`.
  - `effective_from`, `effective_to`: mặc định theo thời hạn tính tiền của hợp đồng.
  - `billing_frequency`, `due_rule`: mặc định kế thừa Payment Schedule của hợp đồng.
  - `included_in_rent`: phí đã bao gồm trong giá thuê hay phải thu thêm; chỉ áp dụng khi `is_fixed_amount = true`.
  - `status`, `note`, `created_by`, `created_at`.
- Các loại phí được thu theo cùng kỳ thanh toán của tiền thuê. Ngày hiệu lực, chu kỳ và ngày đến hạn kế thừa từ hợp đồng/Payment Schedule, trừ khi có Adjustment hoặc Phụ lục hợp lệ quy định khác.
- Nếu `is_fixed_amount = true`:
  - Nếu `included_in_rent = true`, phí chỉ được hiển thị để thuyết minh cơ cấu giá, có số phải thu riêng bằng `0`, không cộng thêm vào tổng Expected và không được phân bổ Actual riêng.
  - Nếu `included_in_rent = false`, hệ thống sinh một thành phần Expected riêng cho loại phí theo đúng `amount` mỗi kỳ và cộng thành phần đó vào tổng phải thu của kỳ.
- Nếu `is_fixed_amount = false`:
  - `contract_fee` chỉ khai báo loại chi phí đang áp dụng cho hợp đồng, không nhập `amount` và không tự sinh Expected Component từ chính dòng `contract_fee` này. `included_in_rent` luôn bằng `false` (phí biến động không thể coi là đã gồm trong giá thuê cố định).
  - Số phải thu thực tế của từng tháng phải được nhập tại tab Luồng chi phí của CARE tương ứng, dùng đúng cơ chế đã đặc tả tại [CARE-SPEC-UPDATE-LUONG-CHI-PHI.md](CARE-SPEC-UPDATE-LUONG-CHI-PHI.md): bản ghi chi phí có phạm vi `Riêng`, bên chịu `Khách chịu`, đúng `care_expense_line_id` khớp `fee_category_id` của `contract_fee` này, và gắn đúng hợp đồng này sẽ tự sinh một Expected Component riêng ở các kỳ dòng tiền khớp ngày hiệu lực của bản ghi.
  - Vì `fee_category_id` trên hợp đồng và `care_expense_line_id` chọn khi nhập tại Luồng chi phí cùng tham chiếu một cây phân loại chi phí duy nhất, việc đối chiếu là tự động theo ID; không còn hai danh mục độc lập cần khớp thủ công theo tên.
  - Ngừng sử dụng (`status = inactive`) một `contract_fee` không mặc định không tự động hủy các bản ghi Luồng chi phí đã tạo cho hợp đồng đó; người dùng phải hủy riêng nếu không còn áp dụng.
- Không được thêm trùng cùng `fee_category_id` trong một hợp đồng.
- Việc đổi tên nhóm/loại/danh mục trong cây phân loại chi phí là thao tác quản trị hệ thống (mục 2.2.3.6, dòng 883: người dùng thường không được đổi trực tiếp) và không làm thay đổi `fee_name_snapshot`/điều khoản lịch sử đã lưu trên hợp đồng.
- Người dùng được chọn phạm vi điều chỉnh phí là `Chỉ kỳ này` hoặc `Từ kỳ này trở đi`. Thay đổi phải tạo Adjustment có lý do, ngày hiệu lực và audit.
- Với kỳ chưa có Actual, Adjustment được dùng để tính lại thành phần và tổng phải thu sau điều chỉnh. Với kỳ đã có Actual hoặc đã khóa, không sửa số gốc; chỉ tạo Adjustment tăng/giảm và không ghi đè allocation còn hiệu lực. Adjustment giảm bị chặn nếu làm Expected sau điều chỉnh nhỏ hơn Payment Allocation `active`.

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

- Nút `Gia hạn` chỉ hiển thị khi hợp đồng đang `active` hoặc `expiring`, còn không quá một tháng đến `lease_end_date` và chưa có hợp đồng gia hạn con ở trạng thái `draft`, `pending_start` hoặc `active`.
- Nhấp `Gia hạn` mở form Tạo Hợp đồng mới và tự gắn `parent_contract_id`, `replaces_contract_id`, `care_record_id`, `product_id` cùng hợp đồng gốc.
- Form kế thừa có kiểm soát loại hợp đồng, chủ nhà, người thuê, phạm vi thuê, lịch giá, lịch thanh toán, phí và điều khoản còn áp dụng. Người dùng phải kiểm tra và được phép sửa dữ liệu của hợp đồng mới trước khi lưu.
- `lease_start_date` của hợp đồng mới mặc định bằng ngày liền sau `lease_end_date` của hợp đồng cũ và không cho chọn ngày sớm hơn. `lease_end_date` của hợp đồng mới để trống để người dùng nhập; đây là field bắt buộc trước khi đưa hợp đồng vào trạng thái `pending_start`.
- `charge_start_date` của hợp đồng gia hạn mặc định bằng `lease_start_date` mới. Người dùng được chọn ngày muộn hơn khi điều khoản có khoảng chưa tính tiền đầu kỳ, nhưng không được chọn trước `lease_start_date` hoặc sau `lease_end_date`.
- `Lưu nháp` giữ hợp đồng mới ở `draft`. Hợp đồng Nháp không tự chuyển trạng thái khi hợp đồng cũ hết hạn và không sinh Payment Schedule hoặc Expected chính thức.
- Khi người dùng hoàn tất form và chọn `Tạo hợp đồng`, hợp đồng mới chuyển `pending_start` - Chờ bắt đầu. Trạng thái này chưa sinh kỳ chính thức trước ngày bắt đầu.
- Khi hợp đồng cũ đến hết `lease_end_date`, job hệ thống chuyển hợp đồng cũ sang `expired`; tại đầu ngày `lease_start_date`, hợp đồng gia hạn `pending_start` tự chuyển `active`. Payment Schedule được lập theo điều khoản mới, nhưng Expected Rent đầu tiên chỉ được tính từ `charge_start_date`; chỉ khi `charge_start_date = lease_start_date` thì nghĩa vụ tiền thuê mới nối tiếp hợp đồng cũ không có khoảng trống.
- Trước khi tự kích hoạt, hệ thống phải kiểm tra lại master data, file hợp đồng đã xác minh, Rent Schedule, Payment Schedule và các field bắt buộc. Nếu không hợp lệ, giữ `pending_start`, không sinh kỳ và tạo cảnh báo/tác vụ cho người phụ trách.
- Chỉ một hợp đồng gia hạn được phép ở `pending_start` hoặc `active` cho cùng một hợp đồng gốc. Request tạo và job kích hoạt phải idempotent.

Quy tắc chấm dứt hợp đồng:

- Không cung cấp nút `Chấm dứt` riêng tại Hub. Người dùng có `care_contract.update` mở màn Sửa Hợp đồng và đổi trạng thái từ `active` hoặc `expiring` sang `terminated` - Chấm dứt hợp đồng.
- Người dùng bắt buộc nhập ngày chấm dứt; ngày này không được trước `lease_start_date` hoặc sau `lease_end_date` hiện tại.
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
cancelled             = Hủy trước hiệu lực
replaced              = Được hợp đồng khác thay thế
```

Không được chuyển `active/pending_start` nếu thiếu master data, file hợp đồng đã xác minh, `rent_schedule_validation_status = valid`, chu kỳ/hạn thanh toán hoặc field bắt buộc. Số lượng hợp đồng hiện có, thời gian trùng nhau và mô tả phạm vi thuê không phải điều kiện chặn kích hoạt.

Quy tắc chuyển trạng thái từ Nháp:

- Người thao tác phải có `care_contract.update` và đúng data scope; không có quyền kích hoạt/phê duyệt riêng.
- `lease_start_date` đã đến: `draft -> active`; trạng thái hợp đồng không phụ thuộc `signed_date` hoặc `charge_start_date`.
- `lease_start_date` ở tương lai: `draft -> pending_start`.
- Hợp đồng `active` có `charge_start_date` ở tương lai vẫn chưa phát sinh Expected Rent hoặc công nợ tiền thuê cho đến ngày đó.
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


Audit trước/sau là bắt buộc khi thay đổi tài sản, các bên, đối tác, thời hạn, thanh toán, đặt cọc, trách nhiệm chi phí hoặc trạng thái. Đối với thời hạn, audit phải lưu riêng `signed_date`, `effective_date`, `lease_start_date`, `charge_start_date` và `lease_end_date`; không gộp các mốc này thành một field ngày bắt đầu/kết thúc chung.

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
  - `source_type = user | contract_event | system` và `source_id` nếu có.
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
9. Mọi bản ghi có trạng thái `draft` hoặc dữ liệu nháp chưa lưu phải bị loại khỏi toàn bộ phép tính nghiệp vụ: Expected, doanh thu dự kiến/thực nhận, công nợ, số đã thu, tuổi nợ, tỷ lệ thu, Yield, dashboard, báo cáo và tổng số nghiệp vụ.
10. Bản Nháp chỉ được hiển thị trong danh sách/hàng đợi xử lý với nhãn và số đếm riêng. Số đếm workflow/technical này không được trộn vào tổng số hợp đồng, kỳ, tài liệu, doanh thu, công nợ hoặc KPI chính thức.
11. Hệ thống được phép chạy validation kỹ thuật và hiển thị preview ngay trong màn nhập Nháp để hỗ trợ người dùng hoàn thiện dữ liệu. Kết quả này phải được gắn nhãn `Nháp/Xem trước`, không tạo dữ liệu tài chính chính thức và không được dùng trong bất kỳ phép tính nghiệp vụ nào.
12. Mọi chỉ số doanh thu thực nhận, số đã thu, tỷ lệ thu, `collection_status`, Actual Yield và doanh thu thuần chỉ được lấy từ Payment Allocation có `status = active`, Actual nguồn có `record_status = recorded`, Expected Component đích là bản ghi chính thức và kỳ đủ điều kiện tính.
13. Công nợ chỉ được giảm bởi đúng tập Payment Allocation còn hiệu lực tại quy tắc 12. Allocation `reversed`, Actual chưa phân bổ hoặc Actual chỉ mới `recorded` không được tính là doanh thu, số đã thu và không làm giảm công nợ.
14. Tổng tiền của Actual `recorded` được phép hiển thị riêng dưới tên `recorded_cash_received` để đối soát tiền đã vào. Đây không phải doanh thu thực nhận, số đã thu của Expected hoặc đầu vào giảm công nợ.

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
- Tổng Payment Allocation `active`.
- Số còn nợ.
- Số ngày quá hạn.
- `collection_status`, `due_status` và các badge suy ra.

```text
component_adjustments
  = SUM(cashflow_adjustment_lines
        WHERE adjustment.status = applied)

component_paid_amount
  = SUM(payment_allocations.amount
        WHERE payment_allocation.status = active
        AND actual.record_status = recorded
        theo expected_component_id)

component_outstanding
  = MAX(0, component_original_amount + component_adjustments - component_paid_amount)

period_outstanding
  = SUM(component_outstanding của Expected Component chính thức trong kỳ đủ điều kiện tính)

days_overdue
  = max(0, ngày đánh giá - collection_due_date), nếu component_outstanding > 0
```

Trong toàn bộ công thức tài chính, `kỳ đủ điều kiện tính` là kỳ có dữ liệu chính thức ở trạng thái `receivable_created / confirmed`, `locked / confirmed`, hoặc `adjustment_required / adjustment_required` đang tiếp tục dùng giá trị hiệu lực gần nhất theo ma trận tại mục 5.7.7.2.3. Các kỳ `planned`, `generation_paused`, `pending`, `draft` và `cancelled` luôn bị loại.

Hệ thống áp dụng bất biến `0 <= component_paid_amount <= component_final_amount`. Mọi thao tác có thể làm số đã phân bổ lớn hơn nghĩa vụ phải bị chặn trước khi ghi dữ liệu. Hệ thống không tạo công nợ âm, credit balance hoặc trạng thái trả thừa.

`collection_status` phải được tính theo từng thành phần, sau đó tổng hợp lên kỳ, hợp đồng, tài sản, chủ nhà hoặc dashboard. `due_status` được tính theo kỳ vì các thành phần trong cùng Payment Period dùng chung hạn thanh toán.

### 6.0.4. Thời gian trống và hiệu quả tài sản

Occupancy Timeline phải lưu đầy đủ thời gian tài sản thực tế ở trạng thái `Vacancy`, bao gồm khoảng trống giữa các hoạt động cho thuê. Khoảng thời gian giữa hai hợp đồng không mặc nhiên là `Vacancy` nếu tài sản vẫn có hợp đồng hoặc hoạt động cho thuê khác.

Các chỉ số tối thiểu ở cấp tài sản:

```text
available_property_days = số ngày trong kỳ - số ngày Pause
occupied_property_days  = số ngày Occupied trong kỳ
vacancy_property_days   = số ngày Vacancy trong kỳ
occupancy_rate          = occupied_property_days / available_property_days
vacancy_rate            = vacancy_property_days / available_property_days
allocated_rental_revenue_of_property
  = SUM(payment_allocations.amount
        WHERE payment_allocation.status = active
        AND actual.record_status = recorded
        AND expected_component là thành phần doanh thu thuê chính thức
        thuộc kỳ đủ điều kiện tính và tài sản/phạm vi báo cáo)

actual_yield
  = allocated_rental_revenue_of_property / giá trị tài sản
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
- Các loại phí đã gắn từ cây phân loại chi phí (mục 2.2.3.6).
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
  = SUM(component_final_amount của Expected Component chính thức thuộc kỳ đủ điều kiện tính)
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
  = SUM(payment_allocations.amount
        WHERE payment_allocation.status = active
        theo actual_id)

allocation_status =
  unallocated          nếu allocated_amount = 0
  partially_allocated  nếu 0 < allocated_amount < actual_recorded_amount
  fully_allocated      nếu allocated_amount = actual_recorded_amount
```

#### 6.2.4. Công thức công nợ

```text
component_paid_amount
  = SUM(payment_allocations.amount
        WHERE payment_allocation.status = active
        AND actual.record_status = recorded
        theo expected_component_id)

component_outstanding
  = MAX(0, component_original_amount
      + component_adjustments
      - component_paid_amount)

period_paid_amount
  = SUM(component_paid_amount của Expected Component chính thức thuộc kỳ đủ điều kiện tính)

period_outstanding
  = SUM(component_outstanding của Expected Component chính thức trong kỳ đủ điều kiện tính)

period_collection_rate
  = period_paid_amount / period_total_expected
    nếu period_total_expected > 0; ngược lại hiển thị N/A
```

Hai chiều trạng thái của kỳ:

```text
collection_status =
  unpaid   nếu period_paid_amount = 0 và period_outstanding > 0
  partial  nếu period_paid_amount > 0 và period_outstanding > 0
  paid     nếu period_outstanding = 0

due_reference_date =
  DATE(fully_paid_at) nếu collection_status = paid
  ngày đánh giá       nếu collection_status = unpaid | partial

due_status =
  not_due   nếu due_reference_date < collection_due_date
  due_today nếu due_reference_date = collection_due_date
  overdue   nếu due_reference_date > collection_due_date

paid_early_badge =
  true nếu collection_status = paid
       và period_paid_amount > 0
       và fully_paid_at < due_date

in_grace_period_badge =
  true nếu collection_status != paid
       và grace_period_days > 0
       và due_date < ngày đánh giá <= collection_due_date
```

- Nhãn hiển thị của `collection_status`: `unpaid = Chưa thu`, `partial = Thu một phần`, `paid = Đã thu đủ`.
- Ở cấp Expected Component, áp dụng cùng ba giá trị theo `component_paid_amount` và `component_outstanding`; trạng thái kỳ được tổng hợp từ toàn bộ component chính thức theo công thức trên.
- Khi kỳ còn nợ, nhãn của `due_status` là `not_due = Chưa quá hạn`, `due_today = Đến hạn hôm nay`, `overdue = Quá hạn`.
- Khi kỳ đã `paid`, hiển thị theo nghĩa lịch sử: `not_due = Đã thanh toán trong hạn`, `due_today = Đã thanh toán vào hạn cuối`, `overdue = Đã thanh toán trễ`.
- `fully_paid_at` là thời điểm sớm nhất mà việc xác nhận Expected chính thức, Payment Allocation `active` hoặc Adjustment `applied` làm `period_outstanding = 0`; nếu đảo phân bổ hoặc Adjustment làm phát sinh lại công nợ thì trạng thái, mốc này và badge phải được tính lại.
- `paid_early` và `in_grace_period` là badge suy ra, không được lưu hoặc sử dụng như giá trị cạnh tranh trong `collection_status` hay `due_status`.
- Kỳ không đủ điều kiện tính theo mục 5.7.7.2.3 không được tính hai trạng thái này. `cancelled` thuộc `payment_period.status`/`total_confirmation_status`, không thuộc `collection_status`.
- `due_status` không tự cho biết kỳ còn nợ hay không; phải đọc cùng `collection_status`. Tổng công nợ quá hạn, cảnh báo và danh sách thu hồi chỉ lấy kỳ có `due_status = overdue` và `period_outstanding > 0`; kỳ `paid + overdue` chỉ phục vụ lịch sử thanh toán trễ.

Không được đánh dấu kỳ là `paid` nếu còn bất kỳ thành phần bắt buộc nào có `component_outstanding > 0`.

Không có trạng thái `overpaid` hoặc `credit_to_resolve`. Nếu `component_paid_amount > component_final_amount`, dữ liệu không hợp lệ và thao tác tạo ra tình trạng đó phải bị chặn; hệ thống không lưu số dư thừa.

Kỳ có `total_confirmation_status = pending | draft | cancelled` không tham gia các công thức công nợ, doanh thu, tuổi nợ hoặc KPI. Chỉ kỳ `confirmed` với Expected Component chính thức mới được tính từ `confirmed_total_amount`; kỳ `adjustment_required` tiếp tục dùng giá trị đã xác nhận/áp dụng gần nhất và loại toàn bộ đề xuất/Adjustment Nháp. Trạng thái xác nhận total kỳ chưa trọn chu kỳ là nghiệp vụ riêng, không phải phê duyệt Actual.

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

- `draft`: được sửa, xóa hoặc áp dụng; không ảnh hưởng Expected, doanh thu, công nợ, KPI, dashboard hoặc báo cáo.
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
| `source_care_expense_entry_id` | Không | Bản ghi tab `Luồng chi phí` là căn cứ điều chỉnh, theo mục 6.3.5.3 |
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
| Luồng chi phí liên quan | Mã bản ghi `Luồng chi phí` đã gắn kèm tên dòng chi phí và số tiền của bản ghi đó; hiển thị `—` khi Adjustment không gắn bản ghi nào (mục 6.3.5.3) |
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
- Số đã thu từ Payment Allocation `active`.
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
| Luồng chi phí liên quan | `source_care_expense_entry_id` | Không | Chọn bản ghi tab `Luồng chi phí` là căn cứ điều chỉnh; xem quy tắc tại mục 6.3.5.3 |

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
| Payment Allocation `active` | Giá trị hiện tại | Không đổi | Giá trị hiện tại |
| Công nợ | Giá trị hiện tại | Tăng/giảm | Công nợ dự kiến |
| `collection_status` | Trạng thái hiện tại | — | Trạng thái dự kiến |
| `due_status` | Trạng thái hiện tại | — | Trạng thái dự kiến |

Khu vực này chỉ giúp người dùng kiểm tra khi nhập, không phải một màn preview riêng và không ghi dữ liệu.

Hành động:

- `Hủy`: đóng màn; nếu form đã thay đổi thì yêu cầu xác nhận mất dữ liệu.
- `Lưu nháp`: lưu `draft`, không cập nhật Expected hoặc công nợ.
- `Áp dụng`: validate và mở modal `Xác nhận áp dụng Adjustment`.

##### 6.3.5.3. Liên kết Luồng chi phí (`source_care_expense_entry_id`)

Field `Luồng chi phí liên quan` cho phép gắn Adjustment với đúng bản ghi chi phí ở tab `Luồng chi phí` được dùng làm căn cứ điều chỉnh, phục vụ truy vết hai chiều giữa chi phí và dòng tiền.

- Field **không bắt buộc**. Adjustment không gắn bản ghi chi phí nào vẫn hợp lệ; giá trị mặc định là `Không gắn bản ghi chi phí`.
- Danh sách chọn chỉ liệt kê bản ghi chi phí thuộc đúng CARE của kỳ, có `record_status = active`, và thỏa một trong hai điều kiện:
  - `scope = rieng` với `contract_id` trùng hợp đồng của kỳ đang điều chỉnh, hoặc
  - `scope = chung` (chi phí toàn tài sản).
- Không liệt kê bản ghi `scope = rieng` thuộc hợp đồng khác, để tránh gắn nhầm căn cứ sang hợp đồng không liên quan.
- Mỗi option hiển thị tối thiểu `care_expense_entry_id`, tên dòng chi phí, kỳ chi phí (nếu có) và số tiền, giúp người dùng đối chiếu nhanh với mã ghi trong nhắc việc.
- Khi danh sách rỗng, field bị vô hiệu hóa kèm dòng gợi ý nêu rõ lý do; không chặn việc lưu Adjustment.
- Liên kết này **chỉ mang tính truy vết**: không tự tính, không tự điền `amount`, không tự sinh hoặc thay đổi Expected Component, và không ràng buộc số tiền Adjustment phải bằng số tiền bản ghi chi phí. Người dùng tự chịu trách nhiệm nhập đúng số tiền và lý do.
- Giá trị được lưu vào `source_care_expense_entry_id` và hiển thị lại ở:
  - màn/tab Danh sách Adjustment: cột riêng `Luồng chi phí liên quan` theo mục `6.3.4`, hiển thị mã bản ghi kèm tên dòng chi phí và số tiền của bản ghi, `—` khi không gắn;
  - màn Chi tiết Adjustment và lịch sử kỳ dòng tiền: dạng `Căn cứ: {mã bản ghi}`.
- Mọi nơi hiển thị đều có link mở bản ghi chi phí khi người dùng có quyền và đúng data scope. Nếu bản ghi nguồn không còn nằm trong phạm vi dữ liệu người dùng được xem, chỉ hiển thị mã, không làm lộ thông tin ngoài scope.
- Adjustment sửa sai (mục `6.3.9`) kế thừa `source_care_expense_entry_id` của Adjustment gốc làm giá trị mặc định; người dùng được đổi trước khi lưu.
- Hủy bản ghi chi phí nguồn **không** làm thay đổi hoặc vô hiệu Adjustment đã tạo; Adjustment đã áp dụng vẫn bất biến theo quy tắc chung. Giao diện chỉ hiển thị trạng thái bản ghi chi phí nguồn để người dùng biết.

Đây là field phục vụ trực tiếp luồng xử lý nhắc việc `TENANT_PAID_OWNER_COST` tại [CARE-SPEC-UPDATE-NHAC-VIEC-VA-TAC-VU.md](CARE-SPEC-UPDATE-NHAC-VIEC-VA-TAC-VU.md) mục `1.9`: người dùng mở nhắc việc, đọc mã chi phí trong mô tả, vào tab `Dòng tiền` tạo Adjustment giảm và chọn lại đúng mã đó ở field này để khép vòng truy vết.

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
8. Tính lại công nợ, `collection_status`, `due_status` và badge suy ra.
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

- Tab Dòng tiền tại CARE hiển thị danh sách kỳ, hạn thu, Expected hiện hành, Payment Allocation `active`, còn phải thu, `payment_period.status`, `collection_status`, `due_status`, badge suy ra và hành động.
- `Chi tiết` mở kỳ đã chọn và giữ ngữ cảnh CARE, tài sản, hợp đồng, người thuê và đồng tiền.
- `Chi tiết & phân bổ` mở màn chi tiết và chọn sẵn tab `Actual & phân bổ`.
- Màn chi tiết gồm các tab: `Thành phần Expected`, `Actual & phân bổ`, `Adjustment`, `Lịch sử giao dịch`, `Đối soát & khóa`.
- Header hiển thị mã CARE, hợp đồng, người thuê, kỳ, `due_date`, `collection_due_date` nếu có ân hạn, đồng tiền, `collection_status`, `due_status`, badge suy ra, trạng thái đối soát và trạng thái khóa.
- KPI gồm Expected hiện hành, Payment Allocation `active` và còn phải thu. Actual chưa phân bổ không được tính là đã thu của kỳ.

#### 6.4.2. Tab Thành phần Expected

Mỗi `expected_component` hiển thị loại thành phần, căn cứ sinh, Expected gốc, Adjustment đã áp dụng, Expected hiện hành, Payment Allocation `active`, còn phải thu và `collection_status` của component; `due_status` hiển thị ở cấp kỳ.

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
  = SUM(payment_allocations.amount
        WHERE payment_allocation.status = active
        AND actual_id = actual đang xem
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
  = actual_recorded_amount
    - SUM(payment_allocations.amount
          WHERE payment_allocation.status = active)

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
6. Tính lại tổng đã phân bổ, số chưa phân bổ, `allocation_status` của Actual, công nợ, `collection_status`, `due_status` và badge suy ra.
7. Ghi audit và phát sự kiện cập nhật các màn liên quan.

Một dòng lỗi thì không lưu dòng nào. Request phải có idempotency key để retry hoặc bấm lặp không tạo allocation trùng.

Sau khi lưu, cập nhật tab Dòng tiền, Công nợ, KPI CARE và báo cáo; thông báo tổng tiền, số dòng đích và số Actual còn dư.

#### 6.4.9. Công thức và trạng thái

```text
actual_unallocated_amount
  = actual_recorded_amount
    - SUM(payment_allocations.amount
          WHERE payment_allocation.status = active)

component_paid_amount
  = SUM(payment_allocations.amount
        WHERE payment_allocation.status = active
        AND actual.record_status = recorded
        theo expected_component_id)

component_outstanding
  = MAX(0, component_final_amount - component_paid_amount)

period_outstanding
  = SUM(component_outstanding của Expected Component chính thức trong kỳ đủ điều kiện tính)
```

- `collection_status` và `due_status` phải được tính lại theo mục 6.2.4 sau mỗi lần phân bổ, đảo phân bổ hoặc áp dụng Adjustment.
- Badge `paid_early` chỉ hiển thị khi `collection_status = paid`, `period_paid_amount > 0` và `fully_paid_at < due_date`; không phải trạng thái thứ tư.
- Badge `in_grace_period` chỉ hiển thị khi kỳ còn nợ và đang nằm sau `due_date` nhưng chưa qua `collection_due_date`.
- Không cho áp dụng Adjustment làm Expected thấp hơn số đã phân bổ. Hệ thống không tạo `credit_to_resolve`, không tự chuyển tiền và không lưu khoản thừa.

#### 6.4.10. Đảo Payment Allocation

Không sửa hoặc xóa Payment Allocation còn hiệu lực. `Đảo phân bổ` mở modal hiển thị Actual nguồn, Expected Component đích, số tiền và bắt buộc nhập lý do; chứng từ bổ sung không bắt buộc.

Khi xác nhận, hệ thống:

1. Tạo bản ghi đảo liên kết allocation gốc.
2. Hoàn số tiền về số dư chưa phân bổ của Actual.
3. Tăng lại công nợ của Expected Component.
4. Tính lại `allocation_status` của Actual, `collection_status`, `due_status` và badge suy ra.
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
- Sau phân bổ hoặc đảo phân bổ, Actual, Expected, công nợ, `collection_status`, `due_status`, badge suy ra, KPI và lịch sử phải đồng nhất.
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

- Không có `care.view`: ẩn menu CARE, Danh sách CARE, link mở Hub CARE, toàn bộ Section CARE tại Hub Hàng hóa, khối 9 tab CARE (`Tổng hợp thông tin`, `CARE`, `Hợp đồng`, `Dòng tiền`, `Tổng chi`, `Công nợ`, `Tác vụ`, `Nhắc việc`, `Ghi chú`) cùng Section `Đối tác CARE` tại Hub Khách hàng, và các cột CARE của chế độ `CARE view` tại Danh sách khách hàng (mục 2.6); truy cập URL/API trực tiếp phải trả lỗi không đủ quyền.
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

Dashboard phase hiện tại sử dụng `total_care_cost` từ các bản ghi chi phí đủ điều kiện thuộc bảy nhóm cố định trong cây `Nhóm -> Loại -> Danh mục` tại tab `Chi phí` để tính `net_rental_revenue`. Báo cáo nhà cung cấp, kỳ phải trả hoặc Actual/Expected Expense vẫn thuộc backlog.


### 10.2. Dòng tiền - Cashflow

Câu hỏi cần trả lời:

> Tiền thực tế đang vào, đang ra và hiện còn lại bao nhiêu?

Chỉ số tối thiểu:

- Thu nhập dự kiến theo hợp đồng - Expected Income.
- Doanh thu thực nhận đã phân bổ - Actual Income.
- Tiền đã ghi nhận vào tài khoản để đối soát - Recorded Cash Received.
- Công nợ phải thu.

Công thức tham chiếu:

```text
expected_income
  = SUM(component_final_amount của Expected Component chính thức
        thuộc kỳ đủ điều kiện tính)

recorded_cash_received
  = SUM(actual.amount
        WHERE actual.record_status = recorded)

actual_income
  = SUM(payment_allocations.amount
        WHERE payment_allocation.status = active
        AND actual.record_status = recorded
        AND expected_component là bản ghi chính thức thuộc kỳ đủ điều kiện tính)

receivable
  = SUM(MAX(0, component_final_amount
      - SUM(payment_allocations.amount
            WHERE payment_allocation.status = active
            AND actual.record_status = recorded
            theo expected_component_id)))
```

- `expected_income` là nghĩa vụ dự kiến từ Expected chính thức sau Adjustment `applied`; đây không phải doanh thu thực nhận.
- `actual_income`, số đã thu, tỷ lệ thu, `collection_status`, Actual Yield và phần làm giảm `receivable` phải dùng cùng tập Payment Allocation `active` từ Actual `recorded`.
- `recorded_cash_received` chỉ phục vụ đối soát tiền đã vào. Phần chưa phân bổ không được gọi là doanh thu/số đã thu và không làm giảm công nợ.
- Mỗi báo cáo phải ghi rõ chiều thời gian dùng để nhóm Allocation, ví dụ `transaction_date` cho dòng tiền vào hoặc kỳ doanh thu của Expected nguồn cho doanh thu theo kỳ; việc chọn chiều thời gian không thay đổi tập Allocation hợp lệ.
Mọi truy vấn báo cáo phải loại record có `status = draft`, kỳ có `total_confirmation_status = pending | draft | cancelled`, dữ liệu nháp chưa lưu và giá trị `suggested_total`. Quy tắc này không mặc nhiên loại trạng thái hợp lệ khác có tên chứa `pending`, như hợp đồng `pending_start`. Dữ liệu Nháp chỉ được hiển thị trong báo cáo/hàng đợi kiểm soát riêng, không cộng vào tổng/KPI chính thức.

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
gross_yield = allocated_rental_revenue_of_property trong năm / giá trị tài sản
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

- Báo cáo Cashflow phải tách `recorded_cash_received` để đối soát tiền vào khỏi `actual_income`/số đã thu được tính bằng Payment Allocation `active`; không dùng toàn bộ Actual `recorded` làm doanh thu hoặc giảm công nợ.
- Báo cáo kế hoạch phải ghi rõ sử dụng Expected.
- Mọi chỉ số tiền và số lượng nghiệp vụ chỉ lấy từ bản ghi đã có hiệu lực theo trạng thái của từng loại; loại record có `status = draft`, kỳ có `total_confirmation_status = pending | draft | cancelled` và dữ liệu nháp chưa lưu. Không loại một trạng thái hợp lệ chỉ vì tên có chứa `pending`. Nếu cần theo dõi Nháp, hiển thị thành chỉ số workflow riêng và không trộn vào KPI chính thức.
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

- Mọi thao tác xóa đối tượng dữ liệu nghiệp vụ phải là xóa mềm theo mục 2.0; không xóa vật lý record bằng bất kỳ giao diện hoặc kênh tích hợp nào.
- Không cho phép đối tác truy cập trực tiếp CRM, CARE, database hoặc API nội bộ.
- Mọi dữ liệu tài chính phải có audit trail.
- Các bản ghi đã đối soát hoặc đã phát sinh Actual không được sửa/xóa trực tiếp.
- Thay đổi phải thực hiện qua Adjustment hợp lệ hoặc quy trình hủy/điều chỉnh tương ứng; không sửa/xóa trực tiếp dữ liệu tài chính đã phát sinh.
- Hệ thống phải hỗ trợ phân quyền đến hành động và phạm vi dữ liệu.
- Quan hệ đối tác phải tham chiếu List khách hàng và không tạo bản sao master data khách hàng.

## 12. Quản lý hợp đồng thuê theo ba cấp độ

### 12.1. Phân loại hợp đồng

CARE phải hỗ trợ ba loại hợp đồng thuê. Loại hợp đồng quyết định bộ trường, quy tắc kiểm tra và mẫu màn hình, nhưng không làm thay đổi các nguyên tắc chung về master data, Rent Schedule, Payment Schedule, Expected/Actual Cashflow và audit. Cây chi phí cố định ba tầng gồm bảy nhóm và các dòng chi phí tại nút lá áp dụng ở cấp CARE; điều khoản chi phí chi tiết theo hợp đồng chưa áp dụng trong phase hiện tại.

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
- Hợp đồng `Chờ bắt đầu`: `Hub`; cho phép mở Sửa để hoàn thiện dữ liệu nhưng không đổi `lease_start_date` nối tiếp nếu việc đổi làm chồng lấn hợp đồng cũ.
- Hợp đồng `Đang hiệu lực`: `Hub` dùng `care_contract.view`; `Sửa`, `Tạo phụ lục/Adjustment` dùng `care_contract.update`; `Tạo hợp đồng thay thế` dùng `care_contract.create`. `Gia hạn` chỉ hiển thị khi có `care_contract.update` và còn không quá một tháng đến ngày kết thúc.
- Hợp đồng `Sắp hết hạn`: ưu tiên hành động `Gia hạn` nếu chưa có hợp đồng gia hạn con.
- Hợp đồng `Hết hạn`/`Đã chấm dứt`: `Hub`, xem lịch sử và `Tạo hợp đồng thay thế`; không cho sửa dữ liệu nghiệp vụ hoặc xóa cứng. Công nợ, cọc, tài liệu và audit còn lại tiếp tục được theo dõi trên chính hợp đồng.
- Các hành động có thể được đặt trong menu mở rộng nhưng tên hành động và ảnh hưởng phải rõ ràng.

Quy tắc xóa hợp đồng Nháp:

- Nút `Xóa` chỉ xuất hiện khi hợp đồng ở trạng thái Nháp và người dùng có `care_contract.delete`.
- Khi nhấp `Xóa`, hệ thống phải mở modal xác nhận; không xóa ngay.
- Modal hiển thị mã hợp đồng, Hàng hóa và cảnh báo ảnh hưởng; có hai hành động `Hủy` và `Xác nhận xóa`.
- Chỉ cho xóa khi hợp đồng chưa phát sinh Expected/Actual, công nợ, Adjustment/Phụ lục, tài liệu đã xác minh hoặc tác vụ hệ thống đang xử lý.
- Khi đủ điều kiện, thao tác `Xác nhận xóa` chỉ xóa mềm hợp đồng Nháp và lưu tombstone theo mục 2.0; không xóa vật lý record.
- Xóa hợp đồng Nháp không được xóa CARE record hoặc các hợp đồng khác của cùng Hàng hóa.
- Hợp đồng đã kích hoạt không được thực hiện hành động xóa; phải sử dụng quy trình hủy, chấm dứt hoặc thay thế.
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
- Không tính Actual chưa phân bổ vào số đã thu và không dùng khoản đó để làm giảm công nợ.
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
- Số đã thu từ Payment Allocation `active`.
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

Tab Dòng tiền hiển thị Expected và Actual theo kỳ của hợp đồng, có bộ lọc năm, `payment_period.status`, `collection_status`, `due_status` và loại thành phần.

Các chỉ số tổng hợp:

- Tổng Expected sau Adjustment.
- Tổng số đã thu từ Payment Allocation `active`.
- Tổng còn phải thu.
- Tỷ lệ đã thu.
- Hành động `Xuất Excel` theo phạm vi lọc hiện tại.

Bảng kỳ tối thiểu gồm:

- Kỳ.
- Expected sau Adjustment.
- Số đã thu từ Payment Allocation `active`.
- Số còn lại.
- Trạng thái.
- `Chi tiết` yêu cầu `care_contract.view`; `Phân bổ` yêu cầu `care_contract.update` và trạng thái hợp lệ.

Quy tắc:

- Có thể drill-down đến Expected Period, từng Expected Component, Actual và Payment Allocation.
- Không cộng Actual chưa phân bổ hoặc Allocation `reversed` vào số đã thu của hợp đồng.
- Một Actual phân bổ cho nhiều hợp đồng chỉ tính phần Allocation thuộc Expected Component của hợp đồng hiện tại.
- Không sửa Expected hoặc Rent Schedule trực tiếp từ tab này.
- Các chỉ số chỉ lấy Expected Component chính thức, Adjustment `applied` và Payment Allocation `active` từ Actual `recorded`; loại toàn bộ hợp đồng/kỳ/Actual/Adjustment Nháp, dữ liệu `pending`, `suggested_total` và dòng nháp chưa lưu.
- Nút `Xuất Excel` hiển thị cho người có `care_contract.view` khi tab có dữ liệu trong scope; export không yêu cầu quyền Sửa riêng và không thay đổi dữ liệu.
- File export phải phản ánh đúng bộ lọc hiện tại của tab tại thời điểm người dùng bấm xuất, bao gồm năm, `payment_period.status`, `collection_status`, `due_status` và loại thành phần.
- Dữ liệu export chỉ bao gồm phần Allocation thuộc Expected Component của hợp đồng hiện tại; không được cộng hoặc lộ dữ liệu phân bổ của hợp đồng khác ngay cả khi Actual nguồn được phân bổ chéo nhiều hợp đồng.
- File Excel tối thiểu gồm hai sheet: `Tong_hop` và `Chi_tiet_ky`.
- Sheet `Tong_hop` hiển thị bộ lọc đã áp dụng, mã hợp đồng, CARE liên quan, người thuê, tổng Expected sau Adjustment, tổng số đã thu, tổng còn phải thu và tỷ lệ đã thu.
- Sheet `Chi_tiet_ky` hiển thị tối thiểu: kỳ, ngày đến hạn, `payment_period.status`, `collection_status`, `due_status`, loại thành phần, Expected sau Adjustment, số đã thu từ Payment Allocation `active` và số còn lại.
- Nếu người dùng đang lọc theo loại thành phần, file export phải chỉ xuất đúng các component thỏa điều kiện lọc; tổng số tại `Tong_hop` phải khớp với dữ liệu đang hiển thị trên màn hình theo filter đó.
- Tên file nên theo mẫu `Contract_Cashflow_{contract_code}_{yyyyMMdd_HHmm}.xlsx`.
- Khi không có dữ liệu trong phạm vi lọc, hệ thống không tạo file rỗng; hiển thị thông báo `Không có dữ liệu để xuất Excel`.
- Export phải ghi audit tối thiểu gồm người xuất, thời điểm, hợp đồng, bộ lọc áp dụng và số dòng được xuất.

##### 12.2.1.1.10. Tab Công nợ

Tab Công nợ tập trung các khoản còn phải thu của hợp đồng.

Bảng tối thiểu gồm:

- Kỳ và ngày đến hạn.
- Số phải thu sau Adjustment.
- Số Payment Allocation `active`.
- Số còn lại.
- Tuổi nợ, `collection_status`, `due_status` và badge suy ra.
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

Tab Tác vụ hiển thị task và cảnh báo gắn trực tiếp với hợp đồng, dùng chung cơ chế `Hub task` với Tab Tác vụ của Hub CARE tại mục `2.2.3.10`, bao gồm modal `Tạo tác vụ`, modal `Chi tiết tác vụ`/`Chỉnh sửa tác vụ` và khả năng liên kết với tối đa mười `queue task` tự động từ màn `Danh sách nhắc việc CARE` tại mục `2.2.4`.

Các cột tối thiểu:

- Tiêu đề tác vụ.
- Loại tác vụ.
- Người phụ trách.
- Hạn xử lý.
- Ưu tiên.
- Trạng thái.
- Nhắc việc liên kết theo dạng `{n}/10`.
- Hành động mở chi tiết.

Nút `Tạo tác vụ` ở đầu tab mở modal `Tạo tác vụ` tại chỗ trên màn hình hiện tại, theo đúng modal dùng chung mô tả tại mục `2.2.3.10.1`; không chuyển trang hoặc mở tab mới. `Tạo tác vụ` phải tự gắn hợp đồng, CARE và tài sản hiện tại. Hoàn thành tác vụ không tự thay đổi hợp đồng, công nợ hoặc cảnh báo nguồn nếu không có hành động nghiệp vụ tương ứng.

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
| Ngày ký (`signed_date`) | Có | Có điều kiện theo trạng thái và `care_contract.update`; không tự tác động lịch hoặc Expected |
| Ngày bắt đầu thuê (`lease_start_date`) | Có | Qua phụ lục/gia hạn/chấm dứt; điều khiển trạng thái `pending_start/active` |
| Ngày bắt đầu tính tiền (`charge_start_date`) | Có | Qua phụ lục/Adjustment phù hợp; điều khiển kỳ nghĩa vụ tiền thuê đầu tiên |
| Ngày kết thúc thuê (`lease_end_date`) | Có | Qua phụ lục/gia hạn/chấm dứt |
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
contract.lease_end_date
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
- Expected, Payment Allocation `active` và công nợ trước/sau.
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
- Cảnh báo dữ liệu thay đổi, kỳ khóa hoặc giá trị mới dự kiến thấp hơn Payment Allocation `active`; các trường hợp này phải được xử lý trước khi áp dụng.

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
- Hành động `Kiểm tra & kích hoạt` để chạy validation trước khi kích hoạt hoặc chuyển `Chờ bắt đầu` đối với hợp đồng tạo mới có `lease_start_date` ở tương lai, hợp đồng gia hạn hoặc hợp đồng thay thế do đổi chủ.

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
   - Ngày bắt đầu thuê (`lease_start_date`).
   - Ngày bắt đầu tính tiền (`charge_start_date`).
   - Ngày kết thúc (`lease_end_date`).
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
   - Lấy các khoản thu ngoài tiền thuê từ cây phân loại chi phí ba tầng (nhóm/loại/danh mục) đã đặc tả tại mục 2.2.3.6, dùng chung với tab Luồng chi phí; chọn ở cấp loại chi phí, không có danh mục phí riêng cho hợp đồng.
   - Cho phép thêm nhiều loại phí vào hợp đồng; mỗi dòng chọn checkbox `Mức phí mặc định theo tháng` để xác định `is_fixed_amount`.
     - Nếu check: nhập mức phí theo kỳ và chọn `Đã bao gồm trong giá thuê` hoặc `Thu thêm ngoài tiền thuê`.
     - Nếu không check: ẩn ô nhập mức phí và lựa chọn `Đã bao gồm trong giá thuê`; dòng chỉ khai báo loại phí áp dụng, số phải thu hàng tháng lấy từ tab Luồng chi phí của CARE (bản ghi `Riêng` + `Khách chịu` + đúng hợp đồng).
   - Loại phí kế thừa ngày hiệu lực, chu kỳ và ngày đến hạn từ hợp đồng/Payment Schedule.
   - Phí mức mặc định và chưa bao gồm trong giá thuê phải sinh thành phần Expected riêng theo `amount`; phí đã bao gồm chỉ thuyết minh cơ cấu giá và không cộng hoặc phân bổ Actual lần thứ hai. Phí không mặc định không tự sinh Expected từ chính hợp đồng; Expected riêng từng tháng do bản ghi Luồng chi phí sinh ra theo cơ chế đã có.
   - Cho phép Adjustment theo phạm vi `Chỉ kỳ này` hoặc `Từ kỳ này trở đi`, áp dụng cho phí mức mặc định.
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

Expected Fee Component (contract_fee, is_fixed_amount = true)
  = mức phí theo kỳ trên contract_fee
  + Adjustment phí đã áp dụng
  nếu included_in_rent = false

Expected Fee Component (contract_fee, is_fixed_amount = true)
  = 0
  nếu included_in_rent = true

Expected Fee Component (contract_fee, is_fixed_amount = false)
  = không tự sinh từ contract_fee; Expected riêng từng kỳ do bản ghi Luồng chi phí
    (Riêng + Khách chịu + đúng hợp đồng, theo CARE-SPEC-UPDATE-LUONG-CHI-PHI.md) sinh ra

Expected Receivable của kỳ
  = Expected Rent Component
  + SUM(Expected Fee Components phải thu từ contract_fee `is_fixed_amount = true`)
  + SUM(Expected Component do Luồng chi phí sinh cho hợp đồng ở kỳ đó)
  + thuế/khoản thu hộ hợp lệ
```
Các công thức Expected Receivable trên chỉ chạy cho Expected Component chính thức thuộc kỳ đủ điều kiện tính. Rent Schedule, contract_fee, Expected/Adjustment hoặc tổng kỳ ở trạng thái Nháp chỉ được dùng để validation/preview kỹ thuật và không được cộng vào Expected, doanh thu, công nợ hoặc KPI.

Khoản giảm nghĩa vụ như `credit_adjustment`, `waiver` hoặc `discount` phải được tạo dưới dạng Adjustment `applied` và gắn vào Expected Component cụ thể. Giá trị này đã nằm trong `component_final_amount`/Expected Rent hoặc Expected Fee nên không được trừ thêm lần nữa ở tổng kỳ. Chặn áp dụng nếu khoản giảm làm `component_final_amount < component_paid_amount`.

Phase hiện tại không có đối tượng, trạng thái hoặc luồng duyệt `Credit note` riêng. Nếu có chứng từ credit note từ nghiệp vụ thực tế, file chỉ được đính kèm vào Adjustment làm căn cứ; tài liệu không tự thay đổi công nợ và không tạo luồng hoàn tiền/credit balance.

- Loại phí lấy từ cây phân loại chi phí ba tầng (mục 2.2.3.6); mức tiền, trạng thái bao gồm trong giá thuê và điều khoản áp dụng được lưu trên hợp đồng.
- Các loại phí sử dụng cùng kỳ, ngày hiệu lực và ngày đến hạn của hợp đồng/Payment Schedule.
- Ngày ký, ngày bàn giao, ngày bắt đầu thuê và ngày bắt đầu tính tiền là các mốc độc lập.
- Thời gian miễn tiền thuê không tự động miễn phí. Miễn/giảm tiền thuê hoặc từng loại phí phải được xác định riêng theo điều khoản hoặc Adjustment.
- Kỳ đầu, kỳ cuối và kỳ chuyển tiếp chưa trọn chu kỳ bắt buộc prorata theo số ngày dương lịch thực tế bằng công thức tại mục `5.7.7.2`; tất cả component phải thu dùng cùng `proration_ratio`, mẫu số là số ngày thực tế của kỳ chuẩn và không cố định 30 ngày.
- Người dùng được điều chỉnh từng thành phần theo phạm vi `Chỉ kỳ này` hoặc `Từ kỳ này trở đi`; kỳ đã có Actual không được sửa số gốc.
- Occupancy `Occupied`, `Vacancy` hoặc `Pause` không tham gia công thức Expected và không tự sinh, xóa, tăng hoặc giảm nghĩa vụ hợp đồng. Việc dừng/giảm từng thành phần Expected phải có căn cứ hợp đồng, ngày dừng nghĩa vụ, Phụ lục hoặc Adjustment hợp lệ.
- Actual phải được phân bổ vào `expected_component_id` cụ thể; hệ thống không tự động quyết định tiền đã trả cho tiền thuê hay loại phí nào.

#### 12.7.2. Chi phí CARE

Phase hiện tại áp dụng các bản ghi chi phí nhập thủ công/phiên bản tại nút lá của cây cố định ba tầng gồm bảy nhóm và công thức `net_rental_revenue` tại mục `2.2.3.6`. `expense_period`, ngày hiệu lực, loại phát sinh, chứng từ và cờ khấu trừ thuế là dữ liệu của bản ghi chi phí; tự sinh kỳ phải trả, Expected/Actual Expense, công nợ chi phí, lợi nhuận, ROI và phân chia vẫn thuộc backlog phase sau.

### 12.8. Quy tắc tạo, sửa và xem hợp đồng

- `Nháp`: được sửa dữ liệu trực tiếp; chưa sinh Expected chính thức.
- `Chờ bắt đầu`: chưa kích hoạt hợp đồng; tự chuyển `Đang hiệu lực` tại `lease_start_date` nếu hợp đồng tạo mới, gia hạn hoặc thay thế do đổi chủ đã hoàn tất validation và vẫn hợp lệ. `signed_date` và `charge_start_date` không được dùng thay `lease_start_date` cho chuyển trạng thái này.
- Job kích hoạt phân biệt nguồn: hợp đồng mới không có `replacement_reason` chạy logic kích hoạt/sinh kỳ thông thường; `renewal` chạy logic nối kỳ; `owner_transfer` chạy logic thay chủ. Mọi nhánh phải idempotent và không sinh Expected trùng.
- `Đang hiệu lực`: mọi thay đổi ảnh hưởng giá, kỳ, mô tả phạm vi thuê hoặc thời hạn phải đi qua Adjustment/Phụ lục.
- Phase hiện tại **không có** trạng thái hoặc luồng `Tạm dừng` ở cấp Hợp đồng. Enum trạng thái hợp đồng chỉ áp dụng theo mục 5.7.13; giao diện không cung cấp hành động `Tạm dừng`/`Tiếp tục` cho hợp đồng. `payment_period.status = generation_paused` là trạng thái của kỳ thanh toán và `Occupancy Timeline.status = pause` là trạng thái vận hành tài sản; cả hai không phải trạng thái hợp đồng và không được dùng để suy diễn hoặc cập nhật `contract.status`.
- `Đã hết hạn`, `Đã chấm dứt`: không cho sửa dữ liệu nghiệp vụ; vẫn cho bổ sung chứng từ và tiếp tục xử lý công nợ/cọc trên chính hợp đồng.

Màn xem hợp đồng phải hiển thị tối thiểu:

- Tổng quan và trạng thái.
- Quan hệ chủ nhà - tài sản - người thuê và mô tả phạm vi thuê nếu có.
- Timeline ngày ký/bàn giao/bắt đầu thuê/bắt đầu tính tiền/hết hạn, hiển thị từng mốc riêng dù có cùng giá trị.
- Rent Schedule và lịch sử điều chỉnh.
- Payment Schedule, Expected, Actual và công nợ.
- Tiền cọc.
- Tài liệu/phụ lục.
- Cảnh báo, tác vụ và audit log.

## 13. Module Thuế - Backlog phase sau

Phần lớn Module Thuế tại Hub Khách hàng/Chủ nhà (Tax Period/Tax Policy Version cấu hình
được, xuất 4 mẫu kê khai đầy đủ, kết nối dữ liệu thật) vẫn không triển khai trong phase
hiện tại — yêu cầu chi tiết được quản lý tại [CARE-SPEC-BACKLOG.md §3](CARE-SPEC-BACKLOG.md#3-module-thuế-tại-hub-khách-hàngchủ-nhà).
Một bản dựng khởi đầu (tab `Thuế`, dữ liệu mock) đã được thêm vào `care-demo` sớm hơn
mốc phase sau ban đầu — xem đầu mục 3 của tài liệu đó để biết chính xác phạm vi đã có.
