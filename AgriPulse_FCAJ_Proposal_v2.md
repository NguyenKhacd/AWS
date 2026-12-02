# AgriPulse — Bản tin thời tiết nông vụ trên AWS

**Đề xuất khởi động FCAJ · 25/11/2026**  
**English title** · AgriPulse — Serverless Weather Briefings for Robusta Growers  
**Phạm vi đề xuất** · 4 thành viên, 4 tuần triển khai kỹ thuật, tối đa 20 người dùng thử nghiệm, 2 cụm thời tiết tại vùng trồng Robusta ở Đắk Lắk.

## 1. Kết luận rà soát

**AgriPulse phù hợp cho nhóm 4 người xây dựng sản phẩm chung trong 4 tuần nếu chốt một luồng end-to-end. Để xét mộc, mỗi người cần Workshop cá nhân đạt chuẩn theo quy định công khai của FCAJ.** Bản gốc tự ghi quy mô 1–2 người. Đây là giả định của tác giả. Hướng dẫn FCAJ công khai yêu cầu Workshop tự triển khai như sản phẩm cá nhân và nêu rõ điều kiện Workshop cá nhân khi xét mộc. Nhóm có thể dùng AgriPulse để tích hợp và học chung. Trong ngày đầu, đối chiếu với mentor cách ghi nhận phần dùng chung. Nếu cần xét mộc, mỗi người triển khai và nộp một lab độc lập theo mục 8, trừ khi ban tổ chức xác nhận một hình thức khác cho đợt thực tập. [Quy định Workshop FCAJ](https://hcm-rules.awsfcaj.com/3-project/) · [Tiêu chí chấm](https://hcm-rules.awsfcaj.com/5-scoring/)

| Tiêu chí | Bản ban đầu | Bản sửa và điều kiện nộp |
| --- | --- | --- |
| Use case và ≥3 dịch vụ AWS | Đúng hướng serverless/event-driven. Phạm vi trải từ giá, thời tiết, email đến thoại, ảnh và Q&A. | Giữ cổng thời tiết, hồ sơ, bản tin Gmail và phản hồi. Đưa các nhánh còn lại vào backlog. |
| Kiến trúc AWS | Có luồng văn bản. CloudFront cache API, nguồn thời tiết, DLQ và mô hình dữ liệu còn thiếu nhất quán. | Chốt luồng và bảng dữ liệu ở mục 3. Sinh viên tự vẽ theo hạ tầng cuối cùng bằng AWS Architecture Icons và lưu tệp nguồn. |
| Triển khai tái lập | Có roadmap. Thiếu IaC và đường chạy ổn định khi nguồn ngoài gián đoạn. | Một stack AWS SAM, hai chế độ dữ liệu, seed và smoke test. Một người khác làm lại trên stack sạch bằng lab guide. |
| Demo thực tế | Có kịch bản. Đổi ngày trên Forecast API chưa đủ để tái hiện kịch bản lịch sử. | Demo bằng fixture có nhãn, xử lý trên AWS thật và gửi tới Gmail đã xác minh. Kiểm tra Open-Meteo live trong cảnh riêng, chiếu video đã quay nếu hội trường gặp sự cố. |
| Log, metric, alert | Có định hướng CloudWatch. Thiếu cách tạo lỗi đi qua đường vận hành thật. | Hai custom metric, bốn alarm, SNS email, các kịch bản lỗi và tiêu chí đo được ở mục 6. |
| Dự toán và clean-up | Giá Free Tier, CloudWatch, loại API và nguồn giá có điểm cần kiểm chứng. | Tệp Calculator xuất cho 11 hạng mục, tổng hiển thị 1,75 USD/tháng ở tải mẫu. Bổ sung chi phí ngoài tệp và checklist xóa tài nguyên ở mục 7 và 9. |
| Hồ sơ FCAJ | Có ý tưởng song ngữ, worklog và blog. 4 tuần kỹ thuật chưa bao phủ worklog 12 tuần hoặc hồ sơ từng người. | Mỗi cá nhân dùng template vi/en, ghi việc thực tế Week 1–12, kèm evidence, blog, event và tự đánh giá theo quy định. |

Khung Best Practices đính kèm cung cấp tiêu chí rà soát. Ví dụ private subnet và VPC endpoint áp dụng khi workload cần mạng VPC. AgriPulse dùng dịch vụ quản lý, Lambda gọi nguồn thời tiết qua HTTPS, bucket S3 private và IAM theo quyền tối thiểu. Bản này là proposal để triển khai. Kết quả đo, sơ đồ tự vẽ và video demo sẽ được tạo từ hệ thống chạy thật.

Hai điểm kỹ thuật cần sửa ngay trong bản gốc. HTTP API có JWT authorizer, còn Usage Plan và API key là tính năng của REST API. Hạn mức theo người dùng cho Q&A cần được thiết kế riêng nếu nhóm triển khai nhánh đó. Với CloudFront, cache API chỉ hoạt động nếu API được cấu hình là origin và có cache behavior phù hợp. MVP ở đây dùng CloudFront cache file tĩnh và gọi HTTP API trực tiếp. [So sánh HTTP API với REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)

## 2. Bài toán, phạm vi và tiêu chí thành công

Nông hộ trồng Robusta cần biết thời tiết sắp tới ảnh hưởng thế nào đến lịch kiểm tra vườn. Người dùng chọn một cụm dự báo và nhóm tuổi cây khi tạo hồ sơ. AgriPulse gửi bản tin 06:30 giờ Việt Nam, giải thích mục cần chú ý, nguồn dữ liệu, thời điểm cập nhật và điều kiện kích hoạt. Cổng công cộng hiển thị dự báo 3 ngày của hai cụm, ví dụ khu vực Krông Pắk và Cư M’gar. Mỗi cụm dùng một tọa độ đại diện cấu hình sẵn. Người thử nghiệm xem lịch sử và đánh giá sau khi đăng nhập.

- **Bắt buộc trong MVP** · Cổng dự báo 3 ngày, đăng nhập, hồ sơ một vườn, bật/tắt bản tin, tối đa một bản tin mỗi hồ sơ mỗi ngày trong luồng bình thường, lịch sử và đánh giá, chế độ live và fixture, quan sát CloudWatch, IaC và clean-up.
- **Backlog** · Giá cà phê khi có nguồn và quyền sử dụng rõ ràng, nhật ký thoại, ảnh lá, Bedrock/Q&A, nhiều vườn một tài khoản và email production. Feedback đi qua đăng nhập và POST. Email chứa đường dẫn chung tới lịch sử.
- **Tiêu chí hoàn thành kỹ thuật** · Hai hồ sơ cùng cụm tạo được hai thông điệp khác nhau khi cùng gặp tình huống mưa. Kiểm thử chứng minh quyền theo chủ sở hữu, xử lý dữ liệu cũ, lặp sự kiện và một lỗi đi vào DLQ với SNS alert. Người thứ hai tái triển khai thành công bằng guide. Các mục 6–9 định nghĩa cách thu bằng chứng.

Nhóm đề xuất bản tin HTML bằng template và quy tắc Python tất định. Phương án dispatcher gửi thẳng SES ít thành phần hơn, phù hợp lab nhỏ. Hàng đợi riêng trong phương án chọn giúp cô lập lỗi, điều tiết tốc độ gửi và minh họa retry/DLQ. Phương án đầy đủ AI trong bản gốc có thể phát triển sau khi luồng chính, nguồn dữ liệu và chi phí được kiểm chứng.

## 3. Kiến trúc, dịch vụ và hợp đồng tích hợp

### Luồng triển khai

1. **Vào ứng dụng** · Trình duyệt tải React/Vite qua CloudFront. Origin là endpoint S3 REST, truy cập bằng Origin Access Control, với S3 Block Public Access. Bản MVP dùng API Gateway HTTP API qua HTTPS riêng. CloudFront cache file tĩnh có tên theo hash, với HTML/cấu hình thời gian cache ngắn. API hồ sơ và lịch sử trả `Cache-Control: no-store`. CORS chỉ cho phép origin CloudFront của stack. [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
2. **Lấy dự báo** · EventBridge Scheduler gọi Lambda `IngestWeather` theo lịch 00:00, 06:00, 12:00, 18:00 `Asia/Ho_Chi_Minh`, tắt flexible time window. Lambda gọi Open-Meteo một lượt cho mỗi cụm khi nguồn hoạt động bình thường. Cấu hình timeout, tối đa hai lần thử lại có backoff và jitter, kiểm dữ liệu rồi ghi DynamoDB. UI đọc snapshot đã lưu. Dispatcher dùng lại snapshot, giảm số request tới nhà cung cấp. [EventBridge Scheduler time zones](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) · [Open-Meteo Forecast API](https://open-meteo.com/en/docs)
3. **Đăng nhập và hồ sơ** · Cognito User Pool Lite dùng hosted UI classic và OAuth Authorization Code + PKCE. Public app client có callback HTTPS chính xác. API Gateway JWT authorizer kiểm issuer, audience/app client và scope `openid`. Lambda kiểm `token_use=access`, lấy `sub` từ claims và dùng nó để tạo khóa DynamoDB. Quản trị viên tạo tài khoản thử, seed email SES đã verify vào thuộc tính server-only của hồ sơ. Người dùng sửa cụm, nhóm tuổi và đồng ý nhận tin. [HTTP API JWT authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) · [Cognito app clients](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html)
4. **Tạo bản tin** · Scheduler gọi `DispatchAdvisories` lúc 06:30 `Asia/Ho_Chi_Minh`. Ngày bản tin live lấy từ `scheduled-time` của Scheduler chuyển sang giờ Việt Nam. Dispatcher Query GSI theo cụm, đọc lại trạng thái profile từ bảng chính trước khi tạo bản tin, lấy snapshot một lần mỗi cụm, chọn luật, ghi có điều kiện và đưa ID bản tin vào SQS FIFO. Luồng demo có thể invoke Lambda theo quyền IAM trong stack fixture. [Thuộc tính sự kiện Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule-context-attributes.html)
5. **Gửi email và phản hồi** · Lambda `SendAdvisory` đọc FIFO, tải hồ sơ và bản tin, kiểm lại consent và trạng thái, rồi gửi SES. SES Sandbox giới hạn theo tài khoản/Region. Xác minh địa chỉ From và Gmail nhận tại cùng Region. UI lưu một đánh giá mỗi bản tin qua API đã xác thực. [Điều kiện SES Sandbox](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html) · [SES mailbox simulator](https://docs.aws.amazon.com/ses/latest/dg/send-an-email-from-console.html)
6. **Vận hành** · Scheduler dùng standard ops DLQ cho lỗi chuyển giao tới target. Hai Lambda được Scheduler invoke có on-failure destination tới standard ops DLQ cho lỗi thực thi async sau retry. Mail worker dùng redrive của FIFO sang FIFO email DLQ. Hai queue lỗi có alarm riêng tới SNS. Ghi correlation ID xuyên lịch chạy, bản tin và worker. [Lambda async destinations](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-retain-records.html) · [Scheduler DLQ](https://docs.aws.amazon.com/scheduler/latest/UserGuide/configuring-schedule-dlq.html) · [Lambda với SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)

### Dịch vụ và lý do chọn

| Dịch vụ | Vai trò |
| --- | --- |
| Amazon S3 + Amazon CloudFront | Storage tĩnh chi phí thấp và phân phối HTTPS, origin riêng qua OAC. |
| Amazon API Gateway HTTP API + Amazon Cognito | API JSON và xác thực JWT cho phần cá nhân, chi phí theo lượt gọi. |
| AWS Lambda | Python 3.13 ARM64 cho ingest, public API, protected API, dispatch và send. Tách role theo quyền truy cập và theo trách nhiệm. |
| Amazon DynamoDB | Truy vấn theo khóa, ghi có điều kiện, on-demand với tải nhỏ. |
| Amazon EventBridge Scheduler | Chạy theo giờ Việt Nam, hỗ trợ retry và DLQ của target. |
| Amazon SQS | Tách tốc độ tạo bản tin khỏi gửi, giới hạn thứ tự xử lý trong lab và giữ sự kiện thất bại. |
| Amazon SES | Gửi email HTML qua API và kiểm tra trong Sandbox. Gmail là hộp thư nhận. |
| Amazon CloudWatch + Amazon SNS | Logs, Metrics, Alarms và email cho người vận hành. |
| IAM, CloudFormation qua AWS SAM, AWS Budgets | Quyền tối thiểu, dựng/xóa tài nguyên theo stack và cảnh báo chi phí. |

**Sơ đồ nộp** · Sinh viên tự vẽ trong draw.io với icon AWS chính thức. Thể hiện trust boundary trình duyệt, CloudFront toàn cầu, tài nguyên regional `ap-southeast-1`, Open-Meteo/Gmail bên ngoài AWS, hai loại DLQ, luồng log/metric và luồng OAuth. Đối chiếu từng mũi tên với cấu hình SAM của bản demo. [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)

### API và bảng DynamoDB

| API | Dữ liệu tối thiểu |
| --- | --- |
| `GET /public/weather?regionId=krong-pak` | `regionId`, `source`, `fetchedAt`, `status`, 3 ngày địa phương gồm nhiệt độ và mưa; chỉ chấp nhận mã cụm trong cấu hình. |
| `GET /me/profile`, `PUT /me/profile` | `regionId`, `ageBand` (`YOUNG` hoặc `MATURE`), `optIn`, thời điểm tương ứng do server đặt khi đổi consent. |
| `GET /me/advisories`, `POST /me/advisories/{advisoryId}/feedback` | 20 bản tin/trang và cursor. Feedback chỉ nhận `HELPFUL` hoặc `NOT_HELPFUL`, ghi đè một đánh giá có thời điểm cho bản tin của chính người dùng. |

Các route cá nhân dùng danh tính từ JWT. Thông tin chủ sở hữu và địa chỉ nhận do server quản lý. Truy vấn feedback với một ID thuộc hồ sơ khác trả 404, JWT thiếu hoặc không hợp lệ trả 401. API không lưu body nhạy cảm trong access log.

| Bảng | Khóa và dữ liệu |
| --- | --- |
| `FarmProfiles` | PK `userId` = Cognito `sub`. GSI thưa `activeRegion` làm PK, `userId` làm SK, chỉ hiện diện khi opt-in. Chứa `regionId`, `ageBand`, `optIn`, `consentUpdatedAt` và email được seed riêng tư. |
| `RegionalWeather` | PK `regionId`, một snapshot hiện hành mỗi cụm trong từng stack. Ghi có điều kiện theo thời điểm thu thập để sự kiện cũ không đè dữ liệu mới. Lưu schema version, nguồn, mốc tải, đơn vị, ngày và tổng mưa mỗi ngày. |
| `DailyAdvisories` | PK `userId`, SK `advisoryDate` theo giờ Việt Nam. Lưu `advisoryId` dạng ngày + UUID riêng của bản tin, `ruleId`, `ruleVersion`, nội dung có cấu trúc, trạng thái gửi, `sesMessageId` nếu SES chấp nhận, feedback và `expiresAt` 30 ngày. API tách ngày để lập khóa cùng `sub`, rồi chỉ update khi `advisoryId` khớp đầy đủ và bản ghi còn hạn. Ứng dụng lọc bản ghi quá hạn khi đọc. |

Mã cụm là mã kỹ thuật. Bản tin và dữ liệu thời tiết giữ provenance. Email, token, địa chỉ chính xác và nội dung hồ sơ không xuất hiện trong log, message SQS hoặc minh chứng công khai. SQS chỉ mang khóa tra bản tin, mốc hết hạn và correlation ID. Quy tắc được version-control cùng code và fixtures.

### Gửi lại và giới hạn Sandbox

- Dispatcher ghi `PENDING` có điều kiện theo `userId + advisoryDate` trước khi enqueue. Nếu enqueue thất bại, lần chạy lại tiếp tục enqueue bản ghi còn `PENDING`. Deduplication ID của FIFO lấy từ hash khóa bản tin. Worker vẫn kiểm trạng thái DynamoDB để xử lý lặp ngoài cửa sổ dedup của FIFO.
- Một nhóm FIFO cố định, batch size 1. Worker cưỡng chế cách ít nhất 1,1 giây trước mỗi lần gọi SES, dùng queue visibility 60 giây cho function timeout 10 giây, và `maxReceiveCount=5`. Sandbox mặc định tối đa 1 email/giây, 200 email/24 giờ mỗi tài khoản/Region. Chạy một sender của dự án tại một thời điểm trong bài lab. Nếu các workload khác dùng chung quota, ghi nhận throttling và retry có giới hạn. [FIFO concurrency](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/fifo-queue-lambda-behavior.html) · [Cấu hình Lambda–SQS](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)
- Ngay trước khi claim và gửi, worker đọc nhất quán mạnh từ bảng hồ sơ chính để kiểm consent và chỉ gửi bản tin live chưa quá 12:30 địa phương. Worker chuyển có điều kiện `PENDING → SENDING` rồi gọi SES. Khi SES xác nhận chấp nhận, ghi `ACCEPTED` kèm MessageId. Với phản hồi xác định chưa chấp nhận và có thể thử lại, ví dụ throttling, worker chuyển có điều kiện `SENDING → PENDING` trước khi báo lỗi cho SQS. Lỗi vĩnh viễn được ghi `FAILED` và kết thúc xử lý message. Thiếu consent hoặc quá hạn thành `SKIPPED`. Nếu timeout hoặc worker chết sau khi claim, lần xử lý lại sau visibility timeout đánh dấu `UNKNOWN` và phát metric, giữ bản tin trong lịch sử để điều tra. Tắt retry ngầm của SDK ở thao tác gửi. Cách này ưu tiên tránh gửi trùng và chấp nhận một số email cần đối soát thủ công. Kiểm tra Gmail riêng để xác minh đã nhận.

## 4. Quy tắc, nguồn và dữ liệu demo

- **Một quy tắc MVP có hai nhánh tuổi cây** · Tính tổng mưa của 3 ngày địa phương kể từ ngày bản tin. Từ 35 mm trở lên, hồ sơ `YOUNG` nhận nhắc kiểm tra khu vực quanh gốc có đọng nước hoặc xói mòn sau mưa. Hồ sơ `MATURE` nhận nhắc kiểm tra rãnh thoát nước/lối đi khi có thể tiếp cận an toàn. Dưới 35 mm, gửi tóm tắt thời tiết thông thường. `ruleId=RAIN_INSPECTION`, `ruleVersion=1`, `thresholdSource=PROTOTYPE_ASSUMPTION`. Câu chữ trước demo được mentor hoặc người có chuyên môn xem lại nếu có điều kiện. Chỉ gắn nguồn WASI cho phát biểu đã đối chiếu ở mức tài liệu, trang và nội dung.
- **Dữ liệu mới / cũ / thiếu** · Ingest 4 ngày địa phương với Open-Meteo `timezone=Asia/Ho_Chi_Minh`, để snapshot của hôm trước còn đủ dữ liệu khi qua nửa đêm. Portal và rule dùng đúng 3 ngày bắt đầu từ ngày đang đánh giá. `FRESH` nếu snapshot hợp lệ dưới 8 giờ và đủ 3 ngày tương ứng. Snapshot 8–24 giờ được hiển thị `STALE`, kèm thời điểm cập nhật. Thiếu dữ liệu, sai ngày hoặc quá 24 giờ thì `UNAVAILABLE`. Với `STALE` hoặc `UNAVAILABLE`, dispatcher bỏ qua bản tin cá nhân hóa và ghi nguyên nhân. Khi gọi API nguồn thất bại, giữ snapshot cuối cùng đã xác thực và phát metric. Hiển thị nguồn, đơn vị mm và attribution Open-Meteo trên web/email với dữ liệu live. [Open-Meteo chính sách dữ liệu](https://open-meteo.com/en/terms) · [Forecast API và tham số](https://open-meteo.com/en/docs)
- **Chế độ `fixture`** · Stack riêng và địa chỉ Gmail thử nghiệm. Fixture có mốc ngày mô phỏng, hai hồ sơ, dự báo mưa tổng 35 mm, một giá trị dưới ngưỡng và ca thiếu dữ liệu. Clock đánh giá rule/snapshot lấy theo `asOf` cố định. Thời hạn message demo là 30 phút từ lúc invoke thật. TTL bản tin là 30 ngày từ thời điểm tạo thật để lịch sử vẫn mở được trong buổi demo. Chuẩn bị ngày bản tin khác cho buổi quay hoặc dùng stack fixture mới, vì chạy lại cùng hồ sơ và ngày sẽ dùng bản ghi cũ. Gắn nhãn **DỮ LIỆU MÔ PHỎNG / SIMULATED DATA** ở web, email, video và báo cáo. Fixture dùng cùng schema và luồng AWS với chế độ live. Live stack không chấp nhận override ngày.
- **Bằng chứng nông học** · Hai nghiên cứu về tưới Robusta trong bản gốc hỗ trợ bối cảnh. Mức 400–500 L/cây, chuỗi 45 ngày và tuyên bố tiết kiệm 20–30% chưa có căn cứ đủ cụ thể cho luật MVP. Giữ bản tin ở mức nhắc kiểm tra hiện trường. [Byrareddy và cộng sự](https://doi.org/10.1016/j.agwat.2020.106350) · [Amarasinghe và cộng sự](https://doi.org/10.1016/j.agsy.2015.02.008)

## 5. AWS Well-Architected

| Trụ cột | Quyết định và bằng chứng cần có |
| --- | --- |
| Operational Excellence | IaC, log JSON, 4 alarm và runbook triage. Quay alarm chuyển ALARM, SNS tới hộp thư và xác định đúng queue. |
| Security | Cognito JWT, kiểm chủ sở hữu, S3 OAC, mã hóa mặc định AWS và IAM role riêng theo bảng/index/queue/identity cần thiết. Dùng thông tin xác thực AWS ngắn hạn và giữ các thông tin riêng ngoài Git. Chứng minh thiếu token 401, truy cập chéo bị chặn và origin S3 trả 403. |
| Reliability | Timeout, retry giới hạn, snapshot cuối hợp lệ, conditional write và DLQ. Chứng minh nhân đôi sự kiện, dữ liệu thiếu và lỗi gửi. |
| Performance Efficiency | Đọc snapshot theo khóa, Query GSI, file tĩnh cache tại edge, đo p50/p95. So số lượt gọi nguồn với số cụm, trong ca không retry. |
| Cost Optimization | Lambda on-demand, DynamoDB on-demand, log retention 7 ngày, metrics ít chiều, không NAT Gateway, lịch lab có thể tắt bằng tham số. Đối chiếu Calculator và số liệu billing khi có. |
| Sustainability | Tái dùng snapshot, giữ dữ liệu cần thiết, dọn môi trường sau lab. Bằng chứng là số lượt gọi được gom nhóm, kích thước dữ liệu và retention đã cấu hình. |

[AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

## 6. Kiểm thử, giám sát và demo

| Ca nghiệm thu | Kết quả kỳ vọng và cách thu bằng chứng |
| --- | --- |
| Quy tắc | Tối thiểu 12 ca unit, gồm 34,9/35/35,1 mm, hai nhóm tuổi, 3 ngày không liên tục, nguồn thiếu/cũ, mốc ngày cắt theo giờ Việt Nam và fixture/live. Lưu kết quả pytest. |
| Phân quyền | Public weather 200, vùng lạ 400, thiếu/invalid JWT 401, hai tài khoản kiểm tra cross-user 404. Kiểm S3 URL trực tiếp 403 và CloudFront phục vụ web 200. |
| Dữ liệu live và lỗi nguồn | Hiển thị nguồn và `fetchedAt` cho hai cụm. Ghi số lần gọi nguồn trong một lượt ingest mặc định. Dùng adapter mô phỏng timeout trên stack fixture, xác minh snapshot cuối còn đúng, nhãn `STALE` khi quá ngưỡng và cảnh báo từ CloudWatch. |
| Cá nhân hóa và email | Hai tài khoản test nhận hai nội dung khác nhau, email có nhãn mô phỏng. Lưu thời điểm enqueue, SES acceptance, Gmail receipt và log correlation ID. Tắt consent rồi chạy với bản tin mới, xác minh không gửi. |
| Lặp sự kiện và lỗi gửi | Invoke dispatcher hai lần cùng ngày, kiểm khóa, queue và số lần chấp nhận gửi theo tài khoản. Tạo ca worker lỗi lặp trước khi gọi SES bằng fixture nội bộ, message tới FIFO DLQ sau redrive. Dùng một ca lỗi thực thi async riêng để xác minh đường ops DLQ. Giả lập SES throttling để xác minh `PENDING` trước khi thử lại, và SES timeout để xác minh `UNKNOWN` sau lần nhận lại. |
| Feedback và hiệu năng | Đăng nhập, POST đánh giá và tải lại lịch sử. Chạy 100 lệnh gọi API thời tiết với tải nhẹ, ghi p50/p95, tỷ lệ 5xx và việc cache file web. Mục tiêu p95 ≤ 1 giây từ máy thử, 0 lỗi 5xx trong bài đo danh định. Với 5 lần gửi được kiểm soát, mục tiêu từ enqueue đến SES acceptance ≤ 2 phút mỗi lần. Ghi điều kiện, số mẫu và kết quả thật. |
| Khả năng tái lập | Người thứ hai dùng tài liệu dựng stack mới, chạy smoke test và đi hết clean-up. Ghi thời gian, phiên bản và các bước đã sửa. |

CloudWatch dùng hai custom metric `WeatherIngestionFailure` và `EmailSendFailure`, trong đó metric gửi ghi các lỗi vĩnh viễn và trạng thái không chắc chắn. CloudWatch Alarms theo dõi hai metric này và số message khả dụng của mỗi DLQ, bốn alarm chuẩn độ phân giải tiêu chuẩn. Dùng `Sum >= 1` trong 5 phút cho lỗi ứng dụng, và `Maximum >= 1` trong 5 phút cho DLQ, đặt missing data là not breaching. Các alarm action dùng SNS email đã xác nhận. Dùng metric có sẵn của API/Lambda để xem 5xx, Duration và Errors. Record JSON có `correlationId`, `phase`, `sourceMode`, `regionId`, `ruleId`, `outcome`, `latencyMs` nếu có. Runbook tra nguyên nhân và kiểm trạng thái trước khi redrive.

**Demo 4–5 phút** · Mở cổng live, chuyển sang fixture có nhãn. Admin chạy ingest/dispatch, mở hai email Gmail thật, đối chiếu nội dung theo nhóm tuổi rồi đăng nhập gửi feedback. Cuối video mở log, message lỗi và lịch sử alarm/SNS đã thu trong lượt kiểm thử trước, vì retry/DLQ có thể kéo dài hơn thời lượng video. Tệp quay che email/ARN/account ID nếu cần công bố. Kết quả đo và ảnh minh chứng được điền sau khi chạy.

## 7. Dự toán AWS và tối ưu chi phí

**AWS Pricing Calculator hiển thị 1,75 USD/tháng, 0 USD trả trước và 21,00 USD/12 tháng cho kịch bản mẫu.** Tệp xuất chính thức [AgriPulse_AWS_Pricing_Calculator.csv](AgriPulse_AWS_Pricing_Calculator.csv) gồm 11 hạng mục cho Singapore và lưu lượng CloudFront APAC. Các dòng bên dưới giữ mức làm tròn theo công cụ. Tải 31 ngày gồm 124 lần ingest, 31 lần dispatch, tối đa 620 bản tin định kỳ và 30 email test. Các con số là dự toán theo cấu hình, trước thuế và trước credits tài khoản áp thêm. Một số mục có bậc theo dịch vụ được Calculator áp sẵn.

| Hạng mục | Đầu vào tháng | USD/tháng |
| --- | --- | ---: |
| CloudWatch | 0,25 GB log ingest, 0,5 GB Logs Insights scan, 2 metric, 4 alarm, xem biểu đồ qua console | 1,18 |
| CloudFront | 2 GB ra internet và 20.000 HTTPS tại APAC; nhập tải trước khi trừ hạn mức CloudFront | 0,26 |
| SQS | 300.000 request FIFO và 5.000 standard, gồm khoảng đệm cho long polling lúc rảnh | 0,15 |
| SES | 650 email đi, không đính kèm, à la carte | 0,07 |
| DynamoDB | 30.000 read unit, 10.000 write unit, trung bình 1 KB/item, 0,1 GB Standard | 0,04 |
| Lambda | 12.000 lượt × 400 ms bình quân × 256 MiB ARM64, không trừ Lambda Free Tier | 0,02 |
| API Gateway | 10.000 request HTTP API, một đơn vị tính phí mỗi request cỡ này | 0,01 |
| S3 | 0,1 GB Standard, 500 PUT/COPY/POST/LIST, 5.000 GET | 0,01 |
| Cognito | 20 direct sign-in MAU, Lite, không bật phụ phí Advanced Security Features | 0,01 |
| Scheduler | 155 invocation | 0,00 |
| SNS | 100 publish, 100 thông báo email | 0,00 |
| **Tổng trên Calculator** | **Một stack hoạt động liên tục trong 31 ngày** | **1,75** |

- **Ngoài tệp CSV** · Dự phòng 0,05 USD cho internet egress của API quy mô nhỏ và log lưu trữ. AWS Budgets dùng một budget cảnh báo thông thường. IAM và CloudFormation cho tài nguyên AWS không thêm dòng phí riêng trong bảng. Giá thực tế thay đổi theo tài khoản, quota dùng chung, tải và thuế. Hai stack chạy cả tháng tương đương khoảng 3,60 USD trước thuế với cùng giả định; đề xuất ngưỡng lab 5 USD/tháng trên tài khoản thử, xem cảnh báo ở 50% và 100%. [API Gateway pricing](https://aws.amazon.com/api-gateway/pricing/) · [AWS Budgets pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/) · [AWS Pricing Calculator](https://calculator.aws/)
- **Kiểm soát vận hành** · Tắt lịch và mapping SQS ở stack fixture ngoài buổi test, giới hạn opt-in, đặt throttling API ở stage/route, cấu hình TTL DynamoDB và log retention 7 ngày, cache static assets và không trải dịch vụ sang nhiều Region. Cảnh báo Budgets có độ trễ. Kiểm quyền Billing và Free Tier của tài khoản trước khi chạy, dùng bảng này trong cả báo cáo lẫn slide. [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) · [AWS Free Tier](https://aws.amazon.com/free/) · [CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/)

## 8. Phân công 4 người và lịch triển khai

| Thành viên | Phụ trách tích hợp | Đầu ra và bên kiểm tra chéo |
| --- | --- | --- |
| 1 · Dữ liệu thời tiết | Open-Meteo, adapter, fixtures, DynamoDB snapshot, API thời tiết. | Schema và test malformed/stale, số lượt gọi mỗi kỳ. TV2 dùng fixture và sign off hợp đồng. |
| 2 · Luật và gửi bản tin | Rule engine, dispatcher, SQS, SES, idempotency, bản tin HTML. | Test biên, retry/DLQ, Gmail trong sandbox. TV4 kiểm lỗi gửi và alarm. |
| 3 · Web và danh tính | React, Cognito JWT, hồ sơ, lịch sử, feedback. | Cổng chạy trên CloudFront, test 401/404 và hai người dùng. TV1 kiểm hiển thị provenance và freshness. |
| 4 · Hạ tầng và vận hành | SAM/IAM, environment parameters, CloudWatch/SNS, cost và clean-up. | Stack chạy sạch, evidence giám sát, lab guide. TV3 tự dựng môi trường mới để kiểm tra guide. |

| Mốc | Việc cần hoàn thành | Bằng chứng đầu ra |
| --- | --- | --- |
| Ngày 1–2 | Xác nhận hình thức nộp với mentor, phân người, chốt schema, chọn Region, xin quyền tài khoản, kiểm SES và xác thực hộp thư. Chốt stack fixture và lịch tắt ngoài giờ. | Quyết định hình thức nộp, payload mẫu, danh sách role, hai Gmail test hoặc SES simulator cho smoke test đầu. |
| Tuần 1 | Viết SAM skeleton, deploy tối thiểu, dựng seed + fixture, kiểm luồng tối giản Lambda → SES, TV1–TV3 tích hợp một snapshot. Nếu xét mộc, mỗi người bắt đầu lab riêng và chứng minh có thể deploy độc lập từ tuần này. | URL CloudFront, forecast endpoint và smoke email trong AWS. Bản nháp sơ đồ do sinh viên tự vẽ. |
| Tuần 2 | Hoàn thành đường chạy chính, UI đăng nhập, hai thông điệp gửi qua queue, lịch sử, feedback. | Hai Gmail thực với cùng forecast, test trùng và xác nhận opt-out. |
| Tuần 3 | Hoàn thiện lỗi dữ liệu, retry/DLQ, CloudWatch/SNS, đo p95 và hoàn thiện báo cáo vi/en. Nếu xét mộc, mỗi người đo và tái triển khai lab cá nhân. | Bộ test kết quả thật, ảnh alarm/dữ liệu, bản nháp Lab Guide và tệp Calculator. |
| Tuần 4 | Tái triển khai bằng guide, clean-up thử, chốt sơ đồ theo stack, quay video, làm slide chi phí và tự đánh giá. | Demo/video, log test, hướng dẫn dọn dẹp đã kiểm lại và link workshop theo template. |

### Phương án nộp cá nhân

Nếu áp dụng quy định Workshop cá nhân, các lab dưới đây có thể dùng cùng bối cảnh nông nghiệp. Mỗi người tự thiết kế, tự triển khai một luồng độc lập trên stack riêng hoặc môi trường riêng được cấp, có ít nhất ba dịch vụ và có demo, kiểm thử, chi phí, clean-up, tài liệu vi/en của mình. Nếu cả bốn người đều cần mộc và thời gian hạn chế, ưu tiên các lab cá nhân từ tuần 1. Sản phẩm chung tích hợp các phần sẵn sàng sau khi mỗi người có đường chạy độc lập. Khi lập dự toán nộp riêng, mỗi người đưa tải và dịch vụ đúng với lab của mình vào Calculator.

| Người | Lab cá nhân và sản phẩm chạy được |
| --- | --- |
| 1 | **Weather snapshot pipeline** · EventBridge Scheduler → Lambda → DynamoDB → API Gateway. Demo forecast 3 ngày, dữ liệu cũ và fallback. |
| 2 | **Reliable digest delivery** · EventBridge Scheduler → Lambda → DynamoDB/SQS → Lambda → SES. Demo xử lý lặp, gửi thật và chuyển DLQ. |
| 3 | **Private farm profiles** · CloudFront/S3 → Cognito → HTTP API → Lambda/DynamoDB. Demo tạo hồ sơ, cập nhật opt-in và chặn truy cập chéo. |
| 4 | **Serverless incident monitoring** · EventBridge Scheduler → Lambda thử nghiệm → CloudWatch → SNS; thêm SQS để nhận sự kiện lỗi. Demo cảnh báo có kiểm soát và điều tra theo log. |

Mỗi người theo dõi tối thiểu 3 tháng thực tập, 10 buổi văn phòng hợp lệ, 3 sự kiện kèm ảnh check-in, 3 blog cá nhân và worklog có references theo template từ Week 1–12. Quy định công khai nêu nộp Workshop trước ngày cần mộc 15 ngày. Kế hoạch 4 tuần ở trên dành cho sản phẩm kỹ thuật. Khi dùng lab cá nhân để xét mộc, mỗi người tự hoàn thiện toàn bộ hồ sơ. [Quy định Workshop FCAJ](https://hcm-rules.awsfcaj.com/3-project/) · [FCAJ Workshop Template](https://github.com/thienluhoan/fcj-workshop-template)

## 9. Lab guide dự kiến và bàn giao

1. **Điều kiện tiên quyết** · Tài khoản AWS được phép dùng SES, Cognito, SNS và CloudFormation. Quyền deploy qua IAM role/SSO, cấp thêm quyền Billing cho người phụ trách. AWS CLI v2, SAM CLI, Python 3.13, Node.js LTS theo phiên bản ghim trong repo, Git và Hugo theo template. Xác minh From/To trong SES và subscribe SNS, dùng IAM credentials ngắn hạn.
2. **Bố trí repo** · Dùng `infra/template.yaml` cho SAM, `backend/` cho 5 Lambda và module rules, `web/` cho React, `fixtures/` cho hai cụm và ca lỗi, `scripts/` cho seed, deploy web, smoke và clean-up. Đặt Hugo vi/en trong `workshop/`. Giữ secrets và file danh sách email thử ngoài Git.
3. **Dựng stack** · Từ `infra/`, chạy `aws sts get-caller-identity`, `sam validate --lint`, `sam build`, `sam deploy --guided --region ap-southeast-1`. Dùng tên stack có hậu tố `-fixture` hoặc `-live`. Tham số tối thiểu gồm `DataMode`, `SchedulesEnabled`, `SenderEnabled`, `SesFromIdentity`, `AlertsEmail`. Ban đầu tắt lịch/sender. Dùng outputs để publish web, cấu hình callback/origin chính xác, tạo user và seed qua quyền quản trị. Guide khi nộp phải kèm câu lệnh thật cho từng thao tác và output kiểm tra.
4. **Smoke và vận hành** · Fixture trước, kiểm tra web/API/queue, xác minh consent và AWS Budgets, rồi bật worker để gửi đến hộp thử. Chạy test live Open-Meteo để xác minh schema và độ mới. Môi trường live chỉ bật lịch sau khi kiểm thử xong. Chụp evidence, cất riêng kết quả thật và số đo, rồi tắt lịch fixture.
5. **Clean-up** · Chọn đúng account/Region/stack. Tắt schedules và event source mapping SQS, xác minh worker không còn gửi. Thu bằng chứng trước khi xóa. Empty riêng bucket web và bucket artifact do lab sở hữu, kể cả versions/delete markers nếu có versioning. Dùng `sam delete --stack-name <name> --region ap-southeast-1`. Chờ CloudFront disable/xóa và CloudFormation kết thúc. Kiểm CloudFormation events nếu xóa lỗi; xử lý bucket non-empty hoặc phụ thuộc còn lại rồi thử lại.
6. **Xác minh sau dọn** · Kiểm danh mục stack outputs và các tài nguyên đã tạo, gồm S3, CloudFront/OAC, API, Cognito/domain, log groups, alarms, SNS, schedules, Lambda, DynamoDB và queues. Xóa SES identities, budget và deployment bucket riêng nếu lab đã tạo ngoài stack và các tài nguyên đó không dùng chung. Xác minh ở trang Billing khi số liệu được cập nhật. Giữ kết quả test và tài liệu, loại PII khỏi nội dung công khai.

**Hồ sơ nộp** · Website Hugo vi/en với thông tin sinh viên, worklog, proposal, blog, events, Workshop, self-evaluation, sharing/feedback. Workshop có prerequisites, data flow, sơ đồ tự vẽ, IaC, lệnh CLI, test/ảnh log/metric/alert, video hoặc link demo, Calculator CSV và checklist clean-up. Slide giữ phần kiến trúc và chi phí. [Template và cấu trúc FCAJ](https://hcm-rules.awsfcaj.com/3-project/) · [Tải/xuất AWS Pricing Calculator](https://docs.aws.amazon.com/pricing-calculator/latest/userguide/export-estimate.html)

### Rủi ro cần theo dõi

| Rủi ro | Xử lý và người phụ trách |
| --- | --- |
| Hình thức nộp 4 người chưa được xác nhận | TV4 ghi quyết định của mentor. Bốn lab cá nhân là đường thực hiện cho hồ sơ xét mộc theo quy định công khai. |
| SES Sandbox hoặc chưa verify địa chỉ | TV2 thử mailbox simulator để xác minh API, lên lịch verify Gmail ở tuần đầu, kiểm spam và quay cảnh Gmail nhận thật khi đã verify. |
| Nguồn chậm hoặc đổi schema | TV1 validate, retry có giới hạn, dự phòng snapshot cuối và fixture; bật alarm. |
| Thông điệp được hiểu là chỉ dẫn nông học | TV2 gắn nhãn ngưỡng thử nghiệm và giới hạn nội dung ở nhắc kiểm tra. Dùng tài liệu có trang/phiên bản trước khi mở rộng. |
| Đội bận triển khai các nhánh phụ | TV4 ưu tiên luồng Gmail và báo cáo đến hết tuần 2, chỉ mở backlog sau khi đạt nghiệm thu. |
| Tài nguyên còn sau demo | TV4 giữ inventory và chạy clean-up thử trước ngày quay. TV3 lặp lại và kiểm Billing sau khi số liệu lên. |

## 10. English proposal

### Problem, scope and submission format

AgriPulse is a four-week serverless workshop prototype for a four-person team. It helps Robusta growers in two representative weather areas in Đắk Lắk plan field inspections. The public portal shows a three-day forecast. Invited testers sign in, configure one farm, opt in to a 06:30 Vietnam-time briefing, review its history and submit feedback. Up to 20 test users and one sender path are assumed. Market prices, transcription, image analysis, generative Q&A and production email remain future work.

FCAJ publishes an individual-workshop requirement for internship certification. Use AgriPulse as the team's integration project. Each candidate who seeks certification can own an independently deployable workshop with at least three AWS services, an original diagram, reproducible steps, a running demo, evidence, costs and clean-up. The four suggested labs cover weather ingestion, reliable digest delivery, private farm profiles and incident monitoring. Confirm any cohort-specific submission arrangement with the mentor. Follow the bilingual Hugo template, keep Weeks 1–12 and daily worklogs, and track the published individual attendance, events and blog requirements. [FCAJ workshop rules](https://hcm-rules.awsfcaj.com/3-project/) · [FCAJ scoring](https://hcm-rules.awsfcaj.com/5-scoring/)

### Architecture and data

CloudFront uses OAC to serve a private S3 origin. The React client calls an API Gateway HTTP API. Cognito OAuth code flow with PKCE issues access tokens for protected routes. Lambda uses the authenticated subject for profile, history and feedback keys. Public routes return the area snapshot only. Regional services run in `ap-southeast-1`. EventBridge Scheduler ingests Open-Meteo forecasts four times daily and runs the daily briefing at 06:30 in `Asia/Ho_Chi_Minh`. Weather is fetched once per area per scheduled attempt and reused. DynamoDB stores profiles, snapshots and advisories. A sparse GSI selects opted-in profiles by region. Feedback is authenticated and stored with the advisory.

The dispatcher evaluates a versioned Python rule and conditionally creates one advisory per user and scheduled local date. An SQS FIFO queue serializes sends to respect the SES sandbox rate. The worker rechecks consent and expiry, tracks SES acceptance and records ambiguous outcomes for investigation. A FIFO DLQ handles mail-worker redrive. A standard operations DLQ captures scheduler target-delivery and Lambda asynchronous execution failures under their respective retry policies. CloudWatch logs, two custom metrics, four alarms and SNS email provide operational evidence. The workshop authors draw the final architecture using AWS Architecture Icons.

### Test design, safety and evidence

At a prototype threshold of 35 mm across three local calendar days, the deterministic rule suggests a different inspection topic for young and mature farms. Below the threshold, send the routine briefing. Fetch four local days for continuity across midnight and display three. Show provenance and freshness. Use the last valid snapshot for display and skip personalized briefs when data is stale or unavailable. A separate fixture stack uses a fixed scenario clock and prominently labels synthetic data. The demonstration uses real AWS processing and verified Gmail test inboxes. A short live-provider check establishes that Open-Meteo integration works.

Collect at least 12 rule and weather cases plus integration evidence for JWT authorization, ownership, private S3 access, opt-out, duplication, upstream failure, DLQs, SNS alert delivery and feedback. Record p50/p95 across 100 forecast requests, provider calls per run, and queue-to-SES-acceptance time for 5 controlled sends. Targets are p95 at most one second for forecast API requests, zero 5xx responses in the nominal test, and at most two minutes from enqueue to SES acceptance in the controlled runs. Confirm actual Gmail receipt separately. A second person rebuilds the workshop and runs clean-up.

### Plan, cost and deliverables

Member 1 owns data and fixtures. Member 2 owns rule evaluation and mail delivery. Member 3 owns the portal, Cognito and feedback. Member 4 owns IaC, alarms, cost and clean-up. Week 1 proves the SES smoke send and forecast route. Certification candidates start their independent labs in week 1 and prioritize them if time is tight. Week 2 delivers the complete personalized path. Week 3 validates failure handling and rehearses individual deployments where needed. Week 4 proves reproducibility and records the bilingual workshop and demo. The main risks are individual submission eligibility, SES sandbox verification, weather schema availability and residual AWS resources. Section 9 gives the corresponding operational steps.

The official AWS Pricing Calculator export contains 11 items and reports **USD 1.75 per month** at the sample load. Allow another USD 0.05 for small API egress and log retention. Estimates are before tax and may differ from actual account usage. Use a USD 5 notification budget for the lab account. The clean-up sequence stops schedules and the sender, empties lab buckets, removes the SAM stack, checks each resource, and removes manual identities and budgets owned by the lab. The final submission includes the student-drawn diagram, source repository, bilingual guide, Calculator CSV, demo, operating evidence and clean-up results.
