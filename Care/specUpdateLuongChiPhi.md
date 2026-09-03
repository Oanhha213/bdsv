# CARE - Spec Update: Tab Luồng chi phí

> **Đã hợp nhất vào CARE-SPEC.md (2026-08-20):** Toàn bộ nội dung nghiệp vụ của tài liệu này đã được hợp nhất vào `CARE-SPEC.md` mục 2.2.3.12 (Tab Luồng chi phí, gồm các mục con 2.2.3.12.1–2.2.3.12.5). Quy tắc sinh nhắc việc khi khách trả hộ chi phí chủ chịu nằm tại `CARE-SPEC.md` mục 2.2.4.11. File này được giữ lại nguyên trạng làm tài liệu tham khảo lịch sử; mọi cập nhật nghiệp vụ về sau phải thực hiện tại `CARE-SPEC.md`.

Tài liệu này chỉ tổng hợp phần cập nhật spec liên quan đến tab mới `Luồng chi phí` trong `Hub CARE`, và các thay đổi kèm theo tại tab `Chi phí` (đã cập nhật trực tiếp trong `CARE-SPEC.md` mục 2.2.3.6).

Tài liệu này là phần update bổ sung, không thay thế toàn bộ đặc tả gốc trong `CARE-SPEC.md`. Toàn bộ cây phân loại chi phí ba tầng (Nhóm/Loại/Danh mục), mô hình `dòng chi phí`/`bản ghi chi phí`, `recording_mode`, `cycle`, quy tắc chứng từ, khấu trừ thuế và các công thức `total_care_cost`/`net_rental_revenue` **giữ nguyên** như `CARE-SPEC.md` mục 2.2.3.6 (dòng ~857-1036) — tài liệu này chỉ mô tả phần thay đổi: tab mới sở hữu hành động ghi, và 2 field phân loại mới.

---

## 1. Mục tiêu cập nhật

Trước đây tab `Chi phí` vừa là nơi nhập liệu vừa là nơi tổng hợp. Cập nhật này tách thành 2 tab:

- **`Luồng chi phí` (mới)**: nơi duy nhất để thêm, điều chỉnh, hủy bản ghi chi phí và quản lý chứng từ. Bổ sung khả năng phân biệt một bản ghi là chi phí **chung** (toàn tài sản) hay **riêng** (gắn với 1 hợp đồng cụ thể), và bên nào **chịu** chi phí đó (**chủ chịu** hay **khách chịu**).
- **`Chi phí` (đã có)**: chỉ còn là màn tổng hợp read-only, hiển thị lại cây phân loại và các chỉ số tổng hợp từ dữ liệu do `Luồng chi phí` tạo ra. Xem `CARE-SPEC.md` mục 2.2.3.6 đã cập nhật.

Khi một bản ghi được đánh dấu **khách chịu** và phạm vi **riêng** (đã gắn đúng 1 hợp đồng), hệ thống tự sinh một Expected Component tương ứng cho hợp đồng đó, tái dùng đúng vòng đời Expected Component/Actual/Allocation đã có (`CARE-SPEC.md` mục 3892-3925, 3774-4093) — không tạo cơ chế công nợ song song mới.

Đây cũng là nơi phát sinh số phải thu hàng tháng cho các loại phí trên hợp đồng đã khai báo `contract_fee.is_fixed_amount = false` ("không có mức phí mặc định theo tháng", `CARE-SPEC.md` mục 5.7.10/12.3 item 7): hợp đồng chỉ khai báo loại phí đang áp dụng, còn số tiền thực thu mỗi tháng phải nhập tại đây bằng một bản ghi `Riêng` + `Khách chịu` + đúng hợp đồng đó. `fee_category_id` trên hợp đồng và `care_expense_line_id` chọn khi nhập tại đây cùng tham chiếu một cây phân loại chi phí duy nhất (`CARE-SPEC.md` mục 2.2.3.6/5.7.10) nên việc đối chiếu là tự động theo ID, không còn hai danh mục độc lập cần khớp thủ công theo tên.

Quy tắc chung không đổi so với `CARE-SPEC.md` mục 2.2.3.6:

- Vẫn dùng chung cây phân loại 7 nhóm/41 loại/38 danh mục cố định theo seed.
- Vẫn không quản lý nhà cung cấp, tự sinh kỳ phải trả, ngày đến hạn, giao dịch chi, trạng thái thanh toán hay đối soát hóa đơn.
- Không có công thức tự động phân bổ % một khoản chi phí chung xuống nhiều hợp đồng con — việc này vẫn thuộc Backlog (`CARE-SPEC-BACKLOG.md` mục 2.4, 2.12). Một bản ghi chi phí chỉ gắn được tối đa 1 hợp đồng (`scope = rieng`); muốn ghi nhận phần chi phí của từng hợp đồng thì tạo nhiều bản ghi riêng biệt, mỗi bản ghi gắn đúng 1 hợp đồng.
- Không có entity "hợp đồng con" hoặc "đơn vị thuê (phòng/tầng)" độc lập; "đơn vị nào" trong yêu cầu nghiệp vụ tương ứng với việc chọn 1 hợp đồng đang hiệu lực trên chính CARE đó (một CARE có thể có nhiều hợp đồng đồng thời theo `CARE-SPEC.md` dòng 3108). Theo dõi chi phí đến cấp phòng/tầng thật sự vẫn thuộc Backlog `Rental Unit/Leasable Space`.

---

## 2. Phạm vi áp dụng

Hành động ghi (thêm/điều chỉnh/hủy bản ghi, quản lý chứng từ) **chỉ** có tại tab `Luồng chi phí` trong `Hub CARE`, đặt ngay sau tab `Chi phí`. `Hub Hợp đồng` không có UI ghi cho luồng này, nhưng dữ liệu phát sinh được hiển thị lại ở hai nơi:

- Tab `Dòng tiền` của hợp đồng (và của CARE): Expected Component tự sinh xuất hiện như mọi Expected Component khác, tham gia đầy đủ vòng đời Actual/Allocation/Adjustment. Tại tab con `Thành phần Expected`, component này phải **hiển thị rõ nguồn gốc** theo mục `11`.
- Tab `Khoản thu/phí` của hợp đồng: hiển thị read-only danh sách khoản khách chịu phát sinh từ Luồng chi phí, theo mục `8`.

---

## 3. Quyền truy cập

- Người có `care.view` và đúng data scope được xem bảng bản ghi của tab `Luồng chi phí`.
- Người có thêm `care.update` được thêm bản ghi, điều chỉnh, gỡ chứng từ và hủy bản ghi khi CARE không bị khóa — giữ nguyên đúng quyền đã áp dụng cho hành động ghi tại `CARE-SPEC.md` mục 2.2.3.6 trước khi tách tab.
- Khi thiếu `care.update`, ngoài data scope hoặc CARE bị khóa: UI không hiển thị hành động ghi; API vẫn phải kiểm tra quyền, scope, trạng thái khóa và `version`.

---

## 4. Field mới trên bản ghi chi phí

Bổ sung vào bản ghi chi phí đã đặc tả tại `CARE-SPEC.md` mục 2.2.3.6 (bảng "Mỗi bản ghi chi phí lưu tối thiểu"):

| Field | Bắt buộc | Quy tắc |
|---|---:|---|
| `scope` | Có | `chung` hoặc `rieng`. `chung` = chi phí toàn tài sản, không gắn hợp đồng cụ thể; `rieng` = gắn với đúng 1 hợp đồng |
| `contract_id` | Có điều kiện | Bắt buộc và phải khác `null` khi `scope = rieng`; bắt buộc là `null` khi `scope = chung`. Hợp đồng tham chiếu phải thuộc cùng `care_record_id` và đang ở trạng thái `Hiệu lực` hoặc `Sắp hết hạn` tại thời điểm lưu |
| `cost_bearer` | Có | `chu_chiu` (chủ nhà tự chi) hoặc `khach_chiu` (khách thuê phải trả). Field độc lập với `payment_group` hiện có — `payment_group` tiếp tục chỉ là metadata "Loại phát sinh" theo đúng nghĩa đã đặc tả tại mục 2.2.3.6, không dùng để suy ra bên chịu chi phí |
| `generated_component_id` | Không | Server set khi đã tự sinh Expected Component liên kết (mục 5); dùng để tránh sinh trùng, để đồng bộ khi sửa `amount`, và để gỡ đúng component khi hủy bản ghi |

`scope`, `contract_id` và `cost_bearer` là metadata phân loại; giống `payment_group`, chứng từ và `is_tax_deductible` đã đặc tả tại `CARE-SPEC.md` dòng 988/1012, các field này **không tự làm đổi `amount` hoặc các công thức `total_care_cost`/`net_rental_revenue`/subtotal loại/nhóm** — điểm khác biệt duy nhất là quy tắc tự sinh Expected Component ở mục 5 dưới đây.

`payment_group` (Loại phát sinh, `CARE-SPEC.md` mục 2.2.3.6) có thêm giá trị thứ ba dùng tại chính form thêm/sửa bản ghi của tab này: `tenant_direct_group` ("Khách chi") — khách thuê tự thanh toán trực tiếp cho bên thứ ba, tiền không qua CARE/công ty thu hộ; khác với `leasing_group` ("Thu của khách") là công ty đứng ra thu tiền từ khách. Cũng như hai giá trị cũ, đây chỉ là metadata phân loại, không ảnh hưởng `cost_bearer`/quy tắc tự sinh Expected Component ở mục 5.

---

## 5. Quy tắc tự sinh Expected Component

Áp dụng khi tạo mới hoặc điều chỉnh một bản ghi chi phí đang `active`:

1. Nếu `cost_bearer = khach_chiu` và `scope = rieng` (đã có `contract_id` hợp lệ):
   - Xác định các `expected_period`/kỳ dòng tiền của `contract_id` đó chưa bị khóa (`locked = false`) và khớp kỳ áp dụng:
     - Với `recording_mode = periodic_actual` hoặc `one_time`: chỉ kỳ có `period` trùng `expense_period` của bản ghi.
     - Với `recording_mode = recurring_fixed`: mọi kỳ chưa khóa từ `effective_date` trở đi (tương tự cách một `contract_fee` với `included_in_rent = false` sinh Expected Component ở mục 12.3 item 7).
   - Với mỗi kỳ khớp, tạo một `expected_component` mới: `component_type = other_fee`, `original_amount = amount` của bản ghi, nhãn hiển thị gồm tên dòng chi phí kèm chú thích nguồn gốc "từ Luồng chi phí", và lưu tham chiếu `source_care_expense_entry_id` trỏ về bản ghi chi phí (song song với `source_contract_fee_id` đã có cho khoản phí khai trên hợp đồng — hai nguồn không loại trừ nhau).
   - Ghi `generated_component_id` lên bản ghi chi phí. Nếu không có kỳ nào khớp/còn mở, không sinh gì cả, UI hiển thị trạng thái "Chưa sinh" và không chặn việc lưu bản ghi chi phí.
2. Nếu `cost_bearer = khach_chiu` nhưng `scope = chung` (không có `contract_id`): không tự sinh Expected Component. UI cảnh báo: "Khoản này đánh dấu khách chịu nhưng chưa gắn hợp đồng nên không tự sinh khoản phải thu; muốn thu của khách cần chọn hợp đồng cụ thể hoặc khai báo thủ công tại mục 7 của hợp đồng."
3. Nếu `cost_bearer = chu_chiu`: không tự sinh Expected Component dù `scope` là gì.
4. **Điều chỉnh bản ghi đã có `generated_component_id`**: nếu `amount` thay đổi, cập nhật lại `original_amount`/`final_amount` của đúng Expected Component đó ở các kỳ **chưa khóa và chưa có `payment_allocation` đang `active`** trỏ tới nó; kỳ đã khóa hoặc đã có Allocation active giữ nguyên, không tự tính lại (tương tự quy tắc "Ngừng thu" tại mục 12.3 item 7). Nếu `scope`/`contract_id`/`cost_bearer` đổi khiến điều kiện ở bước 1 không còn thỏa, gỡ Expected Component khỏi các kỳ đủ điều kiện gỡ theo đúng quy tắc đó, rồi tái sinh theo bộ giá trị mới nếu vẫn thỏa điều kiện.
5. **Hủy bản ghi** (`record_status = voided`): gỡ Expected Component đã sinh khỏi các kỳ chưa khóa và chưa có Allocation active; kỳ đã khóa/đã có Allocation giữ nguyên lịch sử, không tự xóa hoặc tính lại. `generated_component_id` trên bản ghi được xóa sau khi gỡ.
6. Từ thời điểm được sinh, Expected Component này đi theo đúng vòng đời chung: chỉ được tính vào doanh thu/công nợ/KPI khi thuộc kỳ `total_confirmation_status = confirmed`, có Actual `record_status = recorded` và `payment_allocation status = active` trỏ tới đúng nó (`CARE-SPEC.md` dòng 1014-1026, 3774-4093). Điều chỉnh số tiền sau khi đã có Allocation phải qua Adjustment như mọi Expected Component khác, không sửa trực tiếp.

**Trường hợp ngược chiều — không sinh Expected mà sinh nhắc việc.** Khi bản ghi có `payment_group = tenant_direct_group` (`Khách chi`) **và** `cost_bearer = chu_chiu` (`Chủ chịu`), khách thuê đã ứng tiền cho một nghĩa vụ của chủ nhà. Tổ hợp này không sinh Expected Component (Expected chỉ dùng để thu của khách) mà sinh một nhắc việc `auto` loại `TENANT_PAID_OWNER_COST` gán cho chuyên viên phụ trách chính của CARE, áp dụng cho cả `scope = rieng` và `scope = chung`. Điều kiện sinh, nội dung, `generated_reminder_id` và quy tắc đồng bộ vòng đời được đặc tả đầy đủ tại [CARE-SPEC-UPDATE-NHAC-VIEC-VA-TAC-VU.md mục 1.9](CARE-SPEC-UPDATE-NHAC-VIEC-VA-TAC-VU.md#19-nguồn-sinh-tự-động-bổ-sung-luồng-chi-phí--khách-trả-hộ-chi-phí-chủ-chịu).

---

## 6. Bố cục màn hình

Bảng theo từng bản ghi (không phải cây gộp như tab `Chi phí`) cho `Kỳ chi phí đang xem`:

- Cột tối thiểu: `Mã bản ghi`, `Dòng chi phí` (Nhóm/Loại), `Số tiền`, `Phạm vi`, `Bên chịu` (Chủ chịu/Khách chịu), `Khoản phải thu`, `Chứng từ/Thuế`, hành động `Sửa`/`Hủy`.
  - Cột `Mã bản ghi` là cột đầu tiên, hiển thị `care_expense_entry_id` do server cấp kèm số `version` hiện tại của bản ghi, để người dùng đối chiếu nhanh với modal điều chỉnh, lịch sử tại tab `Chi phí` và audit log. Chỉ đọc, không cho sửa.
  - Cột `Phạm vi` hiển thị: `Chung` (không kèm gì thêm) hoặc `Riêng` kèm mã hợp đồng. Riêng bản ghi `Chung` thỏa điều kiện tại mục `6.1` còn hiển thị thêm badge cảnh báo `Chi phí chung chưa xử lý`.
  - Cột `Khoản phải thu` hiển thị: `Đã sinh`, `Chưa sinh`, hoặc `—` khi không áp dụng (`cost_bearer = chu_chiu`).
- Form thêm/sửa dùng lại đúng field đã có tại `CARE-SPEC.md` mục 2.2.3.6 (dòng chi phí theo cây phân loại, kỳ chi phí, số tiền, nhóm thanh toán, chứng từ, khấu trừ thuế, lý do điều chỉnh khi sửa), bổ sung các field mới ở mục 4, xếp theo thứ tự: `Bên chịu chi phí` (Chủ chịu/Khách chịu) **trước**, rồi `Phạm vi` (Chung/Riêng), rồi `Hợp đồng áp dụng` (chỉ hiện khi chọn Riêng).
- **Chọn `Khách chịu` phải dẫn thẳng tới việc chọn hợp đồng phải thu**: nếu `scope` đang là `chung` tại thời điểm bấm `Khách chịu`, hệ thống tự chuyển `scope` sang `rieng` để ô `Hợp đồng áp dụng` hiện ngay — người dùng không phải bấm thêm bước chọn `Phạm vi` riêng. Nếu `scope` đã là `rieng` thì giữ nguyên.
- **Khoảng thời gian tính phí** (`recording_mode = periodic_actual` hoặc `one_time`): field `effective_date` không còn là 1 ngày đơn mà là 2 input `Từ ngày`/`Đến ngày`, ánh xạ vào đúng `effective_date` (Từ ngày) và `effective_to` (Đến ngày) đã có trên bản ghi chi phí. Cả hai đều bắt buộc; `effective_to >= effective_date`. Khác với quy tắc gốc tại `CARE-SPEC.md` dòng 977 ("ngày này phải nằm trong `expense_period` đã chọn"), tab `Luồng chi phí` **không** ràng buộc `effective_date` hay `effective_to` phải nằm trong tháng dương lịch của `expense_period` — chỉ dùng `expense_period` để xác định kỳ tổng hợp/subtotal hiển thị. Một khoảng tính phí được phép bắt đầu từ cuối tháng trước và kết thúc ở tháng đang chọn hoặc xa hơn, phản ánh đúng chu kỳ chốt số hóa đơn thực tế (ví dụ điện/nước chốt theo kỳ 25 tháng trước — 24 tháng này). Đây là ngoại lệ mở rộng phạm vi dùng của `effective_to` so với `CARE-SPEC.md` dòng 964 (vốn chỉ mô tả `effective_to` cho `recurring_fixed`); với `recurring_fixed`, `effective_to` giữ nguyên đúng cơ chế cũ (server tự đóng mức khi có mức mới, người dùng không nhập tay).
  - Với `recording_mode = recurring_fixed`: field giữ nguyên 1 input ngày duy nhất, nhãn `Ngày bắt đầu mức mới`, không đổi so với đặc tả gốc.
- Khi `cost_bearer = khach_chiu` và `scope = chung`, form hiển thị cảnh báo ngay tại chỗ như mô tả ở mục 5.2, không chặn lưu. Sau quy tắc tự chuyển `scope` ở trên, tổ hợp này chỉ còn xảy ra khi người dùng chủ động bấm lại `Chung` sau khi đã chọn `Khách chịu` — tức là cố ý ghi nhận một khoản khách chịu nhưng chưa xác định được hợp đồng nào; hệ thống vẫn cho lưu và không tự sinh khoản phải thu.
- Không có "Lịch sử" riêng tại tab này; xem lịch sử đầy đủ theo dòng chi phí (bao gồm cả field `scope`/`contract_id`/`cost_bearer` và khoảng `effective_date`—`effective_to` trong từng phiên bản) tại tab `Chi phí`.

### 6.1. Badge `Chi phí chung chưa xử lý`

Badge cảnh báo hiển thị tại cột `Phạm vi` của màn list, nhắc chuyên viên phụ trách CARE rằng bản ghi này còn treo ở cấp tài sản và cần được xử lý — chia lại số tiền xuống từng hợp đồng hoặc tạo Adjustment tương ứng.

**Điều kiện hiển thị.** Badge chỉ hiện khi bản ghi có `scope = chung`, `record_status = active`, **và** bên chịu chi phí lệch với bên đã thực trả — tức là đang tồn tại nghĩa vụ tiền giữa chủ và khách nhưng chưa gắn hợp đồng để xử lý:

| `cost_bearer` | `payment_group` | Hiện badge | Diễn giải |
|---|---|---|---|
| `khach_chiu` | `rental_group` / `leasing_group` | **Có** | Công ty/chủ đã trả, cần thu lại của khách nhưng chưa biết hợp đồng nào |
| `chu_chiu` | `tenant_direct_group` | **Có** | Khách đã tự trả thẳng cho nhà cung cấp, chủ nợ lại khách nhưng chưa biết hợp đồng nào |
| `chu_chiu` | `rental_group` / `leasing_group` | Không | Chi phí vận hành chủ tự chi — đây là trạng thái bình thường, không phải việc tồn đọng |
| `khach_chiu` | `tenant_direct_group` | Không | Khách chịu và chính khách đã trả — không bên nào nợ bên nào |

Quy tắc này cố ý **không** badge mọi bản ghi `Chung`. Phần lớn chi phí vận hành của tài sản là `Chung` + `Chủ chịu` và không cần xử lý gì thêm; nếu badge tất cả thì cảnh báo mất tác dụng nhắc việc.

**Cách xử lý.** Badge tự biến mất khi bản ghi không còn thỏa điều kiện trên, tức là khi người dùng đã:

- chuyển bản ghi sang `scope = rieng` và gắn đúng hợp đồng (khi cả khoản thuộc về một hợp đồng); hoặc
- tách thành nhiều bản ghi riêng biệt, mỗi bản ghi gắn đúng một hợp đồng; hoặc
- sửa lại `cost_bearer`/`payment_group` cho đúng thực tế nếu trước đó khai sai.

Nếu khoản tiền đã được xử lý bằng Adjustment trên kỳ dòng tiền thay vì tách bản ghi, người dùng gắn bản ghi chi phí này vào Adjustment qua field `Luồng chi phí liên quan` (`CARE-SPEC.md` mục `6.3.5.3`); badge vẫn còn cho tới khi bản ghi được sửa về đúng phạm vi, vì phạm vi `Chung` là thứ badge phản ánh.

Badge là chỉ báo suy ra từ dữ liệu hiện tại, **không** phải một field trạng thái lưu trên bản ghi và không có thao tác "đánh dấu đã xử lý" thủ công.

### 6.2. Badge `Quá hạn thu · hợp đồng đã kết thúc`

Khi hợp đồng gắn với một bản ghi `Riêng` chuyển sang `Đã kết thúc` (chấm dứt hoặc hết hạn), khoản khách chịu của bản ghi đó có nguy cơ không còn thu được. Màn list hiển thị badge cảnh báo tại cột `Phạm vi`, cạnh mã hợp đồng.

**Điều kiện hiển thị** — đúng đồng thời:

| Điều kiện | Giá trị |
|---|---|
| `record_status` | `active` |
| `scope` | `rieng` và có `contract_id` |
| `cost_bearer` | `khach_chiu` |
| Trạng thái hợp đồng | `Đã kết thúc` |
| Tình trạng thu | **Chưa thu đủ** |

**Cách xác định "đã thu đủ".** So Allocation với Expected của đúng Expected Component do bản ghi này sinh ra (`generated_component_id`), cộng trên **mọi kỳ thanh toán** của hợp đồng có chứa component đó:

```text
expected_cua_ban_ghi  = SUM(expected của component đó ở từng kỳ)
allocated_cua_ban_ghi = SUM(payment_allocation status = active trỏ tới component đó ở từng kỳ)
đã thu đủ  ⇔  expected_cua_ban_ghi > 0  VÀ  allocated_cua_ban_ghi >= expected_cua_ban_ghi
```

- **Đã thu đủ → không hiển thị badge và không cảnh báo gì**, kể cả khi hợp đồng đã kết thúc: nghĩa vụ đã hoàn tất.
- Chưa thu đủ → hiển thị badge. Bản ghi `khach_chiu` + `rieng` chưa từng sinh được Expected Component nào (`generated_component_id` rỗng) cũng tính là chưa thu đủ, vì khoản phải thu còn chưa được ghi nhận.
- Chỉ tính Allocation `active`; Allocation đã đảo không tính là đã thu.

Badge chỉ áp dụng cho `cost_bearer = khach_chiu` — bản ghi `chu_chiu` không có khoản phải thu từ khách nên không có khái niệm quá hạn thu.

Giống badge tại mục `6.1`, đây là chỉ báo suy ra từ dữ liệu, không phải field lưu trên bản ghi. Badge tự biến mất khi khoản được thu đủ, khi bản ghi bị hủy, hoặc khi được gắn lại sang hợp đồng còn hiệu lực.

### 6.3. Xuất Excel

Tab có hành động `Xuất Excel`, xuất **đúng phạm vi lọc hiện tại** — các bản ghi đủ điều kiện của `Kỳ chi phí đang xem`, đúng thứ tự đang hiển thị.

- Quyền: hiển thị cho người có `care.view` và đúng data scope; xuất file **không** yêu cầu `care.update` và không thay đổi dữ liệu — nhất quán với quy tắc export tại tab `Dòng tiền`/`Công nợ`.
- Không có dữ liệu trong phạm vi lọc thì **không tạo file rỗng**; hiển thị thông báo `Không có dữ liệu để xuất Excel`.
- Mỗi dòng xuất tối thiểu: mã bản ghi, version, nhóm chi phí, dòng chi phí, cách ghi nhận, số tiền, loại phát sinh, phạm vi, hợp đồng áp dụng, bên chịu, trạng thái khoản phải thu, cờ `Chi phí chung chưa xử lý`, cờ `Quá hạn thu`, số chứng từ còn hiệu lực, trạng thái khấu trừ thuế.
- File chỉ chứa dữ liệu trong data scope của người xuất; không để lộ bản ghi ngoài scope qua bộ đếm hay dòng trống.

---

## 7. Đồng bộ với các phần spec liên quan

- `CARE-SPEC.md` mục 2.2.3.6 "Tab Chi phí": đã cập nhật thành màn tổng hợp read-only, dẫn chiếu sang tài liệu này cho phần tạo/điều chỉnh/hủy bản ghi.
- `CARE-SPEC-BACKLOG.md` mục 2.4 "Người chịu trách nhiệm thanh toán" và mục 2.12 "Công thức chi phí, lợi nhuận và phân chia dự kiến": ghi chú rằng một lát cắt giới hạn (gắn nhãn `cost_bearer` thủ công + sinh 1 Expected Component khi gắn đúng 1 hợp đồng) đã triển khai qua tài liệu này; phần còn lại (phân bổ % nhiều bên, công thức lợi nhuận chủ/khách đầy đủ, tự động phân bổ chi phí chung xuống nhiều hợp đồng con) vẫn là Backlog.
- `CARE-SPEC-UPDATE-NHAC-VIEC-VA-TAC-VU.md` mục 1.9: bổ sung `Luồng chi phí` làm nguồn sinh nhắc việc `auto` mới, cho tổ hợp `Khách chi` + `Chủ chịu`; kèm field `generated_reminder_id` trên bản ghi chi phí, song song với `generated_component_id` tại mục 5 của tài liệu này.
- `CARE-SPEC.md` mục 6.3.5.3: modal Tạo/Sửa Adjustment có thêm field không bắt buộc `Luồng chi phí liên quan` (`source_care_expense_entry_id`) để gắn Adjustment với bản ghi chi phí làm căn cứ. Danh sách chọn chỉ gồm bản ghi `active` thuộc đúng hợp đồng của kỳ (`scope = rieng`) hoặc chi phí `scope = chung` của tài sản; liên kết chỉ để truy vết, không tự tính hay tự điền số tiền.
- `CARE-SPEC.md` mục 6.3.4: bảng Danh sách Adjustment có thêm **cột riêng** `Luồng chi phí liên quan`, hiển thị mã bản ghi kèm tên dòng chi phí và số tiền của bản ghi đó, `—` khi Adjustment không gắn bản ghi nào.
- `CARE-SPEC.md` mục 2.2.3.6 (tab `Chi phí`): khối chỉ số phân loại được tách theo đúng ba chiều field nhập tại tab này — xem mục `10` của tài liệu này.

---

## 8. Hiển thị tại tab `Khoản thu/phí` của Hub Hợp đồng

Tab `Khoản thu/phí` của một hợp đồng phải cho thấy **đầy đủ** những gì khách thuê phải trả ngoài tiền thuê. Sau cập nhật này tab gồm hai bảng tách biệt:

| Bảng | Nguồn dữ liệu | Thao tác |
|---|---|---|
| `Khoản thu/phí ngoài tiền thuê` | `contract_fee` khai trên chính hợp đồng | Thêm/Ngừng thu tại chỗ như hiện hành |
| `Khoản khách chịu từ Luồng chi phí` | Bản ghi chi phí `active` + `scope = rieng` + `cost_bearer = khach_chiu` + `contract_id` trùng hợp đồng đang xem | **Chỉ xem**; muốn sửa phải về tab `Luồng chi phí` của CARE |

Cột tối thiểu của bảng thứ hai: `Mã bản ghi` (kèm `version`), `Dòng chi phí` (kèm loại phát sinh), `Kỳ chi phí`, `Số tiền`, `Khoản phải thu` (`Đã sinh Expected`/`Chưa sinh`), `Đã thu` (`Đã thu đủ` hoặc số tiền còn lại, tính theo công thức tại mục `6.2`).

Quy tắc:

- Hai nguồn **không loại trừ nhau**: `contract_fee` và bản ghi Luồng chi phí đều sinh Expected Component riêng và cùng cộng vào công nợ của kỳ. Tab phải nói rõ điều này để người dùng không hiểu nhầm là trùng khoản.
- Bộ đếm trên nhãn tab tính tổng cả hai bảng (số `contract_fee` đang áp dụng + số khoản khách chịu từ Luồng chi phí).
- Bảng thứ hai chỉ đọc kể cả với người có `care_contract.update`; không có hành động thêm/sửa/ngừng thu tại đây, tránh hai nơi cùng ghi một loại dữ liệu.
- Ở phía `Hub CARE`, cùng thông tin này xem tại tab `Luồng chi phí`: cột `Khoản phải thu` hiển thị `Đã thu đủ`, hoặc `Đã sinh` kèm số tiền còn phải thu, hoặc `Chưa sinh`.

---

## 9. Validation và error code cho field mới

Bổ sung vào bảng validation của `CARE-SPEC.md` mục 2.2.3.6. Các mã cũ (`EXPENSE_*`, `PAYMENT_GROUP_*`) giữ nguyên.

| Trường hợp | Error code | Message hiển thị | Vị trí hiển thị |
|---|---|---|---|
| Chưa chọn bên chịu chi phí | `EXPENSE_COST_BEARER_REQUIRED` | `Bắt buộc chọn Chủ chịu hoặc Khách chịu` | Dưới nhóm Bên chịu chi phí |
| Bên chịu chi phí ngoài enum hỗ trợ | `EXPENSE_COST_BEARER_INVALID` | `Bên chịu chi phí không hợp lệ. Vui lòng chọn Chủ chịu hoặc Khách chịu` | Dưới nhóm Bên chịu chi phí |
| Chưa chọn phạm vi | `EXPENSE_SCOPE_REQUIRED` | `Vui lòng chọn phạm vi chi phí` | Dưới nhóm Phạm vi |
| Phạm vi ngoài enum hỗ trợ | `EXPENSE_SCOPE_INVALID` | `Phạm vi chi phí không hợp lệ. Vui lòng chọn Chung hoặc Riêng` | Dưới nhóm Phạm vi |
| Phạm vi `Riêng` nhưng chưa chọn hợp đồng | `EXPENSE_CONTRACT_REQUIRED` | `Phạm vi Riêng bắt buộc chọn 1 hợp đồng áp dụng` | Dưới field Hợp đồng áp dụng |
| Hợp đồng đã chọn không thuộc CARE hoặc không còn hiệu lực | `EXPENSE_CONTRACT_INVALID` | `Hợp đồng đã chọn không còn hiệu lực trên CARE này` | Dưới field Hợp đồng áp dụng |
| Phạm vi `Chung` nhưng vẫn gửi kèm `contract_id` | `EXPENSE_CONTRACT_NOT_ALLOWED` | `Phạm vi Chung không được gắn hợp đồng` | Dưới field Hợp đồng áp dụng |

Quy tắc chung:

- Frontend hiển thị message theo `error_code` do API trả về; API là nơi kiểm tra cuối cùng đối với enum, quyền, data scope, trạng thái khóa CARE, trạng thái hợp đồng và `version`.
- `EXPENSE_CONTRACT_INVALID` phải được kiểm tra **lại tại thời điểm lưu**, không chỉ khi mở form, vì hợp đồng có thể đổi trạng thái trong lúc người dùng đang nhập.
- Việc hợp đồng chuyển `Đã kết thúc` **sau khi** bản ghi đã lưu không làm bản ghi thành không hợp lệ và không chặn thao tác sửa các field khác; trường hợp này chỉ cảnh báo bằng badge tại mục `6.2`.

---

## 10. Ảnh hưởng tới tab `Chi phí` (màn tổng hợp)

Ba field nhập tại modal của tab `Luồng chi phí` (`cost_bearer`, `scope`, `payment_group`) trở thành ba chiều phân loại của khối chỉ số tại tab `Chi phí`:

| Nhóm | Các chỉ số |
|---|---|
| `Theo bên chịu` | `Chủ phải chịu`, `Khách phải chịu` |
| `Theo phạm vi` | `Chung · toàn tài sản`, `Riêng · gắn hợp đồng` |
| `Theo loại phát sinh` | `Chủ phải chi`, `Thu của khách`, `Khách chi` |
| `Thuế` | `Đánh dấu khấu trừ + có hóa đơn` |

Quy tắc:

- Ba nhóm đầu **chia đúng cùng một tổng chi phí của kỳ theo ba chiều khác nhau**; tổng mỗi nhóm bằng nhau và bằng tổng chi phí kỳ. Không được cộng dồn các nhóm với nhau. Giao diện phải nêu rõ điều này để tránh hiểu nhầm là bốn khoản tách biệt.
- Chỉ số `Thuế` là lát cắt độc lập, không thuộc ba chiều trên.
- Tất cả chỉ số dùng cùng kỳ tháng đang lọc; không đủ dữ liệu thì hiển thị `0`.
- Ở dòng tổng hợp tại nút lá, cột `Phân loại` hiển thị bên chịu (`Chủ chịu`/`Khách chịu`, hoặc `Nhiều bên chịu` khi các bản ghi trong dòng lẫn nhau) kèm dòng phụ nêu phạm vi (`Chung`, `Riêng`, hoặc `Chung và Riêng`). Đây là thay đổi so với đặc tả gốc tại mục 2.2.3.6 vốn ghi cột này hiển thị `loại phát sinh`.
- Các chỉ số này chỉ là cách nhìn lại dữ liệu; **không** làm đổi `total_care_cost` hay `net_rental_revenue`.

---

## 11. Hiển thị nguồn gốc Expected Component tại tab `Dòng tiền`

Một kỳ dòng tiền có thể chứa Expected Component đến từ ba nguồn khác nhau. Tab con `Thành phần Expected` phải cho biết mỗi component đến từ đâu, để người dùng đối chiếu ngược về bản ghi gốc mà không phải suy đoán theo nhãn.

| Nguồn | Tiền tố `component_id` | Hiển thị |
|---|---|---|
| Điều khoản gốc của hợp đồng (tiền thuê, phí dịch vụ) | không có tiền tố | Không hiển thị dòng nguồn |
| Khoản phí khai trên hợp đồng (`contract_fee`) | `fee-` | `Nguồn: Khoản thu/phí hợp đồng · {mã contract_fee}` |
| Bản ghi tab `Luồng chi phí` | `expflow-` | `Nguồn: Luồng chi phí · {mã bản ghi chi phí}` |

Quy tắc:

- Dòng nguồn hiển thị ngay dưới nhãn component, cạnh dòng `Gốc {số tiền}`; không thay thế nhãn.
- Component từ `Luồng chi phí` dùng icon riêng (`⇄`, trùng icon của chính tab đó) để phân biệt nhanh với component gốc của hợp đồng và component từ khoản phí.
- Nhãn component vẫn giữ chú thích `(từ Luồng chi phí)` như quy tắc sinh tại mục `5`; dòng nguồn bổ sung thêm **mã bản ghi** — thứ mà nhãn không có.
- Đây chỉ là thông tin hiển thị suy từ `component_id`, không phải field mới và không ảnh hưởng cách tính Expected, Allocation hay công nợ.
