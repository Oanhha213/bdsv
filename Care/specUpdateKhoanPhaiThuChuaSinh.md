# CARE — Spec Update: Xử lý thủ công trạng thái "Chưa sinh" của Khoản phải thu

Tài liệu con của [CARE-SPEC-UPDATE-LUONG-CHI-PHI.md](CARE-SPEC-UPDATE-LUONG-CHI-PHI.md) mục 5 — đặc tả riêng hành động `Xử lý` cho trạng thái `Chưa sinh` tại cột `Khoản phải thu` của tab `Luồng chi phí`. Tách thành file riêng để không làm phình mục 5 gốc; mọi thuật ngữ/field không định nghĩa lại ở đây (`cost_bearer`, `scope`, `expected_component`, `cashflow_adjustment`, ...) dùng đúng định nghĩa tại `CARE-SPEC-UPDATE-LUONG-CHI-PHI.md` và `CARE-SPEC.md`.

## 1. Bối cảnh

Theo [CARE-SPEC-UPDATE-LUONG-CHI-PHI.md mục 5 item 1](CARE-SPEC-UPDATE-LUONG-CHI-PHI.md), khi một bản ghi chi phí `cost_bearer = khach_chiu` + `scope = rieng` được lưu, hệ thống tự tìm các kỳ dòng tiền **chưa khóa** của `contract_id` khớp kỳ áp dụng để tự sinh `expected_component`. Nếu không có kỳ nào khớp/còn mở (ví dụ kỳ đúng đã bị khóa, hoặc hợp đồng chưa/không còn kỳ nào tại thời điểm đó), không sinh gì cả — cột `Khoản phải thu` hiển thị `Chưa sinh`, việc lưu bản ghi vẫn không bị chặn.

Mặc định, hệ thống không tự động làm gì thêm với trạng thái `Chưa sinh` — không tự nhắc việc, không tự mở khóa. Mục này bổ sung một hành động thủ công để chuyên viên CARE tự xử lý khi phát hiện dòng `Chưa sinh`.

## 2. Điều kiện hiển thị hành động `Xử lý`

UI hiển thị thêm nút `Xử lý` cạnh badge `Chưa sinh` tại cột `Khoản phải thu` (tab `Luồng chi phí`), khi đồng thời:

- `cost_bearer = khach_chiu`
- `scope = rieng` và có `contract_id` hợp lệ
- `record_status = active`
- Không có `generated_component_id` và chưa có liên kết Adjustment nào theo mục `4` bên dưới (tức đúng trạng thái `Chưa sinh`)
- Người dùng có quyền Sửa tương ứng (Hub đang thao tác)

Bản ghi `scope = chung` không có nút này — xử lý qua badge `Chi phí chung chưa xử lý` riêng ([CARE-SPEC-UPDATE-LUONG-CHI-PHI.md mục 6.1](CARE-SPEC-UPDATE-LUONG-CHI-PHI.md)).

## 3. Hai đường xử lý

Bấm `Xử lý` mở modal cho chọn một trong hai cách:

### 3.1. Thêm vào Expected kỳ sau

Hệ thống xác định kỳ dòng tiền **chưa khóa** gần nhất của `contract_id`:

- Ưu tiên kỳ có ngày bắt đầu **sau** kỳ hiện tại của bản ghi (kỳ khớp `expense_period` với `recording_mode = periodic_actual`/`one_time`, hoặc kỳ recurring gần `effective_date` nhất).
- Nếu không còn kỳ nào sau, dùng kỳ chưa khóa gần nhất còn lại của hợp đồng.
- Hợp đồng không còn kỳ nào chưa khóa → lựa chọn này bị vô hiệu hóa, kèm chú thích lý do.

Khi xác nhận, hệ thống tự sinh `expected_component` đúng như cơ chế 1-1 ở [mục 5 item 1](CARE-SPEC-UPDATE-LUONG-CHI-PHI.md) (chỉ khác kỳ đích), ghi `generated_component_id` lên bản ghi chi phí, cột `Khoản phải thu` chuyển sang `Đã sinh` kèm số còn phải thu — không khác gì một khoản tự sinh bình thường.

### 3.2. Thêm vào Adjustment của kỳ hiện tại

"Kỳ hiện tại" là kỳ khớp đúng `expense_period` (`periodic_actual`/`one_time`) hoặc kỳ recurring gần `effective_date` nhất. Không xác định được kỳ hiện tại của hợp đồng (ví dụ hợp đồng chưa từng có kỳ nào) → lựa chọn này bị vô hiệu hóa.

- **Nếu kỳ hiện tại đang `locked = true`**: hệ thống bắt buộc nhập lý do mở khóa và tự mở khóa kỳ đó trước khi cho tạo Adjustment, theo đúng quy trình mở khóa kỳ chung tại `CARE-SPEC.md` dòng 789 (quyền Sửa của Hub đang thao tác + lý do + audit). **Không có ngoại lệ bỏ qua bước mở khóa** — hành động `Xử lý` không được phép tạo Adjustment thẳng trên kỳ đang khóa.
- Người dùng chọn một `expected_component` **sẵn có** của kỳ (ví dụ tiền thuê hoặc một phí khác — Adjustment không tự tạo component mới, theo đúng quy tắc "Component nguồn tồn tại" tại `CARE-SPEC.md`) để tăng, nhập số tiền tăng thêm (mặc định = `amount` của bản ghi chi phí, có thể sửa) và lý do Adjustment bắt buộc.
- Khi lưu, hệ thống tạo một `cashflow_adjustment` mới ở trạng thái `draft`, số dương (tăng), tự gắn `source_care_expense_entry_id` trỏ về bản ghi chi phí này (theo cơ chế [`CARE-SPEC.md` mục 6.3.5.3](CARE-SPEC.md)), và ghi liên kết đó lên bản ghi chi phí.
- Cột `Khoản phải thu` chuyển sang `Đã sinh` kèm chú thích `qua Adjustment {mã Adjustment} · kỳ {kỳ}`.
- Adjustment tạo ra vẫn ở trạng thái `Nháp` cho tới khi người dùng tự bấm `Áp dụng` tại tab Adjustment của kỳ, theo đúng vòng đời Adjustment chung — hành động `Xử lý` **không tự động áp dụng**.

**Khác biệt với đường 3.1**: khoản qua Adjustment không có `expected_component` riêng để tách bạch "Còn phải thu", vì số tiền đã hòa vào component sẵn có của kỳ; muốn theo dõi số đã thu của khoản này, tra cứu tại đúng Adjustment/component liên quan (không hiển thị số còn phải thu riêng ở cột `Khoản phải thu`/`Đã thu`).

## 4. Hủy bản ghi hoặc sửa khiến điều kiện không còn thỏa

Khi bản ghi đang ở trạng thái `Đã sinh` qua Adjustment (mục 3.2) mà bị hủy (`record_status = voided`) hoặc sửa khiến điều kiện tự sinh không còn thỏa (đổi `cost_bearer`/`scope`/`contract_id`):

- Chỉ gỡ **liên kết hiển thị** trên bản ghi chi phí (đưa cột `Khoản phải thu` về không còn gắn gì).
- **Không** tự động đảo, xóa hay sửa Adjustment đã tạo — Adjustment là bản ghi tài chính độc lập, tiếp tục theo đúng vòng đời riêng của nó (`Nháp` có thể tự sửa/xóa qua thao tác Adjustment thông thường, `Đã áp dụng` thì bất biến, sai sót xử lý bằng Adjustment đối ứng).

Quy tắc này khác với đường 3.1 (Expected kỳ sau), nơi hủy/sửa bản ghi gỡ thẳng `expected_component` khỏi kỳ chưa khóa và chưa có Allocation active, theo đúng quy tắc chung tại [mục 5 item 4-5](CARE-SPEC-UPDATE-LUONG-CHI-PHI.md).

## 5. Ảnh hưởng tới hiển thị

- **Tab `Luồng chi phí`** — cột `Khoản phải thu`: `Đã sinh` (kèm số còn phải thu nếu sinh qua Expected, hoặc chú thích `qua Adjustment {mã} · kỳ {kỳ}` nếu sinh qua Adjustment), `Chưa sinh` (kèm nút `Xử lý` khi đủ điều kiện tại mục `2`), hoặc `—` khi không áp dụng (`cost_bearer = chu_chiu`).
- **Tab `Khoản thu/phí` của Hub Hợp đồng** ([CARE-SPEC.md mục 2.2.3.12.9](CARE-SPEC.md)), bảng `Khoản khách chịu từ Luồng chi phí`: cột `Khoản phải thu` có thêm giá trị `Đã sinh · qua Adjustment`; cột `Đã thu` hiển thị `—` cho các dòng này (không tách được số đã thu riêng).
- **Xuất Excel** (tab `Luồng chi phí`): trạng thái khoản phải thu xuất ra vẫn chỉ gồm `Đã sinh`/`Chưa sinh`/rỗng như mô tả tại [CARE-SPEC-UPDATE-LUONG-CHI-PHI.md mục 6.3](CARE-SPEC-UPDATE-LUONG-CHI-PHI.md) — không phân biệt nguồn sinh (Expected hay Adjustment) trong file xuất.
