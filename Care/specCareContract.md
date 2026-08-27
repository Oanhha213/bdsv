# CARE-SPEC-CONTRACT — Tổng hợp nghiệp vụ Hợp đồng (tài liệu tham chiếu)

> **Tài liệu này là bản tổng hợp/tham chiếu tự động (auto-generated), không phải nguồn chính thức.** Toàn bộ nội dung dưới đây được sao chép nguyên văn từ `CARE-SPEC.md` và `CARE-SPEC-UPDATE-CONTRACT-PAUSE.md` — hai file đó vẫn là nguồn xác lập nghiệp vụ (source of truth) cho toàn bộ đặc tả Hợp đồng. Nếu nội dung trong file này và hai file gốc có bất kỳ sai khác nào, **hai file gốc luôn thắng**. Mỗi mục dưới đây có ghi chú `Nguồn:` ngay dưới tiêu đề để tra ngược về đúng section gốc. Không sửa logic nghiệp vụ trực tiếp tại file này mà không đồng thời cập nhật đúng section tương ứng trong `CARE-SPEC.md` hoặc `CARE-SPEC-UPDATE-CONTRACT-PAUSE.md`.

## Mục lục

- [1. Vòng đời và mô hình dữ liệu hợp đồng](#1-vòng-đời-và-mô-hình-dữ-liệu-hợp-đồng)
- [2. Thông tin đối tác trên hợp đồng](#2-thông-tin-đối-tác-trên-hợp-đồng)
- [3. Quản lý hợp đồng thuê theo ba cấp độ](#3-quản-lý-hợp-đồng-thuê-theo-ba-cấp-độ)
- [4. Trạng thái Hợp đồng "Tạm dừng" (Contract Pause)](#4-trạng-thái-hợp-đồng-tạm-dừng-contract-pause)
- [5. Hợp đồng trong CARE record và Customer Hub](#5-hợp-đồng-trong-care-record-và-customer-hub)

---

## 1. Vòng đời và mô hình dữ liệu hợp đồng

> Nguồn: CARE-SPEC.md §5 (Hợp đồng và lịch giá)

- Module hợp đồng thuê phải hỗ trợ hai luồng tạo hợp đồng:
  1. Tạo từ Deal đã chốt.
  2. Tạo trực tiếp, không qua Deal.
- Một CARE record có nhiều hợp đồng theo thời gian.
- Một hợp đồng có nhiều giai đoạn giá.
- Không sử dụng một mức giá cố định cho toàn bộ thời hạn hợp đồng.
- Các giai đoạn giá không được chồng lấn và phải nằm trong thời hạn hợp đồng.
- Điều chỉnh điều khoản giá tương lai phải đi qua Phụ lục và tạo dòng Rent Schedule mới; Adjustment chỉ xử lý Expected đã sinh, không sửa Rent Schedule.
- File hợp đồng và phụ lục phải có phiên bản, người tải lên và thời điểm tải lên.

### 1.1. Luồng 1 - Tạo hợp đồng từ Deal đã chốt

> Nguồn: CARE-SPEC.md §5.1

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

### 1.2. Luồng 2 - Tạo hợp đồng trực tiếp

> Nguồn: CARE-SPEC.md §5.2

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

### 1.3. Liên kết master data bắt buộc

> Nguồn: CARE-SPEC.md §5.3

Dù được tạo theo luồng nào, hợp đồng thuê phải liên kết với:

- `product_id`: tài sản trong List hàng hóa.
- `owner_id`: chủ nhà trong List khách hàng.
- `tenant_id`: người thuê trong List khách hàng.
- `care_record_id`: hồ sơ CARE của tài sản.

#### 1.3.1. Tự động gắn hợp đồng vào CARE của tài sản

> Nguồn: CARE-SPEC.md §5.3.1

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

### 1.4. Kiểm tra trùng và liên kết

> Nguồn: CARE-SPEC.md §5.4

Trước khi tạo hoặc kích hoạt hợp đồng, hệ thống phải kiểm tra:

- Trùng số hợp đồng.
- Trùng file hoặc mã tham chiếu từ đối tác.
- Người thuê và chủ nhà có hồ sơ master trùng hay không.
- Deal đã được chuyển thành hợp đồng trước đó hay chưa.

Các hợp đồng cùng liên kết với một tài sản được phép trùng thời gian. Hệ thống chỉ hiển thị danh sách và số lượng hợp đồng hiện có trên tài sản để người dùng tham khảo, không coi đây là xung đột và không dùng làm điều kiện chặn.

Hợp đồng trực tiếp phải có `created_by`, `created_at`, `source_type`, `source_note` và thông tin đơn vị bàn giao để phục vụ audit.

### 1.5. Mô hình dữ liệu nguồn hợp đồng

> Nguồn: CARE-SPEC.md §5.5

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

### 1.6. Lịch giá thuê - Rent/Price Schedule

> Nguồn: CARE-SPEC.md §5.6

#### 1.6.1. Nguyên tắc

> Nguồn: CARE-SPEC.md §5.6.1

- Không sử dụng một trường `rent_price` cố định làm nguồn tính toán cho toàn bộ thời hạn hợp đồng.
- Một hợp đồng thuê có thể có một hoặc nhiều giai đoạn giá; mỗi giai đoạn là một bản ghi Rent Schedule độc lập.
- Expected Cashflow, công nợ và báo cáo sử dụng dòng giá đã áp dụng và có hiệu lực trong khoảng doanh thu thực tế.
- Không sửa đè dòng giá đã áp dụng. Khi giá thay đổi, phải giữ giai đoạn cũ và tạo dòng mới qua Phụ lục.
- Rent Schedule không có gửi duyệt, người duyệt, chờ duyệt, đã duyệt hoặc từ chối.
- Tách riêng trạng thái dữ liệu của dòng giá, trạng thái validation của toàn lịch giá và trạng thái thời gian hiển thị; không gộp các khái niệm này vào một field.
- Mọi thay đổi phải lưu lịch sử, nguồn thay đổi, người thực hiện, thời gian và giá trị trước/sau.

#### 1.6.2. Dữ liệu và trạng thái dòng Rent Schedule

> Nguồn: CARE-SPEC.md §5.6.2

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

#### 1.6.3. Trạng thái validation của toàn lịch giá

> Nguồn: CARE-SPEC.md §5.6.3

`rent_schedule_validation_status` là field tính toán ở cấp hợp đồng:

```text
missing     = Chưa có dòng Rent Schedule
incomplete  = Đã có dữ liệu nhưng thiếu field hoặc chưa bao phủ đủ khoảng cần tính tiền
valid       = Đầy đủ và vượt qua toàn bộ validation
invalid     = Có dữ liệu vi phạm quy tắc
```

Trạng thái được tính lại khi thêm, sửa, xóa dòng Nháp; thay đổi thời hạn/ngày tính tiền của hợp đồng; hoặc thay đổi Phụ lục giá Nháp. `valid` là điều kiện bắt buộc để kích hoạt/chuyển `pending_start` và để áp dụng Phụ lục giá.

#### 1.6.4. Ví dụ lịch giá

> Nguồn: CARE-SPEC.md §5.6.4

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

#### 1.6.5. Quy tắc kiểm tra dữ liệu

> Nguồn: CARE-SPEC.md §5.6.5

- Khoảng hiệu lực phải nằm trong thời hạn tính tiền của hợp đồng.
- `effective_from` không được sau `effective_to`.
- Các giai đoạn giá dùng cho cùng một khoảng nghĩa vụ không được chồng lấn.
- Không được để khoảng trống giá trong thời gian hợp đồng có nghĩa vụ thu tiền, trừ khoảng được cấu hình miễn/giảm tiền thuê hợp lệ.
- Mức giá phải lớn hơn hoặc bằng `0`; giá bằng `0` bắt buộc có lý do.
- Điều chỉnh theo phần trăm/số tiền phải xác định dòng giá cơ sở.
- `appendix_id` bắt buộc khi `source_type = appendix` hoặc `adjustment_type = appendix_fixed`.
- Không cho xóa dòng `applied`, dòng đã dùng để sinh Expected hoặc đã có Actual liên quan.
- Validation phải chỉ rõ dòng, khoảng thời gian và nguyên nhân; không chỉ trả về trạng thái `invalid` chung.

#### 1.6.6. Kiểm tra và áp dụng lịch giá ban đầu

> Nguồn: CARE-SPEC.md §5.6.6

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

#### 1.6.7. Sinh Expected Cashflow

> Nguồn: CARE-SPEC.md §5.6.7

Khi sinh kỳ phải thu, hệ thống:

1. Xác định khoảng thời gian của kỳ thanh toán.
2. Chỉ đối chiếu các dòng Rent Schedule `applied` có hiệu lực trong khoảng đó.
3. Đối chiếu điều khoản hợp đồng, thời gian tính tiền và các miễn/giảm hoặc Adjustment hợp lệ.
4. Tính số tiền Expected theo mức giá thực tế của từng khoảng.
5. Lưu `rent_schedule_id` trên từng dòng Expected để truy xuất nguồn giá.

Nếu kỳ thanh toán đi qua nhiều dòng giá, ưu tiên tách thành nhiều Expected Component theo từng giai đoạn; chỉ dùng prorata theo số ngày khi hợp đồng đã cấu hình cách tính này.

Occupancy Timeline không tham gia công thức sinh hoặc tính lại Expected. Trạng thái `Occupied`, `Vacancy` hoặc `Pause` chỉ phản ánh vận hành thực tế và phục vụ KPI/cảnh báo vận hành; việc dừng, giảm hoặc không phát sinh nghĩa vụ phải xuất phát từ hợp đồng, ngày dừng nghĩa vụ, Phụ lục hoặc Adjustment hợp lệ.

Không lấy giá hiển thị hiện tại để tính lại kỳ lịch sử và không dùng dòng Rent Schedule Nháp để sinh Expected.

#### 1.6.8. Thay đổi giá sau khi hợp đồng đã kích hoạt

> Nguồn: CARE-SPEC.md §5.6.8

- Hợp đồng `active/expiring` không được sửa Rent Schedule trực tiếp.
- Thay đổi điều khoản giá tương lai phải đi qua Phụ lục loại `Điều chỉnh giá` theo mục 12.2.3 (xem mục 3.2.3 của tài liệu này).
- Phụ lục Nháp tạo/cập nhật các dòng Rent Schedule `draft` liên kết `appendix_id`; chưa thay đổi dữ liệu đang áp dụng.
- Khi áp dụng Phụ lục, hệ thống rút ngắn `effective_to` của dòng cũ nếu cần, tạo/áp dụng dòng mới và lưu toàn bộ trước-sau trong cùng transaction.
- Expected chưa có Actual và chưa khóa được tính lại theo Phụ lục. Kỳ đã có Actual xử lý chênh lệch bằng Adjustment `applied` theo luồng Phụ lục; không sửa Actual hoặc Payment Allocation. Chặn áp dụng nếu thay đổi làm `component_final_amount < component_paid_amount`.
- Kỳ đã khóa phải mở khóa trước khi áp dụng Phụ lục ảnh hưởng giá.
- Adjustment độc lập chỉ điều chỉnh Expected đã sinh; không tạo, sửa hoặc chuyển trạng thái Rent Schedule.
- Nếu Phụ lục đã áp dụng sai, tạo Phụ lục mới liên kết `related_appendix_id`; không sửa hoặc đảo dòng Rent Schedule `applied` cũ.

#### 1.6.9. Hiển thị và báo cáo

> Nguồn: CARE-SPEC.md §5.6.9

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

### 1.7. Contract Data Dictionary

> Nguồn: CARE-SPEC.md §5.7

#### 1.7.1. Nguyên tắc

> Nguồn: CARE-SPEC.md §5.7.1

- `contracts` chỉ lưu định danh, các bên, thời hạn và điều khoản nền.
- Giá thuê theo thời gian thuộc `rent_schedules`; dòng tiền thuộc các bảng Expected/Actual; trạng thái khai thác thuộc `occupancy_timeline`.
- Tài sản, chủ nhà và người thuê phải liên kết master data bằng ID.
- Thông tin pháp lý tại thời điểm ký phải được lưu snapshot để master data thay đổi không làm sai lịch sử.
- Hợp đồng phải vượt qua validation và được người có `care_contract.update` kích hoạt trước khi sinh Expected hoặc cập nhật vận hành theo quy tắc; không có bước phê duyệt hợp đồng riêng.

#### 1.7.2. Định danh và nguồn hợp đồng

> Nguồn: CARE-SPEC.md §5.7.2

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

#### 1.7.3. Liên kết master data

> Nguồn: CARE-SPEC.md §5.7.3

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

#### 1.7.4. Snapshot pháp lý của các bên

> Nguồn: CARE-SPEC.md §5.7.4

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

#### 1.7.5. Phạm vi tài sản thuê

> Nguồn: CARE-SPEC.md §5.7.5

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

#### 1.7.6. Thời hạn

> Nguồn: CARE-SPEC.md §5.7.6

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

##### 1.7.6.1. Validation mốc ngày hợp đồng

> Nguồn: CARE-SPEC.md §5.7.6.1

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

#### 1.7.7. Điều khoản thanh toán

> Nguồn: CARE-SPEC.md §5.7.7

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

##### 1.7.7.1. Trạng thái Lịch thanh toán

> Nguồn: CARE-SPEC.md §5.7.7.1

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

##### 1.7.7.2. Kỳ thanh toán chưa trọn chu kỳ - bắt buộc xác nhận total

> Nguồn: CARE-SPEC.md §5.7.7.2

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

###### 1.7.7.2.1. Modal Xác nhận số tiền kỳ chưa trọn chu kỳ

> Nguồn: CARE-SPEC.md §5.7.7.2.1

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

###### 1.7.7.2.2. Quyền và trạng thái dữ liệu

> Nguồn: CARE-SPEC.md §5.7.7.2.2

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

###### 1.7.7.2.3. Ma trận trạng thái và phạm vi tính toán

> Nguồn: CARE-SPEC.md §5.7.7.2.3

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

#### 1.7.8. Miễn/giảm tiền thuê

> Nguồn: CARE-SPEC.md §5.7.8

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

#### 1.7.9. Tiền đặt cọc

> Nguồn: CARE-SPEC.md §5.7.9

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

#### 1.7.10. Điều khoản giá và trách nhiệm chi phí

> Nguồn: CARE-SPEC.md §5.7.10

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

#### 1.7.11. Chấm dứt và gia hạn

> Nguồn: CARE-SPEC.md §5.7.11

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
- Chọn `Không` đóng modal và giữ dữ liệu trên màn Sửa. Chọn `Có, tiếp tục` không xóa công nợ mà tiếp tục luồng lưu và mở modal `Xác nhận chỉnh sửa hợp đồng` để nhập lý do như mục 12.2.1.2.6 (xem mục 3.2.1.2.6 của tài liệu này).
- Ngày chấm dứt trở thành ngày kết thúc có hiệu lực. Kỳ chứa ngày này được xử lý theo logic kỳ cuối chưa trọn chu kỳ tại mục 5.7.7.2 (xem mục 1.7.7.2 của tài liệu này); các kỳ tương lai sau ngày chấm dứt không được sinh hoặc phải được hủy hiệu lực nếu chưa có Actual.
- Lưu thành công chuyển hợp đồng sang `terminated`; hợp đồng và toàn bộ công nợ, Actual, tài liệu, audit vẫn được giữ để tiếp tục xử lý.
- Tại record cọc của hợp đồng, hiển thị banner đỏ `Hợp đồng liên quan đã chấm dứt`. Banner không tự hoàn cọc hoặc thay đổi số dư cọc.
- Chấm dứt chỉ cập nhật Occupancy Timeline khi trạng thái vận hành tổng thể thực tế của tài sản thay đổi; không tự chuyển tài sản sang `Vacancy` nếu vẫn còn hợp đồng hoặc hoạt động cho thuê khác.

#### 1.7.12. File và phụ lục

> Nguồn: CARE-SPEC.md §5.7.12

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

#### 1.7.13. Trạng thái hợp đồng

> Nguồn: CARE-SPEC.md §5.7.13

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
- Hợp đồng và toàn bộ Rent Schedule Nháp phải chuyển trạng thái nguyên tử theo mục 5.6.6 (xem mục 1.6.6 của tài liệu này); lỗi một bước thì rollback toàn bộ.

> **Ghi chú đồng bộ:** Xem thêm mục 4 của tài liệu này (nội dung từ `CARE-SPEC-UPDATE-CONTRACT-PAUSE.md`) về đề xuất bổ sung trạng thái `paused` — đề xuất này còn ở dạng DRAFT, chưa hợp nhất vào `CARE-SPEC.md` tại thời điểm tổng hợp tài liệu này.

#### 1.7.14. Kiểm soát và audit

> Nguồn: CARE-SPEC.md §5.7.14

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

#### 1.7.15. Gợi ý cấu hình quyền theo vai trò

> Nguồn: CARE-SPEC.md §5.7.15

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

#### 1.7.16. Các bảng liên quan

> Nguồn: CARE-SPEC.md §5.7.16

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

---

## 2. Thông tin đối tác trên hợp đồng

> Nguồn: CARE-SPEC.md §7

### 2.1. Nguyên tắc

> Nguồn: CARE-SPEC.md §7.1

- Đối tác là thông tin tham chiếu phục vụ lưu trữ và tra cứu bên liên quan của hợp đồng.
- Đối tác phải được chọn từ `List khách hàng` dùng chung; CARE không tạo danh mục đối tác riêng.
- Cho phép chọn bất kỳ hồ sơ khách hàng đang hoạt động nào, không yêu cầu hồ sơ phải có vai trò hoặc phân loại `partner`.
- Việc chọn khách hàng làm đối tác không làm thay đổi hoặc bổ sung vai trò trên hồ sơ khách hàng.
- Hệ thống lưu `partner_id` tham chiếu đến `customer_id`; không nhập tên đối tác dưới dạng text tự do.
- Hệ thống không yêu cầu, lưu hoặc sử dụng mã số thuế trong thông tin đối tác.
- Một hợp đồng có thể không có đối tác hoặc có nhiều đối tác. Mỗi đối tác được lưu thành một dòng quan hệ riêng.
- Đối tác không mặc định là chủ nhà, người thuê, người thụ hưởng hoặc bên nhận thanh toán.
- Thông tin đối tác không làm phát sinh quyền truy cập hệ thống hoặc quyền tài chính.

### 2.2. Mô hình dữ liệu `contract_partner`

> Nguồn: CARE-SPEC.md §7.2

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

### 2.3. Hiển thị trên Hợp đồng

> Nguồn: CARE-SPEC.md §7.3

Form tạo/sửa hợp đồng phải có section `Thông tin đối tác`:

- Tìm và chọn đối tác từ List khách hàng theo tên hoặc mã khách hàng.
- Chỉ cho chọn hồ sơ khách hàng đang hoạt động khi tạo quan hệ mới.
- Cho phép nhập vai trò, thời gian tham gia, mã tham chiếu, tài liệu và ghi chú.
- Cho phép thêm nhiều đối tác hoặc ngừng hiệu lực một quan hệ đối tác.
- Không hiển thị trường tỷ lệ chia, số tiền chia, cơ sở tính lợi nhuận, công nợ đối tác hoặc kỳ đối soát tài chính.

Người có `care_contract.view` được xem tên, mã khách hàng, vai trò, thời gian tham gia, trạng thái, mã tham chiếu, tài liệu và ghi chú đối tác trong data scope. Tên đối tác là hyperlink mở Hub Khách hàng bằng `partner_id` nếu người dùng có quyền xem Hub Khách hàng.

### 2.4. Hiển thị trên CARE

> Nguồn: CARE-SPEC.md §7.4

Hub CARE tổng hợp thông tin đối tác từ các hợp đồng thuộc CARE, gồm:

- Đối tác liên quan.
- Hợp đồng mà đối tác tham gia.
- Vai trò trên từng hợp đồng.
- Thời gian tham gia và trạng thái quan hệ.
- Tài liệu hoặc ghi chú liên quan được hiển thị bằng `care.view` trong data scope.

Không tạo quan hệ đối tác cấp CARE độc lập trong phase hiện tại. Hub CARE chỉ tổng hợp từ `contract_partner`.

### 2.5. Quy tắc dữ liệu

> Nguồn: CARE-SPEC.md §7.5

- Không cho lưu `partner_id` không tồn tại trong List khách hàng.
- Không cho chọn hồ sơ khách hàng đã ngừng hoạt động khi tạo quan hệ mới.
- Nếu khách hàng ngừng hoạt động sau khi đã được chọn, dữ liệu lịch sử vẫn được giữ nguyên.
- Không xóa cứng quan hệ đối tác trên hợp đồng đã kích hoạt hoặc đã kết thúc; sử dụng `inactive` hoặc `effective_to`.
- Không cho các khoảng hiệu lực của cùng một đối tác, cùng vai trò và cùng hợp đồng bị trùng nhau.
- Mọi thao tác thêm, sửa hoặc ngừng quan hệ đối tác phải lưu audit trước và sau thay đổi.

### 2.6. Ngoài phạm vi

> Nguồn: CARE-SPEC.md §7.6

Trong phase hiện tại, CARE không:

- Cấu hình tỷ lệ phần trăm hoặc số tiền cố định phải chia cho đối tác.
- Tính doanh thu hoặc lợi nhuận làm cơ sở chia.
- Tính số phải trả, đã trả, còn phải trả hoặc công nợ đối tác.
- Sinh hoặc quản lý kỳ đối soát tài chính với đối tác.
- Tạo bút toán hoặc Adjustment liên quan đến phân chia đối tác.
- Dùng thông tin đối tác làm người thụ hưởng thanh toán.
- Dùng thông tin đối tác để cấp quyền truy cập dữ liệu.

---

## 3. Quản lý hợp đồng thuê theo ba cấp độ

> Nguồn: CARE-SPEC.md §12

### 3.1. Phân loại hợp đồng

> Nguồn: CARE-SPEC.md §12.1

CARE phải hỗ trợ ba loại hợp đồng thuê. Loại hợp đồng quyết định bộ trường, quy tắc kiểm tra và mẫu màn hình, nhưng không làm thay đổi các nguyên tắc chung về master data, Rent Schedule, Payment Schedule, Expected/Actual Cashflow và audit. Cây chi phí cố định ba tầng gồm bảy nhóm và các dòng chi phí tại nút lá áp dụng ở cấp CARE; điều khoản chi phí chi tiết theo hợp đồng chưa áp dụng trong phase hiện tại.

| Loại hợp đồng | Phạm vi sử dụng | Đặc điểm nghiệp vụ chính |
|---|---|---|
| `residential` - Hợp đồng nhà ở | Căn hộ, nhà phố, biệt thự cho cá nhân/hộ gia đình thuê để ở | Thông tin người ở, tạm trú, bàn giao nội thất, điện nước/phí dịch vụ, đặt cọc và chu kỳ thanh toán đơn giản |
| `business` - Hợp đồng kinh doanh | Mặt bằng bán lẻ, văn phòng, trường học, nhà hàng, trạm viễn thông hoặc diện tích khai thác thương mại | Phạm vi/diện tích thuê, thời gian miễn tiền thuê, cải tạo, biển hiệu, giấy phép, phí quản lý, CPI hoặc biên độ điều chỉnh giá |
| `enterprise` - Hợp đồng doanh nghiệp | Hợp đồng có pháp nhân lớn, quy trình chứng từ và điều kiện thanh toán phức tạp | Hồ sơ pháp nhân, hóa đơn/chứng từ bắt buộc, SLA thanh toán, miễn/giảm tiền thuê, phạt vi phạm, dịch vụ và nhiều phụ lục |

Loại hợp đồng được chọn khi tạo mới. Sau khi hợp đồng đã kích hoạt, không được đổi trực tiếp loại hợp đồng; người dùng phải tạo hợp đồng thay thế và lưu đầy đủ liên kết/audit, không dùng phê duyệt để đổi loại tại chỗ.

### 3.2. Màn quản lý hợp đồng thuê

> Nguồn: CARE-SPEC.md §12.2

Module hợp đồng thuê thuộc CARE/Finance-Rental và tối thiểu có:

- Danh sách hợp đồng: tìm kiếm, lọc theo loại, trạng thái, tài sản, chủ nhà, người thuê, ngày hết hạn và tình trạng công nợ.
- Tạo hợp đồng: hỗ trợ tạo từ Deal đã chốt hoặc tạo trực tiếp.
- Sửa hợp đồng nháp: cho phép cập nhật toàn bộ dữ liệu chưa kích hoạt.
- Xem hợp đồng: hiển thị quan hệ Chủ nhà - Tài sản - Người thuê, mô tả phạm vi thuê nếu có, lịch giá, kỳ thanh toán, cọc, công nợ, tài liệu và lịch sử.
- Điều chỉnh hợp đồng đang hiệu lực: không sửa đè dữ liệu đã sinh dòng tiền; phải tạo Adjustment/Phụ lục có ngày hiệu lực.
- Gia hạn, chấm dứt và tạo hợp đồng thay thế.
- Quản lý phiên bản file hợp đồng, phụ lục, biên bản bàn giao, hóa đơn/chứng từ và tài liệu pháp lý.

#### 3.2.1. Màn Danh sách Hợp đồng

> Nguồn: CARE-SPEC.md §12.2.1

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

#### 3.2.1.1. Màn Hub Hợp đồng

> Nguồn: CARE-SPEC.md §12.2.1.1

Hub Hợp đồng là màn chi tiết của một hợp đồng thuê cụ thể. Màn hình tổng hợp quan hệ các bên, điều khoản, Rent Schedule, Payment Schedule, Expected/Actual Cashflow, công nợ, tiền đặt cọc, tài liệu, tác vụ và audit theo phạm vi `contract_id`; không thay thế Hub CARE hoặc các master Hub liên quan.

##### 3.2.1.1.1. Điều kiện truy cập và phạm vi dữ liệu

> Nguồn: CARE-SPEC.md §12.2.1.1.1

- Người dùng phải có `care_contract.view` và hợp đồng phải thuộc data scope được cấp.
- `care_contract.view` cho phép xem số tiền, tài liệu, Actual, công nợ và audit của hợp đồng trong data scope; không kiểm tra quyền xem riêng cho từng tab hoặc loại dữ liệu.
- API từng tab phải kiểm tra quyền trước khi trả dữ liệu; frontend không được tải toàn bộ dữ liệu rồi chỉ ẩn tab hoặc cột.
- Mọi tổng hợp trên Hub chỉ lấy dữ liệu thuộc hợp đồng hiện tại. Dữ liệu tổng toàn tài sản hoặc toàn CARE phải mở tại Hub CARE.
- Hợp đồng Nháp vẫn có Hub để xem và hoàn thiện dữ liệu nhưng các tab chưa phát sinh nghiệp vụ phải hiển thị trạng thái rỗng phù hợp, không hiển thị số `0` gây hiểu nhầm.

##### 3.2.1.1.2. Phần đầu màn hình và quan hệ hợp đồng

> Nguồn: CARE-SPEC.md §12.2.1.1.2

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

##### 3.2.1.1.3. Hành động đầu màn hình

> Nguồn: CARE-SPEC.md §12.2.1.1.3

Các hành động chính theo trạng thái và quyền:

- `Tạo phụ lục`: mở Modal Tạo phụ lục theo mục 12.2.3 (xem mục 3.2.3 của tài liệu này).
- `Gia hạn`: chỉ hiển thị khi còn không quá một tháng đến hạn; mở form Tạo Hợp đồng mới theo quy tắc tại mục 5.7.11 (xem mục 1.7.11 của tài liệu này).
- `Tạo tác vụ`: mở form/modal tạo tác vụ và tự gắn `contract_id`, `care_record_id`, `product_id`.
- Menu mở rộng có thể gồm `Chỉnh sửa`, `Tạo hợp đồng thay thế` hoặc `Xóa Nháp` theo trạng thái và quyền. Chấm dứt hợp đồng chỉ thực hiện từ màn Sửa Hợp đồng; Hub Hợp đồng không có hành động `Tải xuống` riêng.

Quy tắc:

- Hợp đồng Nháp được sửa trực tiếp; không tạo phụ lục để sửa dữ liệu Nháp.
- Hợp đồng đã kích hoạt không cho sửa đè điều khoản đã sinh dữ liệu; thay đổi phải qua Adjustment/Phụ lục có ngày hiệu lực.
- Hợp đồng đã hết hạn, chấm dứt hoặc hủy chỉ đọc, trừ hành động bổ sung tài liệu, tạo bản thay thế hoặc Adjustment kế toán được phép.
- Hành động nguy hiểm phải yêu cầu xác nhận, nêu ảnh hưởng và chống gửi lặp.

##### 3.2.1.1.4. Chỉ số nhanh

> Nguồn: CARE-SPEC.md §12.2.1.1.4

Phần chỉ số đầu Hub hiển thị tối thiểu:

- `Giá hiện tại`: lấy từ dòng Rent Schedule `applied` có hiệu lực tại ngày xem, kèm ngày bắt đầu áp dụng.
- `Công nợ`: tổng số còn phải thu của các Expected Component thuộc hợp đồng; làm rõ số quá hạn và tuổi nợ lớn nhất.
- `Kỳ thu tiếp theo`: Expected Period gần nhất chưa hoàn tất, kèm ngày đến hạn.

Quy tắc:

- Không lấy một trường giá cố định trên hợp đồng thay cho Rent Schedule.
- Không tính Actual chưa phân bổ vào số đã thu và không dùng khoản đó để làm giảm công nợ.
- Nếu không có dữ liệu hợp lệ, hiển thị `—` và trạng thái giải thích, không mặc định `0`.
- Nhấp chỉ số mở đúng tab và giữ bộ lọc liên quan.

##### 3.2.1.1.5. Danh sách tab

> Nguồn: CARE-SPEC.md §12.2.1.1.5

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

##### 3.2.1.1.6. Tab Tổng quan

> Nguồn: CARE-SPEC.md §12.2.1.1.6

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

##### 3.2.1.1.7. Tab Lịch giá

> Nguồn: CARE-SPEC.md §12.2.1.1.7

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

##### 3.2.1.1.8. Tab Lịch thanh toán

> Nguồn: CARE-SPEC.md §12.2.1.1.8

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

##### 3.2.1.1.9. Tab Dòng tiền

> Nguồn: CARE-SPEC.md §12.2.1.1.9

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

##### 3.2.1.1.10. Tab Công nợ

> Nguồn: CARE-SPEC.md §12.2.1.1.10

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

##### 3.2.1.1.11. Tab Đặt cọc

> Nguồn: CARE-SPEC.md §12.2.1.1.11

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

##### 3.2.1.1.12. Tab Chi phí & trách nhiệm

> Nguồn: CARE-SPEC.md §12.2.1.1.12

Trong phase hiện tại, tab này chỉ hiển thị điều khoản về loại chi phí và trách nhiệm thanh toán lấy từ hợp đồng/Setting, gồm:

- Loại chi phí.
- Bên chịu trách nhiệm.
- Cách thu/chi.
- Có nằm trong giá thuê hay không.
- Ngày hiệu lực.
- Ghi chú và căn cứ.

Tab không tạo kỳ chi phí thực tế, Actual Expense, công nợ nhà cung cấp hoặc lợi nhuận sau chi phí trong phase hiện tại. Thay đổi điều khoản đã kích hoạt phải qua phụ lục/Adjustment.

##### 3.2.1.1.13. Tab Tài liệu

> Nguồn: CARE-SPEC.md §12.2.1.1.13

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

##### 3.2.1.1.14. Tab Tác vụ

> Nguồn: CARE-SPEC.md §12.2.1.1.14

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

##### 3.2.1.1.15. Tab Lịch sử & Audit

> Nguồn: CARE-SPEC.md §12.2.1.1.15

Tab Lịch sử & Audit hiển thị theo trình tự thời gian:

- Tạo, sửa, kích hoạt tự động/thủ công và thay đổi trạng thái hợp đồng.
- Thay đổi Rent Schedule hoặc Payment Schedule.
- Tạo/áp dụng phụ lục và Adjustment.
- Giao dịch cọc.
- Thêm/xác minh tài liệu.
- Các hành động chấm dứt, gia hạn hoặc thay thế.

Mỗi sự kiện hiển thị loại thao tác, dữ liệu trước/sau phù hợp, căn cứ, người thực hiện và thời điểm. Dữ liệu audit chỉ đọc, không cho sửa hoặc xóa từ Hub.

##### 3.2.1.1.16. Đồng bộ, trạng thái rỗng và lỗi

> Nguồn: CARE-SPEC.md §12.2.1.1.16

- Sau thao tác thành công, chỉ làm mới các chỉ số/tab bị ảnh hưởng nhưng phải đảm bảo số tổng hợp nhất quán.
- Khi không có dữ liệu, mỗi tab hiển thị trạng thái rỗng giải thích điều kiện phát sinh và hành động hợp lệ tiếp theo.
- Nếu một API tab lỗi, các tab khác vẫn sử dụng được; hiển thị lỗi cục bộ và hành động thử lại.
- Mọi thao tác ghi phải hỗ trợ chống gửi lặp và ghi audit.
- Dữ liệu tiền tệ phải hiển thị cùng currency của hợp đồng; không cộng hoặc tự quy đổi các currency khác nhau khi chưa có quy tắc quy đổi hợp lệ được cấu hình.
- Hub phải hỗ trợ responsive; dải tab và bảng có thể cuộn ngang nhưng không được làm mất hành động hoặc che dữ liệu quan trọng.

#### 3.2.1.2. Màn Sửa Hợp đồng

> Nguồn: CARE-SPEC.md §12.2.1.2

Màn Sửa Hợp đồng dùng để cập nhật thông tin của một hợp đồng đã tồn tại. Phạm vi trường được sửa phụ thuộc trạng thái hợp đồng, quyền người dùng và việc dữ liệu đã được sử dụng để sinh Rent Schedule, Payment Schedule, Expected, Actual hoặc công nợ hay chưa.

Mọi lần lưu có thay đổi dữ liệu đều bắt buộc nhập lý do chỉnh sửa. Hệ thống phải lưu đầy đủ giá trị cũ, giá trị mới, lý do, người sửa và thời gian sửa.

##### 3.2.1.2.1. Điều kiện mở màn

> Nguồn: CARE-SPEC.md §12.2.1.2.1

Người dùng chỉ được mở màn khi:

- Có `care_contract.update`; quyền này đã phụ thuộc `care_contract.view` theo mục 9.2.5.
- Hợp đồng thuộc data scope của người dùng.
- Hợp đồng vẫn tồn tại.
- Hợp đồng không bị khóa bởi quy trình thay thế, chuyển chủ hoặc tác vụ hệ thống đang xử lý.
- Người dùng có quyền xem các master data liên quan.

API phải kiểm tra lại quyền, data scope, trạng thái hợp đồng và phiên bản dữ liệu; không chỉ dựa vào việc frontend hiển thị nút `Sửa`.

##### 3.2.1.2.2. Phần đầu màn hình

> Nguồn: CARE-SPEC.md §12.2.1.2.2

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

##### 3.2.1.2.3. Quyền sửa theo trạng thái

> Nguồn: CARE-SPEC.md §12.2.1.2.3

| Trạng thái | Khả năng sửa |
|---|---|
| `draft` | Cho phép sửa toàn bộ trường chưa bị khóa bởi dữ liệu nguồn hoặc quy trình khác |
| `pending_start` | Cho phép sửa dữ liệu của hợp đồng mới; lưu Nháp chuyển về `draft`, còn hợp đồng đủ điều kiện giữ `pending_start` |
| `active` | Chỉ sửa trường quản trị không ảnh hưởng nghĩa vụ; điều khoản nghiệp vụ phải qua Phụ lục/Adjustment |
| `expiring` | Áp dụng như hợp đồng đang hiệu lực; thay đổi thời hạn phải qua Gia hạn/Phụ lục |
| `expired` | Chỉ đọc; có thể bổ sung tài liệu hoặc tạo hợp đồng thay thế |
| `terminated`, `cancelled`, `replaced` | Chỉ đọc; bổ sung tài liệu hoặc tác vụ chỉ khi trạng thái cho phép và có `care_contract.update` |

##### 3.2.1.2.4. Phân loại trường

> Nguồn: CARE-SPEC.md §12.2.1.2.4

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

##### 3.2.1.2.5. Phát hiện thay đổi

> Nguồn: CARE-SPEC.md §12.2.1.2.5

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

##### 3.2.1.2.6. Modal Lý do chỉnh sửa

> Nguồn: CARE-SPEC.md §12.2.1.2.6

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

##### 3.2.1.2.7. Xem trước ảnh hưởng

> Nguồn: CARE-SPEC.md §12.2.1.2.7

Modal phải cảnh báo khi thay đổi có thể ảnh hưởng Rent Schedule, Payment Schedule, Expected, công nợ, Actual/Payment Allocation, tiền đặt cọc, chủ sở hữu doanh thu, trạng thái hợp đồng hoặc tài liệu.

Nếu thay đổi thuộc trường bị khóa, modal không cho xác nhận lưu mà cung cấp hành động phù hợp:

- `Tạo phụ lục`.
- `Tạo Adjustment`.
- `Gia hạn hợp đồng`.
- `Tạo hợp đồng thay thế`.
- `Thay đổi chủ nhà`.
- `Chấm dứt hợp đồng`.

Lý do chỉnh sửa không được dùng để bỏ qua quy tắc khóa dữ liệu.

##### 3.2.1.2.8. Xử lý lưu

> Nguồn: CARE-SPEC.md §12.2.1.2.8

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

##### 3.2.1.2.9. Cập nhật đồng thời

> Nguồn: CARE-SPEC.md §12.2.1.2.9

Hợp đồng phải sử dụng optimistic locking bằng `version` hoặc `updated_at`.

Nếu hợp đồng đã được người khác sửa sau khi người dùng mở màn:

- Không ghi đè dữ liệu mới.
- Không tái sử dụng lý do đã nhập để tự động lưu.
- Hiển thị người và thời gian cập nhật gần nhất.
- Hiển thị các field xung đột.
- Cho phép tải dữ liệu mới nhất.
- Yêu cầu người dùng kiểm tra lại và nhập/xác nhận lý do cho lần lưu mới.

#### 3.2.1.3. Tab Lịch sử chỉnh sửa Hợp đồng

> Nguồn: CARE-SPEC.md §12.2.1.3

Hub Hợp đồng phải có tab `Lịch sử chỉnh sửa` riêng, dùng để truy vết các lần thay đổi dữ liệu hợp đồng.

Tab này khác với `Lịch sử & Audit`:

- `Lịch sử chỉnh sửa` tập trung vào các field hợp đồng đã thay đổi.
- `Lịch sử & Audit` ghi nhận toàn bộ sự kiện nghiệp vụ, thay đổi trạng thái, xác nhận, áp dụng, kích hoạt, hệ thống và bảo mật.

##### 3.2.1.3.1. Phân quyền

> Nguồn: CARE-SPEC.md §12.2.1.3.1

- Người dùng phải có `care_contract.view`.
- Lịch sử chỉnh sửa được xem bằng `care_contract.view` trong data scope; không có quyền xem lịch sử riêng.
- Người có `care_contract.view` được xem field trong data scope; không có quyền field riêng.
- Không trả dữ liệu lịch sử ngoài data scope.
- Tab chỉ đọc; không cho sửa hoặc xóa lịch sử.

##### 3.2.1.3.2. Phần tổng hợp và bộ lọc

> Nguồn: CARE-SPEC.md §12.2.1.3.2

Phần tổng hợp hiển thị tổng số lần chỉnh sửa, lần sửa gần nhất, người sửa gần nhất, số field đã thay đổi trong lần gần nhất và badge nếu có thay đổi thuộc nhóm tài chính, pháp lý hoặc master data.

Cho phép lọc theo:

- Khoảng thời gian.
- Người sửa.
- Nhóm thông tin hoặc tên field.
- Loại thay đổi: thêm, sửa hoặc loại bỏ.
- Nguồn thay đổi: màn Sửa, Phụ lục, Adjustment, import, API hoặc hệ thống.
- Từ khóa trong lý do sửa.

##### 3.2.1.3.3. Danh sách lần chỉnh sửa

> Nguồn: CARE-SPEC.md §12.2.1.3.3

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

##### 3.2.1.3.4. Chi tiết lần chỉnh sửa

> Nguồn: CARE-SPEC.md §12.2.1.3.4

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

##### 3.2.1.3.5. Quy tắc hiển thị giá trị

> Nguồn: CARE-SPEC.md §12.2.1.3.5

- ID master phải hiển thị thêm tên/mã dễ hiểu tại thời điểm sửa.
- Ngày giờ hiển thị theo múi giờ hệ thống; số tiền hiển thị cùng currency.
- Giá trị dài có thể thu gọn nhưng phải mở xem đầy đủ.
- Giá trị `null` hiển thị `Trống`.
- File hiển thị tên, phiên bản và checksum; không ghi nội dung file vào lịch sử.
- Dữ liệu trong lịch sử được hiển thị cho người có `care_contract.view` và đúng data scope; không có quyền field riêng.
- Giá trị cũ lấy từ snapshot lịch sử, không truy vấn master hiện tại để thay thế.

##### 3.2.1.3.6. Mô hình và lưu trữ lịch sử

> Nguồn: CARE-SPEC.md §12.2.1.3.6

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

##### 3.2.1.3.7. Quan hệ với Phụ lục và Adjustment

> Nguồn: CARE-SPEC.md §12.2.1.3.7

Thay đổi qua Phụ lục hoặc Adjustment cũng xuất hiện trong tab Lịch sử chỉnh sửa nếu làm thay đổi dữ liệu hợp đồng hoặc cấu hình của hợp đồng.

Bản ghi phải liên kết đến `appendix_id`, `adjustment_id` hoặc hợp đồng thay thế nếu có. Với Phụ lục và Adjustment, lưu người áp dụng, thời gian áp dụng, lý do và giá trị trước/sau.

##### 3.2.1.3.8. Không hoàn tác trực tiếp

> Nguồn: CARE-SPEC.md §12.2.1.3.8

Tab Lịch sử chỉnh sửa không cung cấp nút `Khôi phục phiên bản` trực tiếp.

Nếu cần khôi phục dữ liệu:

- Hợp đồng Nháp: tạo một lần sửa mới với lý do bắt buộc.
- Hợp đồng đã kích hoạt: tạo Phụ lục hoặc Adjustment phù hợp.
- Mọi lần khôi phục phải tạo phiên bản lịch sử mới; không xóa hoặc sửa lịch sử cũ.

---

#### 3.2.2. Modal chọn loại hợp đồng

> Nguồn: CARE-SPEC.md §12.2.2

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

#### 3.2.3. Modal Tạo phụ lục

> Nguồn: CARE-SPEC.md §12.2.3

Từ Hub Hợp đồng, người dùng nhấp `Tạo phụ lục` để mở modal trên màn hình hiện tại. Luồng được thiết kế đơn giản, không có gửi duyệt, người duyệt, cấp duyệt hoặc từ chối.

Phụ lục chỉ có hai trạng thái:

```text
draft   = Nháp
applied = Đã áp dụng
```

- `draft`: được sửa, xóa hoặc áp dụng; chưa thay đổi hợp đồng, lịch giá, lịch thanh toán, Expected hoặc công nợ.
- `applied`: đã áp dụng vào hợp đồng; chỉ đọc, không sửa, xóa hoặc chuyển lại Nháp.

##### 3.2.3.1. Điều kiện hiển thị và quyền

> Nguồn: CARE-SPEC.md §12.2.3.1

- Nút `Tạo phụ lục` hiển thị khi hợp đồng `Đang hiệu lực`, `Sắp hết hạn` hoặc trạng thái khác được phép điều chỉnh theo cấu hình nghiệp vụ.
- Hợp đồng Nháp phải được sửa trực tiếp, không tạo phụ lục.
- Hợp đồng đã chấm dứt hoặc đã hủy chỉ được tạo phụ lục bổ sung hồ sơ; phụ lục này không được làm phát sinh nghĩa vụ tài chính mới.
- Người dùng phải có `care_contract.update` và hợp đồng phải thuộc data scope.
- Người có quyền xem nhưng không có `care_contract.update` chỉ được xem phụ lục đã áp dụng.
- Không có quyền tạo, gửi duyệt, duyệt hoặc áp dụng phụ lục riêng.

##### 3.2.3.2. Thông tin và trường nhập

> Nguồn: CARE-SPEC.md §12.2.3.2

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
- `Chuyển giao quyền và nghĩa vụ`: bên chuyển giao, bên nhận, phạm vi và ngày hiệu lực. Nếu chuyển chủ nhà, điều hướng sang quy trình đổi chủ tại mục 12.2.4 (xem mục 3.2.4 của tài liệu này).
- `Thay đổi/bổ sung điều khoản` hoặc `Khác`: nội dung chi tiết và đối tượng bị ảnh hưởng.

##### 3.2.3.3. Khu vực tóm tắt ảnh hưởng

> Nguồn: CARE-SPEC.md §12.2.3.3

Khu vực tóm tắt cập nhật theo dữ liệu nhập và hiển thị:

- Rent Schedule trước/sau nếu phụ lục ảnh hưởng giá.
- Payment Schedule trước/sau và các kỳ Expected có thể bị ảnh hưởng.
- Chênh lệch tiền cọc nếu điều chỉnh điều khoản cọc.
- Expected, Payment Allocation `active` và công nợ trước/sau.
- Cảnh báo khoảng giá chồng lấn, khoảng trống hoặc ngày hiệu lực mâu thuẫn.
- Cảnh báo kỳ đã khóa, đã đối soát hoặc có Actual.

Khu vực này chỉ hỗ trợ kiểm tra khi nhập, không phải một màn preview hoặc bước duyệt riêng và không ghi dữ liệu.

##### 3.2.3.4. Hành động trong modal

> Nguồn: CARE-SPEC.md §12.2.3.4

- `Hủy`: đóng modal; nếu form đã thay đổi thì yêu cầu xác nhận mất dữ liệu.
- `Lưu nháp`: tạo/cập nhật phụ lục `draft`, chưa thay đổi dữ liệu nghiệp vụ. Nếu là Phụ lục giá, hệ thống tạo/cập nhật các dòng Rent Schedule `draft` liên kết `appendix_id`; các dòng này chưa được dùng để sinh Expected.
- `Áp dụng`: validate và mở modal `Xác nhận áp dụng phụ lục`.

`Lưu nháp` cho phép chưa có file. `Áp dụng` chỉ bật khi tất cả trường bắt buộc hợp lệ và file phụ lục đã tải lên thành công, vượt qua kiểm tra định dạng, dung lượng, checksum và an toàn.

##### 3.2.3.5. Modal Xác nhận áp dụng phụ lục

> Nguồn: CARE-SPEC.md §12.2.3.5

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

##### 3.2.3.6. Xử lý áp dụng

> Nguồn: CARE-SPEC.md §12.2.3.6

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

##### 3.2.3.7. Phụ lục đã áp dụng và sửa sai

> Nguồn: CARE-SPEC.md §12.2.3.7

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

##### 3.2.3.8. Audit và lịch sử chỉnh sửa

> Nguồn: CARE-SPEC.md §12.2.3.8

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

#### 3.2.4. Modal đổi chủ và tạo hợp đồng thay thế

> Nguồn: CARE-SPEC.md §12.2.4

Từ Hub CARE hoặc Lịch sử sở hữu, hành động `Thay đổi chủ sở hữu` mở modal đơn giản, không có gửi duyệt/phê duyệt.

Thông tin người dùng nhập:

- Chủ nhà hiện tại: chỉ đọc.
- Chủ nhà mới: bắt buộc và phải khác chủ hiện tại.
- Ngày hiệu lực: bắt buộc, chỉ chọn hôm nay hoặc tương lai.
- Lý do thay đổi: bắt buộc khi xác nhận.
- Ghi chú và tài liệu chuyển giao: không bắt buộc.
- Trạng thái chuyển giao cọc: `Chưa chuyển giao cọc` hoặc `Đã chuyển giao ngoài hệ thống`.

Ngày bắt đầu tính lại dòng tiền tự động bằng ngày hiệu lực và không hiển thị field riêng. Phương pháp phân bổ cố định là `Prorata theo ngày`, chỉ hiển thị dưới dạng thông tin; người dùng không được chọn toàn bộ cho một chủ hoặc tùy chỉnh.

Khi chủ mới và ngày hiệu lực hợp lệ, hệ thống tự tạo/đồng bộ một bản Nháp hợp đồng thay thế cho từng hợp đồng bị ảnh hưởng theo mục 2.3.3 (xem mục 5.2 của tài liệu này). Modal hiển thị từng cặp hợp đồng cũ - mới với:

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

### 3.3. Cấu trúc màn tạo dùng chung

> Nguồn: CARE-SPEC.md §12.3

Ba màn tạo là ba biến thể giao diện riêng theo `contract_type` nhưng phải sử dụng cùng khung thao tác và cùng mô hình dữ liệu nền.

Phần đầu màn hình:

- Breadcrumb `Danh sách Hợp đồng / Tạo hợp đồng`.
- Tên màn hình và badge loại hợp đồng đã chọn.
- Hành động `Đổi loại hợp đồng` chỉ khả dụng khi hợp đồng còn Nháp và phải tuân theo quy tắc tại mục 12.2.2 (xem mục 3.2.2 của tài liệu này).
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

### 3.4. Mẫu tạo Hợp đồng nhà ở

> Nguồn: CARE-SPEC.md §12.4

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

### 3.5. Mẫu tạo Hợp đồng kinh doanh

> Nguồn: CARE-SPEC.md §12.5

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

### 3.6. Mẫu tạo Hợp đồng doanh nghiệp

> Nguồn: CARE-SPEC.md §12.6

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

### 3.7. Logic tính chi phí và dòng tiền từ hợp đồng

> Nguồn: CARE-SPEC.md §12.7

#### 3.7.1. Nguồn sinh Expected

> Nguồn: CARE-SPEC.md §12.7.1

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
- Kỳ đầu, kỳ cuối và kỳ chuyển tiếp chưa trọn chu kỳ bắt buộc prorata theo số ngày dương lịch thực tế bằng công thức tại mục `5.7.7.2` (xem mục 1.7.7.2 của tài liệu này); tất cả component phải thu dùng cùng `proration_ratio`, mẫu số là số ngày thực tế của kỳ chuẩn và không cố định 30 ngày.
- Người dùng được điều chỉnh từng thành phần theo phạm vi `Chỉ kỳ này` hoặc `Từ kỳ này trở đi`; kỳ đã có Actual không được sửa số gốc.
- Occupancy `Occupied`, `Vacancy` hoặc `Pause` không tham gia công thức Expected và không tự sinh, xóa, tăng hoặc giảm nghĩa vụ hợp đồng. Việc dừng/giảm từng thành phần Expected phải có căn cứ hợp đồng, ngày dừng nghĩa vụ, Phụ lục hoặc Adjustment hợp lệ.
- Actual phải được phân bổ vào `expected_component_id` cụ thể; hệ thống không tự động quyết định tiền đã trả cho tiền thuê hay loại phí nào.

#### 3.7.2. Chi phí CARE

> Nguồn: CARE-SPEC.md §12.7.2

Phase hiện tại áp dụng các bản ghi chi phí nhập thủ công/phiên bản tại nút lá của cây cố định ba tầng gồm bảy nhóm và công thức `net_rental_revenue` tại mục `2.2.3.6`. `expense_period`, ngày hiệu lực, loại phát sinh, chứng từ và cờ khấu trừ thuế là dữ liệu của bản ghi chi phí; tự sinh kỳ phải trả, Expected/Actual Expense, công nợ chi phí, lợi nhuận, ROI và phân chia vẫn thuộc backlog phase sau.

### 3.8. Quy tắc tạo, sửa và xem hợp đồng

> Nguồn: CARE-SPEC.md §12.8

- `Nháp`: được sửa dữ liệu trực tiếp; chưa sinh Expected chính thức.
- `Chờ bắt đầu`: chưa kích hoạt hợp đồng; tự chuyển `Đang hiệu lực` tại `lease_start_date` nếu hợp đồng tạo mới, gia hạn hoặc thay thế do đổi chủ đã hoàn tất validation và vẫn hợp lệ. `signed_date` và `charge_start_date` không được dùng thay `lease_start_date` cho chuyển trạng thái này.
- Job kích hoạt phân biệt nguồn: hợp đồng mới không có `replacement_reason` chạy logic kích hoạt/sinh kỳ thông thường; `renewal` chạy logic nối kỳ; `owner_transfer` chạy logic thay chủ. Mọi nhánh phải idempotent và không sinh Expected trùng.
- `Đang hiệu lực`: mọi thay đổi ảnh hưởng giá, kỳ, mô tả phạm vi thuê hoặc thời hạn phải đi qua Adjustment/Phụ lục.
- Phase hiện tại **không có** trạng thái hoặc luồng `Tạm dừng` ở cấp Hợp đồng. Enum trạng thái hợp đồng chỉ áp dụng theo mục 5.7.13 (xem mục 1.7.13 của tài liệu này); giao diện không cung cấp hành động `Tạm dừng`/`Tiếp tục` cho hợp đồng. `payment_period.status = generation_paused` là trạng thái của kỳ thanh toán và `Occupancy Timeline.status = pause` là trạng thái vận hành tài sản; cả hai không phải trạng thái hợp đồng và không được dùng để suy diễn hoặc cập nhật `contract.status`.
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

---

## 4. Trạng thái Hợp đồng "Tạm dừng" (Contract Pause)

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md

> **Trạng thái tài liệu:** DRAFT — đề xuất chờ xác nhận, chưa hợp nhất vào `CARE-SPEC.md`, chưa cài đặt vào `care-demo`.

Tài liệu này chỉ tổng hợp đề xuất bổ sung nghiệp vụ:

1. Cho phép chuyển trạng thái Hợp đồng sang `Tạm dừng` (`paused`) khi có lý do bất khả kháng.
2. Trong khoảng thời gian tạm dừng, miễn nghĩa vụ tiền thuê (Rent) phát sinh từ hợp đồng đó.
3. Bắt buộc nhập khoảng thời gian (ngày bắt đầu, ngày dự kiến kết thúc) và lý do tạm dừng.
4. Ghi log/audit đầy đủ cho hành động tạm dừng và tiếp tục.

Tài liệu là phần update bổ sung, không thay thế toàn bộ đặc tả gốc trong `CARE-SPEC.md`.

### 4.0. Quan hệ với quyết định đã đóng trước đó

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §0

Tài liệu [CARE-OPEN-QUESTIONS-CONTRACT-PAUSE.md](CARE-OPEN-QUESTIONS-CONTRACT-PAUSE.md) đã ghi nhận quyết định ngày 06/08/2026: phase trước đó **không có** trạng thái/luồng `Tạm dừng` ở cấp Hợp đồng.

Đề xuất này **mở lại** phạm vi đó theo yêu cầu nghiệp vụ mới (lý do bất khả kháng, miễn tiền thuê trong thời gian tạm dừng). Nếu được chấp thuận, cần:

- Cập nhật `CARE-OPEN-QUESTIONS-CONTRACT-PAUSE.md` từ `OUT_OF_SCOPE` sang `SUPERSEDED_BY / CARE-SPEC-UPDATE-CONTRACT-PAUSE.md`.
- Sửa `CARE-SPEC.md` mục `5.7.13` (thêm enum `paused`) và mục `12.8` (bỏ câu "Phase hiện tại không có trạng thái hoặc luồng Tạm dừng ở cấp Hợp đồng").
- Đồng bộ logic vào `care-demo` theo đúng rule đồng bộ hai chiều của repo (trừ phần phân quyền, theo ngoại lệ đã có trong `CLAUDE.md`).

Các quyết định nghiệp vụ cốt lõi đã được xác nhận với người dùng:

| Quyết định | Lựa chọn đã chốt |
|---|---|
| Phạm vi miễn phí trong lúc pause | Chỉ tiền thuê (Rent); Fee (điện, nước, dịch vụ, quản lý...), thuế/khoản thu hộ vẫn tính bình thường theo lịch gốc |
| Ảnh hưởng `lease_end_date` | Không tự động lùi; giữ nguyên ngày kết thúc gốc |
| Cơ chế resume | Thủ công — người có quyền phải bấm `Tiếp tục` |
| Tạm dừng hồi tố | Cho phép tự do, kể cả đè lên kỳ đã `locked`/đã có Actual, xử lý bằng Adjustment |

### 4.1. Enum trạng thái Hợp đồng — bổ sung `paused`

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §1

Sửa `CARE-SPEC.md` mục `5.7.13`:

```text
draft                 = Nháp
pending_start         = Chờ bắt đầu
active                = Đang hiệu lực
expiring              = Sắp hết hạn
paused                = Tạm dừng               <-- MỚI
active                = Đang hiệu lực
expired               = Hết hạn
terminated            = Chấm dứt trước hạn
cancelled             = Hủy trước hiệu lực
replaced              = Được hợp đồng khác thay thế
```

#### 4.1.1. Ma trận chuyển trạng thái

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §1.1

| Từ | Sang | Điều kiện |
|---|---|---|
| `active` | `paused` | Có `care_contract.update`, đúng data scope, nhập đủ dữ liệu tạm dừng tại mục `2` |
| `expiring` | `paused` | Như trên |
| `paused` | `active` hoặc `expiring` | Người dùng bấm `Tiếp tục`; trạng thái đích tính lại theo khoảng cách tới `lease_end_date` tại thời điểm resume, dùng cùng ngưỡng ≤1 tháng như mục `5.7.13` hiện có |
| `paused` | `terminated` | Cho phép chấm dứt trực tiếp từ `paused` mà không bắt buộc resume trước (bất khả kháng có thể dẫn tới chấm dứt hẳn); áp dụng nguyên vẹn quy tắc chấm dứt tại `5.7.11` |
| `draft`, `pending_start` | `paused` | **Không cho phép.** Hợp đồng chưa kích hoạt/chưa phát sinh nghĩa vụ nên không có gì để "tạm dừng"; người dùng dùng `Lưu nháp`/hủy nếu cần trì hoãn |
| `expired`, `cancelled`, `replaced` | `paused` | **Không cho phép** — trạng thái đã đóng |

- Chỉ một giai đoạn pause được active tại một thời điểm cho một hợp đồng (không cho tạo pause mới khi đang `paused`).
- Request tạm dừng/tiếp tục phải idempotent theo `idempotency_key`, dùng `version` để chống ghi đè đồng thời — nhất quán với các luồng trạng thái khác trong spec.

#### 4.1.2. Ảnh hưởng tới điều kiện Gia hạn (`5.7.11`)

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §1.2

- Nút `Gia hạn` hiện chỉ hiện khi hợp đồng `active`/`expiring`. Hợp đồng `paused` **không** thỏa điều kiện này — ẩn nút `Gia hạn` cho tới khi resume. Nếu `lease_end_date` sắp tới trong lúc đang `paused`, hệ thống phải tạo cảnh báo/nhắc việc để người phụ trách chủ động resume hoặc chấm dứt trước hạn, tránh hợp đồng "treo" ở `paused` qua khỏi ngày kết thúc gốc.
- Vì `lease_end_date` không tự lùi (theo quyết định đã chốt), thời hạn thuê thực tế bị rút ngắn tương ứng số ngày pause trừ khi người dùng chủ động tạo Phụ lục gia hạn thời hạn riêng (cơ chế Phụ lục thay đổi thời hạn đã có sẵn tại mục `5.9`/`12.2`).

### 4.2. Luồng thao tác

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §2

#### 4.2.1. Entry point

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §2.1

- Không có nút `Tạm dừng` độc lập tại Hub Hợp đồng, theo đúng pattern đã dùng cho `Chấm dứt` (`5.7.11`): người có `care_contract.update` mở màn **Sửa Hợp đồng**, đổi field trạng thái sang `Tạm dừng`.
- Đây là thao tác áp dụng trực tiếp, **không có gửi duyệt/người duyệt**, nhất quán với toàn bộ nguyên tắc luồng trạng thái khác trong spec (Adjustment, thay đổi trạng thái vận hành CARE...).

#### 4.2.2. Dữ liệu bắt buộc khi tạm dừng

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §2.2

| Trường | Bắt buộc | Quy tắc |
|---|---:|---|
| `pause_from` | Có | Ngày bắt đầu tạm dừng; **cho phép** quá khứ, hôm nay hoặc tương lai (hồi tố tự do theo quyết định đã chốt) |
| `pause_to_expected` | Có | Ngày dự kiến kết thúc tạm dừng; phải `>= pause_from`; chỉ là mốc tham chiếu/nhắc việc, **không** tự động resume tại ngày này |
| `pause_reason_code` | Có | Enum: `force_majeure_natural_disaster`, `force_majeure_legal_order`, `property_damage_repair`, `dispute_legal_hold`, `other` |
| `pause_reason_note` | Có | Textarea, tối thiểu 10 ký tự có nghĩa, tối đa 1.000 ký tự; bắt buộc khi `pause_reason_code = other`, khuyến khích luôn nhập để phục vụ audit — áp dụng validation giống Modal Lý do chỉnh sửa tại `12.2.1.2.6` |
| Tài liệu đính kèm | Không | Chứng từ bất khả kháng nếu có (thông báo thiên tai, quyết định cơ quan nhà nước...) |

Khi bấm `Lưu thay đổi`, mở modal xác nhận riêng `Xác nhận tạm dừng hợp đồng` (không dùng chung modal `12.2.1.2.6` vì cần thêm cảnh báo tài chính đặc thù — xem mục `2.4`), yêu cầu xác nhận rõ:

> Trong thời gian tạm dừng, hệ thống sẽ **miễn tiền thuê (Rent)** phát sinh từ {pause_from} đến khi được tiếp tục. Các loại phí khác (điện, nước, dịch vụ, quản lý...) và khoản thu hộ/thuế **vẫn tính và thu bình thường theo lịch gốc**. Hành động này không tự động thay đổi ngày kết thúc hợp đồng.

#### 4.2.3. Dữ liệu khi tiếp tục (`Tiếp tục` / resume)

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §2.3

| Trường | Bắt buộc | Quy tắc |
|---|---:|---|
| `pause_to_actual` | Có | Ngày tạm dừng thực tế kết thúc; có thể khác `pause_to_expected` (sớm hơn hoặc muộn hơn); không được trước `pause_from` |
| `resume_note` | Không | Ghi chú nếu ngày thực tế khác dự kiến |

Sau khi resume, trạng thái đích (`active` hay `expiring`) tính lại theo khoảng cách thực tế từ hôm nay tới `lease_end_date`, dùng đúng ngưỡng đã có trong `5.7.13`/`5.7.11`.

#### 4.2.4. Cảnh báo ảnh hưởng dữ liệu tài chính

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §2.4

Modal xác nhận (cả tạm dừng lẫn tiếp tục) phải liệt kê, giống pattern `12.2.1.2.7`:

- Số kỳ Payment Period bị ảnh hưởng trong khoảng pause.
- Số kỳ đã `locked` hoặc đã có Actual nằm trong khoảng pause — nếu có, cảnh báo rõ hệ thống sẽ tạo Adjustment hoàn ngược thay vì sửa Actual/kỳ đã khóa (xem mục `3.3`).
- Không cho xác nhận nếu tồn tại Adjustment `draft` chưa xử lý xong trên cùng kỳ bị ảnh hưởng (tránh xung đột áp dụng đồng thời).

### 4.3. Xử lý Expected/Payment Period trong khoảng tạm dừng

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §3

Nguyên tắc chung: **chỉ Rent Component bị miễn**; Fee Component (điện, nước, dịch vụ, quản lý, gửi xe... theo `Setting > Danh mục phí`), thuế/khoản thu hộ giữ nguyên nghĩa vụ, vẫn phát sinh Expected và thu bình thường theo đúng lịch gốc trong toàn bộ khoảng pause — kể cả các loại phí theo định mức tiêu thụ thực tế (điện, nước) vẫn tính theo cách đo/điều khoản hiện hành của hợp đồng, đề xuất này không thay đổi cách tính các phí đó.

#### 4.3.1. Kỳ chưa tạo Expected (`planned`)

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §3.1

- Kỳ nằm **trọn** trong `[pause_from, pause_to_actual]`: chuyển `payment_period.status = generation_paused` cho phần Rent; Fee/thuế của kỳ đó vẫn tạo Expected bình thường theo lịch.
- Kỳ **giao nhau một phần** với khoảng pause (đầu hoặc cuối): áp dụng cơ chế kỳ chưa trọn chu kỳ đã có sẵn tại `5.7.7.2`, dùng đúng `partial_period_reason` đã được định nghĩa từ trước nhưng chưa từng được kích hoạt ở cấp hợp đồng:
  - `obligation_pause` cho phần kỳ bị cắt khi bắt đầu tạm dừng.
  - `obligation_resume` cho phần kỳ bị cắt khi resume.
  - Rent Component prorate theo đúng công thức `5.7.7.2` (mẫu số là số ngày thực tế của kỳ chuẩn), chỉ tính Rent cho phần ngày **ngoài** khoảng pause; Fee Component không bị prorate theo pause (giữ nguyên số phải thu đầy đủ của kỳ, trừ khi bản thân Fee đó vốn đã prorate theo lý do khác như đầu/cuối hợp đồng).

#### 4.3.2. Kỳ đã tạo Expected nhưng chưa `locked`/chưa có Actual

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §3.2

- Rent Component của kỳ chuyển sang `adjustment_required`; tạo Adjustment `waiver`, `direction = decrease`, `reason_code` tham chiếu tới lý do pause, gắn `expected_period_id`/`expected_component_id` tương ứng, theo đúng mô hình dữ liệu `6.3.2`.
- Adjustment áp dụng phần Rent tương ứng đúng số ngày prorate nằm trong khoảng pause, dùng cùng công thức `5.7.7.2`.
- Không sửa đè Expected gốc, không xóa Payment Schedule — đúng nguyên tắc bất biến `6.0.1`.

#### 4.3.3. Kỳ đã `locked` hoặc đã có Actual trong khoảng pause (hồi tố)

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §3.3

Theo quyết định đã chốt (cho hồi tố tự do, xử lý bằng Adjustment):

1. Nếu kỳ `locked`: phải mở khóa kỳ trước khi áp dụng Adjustment, đúng quy tắc đã có tại bảng `6.3.1` ("Điều chỉnh component thuộc kỳ đã khóa → Phải mở khóa kỳ trước khi áp dụng Adjustment").
2. Tạo Adjustment `waiver`/`credit_adjustment`, `direction = decrease` cho phần Rent tương ứng số ngày pause của kỳ đó. **Không sửa Actual, không đảo Payment Allocation** — đúng nguyên tắc bất biến `6.0.1`/`6.0.2` và bảng `6.3.1`.
3. Nếu Actual đã thu **vượt** nghĩa vụ Rent còn lại sau khi trừ phần miễn (khách đã trả tiền cho kỳ giờ được miễn), hệ thống **không tự động hoàn tiền** — đúng giới hạn đã nêu tại `6294-6296` ("Phase hiện tại không có đối tượng, trạng thái hoặc luồng duyệt Credit note riêng"). Phần chênh lệch này phải:
   - Hiển thị rõ ràng như "số dư Rent đã thu vượt do tạm dừng hồi tố" trên Hub Hợp đồng/Adjustment liên quan, và
   - Được xử lý thủ công bằng cách bù trừ vào Adjustment giảm của kỳ Rent kế tiếp (nếu còn), hoặc xử lý hoàn tiền ngoài hệ thống theo quy trình kế toán hiện có — **không** thuộc phạm vi tự động của đề xuất này.
4. Modal xác nhận tạm dừng (mục `2.4`) phải liệt kê rõ các kỳ thuộc trường hợp này trước khi cho xác nhận, để người thực hiện ý thức được cần xử lý thủ công phần chênh lệch.

#### 4.3.4. Idempotency và tính toàn vẹn

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §3.4

- Toàn bộ Adjustment tự sinh khi tạm dừng/tiếp tục phải nằm trong cùng transaction với việc đổi `contract.status`; lỗi một bước → rollback toàn bộ.
- Không được sinh Adjustment trùng cho cùng kỳ nếu request tạm dừng bị gửi lặp (idempotency_key).

### 4.4. Độc lập với Occupancy Timeline và trạng thái Hàng hóa

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §4

Giữ nguyên nguyên tắc "các lớp độc lập" đã xác lập xuyên suốt spec:

- Tạm dừng hợp đồng **không** tự động tạo giai đoạn `Pause` trên Occupancy Timeline của CARE, và **không** tự động đổi trạng thái Hàng hóa.
- Nếu hoạt động khai thác thực tế của tài sản cũng ngừng theo, người dùng phải chủ động cập nhật Occupancy Timeline riêng theo `2.2.2.2.6`.
- Nếu trạng thái Hợp đồng `paused` nhưng Occupancy Timeline vẫn `Occupied`, đây không phải lỗi hệ thống — chỉ hiển thị cảnh báo sai lệch nếu nghiệp vụ yêu cầu (tương tự cơ chế cảnh báo tại `2.2.1.1`, có thể mở rộng bảng đó thêm dòng `paused`/`Occupied` nếu được duyệt).

### 4.5. Báo cáo, KPI, Risk

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §5

- Hợp đồng `paused` bị loại khỏi doanh thu Rent đang hoạt động và KPI chính thức trong khoảng thời gian pause, nhất quán với nguyên tắc loại `generation_paused`/`not_applicable`/`draft` khỏi Expected chính thức tại `6.0.4`/`5031`/`5173`.
- Danh sách Hợp đồng, bộ lọc trạng thái và Dashboard phải hỗ trợ giá trị `paused` như một trạng thái hiển thị riêng (không gộp vào `active`/`terminated`).
- Bổ sung chỉ số theo dõi riêng: "Đang tạm dừng", "Tạm dừng quá `pause_to_expected`" (để Risk phát hiện các hợp đồng treo pause quá lâu chưa resume/chấm dứt).

### 4.6. Audit và log

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §6

Bổ sung các trường audit tối thiểu trên hợp đồng (giống pattern `5.7.14`):

| Trường | Kiểu | Ghi chú |
|---|---|---|
| `paused_by`, `paused_at` | ID/Datetime | Người và thời điểm thao tác tạm dừng |
| `pause_from`, `pause_to_expected` | Date | Khoảng thời gian đã nhập |
| `pause_reason_code`, `pause_reason_note` | Enum/Text | Lý do bất khả kháng |
| `pause_documents` | Danh sách file | Chứng từ đính kèm nếu có |
| `resumed_by`, `resumed_at`, `pause_to_actual`, `resume_note` | ID/Datetime/Date/Text | Người và thời điểm tiếp tục |
| `related_adjustment_ids` | Danh sách ID | Các Adjustment được sinh do pause/resume này |

- Mỗi lần tạm dừng/tiếp tục là một dòng lịch sử riêng (không sửa đè); một hợp đồng có thể có nhiều chu kỳ pause khác nhau theo thời gian (miễn không chồng lấn).
- Audit trước/sau bắt buộc khi đổi trạng thái sang/ra khỏi `paused`, đúng nguyên tắc chung tại `5.7.14`.
- Thông báo lỗi gợi ý (đặt tên theo pattern hiện có của spec):
  - `CONTRACT_PAUSE_INVALID_STATUS`: hợp đồng không ở `active`/`expiring` khi yêu cầu tạm dừng.
  - `CONTRACT_PAUSE_ALREADY_ACTIVE`: hợp đồng đang có một giai đoạn pause khác chưa resume.
  - `CONTRACT_PAUSE_INVALID_RANGE`: `pause_to_expected < pause_from` hoặc `pause_to_actual < pause_from`.
  - `CONTRACT_PAUSE_STALE_DATA`: dữ liệu đã đổi trong lúc modal mở (version conflict).

### 4.7. Việc cần làm nếu đề xuất được duyệt

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §7

1. Cập nhật `CARE-SPEC.md`:
   - Mục `5.7.13`: thêm enum `paused` và ma trận chuyển trạng thái tại mục `1.1` trên.
   - Mục `5.7.11`: bổ sung quy tắc tạm dừng song song với quy tắc gia hạn/chấm dứt hiện có; cập nhật điều kiện hiện nút `Gia hạn`.
   - Mục `5.7.7.1`/`5.7.7.2`: xác nhận kích hoạt chính thức `generation_paused` và `obligation_pause`/`obligation_resume` ở cấp hợp đồng (hiện đã có enum nhưng chưa có luồng nào sinh ra chúng).
   - Mục `6.3`: bổ sung "tạm dừng hợp đồng" vào danh sách điểm bắt đầu tạo Adjustment tại `6.3.3` (đã có sẵn cụm "dừng nghĩa vụ" — cần làm rõ đây chính là luồng đó).
   - Mục `12.8`: bỏ đoạn khẳng định không có trạng thái `Tạm dừng`.
2. Cập nhật `CARE-OPEN-QUESTIONS-CONTRACT-PAUSE.md` sang trạng thái `SUPERSEDED`.
3. Đồng bộ `care-demo`: thêm trạng thái `paused` vào state machine hợp đồng, form Sửa Hợp đồng, modal tạm dừng/tiếp tục, hiển thị badge trạng thái, và logic miễn Rent trong tính Expected — **trừ** phần phân quyền chi tiết theo ngoại lệ đã có trong `CLAUDE.md`.
4. Build/typecheck/lint prototype sau khi đồng bộ.

### 4.8. Điểm còn cần xác nhận thêm trước khi triển khai

> Nguồn: CARE-SPEC-UPDATE-CONTRACT-PAUSE.md §8

Các điểm dưới đây tôi đã tự đề xuất giá trị mặc định hợp lý dựa trên pattern sẵn có của spec, nhưng nên được xác nhận thêm trước khi code:

- Danh mục `pause_reason_code` (mục `2.2`) — có cần thêm loại lý do nào khác ngoài 4 loại đề xuất không?
- Ngưỡng validation `pause_reason_note` (10–1.000 ký tự) — có muốn dùng chung với mức đang áp dụng cho `Lý do chỉnh sửa` (`12.2.1.2.6`) hay set riêng?
- Có cần giới hạn số lần tạm dừng tối đa trên một hợp đồng, hoặc tổng số ngày pause tối đa, để tránh lạm dụng không?

---

## 5. Hợp đồng trong CARE record và Customer Hub

### 5.1. Tab Hợp đồng (Hub CARE)

> Nguồn: CARE-SPEC.md §2.2.3.3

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

### 5.2. Hợp đồng thay thế

> Nguồn: CARE-SPEC.md §2.3.3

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

### 5.3. Tab Hợp đồng (Customer Hub)

> Nguồn: CARE-SPEC.md §2.6.5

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

### 5.4. Quy tắc áp dụng quyền Hợp đồng

> Nguồn: CARE-SPEC.md §9.2.4

- Không có `care_contract.view`: ẩn menu/danh sách hợp đồng, link mở Hub Hợp đồng và tab Hợp đồng trong Hub CARE; mã hợp đồng tại màn khác chỉ hiển thị dạng văn bản nếu người dùng có quyền xem bản ghi cha.
- Có `care_contract.view`: được xem Hub Hợp đồng và dữ liệu trong các tab của Hub, bao gồm số tiền, tài liệu và audit thuộc data scope; không mặc nhiên có quyền tạo, sửa hoặc xóa.
- Không có `care_contract.create`: ẩn/vô hiệu hóa mọi hành động `Tạo hợp đồng`, `Tạo từ Deal`, `Tạo trực tiếp` và `Tạo hợp đồng thay thế`.
- Không có `care_contract.update`: ẩn/vô hiệu hóa `Sửa`, `Kiểm tra & kích hoạt` và mọi hành động thêm hoặc làm thay đổi record trong các tab của Hub Hợp đồng, gồm Actual, Payment Allocation, Adjustment, Phụ lục, total kỳ chưa trọn, đối soát và khóa/mở khóa; API phải chặn thao tác tương ứng.
- Không có `care_contract.delete`: ẩn/vô hiệu hóa `Xóa` hợp đồng Nháp.
- Có `care_contract.update`: được sửa, kiểm tra và kích hoạt/chuyển `pending_start` cho hợp đồng Nháp; đồng thời được thêm/thao tác các record thuộc tab trong Hub Hợp đồng theo trạng thái và data scope. Quyền này không cho sửa đè trường đã khóa của hợp đồng đã kích hoạt và không bỏ qua luồng Adjustment/Phụ lục hoặc validation nghiệp vụ.
- Có `care_contract.delete` không cho xóa hợp đồng đã kích hoạt hoặc hợp đồng Nháp đã phát sinh dữ liệu bị khóa theo mục 12.2.1 (xem mục 3.2.1 của tài liệu này).
- `care_contract.create` và `care_contract.delete` chỉ điều khiển việc tạo/xóa hồ sơ Hợp đồng gốc; không được dùng làm điều kiện tạo hoặc xóa record con trong tab.
