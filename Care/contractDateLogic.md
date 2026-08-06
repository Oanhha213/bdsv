# Logic ngày hợp đồng và thời điểm bắt đầu tính tiền thuê

## 1. Mục đích

Tài liệu này chuẩn hóa các mốc ngày của hợp đồng thuê, phân biệt ngày có hiệu lực pháp lý với ngày bắt đầu phát sinh nghĩa vụ tiền thuê, đồng thời quy định cách tạo Rent Schedule, Payment Schedule và Expected.

Nguồn chuẩn đầy đủ vẫn là `CARE-SPEC.md`. Tài liệu này là phần diễn giải tập trung cho logic ngày hợp đồng.

## 2. Các field ngày chuẩn

| Field | Ý nghĩa | Ảnh hưởng nghiệp vụ |
|---|---|---|
| `signed_date` | Ngày các bên ký hợp đồng về mặt pháp lý | Chỉ dùng để ghi nhận sự kiện pháp lý; không kích hoạt hợp đồng, Rent Schedule, Payment Schedule hoặc Expected |
| `effective_date` | Ngày hợp đồng có hiệu lực pháp lý theo thỏa thuận | Không thay thế `lease_start_date` hoặc `charge_start_date` |
| `lease_start_date` | Ngày bắt đầu thời hạn thuê | Dùng để xác định hợp đồng đã tới thời điểm bắt đầu hay vẫn ở trạng thái chờ |
| `charge_start_date` | Ngày đầu tiên phát sinh nghĩa vụ tiền thuê | Là mốc đầu tiên được phép sinh Expected Rent và là nguồn của `actual_charge_from` trong kỳ đầu |
| `lease_end_date` | Ngày cuối cùng của thời hạn thuê | Là giới hạn cuối của Rent Schedule, Expected Rent và các khoảng miễn/giảm tiền thuê |

Các ngày bàn giao, nhận mặt bằng hoặc bắt đầu vận hành là các sự kiện riêng. Chúng không tự động thay thế `lease_start_date` hay `charge_start_date`.

## 3. Quan hệ ngày bắt buộc

Quy tắc tối thiểu:

```text
lease_start_date <= charge_start_date <= lease_end_date
```

Ngoài ra:

- Mọi field ngày phải có giá trị Date hợp lệ.
- `lease_start_date` không được sau `lease_end_date`.
- `charge_start_date` phải nằm trong thời hạn thuê, tính cả hai đầu mút.
- `signed_date` và `effective_date` không được dùng để suy ra `charge_start_date` nếu hợp đồng không quy định rõ.
- Bản nháp có thể tạm thiếu các ngày bắt buộc. Khi kích hoạt, chuyển sang trạng thái chờ bắt đầu hoặc hoàn tất import, hệ thống phải chặn nếu còn thiếu hoặc sai quan hệ ngày.

## 4. Logic kích hoạt và phát sinh nghĩa vụ

### 4.1. Ngày ký hợp đồng

Việc nhập hoặc thay đổi `signed_date` chỉ ghi nhận ngày ký pháp lý. Hành động này không được:

- kích hoạt hợp đồng;
- kích hoạt hoặc sinh Rent Schedule;
- kích hoạt hoặc sinh Payment Schedule;
- sinh Expected;
- ghi nhận doanh thu hoặc công nợ tiền thuê.

### 4.2. Ngày bắt đầu thời hạn thuê

`lease_start_date` được dùng để xác định thời điểm hợp đồng bắt đầu:

- Nếu `lease_start_date` ở tương lai, hợp đồng ở trạng thái chờ bắt đầu.
- Khi đến `lease_start_date`, hợp đồng có thể chuyển sang trạng thái hoạt động theo workflow được phê duyệt.
- Nếu `charge_start_date` vẫn ở tương lai, hợp đồng có thể đang hoạt động nhưng chưa phát sinh Expected Rent.

### 4.3. Ngày bắt đầu tính tiền

`charge_start_date` là mốc duy nhất bắt đầu nghĩa vụ tiền thuê:

- Không sinh Expected Rent trước ngày này.
- Không ghi nhận doanh thu hoặc công nợ tiền thuê trước ngày này.
- Rent Schedule phải bao phủ từ `charge_start_date` đến `lease_end_date`.
- Payment Schedule chỉ được tạo từ nghĩa vụ hợp lệ phát sinh theo Rent Schedule và không được dùng `signed_date` làm mốc kích hoạt.

## 5. Kỳ tính tiền thuê đầu tiên

Đối với kỳ đầu tiên:

```text
actual_charge_from = charge_start_date
```

Không được lấy `signed_date`, `effective_date`, `lease_start_date`, ngày bàn giao, ngày nhập liệu hoặc ngày kích hoạt làm `actual_charge_from`.

Nếu `charge_start_date` nằm giữa một kỳ danh nghĩa:

- Kỳ danh nghĩa vẫn được xác định theo chu kỳ tính tiền của hợp đồng.
- `actual_charge_from` của kỳ đầu bằng `charge_start_date`.
- Số ngày hoặc số tháng tính tiền thực tế được tính từ `actual_charge_from` đến cuối kỳ danh nghĩa.
- Ghi nhận lý do kỳ lẻ là `partial_period_reason = charge_start`.
- Không được tạo Expected Rent có `actual_charge_from < charge_start_date`.

## 6. Khoảng trước ngày bắt đầu tính tiền

Khoảng thời gian:

```text
[lease_start_date, charge_start_date)
```

không phát sinh nghĩa vụ tiền thuê. Khoảng này:

- không phải là thời gian `rent_free`;
- không sinh Expected Rent;
- không ghi nhận doanh thu hoặc công nợ tiền thuê;
- không được tạo thành một khoản giảm trừ.

Quy tắc này tránh trường hợp hệ thống vừa loại bỏ thời gian trước `charge_start_date`, vừa áp dụng `rent_free` lên cùng khoảng thời gian và làm giảm tiền hai lần.

## 7. Logic rent-free

Khoảng miễn tiền thuê phải thỏa mãn:

```text
rent_free_from >= charge_start_date
rent_free_to <= lease_end_date
rent_free_from <= rent_free_to
```

Trình tự tính nghĩa vụ:

1. Xác định nghĩa vụ tiền thuê cơ sở từ `charge_start_date`.
2. Tạo các kỳ tính tiền hợp lệ trong thời hạn thuê.
3. Áp dụng `rent_free` đúng một lần lên phần nghĩa vụ giao với khoảng miễn tiền.
4. Sinh Expected và Payment Schedule từ kết quả sau miễn/giảm.

Nếu khoảng `rent_free` bắt đầu trước `charge_start_date`, API phải từ chối thay vì tự động cắt khoảng hoặc âm thầm điều chỉnh dữ liệu.

## 8. Chuẩn hóa tên field

Mọi API, database mapping, import/export, audit log và giao diện phải dùng tên cụ thể:

- `signed_date`
- `effective_date`
- `lease_start_date`
- `charge_start_date`
- `lease_end_date`

Không sử dụng alias chung chung như `start_date` hoặc `end_date` trong contract domain.

Đối với dữ liệu cũ:

- `start_date` chỉ được map sang `lease_start_date`.
- `end_date` chỉ được map sang `lease_end_date`.
- Không được tự động coi `start_date` là `charge_start_date`.
- `charge_start_date` phải được lấy từ điều khoản hợp đồng, Rent Schedule, kỳ Expected đầu tiên hoặc đưa vào danh sách cần người dùng rà soát.

## 9. Mã lỗi

### 9.1. Lỗi ngày hợp đồng

| Error code | Điều kiện |
|---|---|
| `CONTRACT_SIGNED_DATE_REQUIRED` | Thiếu ngày ký tại bước nghiệp vụ bắt buộc phải có |
| `CONTRACT_EFFECTIVE_DATE_REQUIRED` | Thiếu ngày hiệu lực tại bước nghiệp vụ bắt buộc phải có |
| `CONTRACT_LEASE_START_DATE_REQUIRED` | Thiếu ngày bắt đầu thời hạn thuê |
| `CONTRACT_CHARGE_START_DATE_REQUIRED` | Thiếu ngày bắt đầu tính tiền thuê |
| `CONTRACT_LEASE_END_DATE_REQUIRED` | Thiếu ngày kết thúc thời hạn thuê |
| `CONTRACT_DATE_INVALID` | Một hoặc nhiều field không phải Date hợp lệ |
| `CONTRACT_CHARGE_START_OUT_OF_LEASE_TERM` | `charge_start_date` nằm ngoài khoảng từ `lease_start_date` đến `lease_end_date` |
| `CONTRACT_DATE_RELATION_INVALID` | Quan hệ giữa các ngày không hợp lệ, ví dụ `lease_start_date > lease_end_date` |

Thứ tự ưu tiên trả lỗi:

1. Thiếu field bắt buộc.
2. Giá trị ngày không hợp lệ.
3. Quan hệ `lease_start_date > lease_end_date`.
4. `charge_start_date` nằm ngoài thời hạn thuê.

Không trả đồng thời nhiều mã lỗi cho cùng một nguyên nhân gốc.

### 9.2. Lỗi rent-free

| Error code | Điều kiện |
|---|---|
| `CONTRACT_RENT_FREE_BEFORE_CHARGE_START` | Khoảng miễn tiền bắt đầu trước `charge_start_date` |
| `CONTRACT_RENT_FREE_OUT_OF_LEASE_TERM` | Khoảng miễn tiền nằm ngoài thời hạn thuê |
| `CONTRACT_RENT_FREE_RANGE_INVALID` | Ngày bắt đầu miễn tiền sau ngày kết thúc miễn tiền |

## 10. Ví dụ

### 10.1. Hợp đồng bắt đầu thuê trước khi tính tiền

```text
signed_date       = 2026-01-10
effective_date    = 2026-01-15
lease_start_date  = 2026-02-01
charge_start_date = 2026-02-15
lease_end_date    = 2027-01-31
```

Kết quả:

- Ngày 2026-01-10 không kích hoạt schedule hay Expected.
- Hợp đồng bắt đầu thời hạn thuê từ 2026-02-01.
- Từ 2026-02-01 đến hết 2026-02-14 không phát sinh tiền thuê và không được coi là `rent_free`.
- Kỳ tính tiền đầu có `actual_charge_from = 2026-02-15`.

### 10.2. Rent-free hợp lệ

```text
charge_start_date = 2026-02-15
rent_free_from    = 2026-03-01
rent_free_to      = 2026-03-31
```

Hệ thống tạo nghĩa vụ từ 2026-02-15, sau đó miễn tiền đúng một lần cho khoảng từ 2026-03-01 đến 2026-03-31.

### 10.3. Rent-free không hợp lệ

```text
charge_start_date = 2026-02-15
rent_free_from    = 2026-02-01
rent_free_to      = 2026-02-28
```

API từ chối với `CONTRACT_RENT_FREE_BEFORE_CHARGE_START`; không tự động đổi `rent_free_from` thành 2026-02-15.

## 11. Checklist triển khai

- Form hợp đồng hiển thị riêng năm field ngày chuẩn.
- API không nhận alias `start_date`/`end_date` cho contract domain mới.
- Validation được chạy trước khi kích hoạt, chuyển trạng thái chờ hoặc hoàn tất import.
- Rent Schedule bắt đầu tại `charge_start_date`.
- Kỳ đầu có `actual_charge_from = charge_start_date`.
- Không có Expected Rent trước `charge_start_date`.
- Rent-free không bao phủ khoảng trước `charge_start_date`.
- Audit log lưu riêng từng field ngày và giá trị trước/sau khi thay đổi.
- Dữ liệu cũ chưa xác định được `charge_start_date` phải được đưa vào hàng đợi rà soát, không tự suy diễn.

