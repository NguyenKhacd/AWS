# AgriPulse: Sổ cái chi phí, giá hòa vốn và so sánh đồng đẳng cho hợp tác xã cà phê trên AWS

**Đề xuất FCAJ, phiên bản 3.2 · 27/11/2026**
**English title:** AgriPulse: Serverless Farm Cost Ledger, Break-Even Analytics and Peer Benchmarking for Robusta Cooperatives
**Hình thức:** 4 thành viên làm chung và chấm điểm chung một Workshop · 4 tuần kỹ thuật · AWS `ap-southeast-1`
**Đối tượng hướng tới:** hợp tác xã (HTX) cà phê tại Krông Pắk và Cư M’gar, Đắk Lắk. Hiện chưa có HTX đối tác được xác nhận.

> **Xác nhận phạm vi nộp bài:** Nhóm 4 người làm chung và chấm điểm chung một Workshop trong 4 tuần kỹ thuật (đối chiếu thêm với mentor về hồ sơ cá nhân: worklog Week 1–12, 3 blog, 3 sự kiện check-in theo [trang quy định FCAJ](https://hcm-rules.awsfcaj.com/3-project/)).

---

## 1. Bài toán và giá trị đề xuất

Một hộ trồng cà phê khó biết **mỗi kg nhân tốn bao nhiêu tiền** khi chi phí rải rác trong cả vụ, công gia đình không được ghi lại, và sản lượng được cân ở nhiều dạng (quả tươi, quả khô, nhân). HTX cũng khó so sánh chi phí giữa các hộ mà không để lộ số liệu của từng người.

AgriPulse giải quyết bốn việc:

1. Ghi chi phí và sản lượng theo vụ. Nông dân tự nhập, hoặc cán bộ HTX nhập thay.
2. Tính giá hòa vốn **chỉ khi dữ liệu đủ điều kiện**, và nói rõ còn thiếu gì.
3. So sánh chi phí giữa các hộ đã đóng vụ, có biện pháp giảm nguy cơ nhận diện.
4. Gửi email khi giá tham chiếu vừa vượt mức mục tiêu mà nông dân đã chọn.

**Nguyên tắc:** thiếu dữ liệu thì không kết luận; mỗi con số truy được về dữ liệu đầu vào và phiên bản công thức; hệ thống không khuyên bán, lưu kho, bón phân hay tưới.

---

## 2. Phạm vi

| Trong MVP | Backlog |
| --- | --- |
| Quản lý hộ, liên kết tài khoản, thửa đất | Định mức N / P₂O₅ / K₂O |
| Vụ mùa, 6 nhóm chi phí, sản lượng, sửa và hủy | Cảnh báo tưới |
| Giá hòa vốn dự kiến và cuối vụ | Khuyến nghị bán hoặc lưu kho |
| Benchmark các vụ đã đóng | Benchmark giữa vụ theo mốc chốt |
| Import giá, dải biến động 60 ngày | Lô hàng, QR, truy xuất chuỗi |
| Một loại email: giá vượt mục tiêu | Bản tin tuần, feedback, Zalo/SMS, SES Production |
| Kiểm tra tọa độ (`geolocationValid`) | Hồ sơ thẩm định EUDR |
| Hiển thị mưa và ET0 để tham khảo | Quy tắc nông học dựa trên thời tiết |

Một tính năng chỉ rời backlog khi có đủ **dữ liệu đầu vào, cơ sở chuyên môn và cách kiểm chứng**.

Dữ liệu 60 hộ mô phỏng dùng để kiểm tra hệ thống chạy đúng. Nó **không chứng minh** hiệu quả kinh tế, mức tiết kiệm hay việc nông dân sẽ sử dụng.

---

## 3. Người dùng và quyền

| Vai trò | Được làm | Không được làm |
| --- | --- | --- |
| Khách | Xem giá và thời tiết công khai của HTX demo | Xem dữ liệu hộ |
| `FARMER` | Quản lý thửa, vụ, sự kiện của mình; đặt mục tiêu giá; bật hoặc tắt email; xem benchmark | Xem hộ khác; sửa `role`, `coopId`, `memberId`, `regionId` |
| `COOP_ADMIN` | Quản lý hộ trong HTX mình, nhập thay, import giá, công bố benchmark | Truy cập HTX khác; bật email thay nông dân |
| Vận hành (IAM) | Tạo HTX, gán nhóm `COOP_ADMIN`, chạy runbook | Không có giao diện web riêng |

**Liên kết tài khoản với hồ sơ hộ:**

1. Cán bộ HTX tạo hồ sơ `memberId`. Hộ chưa cần tài khoản.
2. Khi hộ muốn tự dùng, cán bộ xác minh trực tiếp rồi tạo mã mời dùng một lần, hết hạn sau 48 giờ. Hệ thống chỉ lưu mã băm.
3. Nông dân đăng nhập Cognito và gọi `POST /me/claim`.
4. Một DynamoDB transaction đánh dấu mã đã dùng, gắn `cognitoSub` vào `memberId`, và tạo bản ghi `AccountLinks` khóa theo `cognitoSub`. Điều kiện ghi bảo đảm mỗi tài khoản và mỗi hồ sơ chỉ liên kết một lần.

GSI không bảo đảm tính duy nhất, nên liên kết dùng bảng `AccountLinks`. Tài khoản chưa liên kết không đọc được dữ liệu hộ nào. Mọi thao tác nhập thay đều lưu `recordedBy`.

---

## 4. Mô hình vụ và dữ liệu đầu vào

### 4.1. Vụ mùa

Mỗi hộ có một hồ sơ cho mỗi vụ cà phê (`seasonId`, ví dụ `2026-27`), gồm:

- `productiveAreaHa`: diện tích cà phê cho thu hoạch quy đổi trong vụ (với vườn trồng xen, chỉ tính phần diện tích cà phê tương ứng để khớp với chi phí đã nhân `coffeeSharePct`), được lưu cố định theo vụ để sửa thửa đất không làm đổi vụ cũ.
- `expectedGreenYieldKg`: sản lượng nhân **cả vụ** do hộ hoặc cán bộ HTX khai, kèm ngày cập nhật.
- `status`: `OPEN` hoặc `CLOSED`.
- Trạng thái của từng nhóm chi phí.
- `inputVersion`: tăng mỗi khi dữ liệu đầu vào thay đổi.

MVP tính ở **cấp hộ và vụ**, không phân bổ xuống từng thửa. Chi phí được gán theo vụ mà nó phục vụ, không theo ngày chi tiền. Với chi phí dùng chung cho vườn trồng xen, người nhập khai tổng tiền và `coffeeSharePct`; hệ thống chỉ tính phần của cà phê và ghi rõ tỷ lệ này là do người dùng khai.

### 4.2. Sáu nhóm chi phí

| Mã | Nội dung |
| --- | --- |
| `FERTILIZER` | Phân bón |
| `IRRIGATION` | Điện, dầu, nước, chi phí tưới |
| `PESTICIDE` | Thuốc bảo vệ thực vật |
| `LABOR` | Công chăm sóc, cắt tỉa, thu hái; gồm công thuê và công gia đình |
| `TRANSPORT_POSTHARVEST` | Vận chuyển, phơi, sấy, sơ chế |
| `OTHER_FINANCE` | Lãi vay, phần khấu hao phân bổ cho vụ, chi phí khác |

Máy móc và chi phí trồng mới chỉ được ghi **phần phân bổ cho vụ**. Mỗi khoản có `costNature` là `CASH` hoặc `NON_CASH`.

**Công gia đình** được nhập theo ngày công (`laborDays`), không lưu số tiền cố định ở sự kiện; `EconomicsEngine` nhân `laborDays × familyLaborDayRateVnd` của đúng vụ đó và tính vào `NON_CASH`. Nhờ vậy hộ dùng công nhà không bị coi là có chi phí thấp hơn chỉ vì không trả tiền. Đơn giá phải được đặt trước khi nhập ngày công gia đình đầu tiên và **không đổi qua API trong vụ đó** (`PUT /coop/settings` trả `409` nếu đã phát sinh sự kiện công gia đình), vì thay đổi này không làm tăng `inputVersion` của từng hộ. Nếu đặt sai, vận hành sửa theo runbook rồi chạy `recompute_all` cho HTX; benchmark đã công bố dùng đơn giá cũ phải được thu hồi.

### 4.3. Độ đầy đủ theo từng nhóm

Không có sự kiện **không có nghĩa là không phát sinh**. Mỗi nhóm phải có một trạng thái:

| Trạng thái | Ý nghĩa |
| --- | --- |
| `UNKNOWN` | Chưa xác nhận. Đây là mặc định |
| `IN_PROGRESS` | Đã nhập đủ đến ngày `completeThrough`, còn có thể phát sinh |
| `COMPLETE` | Người nhập xác nhận đã đủ cho cả vụ |
| `NOT_APPLICABLE` | Người nhập xác nhận cả vụ không phát sinh |

Với nhóm `IN_PROGRESS`, dự báo cần `remainingCashVnd`, `remainingNonCashVnd` và thời điểm xác nhận. Giá trị 0 hợp lệ, để trống thì không.

**Chống tính đôi:** khi có sự kiện được thêm, sửa hoặc hủy trong một nhóm sau thời điểm xác nhận ước tính, ước tính đó chuyển thành **hết hiệu lực**. Người dùng phải xác nhận lại phần còn lại. Hệ thống không tự trừ vì không biết khoản mới có nằm trong ước tính cũ hay không. Nhóm đang `COMPLETE` hoặc `NOT_APPLICABLE` mà có thay đổi thì quay về `IN_PROGRESS`.

### 4.4. Sản lượng

Sự kiện `HARVEST` nhận ba dạng: `GREEN_BEAN`, `DRIED_CHERRY`, `FRESH_CHERRY`. Một lượng cà phê chỉ được ghi một lần, ở dạng đã cân tại thời điểm thu hoạch.

- Dạng khác nhân bắt buộc có `toGreenRatio` (kg nhân trên 1 kg đầu vào) và `ratioSource`: `MEASURED_LOT` hoặc `COOP_DECLARED`.
- `DEMO_DEFAULT` (ví dụ quả tươi `0.22`) **chỉ được dùng trong stack `-fixture`**. Đây là giá trị minh họa, không phải định mức. Stack `-live` từ chối giá trị này.
- HTX phải thống nhất tiêu chuẩn độ ẩm của nhân trước khi dùng số liệu thật.

### 4.5. Đóng vụ và sửa sai

- Chỉ đóng được vụ khi **cả 6 nhóm** là `COMPLETE` hoặc `NOT_APPLICABLE`, diện tích lớn hơn 0, sản lượng nhân thực tế lớn hơn 0, và người dùng xác nhận đã thu hoạch xong.
- Vụ đã đóng từ chối sự kiện mới. Muốn sửa phải mở lại (`reopen`), có ghi lý do. Hệ thống chặn `reopen` (`409`) nếu nhóm/vụ đó đã có `CoopBenchmarks` ở trạng thái `PUBLISHED` (muốn sửa phải thu hồi benchmark trước).
- Sửa sự kiện tạo bản ghi mới có `supersedesEventId` và chuyển bản cũ sang `CANCELLED` trong cùng một transaction. Không xóa lịch sử.
- Mỗi yêu cầu tạo mới mang `Idempotency-Key` để bấm gửi hai lần không tạo hai khoản chi.

---

## 5. Công thức

Chỉ cộng sự kiện `ACTIVE`, sau khi áp `coffeeSharePct`.

| Chỉ số | Công thức | Điều kiện hiển thị |
| --- | --- | --- |
| Chi phí đã ghi nhận trên ha | `IncurredCost / productiveAreaHa` | Diện tích > 0. Luôn kèm trạng thái 6 nhóm |
| Giá hòa vốn dự kiến | `(IncurredCost + Remaining) / expectedGreenYieldKg` | Vụ `OPEN`; không nhóm nào `UNKNOWN`; nhóm `IN_PROGRESS` có ước tính còn hiệu lực; sản lượng dự kiến > 0 và không nhỏ hơn sản lượng đã hái |
| Giá hòa vốn cuối vụ | `IncurredCost / actualGreenYieldKg` | Vụ `CLOSED` |

Trong thời gian vụ còn mở, mẫu số **luôn là sản lượng dự kiến cả vụ**, kể cả khi đã hái một phần.

Mỗi giá hòa vốn được tính theo hai cách:

- **Đầy đủ:** gồm cả chi phí không tiền mặt (công gia đình quy đổi, khấu hao).
- **Tiền mặt:** chỉ gồm khoản `CASH`.

**Trạng thái kết quả:** `INCOMPLETE` (kèm `missingReasons[]`), `PROJECTABLE`, `FINAL`.

Ví dụ lý do thiếu: `CATEGORY_UNKNOWN`, `ESTIMATE_MISSING`, `ESTIMATE_STALE`, `EXPECTED_YIELD_MISSING`, `EXPECTED_YIELD_BELOW_HARVESTED`.

### Ví dụ kiểm thử chuẩn (số giả định)

Diện tích 2 ha, vụ đang mở. Đơn vị triệu đồng.

| Khoản | Đã chi | Còn lại |
| --- | ---: | ---: |
| Phân bón | 40 | 0 |
| Tưới | 8 | 0 |
| Thuốc | 4 | 0 |
| Công thuê | 10 | 18 |
| Công gia đình (30 ngày × 300.000 đ) | 9 | 0 |
| Vận chuyển, sơ chế | 2 | 4 |
| Khác, trả bằng tiền | 3 | 0 |
| Khấu hao (không tiền mặt) | 4 | 0 |
| **Tổng** | **80** | **22** |

Sản lượng nhân dự kiến cả vụ là 6.000 kg, đã hái 2.000 kg.

- Chi phí đã ghi nhận: 40 triệu đồng/ha.
- Giá hòa vốn dự kiến đầy đủ: 102.000.000 / 6.000 = **17.000 đ/kg**.
- Giá hòa vốn dự kiến tiền mặt: 89.000.000 / 6.000 ≈ **14.833 đ/kg**.
- Cách tính sai cần có test chặn: 102.000.000 / 2.000 = 51.000 đ/kg.

Các số này chỉ để kiểm thử công thức, không đại diện chi phí thực tế tại Đắk Lắk.

**So với giá tham chiếu:** chênh lệch `giá tham chiếu − giá hòa vốn` được tính lúc đọc, từ kết quả hòa vốn và giá mới nhất, kèm ngày và nguồn giá. Giá thay đổi không làm đổi giá hòa vốn. Giao diện gọi đây là **chênh lệch tham khảo**, không gọi là lãi, vì giá bán thực nhận còn phụ thuộc chất lượng, độ ẩm và người mua.

---

## 6. Benchmark

### 6.1. So sánh cái gì

- Chỉ dùng vụ **`CLOSED`** có kết quả `FINAL`.
- Nhóm so sánh: cùng `coopId`, `regionId`, `seasonId`; mỗi `memberId` tính một lần.
- Hai chỉ số: **chi phí đầy đủ trên ha** và **giá hòa vốn đầy đủ trên kg**.
- Khi vụ hiện tại còn mở, giao diện chỉ cho xem benchmark **vụ trước để tham khảo**, có ghi rõ năm vụ. Không xếp hạng số liệu dự kiến.

MVP chưa tách theo tuổi cây, mật độ hay trồng xen. Chi phí thấp hơn **không đồng nghĩa canh tác tốt hơn**, nên giao diện không dùng các nhãn như "lãng phí" hay "tiết kiệm nhất".

### 6.2. Giảm nguy cơ nhận diện

| Số hộ hợp lệ | Công bố cho nông dân |
| --- | --- |
| N < 10 | Không công bố |
| 10 ≤ N < 20 | Khoảng chứa p50 |
| N ≥ 20 | Khoảng chứa p25, p50, p75 |

- Chỉ công bố **khoảng giá trị**, không công bố giá trị chính xác. Cấu hình demo: bậc 5.000.000 đ/ha và 2.000 đ/kg.
- Phân vị dùng nội suy tuyến tính. Khoảng được xác định theo `[floor(x / bậc) × bậc, cận dưới + bậc)`.
- Hộ chỉ thấy số của mình nằm **dưới, trong hay trên** khoảng chứa trung vị. Không hiện phần trăm chênh lệch chính xác.
- Cán bộ HTX chủ động công bố **một bản cố định** cho mỗi nhóm và vụ, khi đã chốt danh sách. Hệ thống không tự tính lại. Nếu phát hiện sai, bản đó bị thu hồi và không công bố lại cho cùng nhóm, vụ trong MVP.
- Không công bố số hộ chính xác, chỉ ghi mức "từ 10" hoặc "từ 20".

**Giới hạn:** các biện pháp này làm giảm nhưng **không bảo đảm ẩn danh**. Ví dụ, với N = 11, p50 nội suy tuyến tính đúng bằng số của một hộ; với N = 21, cả ba phân vị đều trùng số của một hộ cụ thể. Khoảng giá trị che bớt con số nhưng không loại hết khả năng suy đoán, nhất là khi người xem biết rõ các hộ khác. Cán bộ HTX có quyền xem dữ liệu từng hộ, và điều này phải được nói rõ khi thu thập sự đồng ý.

---

## 7. Giá, thời tiết và cảnh báo

### 7.1. Giá

Đề xuất chưa xác định được nguồn giá nội địa nào vừa ổn định vừa được phép lấy tự động. Vì vậy cán bộ HTX **import CSV/JSON**. Mỗi HTX có chuỗi giá riêng, để dữ liệu của HTX này không ảnh hưởng HTX khác.

- Trường bắt buộc: `priceDate`, `price`, `unit=VND/kg`, `commodity=ROBUSTA_GREEN`, `sourceName`, `sourceRef`.
- Chế độ `BACKFILL` nạp lịch sử và **không bao giờ gửi cảnh báo**. Chế độ `LIVE` nhận một quan sát mới.
- Mỗi ngày có một giá hiện hành. Sửa giá tạo bản sửa đổi có lịch sử và không gửi cảnh báo.
- Dữ liệu cũ không được ghi đè dữ liệu mới.
- Giá quá 2 ngày được gắn `STALE` (cấu hình được).
- **Dải biến động 60 ngày:** `MA60 ± 1 độ lệch chuẩn mẫu` trên các quan sát trong 60 ngày lịch gần nhất. Cần ít nhất 40 quan sát, nếu không thì `UNAVAILABLE`. Đây là thống kê mô tả, không phải dự báo hay lời khuyên.

Stack `-fixture` có chuỗi giá mô phỏng và hiện nhãn **DỮ LIỆU MÔ PHỎNG**.

### 7.2. Thời tiết

Open-Meteo cung cấp mưa và ET0 theo cụm, lấy 4 lần mỗi ngày. Dữ liệu **chỉ để hiển thị**, không tham gia công thức hay cảnh báo. Khi nguồn lỗi, hệ thống giữ bản hợp lệ gần nhất và gắn `STALE`.

Giao diện ghi nguồn theo CC BY 4.0. [Gói miễn phí chỉ dành cho mục đích phi thương mại](https://open-meteo.com/en/terms); nhóm dùng cho lab học thuật. Triển khai thương mại phải xem lại giấy phép và chi phí.

### 7.3. Quy tắc cảnh báo

Email được tạo khi **đủ tất cả** điều kiện:

1. Quan sát giá `LIVE` mới, có `priceDate` mới hơn giá hiện hành, và còn `FRESH`.
2. Giá trước thấp hơn mục tiêu, giá mới bằng hoặc cao hơn mục tiêu.
3. Giá trước cũng cách giá mới không quá số ngày cấu hình (mặc định 7).
4. Hộ đã liên kết tài khoản và đang `optIn`.

Giá tiếp tục nằm trên mục tiêu thì không gửi lại. Quan sát đầu tiên không gửi. Đặt mục tiêu thấp hơn giá hiện tại thì giao diện báo "đã đạt" và không gửi email. Khóa chống trùng là `memberId + seriesId + priceDate + targetVersion`.

Email gồm giá, ngày, nguồn, mục tiêu, và giá hòa vốn nếu đủ điều kiện (nếu không thì ghi còn thiếu gì).

---

## 8. Kiến trúc AWS

```
[Web React] ── CloudFront + S3 (OAC)
     └─ HTTPS + JWT ─► API Gateway HTTP API ─► Lambda API (members / ledger / prices / insights)

(A) Tính giá hòa vốn
API ghi sự kiện + tăng inputVersion (một transaction: FarmEvents + CropSeasons)
CropSeasons ─ Stream ─► EconomicsEngine ─► FarmInsights

(B) Cảnh báo giá
IngestPrices ─► PriceSeries + SignalSnapshots
SignalSnapshots (khóa PRICE#<coopId>#<seriesId>) ─ Stream ─► AlertEvaluator (kiểm tra LIVE & !isCorrection)
AlertEvaluator ─► EventBridge bus [PriceTargetCrossed] ─► Dispatcher
Dispatcher ─► DeliveryLogs ─► SQS FIFO (1 MessageGroupId) ─► Notifier ─► SES

(C) Benchmark
POST /coop/benchmarks/publish ─► BenchmarkEngine ─► CoopBenchmarks

(D) Thời tiết (chỉ hiển thị)
EventBridge Scheduler ─► IngestWeather ─► SignalSnapshots + S3

Lỗi (A), (B-stream), EventBridge, Lambda async ─► Standard Ops DLQ
Lỗi worker email ─► FIFO Email DLQ
CloudWatch Alarms ─► SNS email
```

### 8.1. Tính lại an toàn

- Mọi thay đổi ảnh hưởng đến kết quả đều tăng `CropSeasons.inputVersion` trong cùng transaction. Vì vậy chỉ cần một stream để kích hoạt tính lại.
- `EconomicsEngine` đọc lại toàn bộ sự kiện của vụ bằng truy vấn nhất quán mạnh, trên bảng chính. Nếu `inputVersion` thay đổi trong lúc đọc thì thử lại.
- Kết quả chỉ được ghi khi không cũ hơn phiên bản đang lưu. Chạy lại nhiều lần cho cùng kết quả.
- API trả cả hai phiên bản. Nếu `FarmInsights` đi sau `CropSeasons`, giao diện hiện "đang tính lại".
- Giá thay đổi không tính lại `FarmInsights` (xem mục 5).

### 8.2. Xử lý lỗi stream

Hai event source mapping đặt `MaximumRetryAttempts=3`, `BisectBatchOnFunctionError=true`, `OnFailure` trỏ về Ops DLQ. Với đích SQS, [bản ghi lỗi chỉ chứa metadata](https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-errors.html), không chứa dữ liệu stream.

| Luồng lỗi | Runbook |
| --- | --- |
| Giá hòa vốn | Chạy `recompute_all`, tính lại từ bảng chính. Không phụ thuộc stream còn dữ liệu hay không |
| Cảnh báo giá | Chạy `replay_price --date` từ `PriceSeries`, dùng cùng khóa chống trùng. Cảnh báo đã quá hạn theo quy tắc `FRESH` thì không gửi |

`AlertEvaluator` kiểm tra `FailedEntryCount` của `PutEvents`; có phần tử lỗi thì ném lỗi để thử lại. EventBridge rule có DLQ cho lỗi chuyển sự kiện, còn Lambda gọi bất đồng bộ có on-failure destination.

### 8.3. Gửi email

- Mọi message dùng một `MessageGroupId`, `BatchSize=1`, chờ ít nhất 1,1 giây trước mỗi lần gửi. [Mỗi message group chỉ được một instance Lambda xử lý tại một thời điểm](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/fifo-queue-lambda-behavior.html). Nút thắt này là chủ ý cho Sandbox.
- Lambda timeout 30 giây, visibility timeout 180 giây, `maxReceiveCount=5`. Một message lỗi lặp có thể **chặn hàng đợi khoảng 12–15 phút** trước khi vào DLQ. MVP chấp nhận điều này và đặt cảnh báo theo tuổi của message cũ nhất.
- `Dispatcher` tạo `DeliveryLogs` bằng ghi có điều kiện. Nếu bản ghi đã tồn tại và còn `PENDING`, nó đẩy lại vào hàng đợi để không mất cảnh báo khi lần trước dừng giữa chừng.
- `Notifier` kiểm tra lại `optIn`, rồi chuyển `PENDING → SENDING` bằng ghi có điều kiện.

| Tình huống | Xử lý |
| --- | --- |
| SES nhận yêu cầu | `ACCEPTED`, lưu `sesMessageId` |
| SES từ chối rõ ràng, lỗi tạm thời | Trả về `PENDING`, ném lỗi để thử lại |
| Lỗi vĩnh viễn | `FAILED` |
| Đã tắt email | `SKIPPED` |
| Không rõ SES đã nhận hay chưa (timeout, worker dừng khi đang `SENDING`) | `UNKNOWN`, **không tự gửi lại**, phát metric để xử lý tay |

Thiết kế ưu tiên tránh gửi trùng, chấp nhận khả năng sót một email phải kiểm tra tay. Nó **không bảo đảm gửi đúng một lần**. `ACCEPTED` chỉ có nghĩa SES đã nhận, không chứng minh email đã tới hộp thư.

[SES Sandbox](https://docs.aws.amazon.com/console/ses/sandbox) giới hạn 200 email trong 24 giờ, 1 email mỗi giây, và chỉ gửi tới địa chỉ đã xác minh (hoặc mailbox simulator). Lab chỉ gửi tới hộp thư của thành viên và người thử đã đồng ý.

---

## 9. Dữ liệu và API

### 9.1. Bảng dữ liệu

| Bảng | Khóa | Thuộc tính chính |
| --- | --- | --- |
| `Cooperatives` | `coopId` | Đơn giá công gia đình theo vụ, cấu hình bậc benchmark |
| `CoopMembers` | `memberId`; GSI `coopId + memberId` | `coopId`, `regionId`, `role`, `cognitoSub?`, `optIn`, `priceTarget`, `targetVersion`, email |
| `AccountLinks` | `cognitoSub` | `memberId`, `coopId`, `role` |
| `Invites` | `codeHash` | `memberId`, `expiresAt`, `usedAt` |
| `FarmPlots` | `memberId`, `plotId` | `areaHa`, `geometryType`, `geometry` hoặc khóa S3, `geolocationValid` |
| `CropSeasons` (Stream) | `memberId`, `seasonId` | `productiveAreaHa`, `expectedGreenYieldKg`, `categories{}`, `status`, `inputVersion` |
| `FarmEvents` | `memberId`, `seasonId#eventId` | `type`, `amountVnd`, `coffeeSharePct`, `costNature`, `laborDays`, `quantityKg`, `form`, `toGreenRatio`, `ratioSource`, `status`, `supersedesEventId`, `recordedBy` |
| `FarmInsights` | `memberId`, `seasonId` | Chi phí, hai loại giá hòa vốn, `resultStatus`, `missingReasons[]`, `inputVersion`, `formulaVersion` |
| `CoopBenchmarks` | `coopId#regionId`, `seasonId` | Mức cỡ mẫu, các khoảng, `publishedAt`, `publishedBy`, `status` |
| `PriceSeries` | `seriesId`, `priceDate#revision` | Giá, nguồn, `importMode` |
| `SignalSnapshots` (Stream) | `signalKey` (`PRICE#<coopId>#<seriesId>`, `WEATHER#<coopId>#<regionId>`) | `coopId`, giá trị hiện hành, giá trước, `importMode`, `isCorrection`, dải 60 ngày, độ mới |
| `DeliveryLogs` | `memberId`, `triggerKey` | `status`, `sesMessageId`, thời điểm, TTL |

S3 private lưu lịch sử thời tiết, file import giá gốc và GeoJSON lớn.

### 9.2. API

| Endpoint | Quyền | Chức năng |
| --- | --- | --- |
| `GET /public/signals?coopId&regionId` | Công khai | Giá, dải 60 ngày, thời tiết, nguồn, độ mới. Chỉ HTX bật chia sẻ công khai |
| `POST /me/claim` | Đã đăng nhập | Dùng mã mời |
| `GET/PUT /me/profile` | `FARMER` | Chỉ sửa `optIn`, `priceTarget` |
| `GET/POST /me/plots`, `PUT /me/plots/{id}` | `FARMER` | Thửa đất |
| `GET/POST /me/seasons`, `PUT /me/seasons/{sid}` | `FARMER` | Diện tích, sản lượng dự kiến, trạng thái nhóm, ước tính |
| `GET/POST /me/seasons/{sid}/events` | `FARMER` | Xem, thêm sự kiện |
| `POST /me/seasons/{sid}/events/{eid}/supersede`, `.../cancel` | `FARMER` | Sửa, hủy |
| `POST /me/seasons/{sid}/close`, `.../reopen` | `FARMER` | Đóng, mở lại vụ |
| `GET /me/seasons/{sid}/insights`, `.../benchmark` | `FARMER` | Kết quả của mình |
| `GET /me/deliveries` | `FARMER` | Lịch sử email |
| `GET/POST /coop/members`, `GET/PUT /coop/members/{mid}` | `COOP_ADMIN` | Quản lý hộ, kể cả `regionId` |
| `POST /coop/members/{mid}/invite` | `COOP_ADMIN` | Tạo mã mời |
| `/coop/members/{mid}/plots...`, `/seasons...` | `COOP_ADMIN` | Cùng thao tác như `/me`, dùng chung lớp nghiệp vụ |
| `PUT /coop/settings` | `COOP_ADMIN` | Đặt đơn giá công gia đình theo vụ (`409` nếu vụ đã có công gia đình) |
| `POST /coop/prices/import` | `COOP_ADMIN` | Import giá |
| `POST /coop/benchmarks/publish`, `.../withdraw`, `GET /coop/benchmarks` | `COOP_ADMIN` | Công bố, thu hồi, xem |

Lỗi dùng chung: `400` dữ liệu sai; `401` thiếu hoặc sai token; `403` sai vai trò hoặc khác HTX; `404` không tìm thấy tài nguyên trong phạm vi của người gọi; `409` sai phiên bản, trùng hoặc vụ đã đóng.

---

## 10. Bảo mật, dữ liệu cá nhân và EUDR

### 10.1. Kiểm soát truy cập

- Cognito Authorization Code + PKCE; API Gateway xác thực JWT; Lambda kiểm `token_use=access`.
- Nhóm Cognito xác định vai trò; `memberId` và `coopId` lấy từ `AccountLinks`, **không lấy từ client**.
- Mọi route `/coop/*` kiểm `caller.coopId == resource.coopId`.
- API chỉ nhận các trường trong danh sách cho phép.
- S3 chặn truy cập công khai; CloudFront dùng OAC; mỗi Lambda có IAM role riêng.
- Log không chứa email, token, tọa độ hay số tiền của hộ.

### 10.2. Dữ liệu cá nhân

Tọa độ vườn, chi phí, sản lượng và email gắn với từng người. [Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15 có hiệu lực từ 01/01/2026](https://www.tilleke.com/insights/vietnams-new-personal-data-protection-law-a-closer-look/82/). Nhóm chưa đánh giá pháp lý. Trong lab **chỉ dùng dữ liệu mô phỏng** và email của người đã đồng ý.

Trước khi dùng dữ liệu nông hộ thật phải có: thông báo mục đích và người được xem, cơ chế ghi nhận đồng ý (kể cả khi cán bộ nhập thay), tách đồng ý lưu dữ liệu khỏi đồng ý nhận email, quy trình sửa và xóa, thời hạn lưu, và rà soát của người có chuyên môn pháp lý.

### 10.3. Kiểm tra tọa độ

- Thửa **trên 4 ha** (`areaHa > 4.0`) bắt buộc `Polygon`. Thửa **từ 4 ha trở xuống** được dùng `Point` hoặc `Polygon`. ([ECF](https://www.ecf-coffee.org/european-union-deforestation-regulation-eudr/))
- MVP kiểm tra: kinh độ, vĩ độ trong miền hợp lệ; theo thứ tự GeoJSON; polygon khép kín, đủ ít nhất 4 vị trí, không tự cắt.
- Dữ liệu EUDR yêu cầu **ít nhất 6 chữ số thập phân** cho kinh độ và vĩ độ theo Điều 2(28) [Quy định (EU) 2023/1115](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32023R1115). Giữ nguyên chuỗi tọa độ gốc để số 0 ở cuối không bị mất khi kiểm tra.
- Cờ `geolocationValid` **không có nghĩa là tuân thủ EUDR**. Hệ thống không kiểm tra phá rừng sau 31/12/2020, tính hợp pháp hay hồ sơ thẩm định.
- [Mốc áp dụng](https://polygon-one.com/en/eudr-current-status): 30/12/2026 với doanh nghiệp vừa và lớn; 30/06/2027 với nhóm siêu nhỏ, nhỏ và cá nhân đủ điều kiện. Cần đối chiếu lại EUR-Lex khi nộp.

---

## 11. Vận hành, Well-Architected và chi phí

| Trụ cột | Quyết định | Bằng chứng |
| --- | --- | --- |
| Vận hành | AWS SAM; log JSON có `correlationId` được truyền qua bản ghi, sự kiện và message; runbook | Dựng lại stack sạch; diễn tập runbook |
| Bảo mật | Mục 10 | Bộ test phân quyền |
| Độ tin cậy | Transaction, ghi có điều kiện, tính lại lặp được, 2 DLQ | Test lỗi và phục hồi |
| Hiệu năng | Đọc kết quả tính sẵn theo khóa, tránh scan khi mở trang | `p95 ≤ 1s`, không lỗi 5xx trong 100 request cho mỗi API chính (`GET /public/signals`, `GET /me/seasons/{sid}/insights`, `POST /me/seasons/{sid}/events`) |
| Chi phí | Serverless on-demand; không EC2, RDS, NAT Gateway; log giữ 7 ngày | Calculator CSV, Budgets |
| Bền vững | Lấy thời tiết theo cụm; chỉ tính khi dữ liệu đổi hoặc khi công bố | Cấu hình lịch |

**5 alarm:** (1) Ops DLQ có message; (2) Email DLQ có message; (3) lỗi `EconomicsEngine` hoặc `AlertEvaluator`; (4) email `FAILED` hoặc `UNKNOWN`; (5) tuổi của message cũ nhất trong hàng đợi email.

**Chi phí:** đề xuất chưa công bố con số hằng tháng hay chi phí mỗi hộ vì chưa lập bảng tính. TV4 sẽ lập AWS Pricing Calculator cho `ap-southeast-1`, xuất `AgriPulse_AWS_Pricing_Calculator.csv`, ghi rõ giả định số hộ, request, email, dung lượng log và lịch chạy, rồi tính hai quy mô 100 và 300 hộ. Quy mô gửi thật tới nông dân cần SES Production Access. Chi phí vận hành, hỗ trợ người dùng và giấy phép dữ liệu ngoài AWS được liệt kê riêng.

Lab đặt AWS Budgets 5 USD/tháng, cảnh báo ở 50% và 100%. Đây là ngưỡng cảnh báo, không phải giới hạn chi tiêu và không phải dự toán.

**Clean-up:** tắt lịch và event source mapping → làm trống các S3 bucket (gồm cả version) → `sam delete` → xóa tài nguyên ngoài stack (SES identity, Budgets, bucket deploy) → kiểm tra log group, tài nguyên còn lại và Billing.

---

## 12. Phân công và lộ trình

| Thành viên | Phụ trách | Test và tài liệu | Kiểm tra chéo |
| --- | --- | --- | --- |
| **TV1** Dữ liệu ngoài, cảnh báo, địa lý | Import giá và giao diện import, dải 60 ngày, thời tiết, trang công khai, `AlertEvaluator`, bộ kiểm tra GeoJSON | Quy tắc vượt ngưỡng, backfill, `STALE`, GeoJSON | Phân hệ TV3 |
| **TV2** Danh tính, sổ cái, web | Cognito, phân quyền, hộ, mã mời, API thửa/vụ/sự kiện, portal | 401/403/404/409, liên kết tài khoản, sửa và hủy | Phân hệ TV1 |
| **TV3** Kinh tế, benchmark | Công thức, `EconomicsEngine`, `BenchmarkEngine`, giao diện kết quả, seed, `recompute_all` | Ví dụ chuẩn, độ đầy đủ, phân vị, ngưỡng công bố | Phân hệ TV4 |
| **TV4** Gửi tin, IaC, vận hành | SAM, IAM, EventBridge, SQS, SES, DLQ, giám sát, Calculator, clean-up | Chống trùng, lỗi, alarm, tái lập stack | Phân hệ TV2 |

Mỗi người viết phần Workshop của phân hệ mình. TV4 ghép nối, không viết thay. Theo bản đề xuất trước, mỗi thành viên vẫn tự hoàn thiện nhật ký Week 1–12, 3 blog, 3 sự kiện check-in và tự đánh giá (cần đối chiếu quy định).

| Tuần | Việc chính | Điều kiện hoàn thành |
| --- | --- | --- |
| **1** | Chốt mô hình vụ, bảng, API, hợp đồng sự kiện; SAM skeleton; công thức và quy tắc công bố | Ví dụ chuẩn và test ẩn danh đạt; stack `-fixture` deploy được; Cognito đăng nhập được; đã gửi yêu cầu xác minh SES |
| **2** | Hai luồng đầu-cuối: nhập liệu → hòa vốn; import giá → email | Demo được trên AWS; nhận email thật ở hộp thư đã xác minh |
| **3** | Đóng vụ, benchmark, GeoJSON, phân quyền, lỗi và phục hồi, đo `p95`. **Đóng băng tính năng cuối tuần** | Ma trận nghiệm thu đạt; có ảnh log, metric, alarm |
| **4** | Calculator, thành viên khác dựng lại từ Lab Guide, clean-up, sơ đồ AWS tự vẽ, video, Hugo Việt/Anh | Dựng và xóa sạch thành công; đủ hồ sơ nộp |

**Rủi ro chính**

| Rủi ro | Ứng phó |
| --- | --- |
| Thời gian thực ít hơn 4 tuần | Xác nhận hạn trước; ưu tiên theo thứ tự: sổ cái và hòa vốn → phân quyền → email và giám sát → benchmark → thời tiết |
| API và web dồn vào TV2 | Chốt hợp đồng API tuần 1; TV1 và TV3 tự làm giao diện phần mình |
| Không có HTX đối tác | Ghi rõ là bản mẫu kỹ thuật, không tuyên bố nhu cầu hay hiệu quả đã được kiểm chứng |
| Nhập liệu nặng, người dùng bỏ | Cho nhập thay; khi có người dùng thử, đo thời gian nhập và tỷ lệ đóng vụ đủ dữ liệu |
| SES xác minh hoặc gửi lỗi | Xác minh từ tuần 1; dùng mailbox simulator cho kiểm thử |

---

## 13. Nghiệm thu

Tối thiểu 30 unit test cho cả nhóm, trong đó ít nhất 20 test cho công thức và benchmark. Số lượng không thay thế các tình huống bắt buộc dưới đây.

| # | Tình huống | Kết quả mong đợi |
| --- | --- | --- |
| E1 | Dữ liệu ví dụ chuẩn | 40.000.000 đ/ha; 17.000 đ/kg đầy đủ; ≈14.833 đ/kg tiền mặt; `PROJECTABLE` |
| E2 | Một nhóm `UNKNOWN` | `INCOMPLETE`, không hiện giá hòa vốn |
| E3 | Thêm tiền công sau khi xác nhận ước tính | `ESTIMATE_STALE`, không cộng ước tính cũ |
| E4 | 1.000 kg quả tươi, tỷ lệ demo 0,22 | 220 kg nhân trong `-fixture`; `-live` từ chối `DEMO_DEFAULT` |
| E5 | Đóng vụ khi còn nhóm chưa đủ | Bị chặn |
| E6 | Sửa, hủy, gửi lặp cùng `Idempotency-Key` | Không tính đôi; còn lịch sử |
| B1 | N = 9, 10, 19, 20 | Không công bố / chỉ khoảng p50 / chỉ khoảng p50 / đủ ba khoảng |
| B2 | Có vụ đang mở trong nhóm | Không được tính |
| B3 | API cho nông dân | Không trả giá trị phân vị chính xác hay N chính xác |
| P1 | Giá đi từ dưới lên trên mục tiêu | Một cảnh báo |
| P2 | Giá vẫn trên mục tiêu; import backfill; sửa giá; quan sát đầu tiên | Không cảnh báo |
| S1 | Nông dân gọi `/coop/*`; cán bộ HTX A gọi dữ liệu HTX B | `403` |
| S2 | Gửi kèm `role`, `coopId`, `memberId`, `regionId` ở `/me/profile` | Bị từ chối, dữ liệu không đổi |
| S3 | Nông dân dùng ID sự kiện của hộ khác | `404` |
| S4 | Mã mời hết hạn, đã dùng, hoặc hai yêu cầu cùng lúc | Chỉ tối đa một liên kết |
| S5 | Thiếu hoặc sai JWT; mở thẳng S3 | `401`; `403` |
| G1 | 4,0 ha dùng Point; 4,01 ha dùng Point | Hợp lệ; `400` |
| G2 | Polygon hở hoặc tự cắt | `400` |
| G3 | Tọa độ dưới 6 chữ số thập phân (`"12.66500"`) vs 6 chữ số có số `0` cuối (`"12.665000"`) | `400` / hợp lệ và giữ nguyên chuỗi gốc |
| R1 | Làm lỗi `EconomicsEngine` | Vào Ops DLQ, alarm bật; sửa lỗi rồi `recompute_all` ra kết quả đúng |
| R2 | Làm lỗi `Notifier` | Vào Email DLQ, alarm bật, SNS gửi email |
| R3 | Giao lại cùng message; worker dừng khi `SENDING` | Không gửi lại tự động; trường hợp sau thành `UNKNOWN` |
| O1 | Dựng stack mới và clean-up | Thành công theo Lab Guide, do người không viết template thực hiện |

---

## 14. Kịch bản demo (5–6 phút)

Toàn bộ dùng dữ liệu mô phỏng. Vụ `2025-26` đã đóng để minh họa benchmark; vụ `2026-27` đang mở để minh họa dự báo.

1. **Nhập thay (60 giây):** cán bộ HTX tạo hoặc mở một hộ, thấy kết quả `INCOMPLETE` và lý do thiếu.
2. **Hoàn thiện dữ liệu (90 giây):** bổ sung trạng thái và ước tính, thấy giá hòa vốn dự kiến. Thêm một khoản công, thấy ước tính cũ hết hiệu lực.
3. **Benchmark (60 giây):** công bố vụ trước cho cụm đủ 20 hộ; mở cụm có 10–19 hộ để thấy chỉ còn khoảng trung vị.
4. **Cảnh báo (60 giây):** import giá `LIVE` vượt mục tiêu, nhận email. Import giá tiếp theo vẫn trên mục tiêu, không có email mới.
5. **Bảo mật và vận hành (60 giây):** một request chéo HTX bị `403`; xem log theo `correlationId`, alarm và DLQ từ lần test lỗi đã ghi lại.

**Bộ seed:** 60 hộ, 30 hộ mỗi cụm. Với vụ `2025-26`, cụm Krông Pắk có 24 hộ đã đóng vụ và 6 hộ thiếu dữ liệu; cụm Cư M’gar có 14 hộ đã đóng và 16 hộ thiếu. Trường hợp N < 10 được kiểm bằng unit test. Số liệu do script sinh, ghi rõ giả định và seed ngẫu nhiên, và **không được trình bày như số liệu khảo sát**.

---

## 15. Cơ sở tham khảo và giới hạn

| Nguồn | Dùng để nói | Không dùng để nói |
| --- | --- | --- |
| [Byrareddy và cs. (2019), *Agronomy*](https://agris.fao.org/search/es/records/65de65b6b766d82b18fd48b0), DOI `10.3390/agronomy9090499` (tóm tắt) | Nông dân trong khảo sát tại Việt Nam bón phân hóa học mất cân đối, cao hơn khuyến cáo | Định mức cho từng vườn |
| [Byrareddy và cs. (2020), *Agricultural Water Management*](https://research.usq.edu.au/item/q5w02/win-win-improved-irrigation-management-saves-water-and-increases-yield-for-robusta-coffee-farms-in-vietnam), DOI `10.1016/j.agwat.2020.106350` | Trong năm mưa trung bình, lượng tưới có thể giảm 300–590 m³/ha/năm so với hiện trạng mà vẫn đạt trên 3.000 kg/ha | Lịch tưới hay cảnh báo cho từng vườn |
| [Fabregas, Kremer & Schilbach (2019), *Science*](https://pubmed.ncbi.nlm.nih.gov/31831641/), DOI `10.1126/science.aay3038` (tóm tắt) | Các méo mó của thị trường thông tin hạn chế khả năng đạt quy mô tối ưu xã hội nếu chỉ làm thương mại; hỗ trợ công có vai trò rõ ràng | Chứng minh mô hình HTX bền vững |
| [Nguyen và cs. (2023), ThIRST](https://www.frontiersin.org/journals/sustainable-food-systems/articles/10.3389/fsufs.2023.1267388/full) | Cần hướng dẫn trực tiếp tại vườn; đồng thiết kế giúp tăng niềm tin. Trong 237 hộ khảo sát cuối kỳ, 48 hộ ban đầu đã cài ứng dụng và 10 hộ cho biết còn giữ | Chứng minh nhập thay sẽ tăng tỷ lệ sử dụng |

Hai nghiên cứu của Byrareddy chỉ cho thấy phân bón và nước đáng được theo dõi. Chúng không đo tỷ trọng của hai khoản này trong giá thành và không kiểm chứng công cụ so sánh chi phí. **Nhập thay, mô hình qua HTX và lợi ích của benchmark là giả thuyết thiết kế của nhóm**, cần kiểm chứng bằng người dùng thật.

Khi có HTX đối tác, nhóm cần hỏi: dữ liệu chi phí hiện được ghi thế nào; ai nhập và mất bao lâu; HTX và hộ dùng giá hòa vốn để quyết định gì; ai được xem dữ liệu; ai chịu chi phí.

---

## 16. Cấu trúc repo và sản phẩm nộp

```text
agripulse/
├── infra/            # SAM template, tham số -fixture / -live
├── backend/
│   ├── signals/      # TV1: giá, thời tiết, cảnh báo, GeoJSON
│   ├── ledger/       # TV2: hộ, liên kết, vụ, sự kiện
│   ├── analytics/    # TV3: công thức, benchmark
│   └── delivery/     # TV4: dispatcher, notifier
├── web/              # Portal React
├── fixtures/         # Seed 60 hộ, chuỗi giá, ca lỗi
├── scripts/          # seed, recompute_all, replay_price, smoke test, clean-up
├── tests/
├── docs/             # Sơ đồ draw.io, Calculator CSV, runbook
└── workshop/         # Hugo Việt/Anh
```

Sản phẩm nộp: repository, Workshop Hugo song ngữ, sơ đồ kiến trúc tự vẽ bằng AWS Architecture Icons, Calculator CSV, bằng chứng kiểm thử và clean-up, slide và video demo.

---

## 17. English Proposal

### 17.1 Problem and value

Coffee farmers can struggle to know their cost per kilogram of green coffee: costs are spread across a season, family labour often goes unrecorded, and harvests are weighed in different forms. AgriPulse is a shared four-member FCAJ workshop (four engineering weeks, `ap-southeast-1`) aimed at Robusta cooperatives in Dak Lak. No partner cooperative is confirmed yet. It records seasonal costs and harvests (by farmers or by cooperative staff on their behalf), calculates break-even only when the data qualify, compares closed seasons with disclosure controls, and emails an opted-in farmer when a reference price crosses that farmer's target. It gives no selling, storage, fertiliser or irrigation advice.

### 17.2 Data and calculation rules

- One record per member and crop season, with productive area and expected full-season green yield.
- Six cost categories: fertiliser, irrigation, pesticide, labour, transport/post-harvest, and finance/other. Family labour is valued at one cooperative-set daily rate as a non-cash cost. Both full and cash break-even are reported.
- Each category is `UNKNOWN`, `IN_PROGRESS`, `COMPLETE` or `NOT_APPLICABLE`. A missing event never means zero cost.
- An open-season projection equals incurred plus confirmed remaining cost, divided by **expected full-season** yield. It requires no unknown category and no missing or stale estimate. Any later change in a category invalidates its estimate, which prevents double counting.
- Final break-even requires a closed season: every category complete or not applicable, and actual green yield above zero.
- Fresh and dried cherry require an explicit conversion ratio and its source. Demo ratios are rejected in the live stack.
- Reference price minus break-even is computed at read time and is not presented as realised profit. A price change does not change break-even.

### 17.3 Benchmarking

Only closed seasons are compared, within the same cooperative, region and season. Farmers see value ranges only: nothing below 10 farms, the median range for 10 to 19, and p25, p50 and p75 ranges from 20. A cooperative administrator publishes one fixed snapshot per group and season. These controls reduce but **do not guarantee** protection against identification. With linear interpolation, for example, the median of 11 values is one farm's exact value. Tree age, density and intercropping are not yet controlled for, and lower cost is not described as better farming.

### 17.4 Architecture

CloudFront with a private S3 origin serves the web application. Cognito (code flow with PKCE) and an API Gateway HTTP API secure the Lambda APIs. Member profiles are separate from login accounts and are linked through single-use invitation codes. Cooperative and member identity are resolved server-side, and cross-cooperative access is rejected.

Every input change increments a season version in the same DynamoDB transaction. A stream on that table triggers an idempotent full recomputation. Reopening a closed season is blocked (`409`) once a benchmark snapshot for that group and season is published. A second stream on cooperative-scoped `SignalSnapshots` (`PRICE#<coopId>#<seriesId>`) drives alert evaluation, which checks `LIVE` non-correction updates and publishes `PriceTargetCrossed` to EventBridge, followed by a dispatcher, a single-group SQS FIFO queue, and a paced SES sender. Only a new, fresh live observation crossing the target from below raises an alert; backfills and corrections never do. A repeatedly failing message can delay the queue for about 12–15 minutes. Ambiguous sends are marked `UNKNOWN` and are not resent automatically, so exactly-once delivery is not claimed. SQS stream-failure records hold metadata only, so recovery recomputes from the source tables or replays from stored price history. Observability uses structured logs, five alarms, SNS and two dead-letter queues. Infrastructure is defined with AWS SAM.

Prices are imported by cooperative staff with source provenance. The 60-day mean plus or minus one sample standard deviation is descriptive only. Open-Meteo weather is display-only, attributed, and used under its non-commercial terms for this academic lab.

### 17.5 Privacy, EUDR and cost

The lab uses synthetic farm data and consenting test inboxes. Real farmer data would first require a legal review under Vietnam's Personal Data Protection Law (No. 91/2025/QH15, effective 1 January 2026). Plots above 4 ha require a polygon; plots of 4 ha or less may use a point, and coordinates require at least six decimal digits under Article 2(28) of Regulation (EU) 2023/1115. `geolocationValid` is not EUDR compliance. Application dates are 30 December 2026 for large and medium operators and 30 June 2027 for qualifying micro and small operators and natural persons.

No monthly or per-farm cost is claimed before the AWS Pricing Calculator estimate is produced for 100 and 300 farms. SES sandbox limits (200 messages per 24 hours, one per second, verified recipients or the mailbox simulator) restrict the lab; sending to real farmers requires production access.

### 17.6 Validation and deliverables

Acceptance covers the worked break-even example, completeness and stale-estimate rules, benchmark thresholds, price-crossing behaviour, tenant isolation, invitation misuse, geometry and six-decimal boundaries, failure recovery, latency (`p95 <= 1s` with no 5xx over 100 requests per measured API: public signals, season insights, and event creation), clean redeployment and clean-up. Sixty synthetic farms verify technical behaviour only; they are not evidence of adoption, savings or return on investment. Cooperative-assisted entry, the cooperative model and the value of benchmarking remain hypotheses for field validation. Deliverables are the repository, a bilingual Hugo workshop, a student-drawn AWS diagram, the calculator export, test and clean-up evidence, slides and a 5–6 minute demo.

---

## Phụ lục: Thay đổi chính so với v3.1

| Vấn đề | v3.2 |
| --- | --- |
| Benchmark giữa vụ mâu thuẫn với điều kiện đủ dữ liệu | Chỉ so vụ đã đóng |
| Chưa định nghĩa dữ liệu đầy đủ | Trạng thái theo từng nhóm và điều kiện đóng vụ |
| Mẫu số và chi phí còn lại dễ sai | Dùng sản lượng cả vụ; ước tính tự hết hiệu lực |
| Thiếu hồ sơ vụ | Thêm `CropSeasons`, một stream theo phiên bản |
| Công gia đình làm lệch so sánh | Quy đổi theo đơn giá chung của HTX |
| Giá thay đổi kích hoạt tính lại hòa vốn | Giá chỉ đi vào cảnh báo; chênh lệch tính lúc đọc |
| Cảnh báo có thể lặp | Chỉ gửi khi vượt từ dưới lên |
| Ẩn danh | Công bố khoảng, bản cố định, nêu rủi ro còn lại |
| Liên kết tài khoản | Mã mời một lần và bảng liên kết duy nhất |
| Hồ sơ thiếu | Khôi phục dữ liệu, API, Well-Architected, nghiệm thu, demo, repo |
