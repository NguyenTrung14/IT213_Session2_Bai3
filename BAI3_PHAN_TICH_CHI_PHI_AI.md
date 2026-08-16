# Bài 3: Phân tích tài chính — Tính toán chi phí AI

## 1. Dữ liệu đầu vào và giả định

Hệ thống của R-Logistics xử lý trung bình **10.000 hóa đơn/ngày**.

| Thông số | Giá trị |
|---|---:|
| Số hóa đơn mỗi ngày | 10.000 |
| Input cho mỗi hóa đơn | 1.500 tokens |
| Output cho mỗi hóa đơn | 500 tokens |
| Số ngày tính trong một tháng | 30 ngày |

Đơn giá của hai phương án:

| Phương án | Giá input/1 triệu tokens | Giá output/1 triệu tokens |
|---|---:|---:|
| Mô hình A — Direct API, DeepSeek Chat | $0,14 | $0,28 |
| Mô hình B — OpenRouter, Gemini 2.5 Flash | $0,075 | $0,30 |

Giả định toàn bộ hóa đơn đều có mức sử dụng token trung bình như đề bài. Chi phí chưa bao gồm thuế, phí chuyển đổi ngoại tệ, lưu trữ, mạng, giám sát và các thành phần hạ tầng khác.

## 2. Tổng số token hệ thống sử dụng

### 2.1. Token mỗi ngày

Input:

```text
10.000 × 1.500 = 15.000.000 tokens/ngày
                  = 15 triệu tokens/ngày
```

Output:

```text
10.000 × 500 = 5.000.000 tokens/ngày
               = 5 triệu tokens/ngày
```

Tổng cộng:

```text
15.000.000 + 5.000.000 = 20.000.000 tokens/ngày
```

### 2.2. Token mỗi tháng

```text
Input  = 15.000.000 × 30 = 450.000.000 tokens/tháng
Output =  5.000.000 × 30 = 150.000.000 tokens/tháng
Tổng   = 600.000.000 tokens/tháng
```

## 3. Chi phí Mô hình A — Direct API, DeepSeek Chat

### 3.1. Chi phí mỗi ngày

Chi phí input:

```text
(15.000.000 / 1.000.000) × $0,14
= 15 × $0,14
= $2,10/ngày
```

Chi phí output:

```text
(5.000.000 / 1.000.000) × $0,28
= 5 × $0,28
= $1,40/ngày
```

Tổng chi phí:

```text
$2,10 + $1,40 = $3,50/ngày
```

### 3.2. Chi phí mỗi tháng

```text
$3,50 × 30 = $105,00/tháng
```

Có thể kiểm tra lại theo tổng token tháng:

```text
Input  = 450 × $0,14 = $63,00
Output = 150 × $0,28 = $42,00
Tổng   = $63,00 + $42,00 = $105,00/tháng
```

## 4. Chi phí Mô hình B — OpenRouter gọi Gemini 2.5 Flash

### 4.1. Chi phí mỗi ngày khi chưa tính retry

Chi phí input:

```text
(15.000.000 / 1.000.000) × $0,075
= 15 × $0,075
= $1,125/ngày
```

Chi phí output:

```text
(5.000.000 / 1.000.000) × $0,30
= 5 × $0,30
= $1,50/ngày
```

Tổng chi phí:

```text
$1,125 + $1,50 = $2,625/ngày
```

### 4.2. Chi phí mỗi tháng khi chưa tính retry

```text
$2,625 × 30 = $78,75/tháng
```

Có thể kiểm tra lại theo tổng token tháng:

```text
Input  = 450 × $0,075 = $33,75
Output = 150 × $0,30  = $45,00
Tổng   = $33,75 + $45,00 = $78,75/tháng
```

## 5. Chi phí thực tế của Mô hình B khi có lỗi và retry

Đề bài cho biết tỉ lệ lỗi hoặc mất kết nối là **0,5%**, và các lần retry làm phát sinh thêm khoảng **5% tổng số input token hằng ngày**. Vì đề bài chỉ nói tăng input token, phần output được giữ nguyên.

### 5.1. Token input phát sinh do retry

```text
15.000.000 × 5% = 750.000 tokens/ngày
```

Input thực tế sau retry:

```text
15.000.000 + 750.000 = 15.750.000 tokens/ngày
```

### 5.2. Chi phí thực tế mỗi ngày

Chi phí input sau retry:

```text
(15.750.000 / 1.000.000) × $0,075
= 15,75 × $0,075
= $1,18125/ngày
```

Chi phí output không đổi:

```text
5 × $0,30 = $1,50/ngày
```

Tổng chi phí thực tế:

```text
$1,18125 + $1,50 = $2,68125/ngày
```

Làm tròn đến cent: **khoảng $2,68/ngày**.

### 5.3. Chi phí thực tế mỗi tháng

```text
$2,68125 × 30 = $80,4375/tháng
```

Làm tròn đến cent: **khoảng $80,44/tháng**.

Chi phí retry làm tăng:

```text
Mỗi ngày  = $2,68125 - $2,625 = $0,05625
Mỗi tháng = $80,4375 - $78,75 = $1,6875 ≈ $1,69
```

Retry làm tổng hóa đơn API của Mô hình B tăng khoảng:

```text
($80,4375 - $78,75) / $78,75 × 100% ≈ 2,14%
```

Mức tăng tổng chi phí chỉ là 2,14%, thay vì 5%, vì phần tăng 5% chỉ áp dụng cho input; chi phí output không thay đổi.

> Lưu ý: nếu một lần retry phải thực hiện lại cả input lẫn output, chi phí sẽ cao hơn phép tính trên. Khi đó cần thống kê token thực tế từ log để lập ngân sách chính xác.

## 6. Bảng tổng hợp chi phí

| Phương án | Input/ngày | Output/ngày | Tổng/ngày | Tổng/tháng |
|---|---:|---:|---:|---:|
| Mô hình A | $2,10 | $1,40 | **$3,50** | **$105,00** |
| Mô hình B, chưa retry | $1,125 | $1,50 | **$2,625** | **$78,75** |
| Mô hình B, có retry | $1,18125 | $1,50 | **$2,68125** | **$80,4375 ≈ $80,44** |

So với Mô hình A, Mô hình B sau khi tính retry vẫn tiết kiệm:

```text
Mỗi ngày  = $3,50 - $2,68125 = $0,81875
Mỗi tháng = $105,00 - $80,4375 = $24,5625 ≈ $24,56
Tỉ lệ     = $24,5625 / $105,00 × 100% ≈ 23,39%
```

Về chi phí API thuần túy, **Mô hình B rẻ hơn khoảng 23,39%** sau khi đã tính phần input phát sinh do retry.

## 7. Phân tích kiến trúc: Direct API và API Aggregator

### 7.1. Vendor lock-in

**Direct API:**

- Ứng dụng thường phụ thuộc trực tiếp vào SDK, API schema, cơ chế xác thực và định dạng lỗi của một nhà cung cấp.
- Việc chuyển sang mô hình khác có thể cần sửa mã nguồn, kiểm thử lại prompt, JSON schema và cơ chế xử lý lỗi.
- Đổi lại, đội phát triển được sử dụng sớm và đầy đủ các tính năng riêng của nhà cung cấp.

**Aggregator:**

- Cung cấp một giao diện tương đối thống nhất để gọi nhiều mô hình, giúp chuyển đổi hoặc bổ sung nhà cung cấp nhanh hơn.
- Hỗ trợ chiến lược fallback, A/B testing và định tuyến theo chi phí hoặc chất lượng.
- Tuy nhiên, hệ thống vẫn có thể bị lock-in vào API, mã model, cơ chế routing và chính sách tính phí của chính aggregator.
- Cần thiết kế một lớp `AI Gateway` nội bộ để nghiệp vụ không gọi trực tiếp cấu trúc riêng của OpenRouter. Khi đó có thể thay aggregator hoặc chuyển sang direct API với ít thay đổi hơn.

**Đánh giá:** Aggregator có lợi thế về khả năng thay đổi mô hình, nhưng không tự động loại bỏ vendor lock-in. Lớp trừu tượng nội bộ mới là biện pháp quan trọng nhất.

### 7.2. Latency

**Direct API:**

- Ít hơn một tầng trung gian nên thường có đường truyền ngắn và dễ xác định nguyên nhân khi chậm.
- Độ trễ vẫn phụ thuộc vị trí máy chủ, tải của nhà cung cấp và thời gian suy luận của mô hình.

**Aggregator:**

- Có thêm một tầng định tuyến, xác thực và ghi nhận sử dụng nên có thể phát sinh độ trễ.
- Một yêu cầu phụ thuộc vào cả aggregator và nhà cung cấp mô hình; sự cố ở một trong hai bên đều có thể ảnh hưởng.
- Mặt tích cực là aggregator có thể định tuyến hoặc fallback sang mô hình khác nếu kiến trúc và chính sách cho phép.

**Đánh giá:** Với xử lý hóa đơn theo lô, một phần độ trễ tăng nhỏ có thể chấp nhận được. Nếu hệ thống cần phản hồi thời gian thực, cần benchmark p50, p95 và p99 bằng dữ liệu hóa đơn thực tế trước khi quyết định.

### 7.3. SLA và độ ổn định

**Direct API:**

- Có ít điểm lỗi hơn và quan hệ hỗ trợ trực tiếp với nhà cung cấp.
- Dễ đối chiếu SLA, trạng thái dịch vụ và trách nhiệm xử lý sự cố.
- Nếu chỉ dùng một nhà cung cấp, sự cố của nhà cung cấp đó có thể làm toàn bộ quy trình dừng lại.

**Aggregator:**

- Chuỗi phụ thuộc dài hơn: ứng dụng → aggregator → nhà cung cấp mô hình.
- SLA đầu-cuối không đơn giản là SLA riêng của từng bên; độ sẵn sàng thực tế có thể giảm vì có nhiều điểm lỗi.
- Aggregator có thể nâng độ bền nếu hỗ trợ fallback thực sự sang mô hình hoặc nhà cung cấp khác.
- Retry phải dùng exponential backoff, jitter, timeout và giới hạn số lần thử để tránh “retry storm”.
- Mỗi hóa đơn cần một idempotency key hoặc mã công việc duy nhất để tránh xử lý và ghi kết quả trùng lặp.

**Đánh giá:** Direct API đơn giản và dễ kiểm soát hơn. Aggregator chỉ có ưu thế rõ về độ bền khi đội dự án chủ động cấu hình fallback và kiểm thử kịch bản sự cố.

### 7.4. Các yếu tố phi tài chính bổ sung

- **Chất lượng trích xuất:** Cần đo độ chính xác theo từng trường JSON, tỉ lệ JSON hợp lệ, tỉ lệ phải kiểm tra thủ công và khả năng xử lý hóa đơn khó. Giá token thấp không có ý nghĩa nếu lỗi nghiệp vụ làm tăng chi phí vận hành.
- **Bảo mật và dữ liệu:** Cần kiểm tra vị trí lưu trữ dữ liệu, thời gian lưu log, chính sách sử dụng dữ liệu, mã hóa, quyền truy cập và yêu cầu bảo mật của R-Logistics. Aggregator đưa thêm một bên xử lý dữ liệu vào chuỗi.
- **Quan sát hệ thống:** Cần theo dõi số token, chi phí, latency, lỗi theo nhà cung cấp, số lần retry, tỉ lệ fallback và chất lượng kết quả.
- **Giới hạn lưu lượng:** Cần so sánh rate limit và quota. Hệ thống xử lý 10.000 hóa đơn/ngày nhưng tải có thể dồn vào một vài khung giờ.
- **Tính năng và thay đổi mô hình:** Cần xem xét structured output, JSON schema, giới hạn context, versioning và nguy cơ model bị đổi hoặc ngừng cung cấp.
- **Hỗ trợ kỹ thuật:** Hợp đồng doanh nghiệp, thời gian phản hồi sự cố và khả năng escalation có thể quan trọng hơn chênh lệch khoảng $24,56/tháng.

## 8. Khuyến nghị của Kỹ sư giải pháp

Chênh lệch chi phí hiện tại khá nhỏ về giá trị tuyệt đối: Mô hình B sau retry tiết kiệm khoảng **$24,56/tháng** so với Mô hình A. Vì vậy, không nên quyết định chỉ dựa trên giá token.

Đề xuất cho dự án lâu dài:

1. **Ưu tiên Mô hình B nếu** kết quả thử nghiệm cho thấy chất lượng trích xuất tương đương, latency đáp ứng mục tiêu và chính sách bảo mật cho phép dữ liệu đi qua aggregator. Lợi ích chính không chỉ là tiết kiệm 23,39%, mà còn là khả năng thử nghiệm, chuyển đổi và fallback giữa nhiều mô hình.
2. Xây dựng **AI Gateway nội bộ** với một interface chung, tách logic nghiệp vụ khỏi OpenRouter và Gemini. Gateway quản lý timeout, retry, idempotency, JSON validation, logging, đo token và chi phí.
3. Duy trì **Mô hình A hoặc một direct API khác làm đường dự phòng** cho các sự cố kéo dài. Không gửi retry vô hạn; sau ngưỡng retry, đưa yêu cầu vào hàng đợi hoặc chuyển provider.
4. Trước khi triển khai chính thức, chạy thử nghiệm trên một tập hóa đơn đại diện và so sánh: độ chính xác, tỉ lệ JSON hợp lệ, p95 latency, tỉ lệ lỗi, chi phí trên mỗi hóa đơn xử lý thành công và số trường hợp cần con người sửa.
5. Nếu R-Logistics yêu cầu SLA nghiêm ngặt, xử lý dữ liệu nhạy cảm hoặc cần một đầu mối chịu trách nhiệm rõ ràng, **Direct API với hợp đồng doanh nghiệp** có thể là lựa chọn an toàn hơn, dù chi phí token cao hơn.

### Kết luận

Với dữ liệu của đề bài, lựa chọn hợp lý là **Mô hình B qua aggregator**, kèm lớp AI Gateway nội bộ và cơ chế fallback. Phương án này có chi phí thực tế khoảng **$2,68/ngày** hoặc **$80,44/tháng**, thấp hơn Mô hình A khoảng **23,39%**. Tuy nhiên, quyết định cuối cùng phải dựa trên benchmark chất lượng và SLA thực tế; nếu aggregator không đạt yêu cầu về ổn định, bảo mật hoặc latency thì nên chọn Direct API.
