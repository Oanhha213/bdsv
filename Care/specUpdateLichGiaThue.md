# CARE - Spec Update: Thao tác Lịch giá thuê trên màn Hợp đồng

Tài liệu này bổ sung chi tiết **thao tác UI/luồng nhập liệu** cho Rent Schedule đã đặc
tả nghiệp vụ tại [CARE-SPEC.md §5.6 — Lịch giá thuê](CARE-SPEC.md) (nguyên tắc dữ liệu,
trạng thái, validation, sinh Expected). Tài liệu này **không thay đổi** nghiệp vụ đã chốt
ở §5.6 — chỉ làm rõ cách các nguyên tắc đó thể hiện thành thao tác cụ thể trên hai màn:
màn Tạo/Sửa hợp đồng và tab "Lịch giá thuê" trong Hub hợp đồng, cùng cách Phụ lục "Điều
chỉnh giá" ghi dữ liệu xuống Rent Schedule.

Phần mô tả dưới đây **đã được dựng trong `care-demo`** bằng dữ liệu mock (`rentSchedules`
ở cấp app, xem `care-demo/app/prototype-data.ts` và `care-demo/app/ContractViews.tsx`),
minh họa đúng nguyên tắc "không tự động tăng giá trừ khi có thay đổi được xác nhận qua
Phụ lục" — chưa nối dữ liệu/DB thật.

---

## 1. Vấn đề cần làm rõ

CARE-SPEC.md §5.6.1 đã nêu nguyên tắc "một hợp đồng có thể có một hoặc nhiều giai đoạn
giá" và §5.6.6 đã nêu "khi hợp đồng còn draft, người dùng được nhập/sửa/xóa các dòng Rent
Schedule Nháp", nhưng chưa mô tả cụ thể **màn hình nào**, **thao tác nào** cho phép nhập
lịch giá nhiều giai đoạn, và **mức mặc định** khi tạo hợp đồng mới là gì. Thiếu chi tiết
này khiến bản dựng ban đầu của `care-demo` chỉ có một field giá thuê cố định kèm một dòng
xem trước "tăng giá 5%" gán cứng — gây hiểu nhầm rằng hệ thống tự tăng giá theo lộ trình
định sẵn, trái với §5.6.1 ("không sửa đè dòng giá đã áp dụng... giá thay đổi phải tạo
dòng mới qua Phụ lục"). Mục 2–4 dưới đây chốt lại đúng hành vi.

## 2. Nhập lịch giá khi tạo/sửa hợp đồng (bổ sung §5.6.6)

Màn **Tạo hợp đồng**, mục "Thời hạn và lịch giá thuê":

- Ba field `Ngày bắt đầu`, `Ngày kết thúc`, `Giá thuê/tháng` luôn xác định **giai đoạn
  đầu tiên** (`adjustment_type = initial`), phủ toàn bộ thời hạn hợp đồng theo mặc định.
  Không có giai đoạn thứ hai nào được sinh sẵn.
- Người dùng có thể bấm **"Thêm giai đoạn"** để khai báo trước các mốc tăng/giảm giá đã
  thỏa thuận ngay khi tạo hợp đồng (ví dụ hợp đồng 3 năm đã chốt tăng 10%/năm — xem ví dụ
  tại CARE-SPEC.md §5.6.4). Mỗi giai đoạn thêm yêu cầu nhập: hiệu lực từ/đến, giá thuê,
  loại điều chỉnh (`agreement_fixed`, `percentage_increase`, `amount_increase`,
  `periodic_review`, `other` — không gồm `initial`/`appendix_fixed`), lý do.
  - Giai đoạn mới luôn được chèn nối tiếp ngay sau giai đoạn cuối cùng hiện có và mặc
    định kéo dài đến ngày kết thúc hợp đồng; giai đoạn liền trước tự co lại
    (`effective_to` lùi một ngày) để không chồng lấn — đúng quy tắc "không được chồng
    lấn" ở §5.6.5. Người dùng chỉnh lại ngày/giá theo đúng thỏa thuận.
  - Mức giá gợi ý cho giai đoạn mới **luôn lấy bằng giai đoạn liền trước** (copy nguyên
    giá trị, không nhân thêm phần trăm) — không có công thức tăng giá mặc định nào được
    áp dụng tự động; người dùng phải tự nhập/sửa mức giá và loại điều chỉnh.
- Khi lưu, toàn bộ giai đoạn (giai đoạn đầu + các giai đoạn tự thêm) được ghi thành các
  dòng Rent Schedule với `source_type = contract`, trạng thái `draft` nếu hợp đồng lưu
  Nháp, hoặc `applied` nếu hợp đồng được Kích hoạt ngay — khớp giao dịch với chuyển trạng
  thái hợp đồng theo §5.6.6.
- Màn **Sửa hợp đồng** (hợp đồng đã tồn tại): không hiển thị lại trình soạn nhiều giai
  đoạn nêu trên. Rent Schedule hiện tại được giữ nguyên; màn chỉ nhắc người dùng rằng đổi
  giá cho kỳ tương lai phải tạo Phụ lục "Điều chỉnh lịch giá thuê" — đúng §5.6.8 ("Hợp
  đồng active/expiring không được sửa Rent Schedule trực tiếp").

## 3. Tab "Lịch giá thuê" trong Hub hợp đồng (bổ sung §5.6.9)

- Bảng hiển thị đọc trực tiếp từ các dòng Rent Schedule của hợp đồng, sắp theo
  `effective_from`, đủ các cột đã liệt kê ở §5.6.9 (khoảng hiệu lực, giá, loại/công thức
  điều chỉnh, nguồn Hợp đồng/Phụ lục kèm liên kết, trạng thái dữ liệu Nháp/Đã áp dụng,
  trạng thái thời gian Tương lai/Đang áp dụng/Đã kết thúc tính theo ngày xem hiện tại).
- Nút **"Thêm giai đoạn"** chỉ bật khi hợp đồng đang ở trạng thái `Nháp` (được sửa/thêm
  dòng Nháp trực tiếp theo §5.6.6). Khi hợp đồng đã `Hiệu lực`/`Sắp hết hạn`, nút này bị
  khóa kèm chú thích "đổi giá qua tab Phụ lục" và tab hiển thị callout nhắc lại quy tắc
  §5.6.8 — không có đường tắt nào cho phép sửa hoặc thêm dòng giá trực tiếp trên hợp đồng
  đã kích hoạt.

## 4. Phụ lục "Điều chỉnh lịch giá thuê" ghi xuống Rent Schedule (bổ sung §5.6.8)

Khi tạo Phụ lục với loại thay đổi "Điều chỉnh lịch giá thuê", form yêu cầu thêm **Giá
thuê mới/tháng** bên cạnh ngày hiệu lực và lý do đã có. Khi Phụ lục ở trạng thái `draft`
được bấm **Áp dụng** (áp dụng trực tiếp bằng xác nhận ngắn, không qua phê duyệt — đúng
§5.6.6/§5.6.8), hệ thống trong cùng một thao tác:

1. Tìm (các) dòng Rent Schedule `applied` của hợp đồng có `effective_to` từ ngày hiệu lực
   Phụ lục trở về sau, rút ngắn `effective_to` của dòng đó về đúng một ngày trước ngày
   hiệu lực Phụ lục.
2. Tạo dòng Rent Schedule mới: `effective_from` = ngày hiệu lực Phụ lục, `effective_to` =
   ngày kết thúc hợp đồng, `amount` = giá thuê mới đã nhập, `adjustment_type =
   appendix_fixed`, `source_type = appendix`, `appendix_id` = mã Phụ lục vừa áp dụng,
   `record_status = applied`.
3. Dòng giá cũ không bị xóa hoặc sửa số tiền — chỉ co lại khoảng hiệu lực, giữ đúng
   nguyên tắc "không sửa đè dòng giá đã áp dụng" ở §5.6.1.

Đây là **con đường duy nhất** để một hợp đồng đã Hiệu lực có thêm giai đoạn giá mới; nếu
không có Phụ lục nào được áp dụng, Rent Schedule của hợp đồng giữ nguyên số giai đoạn đã
có từ lúc tạo/kích hoạt — không tự phát sinh thêm giai đoạn hoặc tự tăng giá theo bất kỳ
lịch trình ngầm định nào.
