# Bài 4: Giám Sát Chi Phí & Phân Tích Latency

## 1. Cơ chế Token & Cost Tracking của Langfuse

Langfuse theo dõi usage và cost trên các observation dạng **Generation** và **Embedding**. Với mỗi lần gọi LLM, hệ thống có thể nhận trực tiếp số token từ provider hoặc tự suy ra token/cost dựa trên model definition và bảng giá đã cấu hình. Khi cả usage và cost được gửi trực tiếp, dữ liệu được gửi từ provider được ưu tiên hơn dữ liệu Langfuse tự suy ra.

Các thông tin quan trọng gồm:

* **Input tokens**: số token của prompt gửi vào model.
* **Output tokens**: số token model sinh ra.
* **Total tokens**: tổng số token sử dụng.
* **Cost**: chi phí tương ứng với lượng token sử dụng.

Công thức cơ bản:

```text
Input Cost  = Input Tokens  × Input Price / 1,000,000
Output Cost = Output Tokens × Output Price / 1,000,000

Total Cost = Input Cost + Output Cost
```

Langfuse lưu usage và cost trên Generation observation, sau đó có thể tổng hợp theo model, user, session, trace, prompt version hoặc khoảng thời gian. Langfuse Metrics/Dashboard hỗ trợ phân tích cost và latency theo nhiều dimension khác nhau.

---

## 2. Langfuse tự động lấy token từ Spring AI như thế nào?

Khi tích hợp Spring AI với Langfuse thông qua OpenTelemetry, các operation của Spring AI như gọi `ChatModel` hoặc `EmbeddingModel` được ghi nhận thành các span. Các span có thể chứa model name, token usage và các thuộc tính GenAI tương ứng.

Luồng hoạt động:

```text
Spring AI ChatClient
        |
        v
      ChatModel
        |
        v
     LLM Provider
        |
        | Response + token usage
        v
Spring AI Observation / OpenTelemetry
        |
        | input tokens
        | output tokens
        | model
        v
     Langfuse
        |
        v
Model Definition + Price
        |
        v
       Cost
```

Ví dụ nếu provider trả về:

```text
input  = 1,000 tokens
output = 300 tokens
total  = 1,300 tokens
```

Langfuse có thể ghi nhận usage này trên Generation. Nếu model có Model Definition chứa tokenizer và giá, Langfuse có thể dùng usage cùng giá đã cấu hình để tính cost.

---

# 3. Thiết lập Custom Model Prices trên Langfuse

Đối với model không có sẵn hoặc model nội bộ/custom, cần tạo Model Definition để Langfuse biết cách ánh xạ model với bảng giá.

Thực hiện trên Dashboard:

```text
Langfuse
   |
   +--> Project
          |
          +--> Project Settings
                  |
                  +--> Models
```

Tại **Project Settings → Models**, chọn thêm Model Definition mới.

Cần cấu hình tối thiểu:

```text
Model Name / Match Pattern
Input Price
Output Price
Tokenizer (nếu Langfuse có thể tự token hóa model)
```

Langfuse ghép giá dựa trên `model` của Generation với `match_pattern` của Model Definition. Model do người dùng tự định nghĩa được ưu tiên hơn model definition mặc định của Langfuse.

Ví dụ:

```text
Model:
gemini-2.5-flash

Match Pattern:
(?i)^gemini-2\.5-flash$

Input:
0.30 USD / 1M tokens

Output:
2.50 USD / 1M tokens
```

Giá Gemini 2.5 Flash Standard hiện được Google công bố là **$0.30/1M input tokens** và **$2.50/1M output tokens** đối với text/image/video.

Đối với DeepSeek-V3, mức giá được công bố trong thông báo phát hành V3 là:

```text
Input cache miss: $0.27 / 1M tokens
Input cache hit : $0.07 / 1M tokens
Output          : $1.10 / 1M tokens
```

Đây là mức giá được DeepSeek công bố cho V3 trong thông báo giá của model; giá thực tế có thể thay đổi theo thời điểm/provider.

---

# 4. So sánh chi phí Gemini-2.5-Flash và DeepSeek-V3

Để so sánh công bằng, giả sử một request có:

```text
Input  = 1,000 tokens
Output = 300 tokens
```

### Gemini 2.5 Flash

```text
Input Cost
= 1,000 / 1,000,000 × $0.30
= $0.00030

Output Cost
= 300 / 1,000,000 × $2.50
= $0.00075

Total
= $0.00105 / request
```

### DeepSeek-V3

Giả sử toàn bộ 1,000 input tokens là cache miss:

```text
Input Cost
= 1,000 / 1,000,000 × $0.27
= $0.00027

Output Cost
= 300 / 1,000,000 × $1.10
= $0.00033

Total
= $0.00060 / request
```

So sánh:

```text
Gemini 2.5 Flash : $0.00105
DeepSeek-V3      : $0.00060

Chênh lệch       : $0.00045 / request
```

DeepSeek-V3 trong ví dụ này rẻ hơn khoảng:

```text
0.00045 / 0.00105 × 100
≈ 42.86%
```

Tuy nhiên, đây chỉ là **ví dụ cùng một mức token usage**, không phải chi phí trung bình thực tế của RikkeiPay. Chi phí trung bình thực tế phải được lấy từ dữ liệu Generation trên Langfuse vì mỗi model có input/output token distribution khác nhau.

---

# 5. Cách xem chi phí trung bình trên Langfuse

Trong Langfuse Dashboard có thể tạo dashboard/widget để phân tích:

```text
Metric:
Average Cost

Dimension:
Model

Filter:
Environment = production
```

Có thể xây dựng các biểu đồ:

```text
1. Average Cost / Request
2. Total Cost / Day
3. Input Tokens / Request
4. Output Tokens / Request
5. Cost by Model
6. Cost by Prompt Version
7. Cost by User / Feature
```

Langfuse cho phép dashboard phân tích cost, token usage và latency theo model, user, session, feature và prompt version.

Nếu cần báo cáo tự động, có thể sử dụng Metrics API để lấy dữ liệu aggregate về cost, token usage, volume và latency thay vì tự lấy từng trace rồi tính toán thủ công.

---

# 6. Cơ chế theo dõi Latency

Latency của một observation có thể hiểu là khoảng thời gian từ lúc observation bắt đầu đến khi kết thúc.

Đối với một RAG pipeline:

```text
Request
   |
   +--> Query Processing
   |
   +--> Embedding
   |
   +--> Vector DB Retrieval
   |
   +--> Context Preparation
   |
   +--> LLM Generation
   |
   +--> Response
```

Nên tạo observation/span riêng cho từng bước để có thể xác định chính xác bước nào gây chậm.

Ví dụ:

```text
RAG Request                 2.8 s
│
├── Query Embedding          0.2 s
│
├── Vector Retrieval         1.4 s
│
├── Context Preparation      0.1 s
│
└── LLM Generation           1.1 s
```

Langfuse hiển thị timing của các observation và có thể phân tích latency ở từng bước của trace. Generation còn có thể có thông tin **Time to First Token (TTFT)** để phân tích thời gian bắt đầu nhận token từ LLM.

---

# 7. Cách xác định bottleneck của RAG

## Trường hợp 1: Retrieval là bottleneck

Ví dụ:

```text
Total RAG latency = 3.0 s

Embedding          = 0.2 s
Vector Retrieval   = 2.1 s
Context Processing = 0.2 s
LLM Generation     = 0.5 s
```

Nhận xét:

```text
Retrieval = 2.1 / 3.0 × 100
          = 70%
```

Khoảng 70% thời gian nằm ở Vector Retrieval.

=> Bottleneck nằm ở **Vector DB/Retrieval**.

Các nguyên nhân cần kiểm tra:

* Vector DB query chậm.
* Index chưa tối ưu.
* Query quá phức tạp.
* `topK` quá lớn.
* Database thiếu tài nguyên.
* Network latency giữa application và database.
* Embedding hoặc filtering chưa tối ưu.

---

## Trường hợp 2: LLM Generation là bottleneck

Ví dụ:

```text
Total RAG latency = 3.0 s

Embedding          = 0.2 s
Vector Retrieval   = 0.3 s
Context Processing = 0.2 s
LLM Generation     = 2.3 s
```

LLM Generation chiếm:

```text
2.3 / 3.0 × 100
≈ 76.7%
```

=> Bottleneck nằm ở **LLM Generation**.

Các nguyên nhân có thể gồm:

* Model phản hồi chậm.
* Prompt quá dài.
* Context RAG quá lớn.
* Output quá dài.
* Model đang sử dụng reasoning/thinking.
* Provider/network latency cao.
* `maxTokens` quá lớn.

---

# 8. Chiến lược đọc Trace trên Langfuse

Khi một request RAG bị chậm, không nên chỉ nhìn tổng latency.

Cần mở trace và kiểm tra cây observation:

```text
RAG Trace
│
├── Retrieval Span
│      └── Vector DB Query
│
└── Generation
       └── LLM Call
```

Sau đó so sánh:

```text
Retrieval Duration
vs
Generation Duration
```

Quy tắc phân tích:

```text
Retrieval >> Generation
        ↓
Bottleneck = Vector DB / Retrieval

Generation >> Retrieval
        ↓
Bottleneck = LLM

Cả hai đều cao
        ↓
Cần tối ưu cả Retrieval và Generation
```

Langfuse có thể lưu timing, model, token usage và cost trên các observation, giúp kết hợp phân tích latency với token/cost để tìm nguyên nhân hiệu năng.

---

# 9. Mã nguồn Java gửi token usage thủ công

Với custom/self-hosted model không cung cấp usage tự động, có thể lấy token count từ response của provider rồi gắn thủ công vào OpenTelemetry Generation span.

Đây là hướng phù hợp với kiến trúc Langfuse hiện tại vì Langfuse khuyến nghị OpenTelemetry cho trace ingestion. Legacy Ingestion API đang trong quá trình sunset và Langfuse Cloud dự kiến ngừng legacy trace ingestion vào **16/11/2026**.

## `CustomLlmTracingService.java`

```java
package com.rikkeipay.service;

import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.Tracer;
import org.springframework.stereotype.Service;

@Service
public class CustomLlmTracingService {

    private final Tracer tracer;

    public CustomLlmTracingService(Tracer tracer) {
        this.tracer = tracer;
    }

    public String callCustomModel(
            String prompt,
            String modelName,
            int inputTokens,
            int outputTokens
    ) {

        Span span = tracer.spanBuilder("custom-llm-generation")
                .startSpan();

        try (var scope = span.makeCurrent()) {

            /*
             * Thông tin model
             */
            span.setAttribute(
                    "gen_ai.operation.name",
                    "chat"
            );

            span.setAttribute(
                    "gen_ai.system",
                    "custom-provider"
            );

            span.setAttribute(
                    "gen_ai.request.model",
                    modelName
            );

            /*
             * Gọi custom LLM
             */
            String response = callModel(prompt);

            /*
             * Gửi token usage thủ công
             */
            span.setAttribute(
                    "gen_ai.usage.input_tokens",
                    inputTokens
            );

            span.setAttribute(
                    "gen_ai.usage.output_tokens",
                    outputTokens
            );

            span.setAttribute(
                    "gen_ai.usage.total_tokens",
                    inputTokens + outputTokens
            );

            /*
             * Output của LLM
             */
            span.setAttribute(
                    "gen_ai.response.finish_reasons",
                    "stop"
            );

            return response;

        } catch (Exception ex) {

            span.recordException(ex);

            span.setAttribute(
                    "error.type",
                    ex.getClass().getName()
            );

            throw ex;

        } finally {
            span.end();
        }
    }

    private String callModel(String prompt) {

        // Custom LLM API call
        // Ví dụ minh họa
        return "Custom model response";
    }
}
```

Các thuộc tính:

```text
gen_ai.usage.input_tokens
gen_ai.usage.output_tokens
gen_ai.usage.total_tokens
```

cho phép hệ thống observability nhận token usage từ application. Langfuse ánh xạ các GenAI usage attributes vào Generation và có thể dùng chúng cho cost calculation khi model definition phù hợp.

---

# 10. Cấu hình OpenTelemetry để gửi sang Langfuse

Ví dụ biến môi trường:

```bash
LANGFUSE_PUBLIC_KEY=pk-lf-xxxxxxxx
LANGFUSE_SECRET_KEY=sk-lf-xxxxxxxx

OTEL_EXPORTER_OTLP_ENDPOINT=https://cloud.langfuse.com/api/public/otel
OTEL_EXPORTER_OTLP_HEADERS=Authorization=Basic <BASE64_PUBLIC_KEY_SECRET_KEY>,x-langfuse-ingestion-version=4
```

Trong production cần dùng HTTPS và không hardcode API Key vào source code.

Langfuse hỗ trợ OTLP endpoint cho OpenTelemetry và trên Langfuse v4 nên gửi header `x-langfuse-ingestion-version: 4` để dữ liệu được xử lý theo ingestion model hiện tại và tránh độ trễ dữ liệu.

---

# 11. Kết hợp Token, Cost và Latency để tối ưu RikkeiPay

Một dashboard production nên có các metric chính:

| Metric                      | Mục đích                                 |
| --------------------------- | ---------------------------------------- |
| **Average Cost / Request**  | Theo dõi chi phí trung bình              |
| **Total Cost / Day**        | Theo dõi ngân sách                       |
| **Input Tokens / Request**  | Phát hiện prompt/context quá dài         |
| **Output Tokens / Request** | Phát hiện response quá dài               |
| **Average Latency**         | Theo dõi tốc độ phản hồi                 |
| **P95 Latency**             | Phát hiện request chậm bất thường        |
| **Retrieval Latency**       | Theo dõi Vector DB                       |
| **Generation Latency**      | Theo dõi LLM                             |
| **TTFT**                    | Đánh giá thời gian bắt đầu nhận response |
| **Cost by Model**           | So sánh các model                        |
| **Cost by Prompt Version**  | Phát hiện prompt làm tăng chi phí        |

Ví dụ:

```text
                    RikkeiPay LLMOps Dashboard

Cost
 ├── Average Cost / Request
 ├── Total Cost / Day
 └── Cost by Model
          ├── Gemini 2.5 Flash
          └── DeepSeek-V3

Token Usage
 ├── Average Input Tokens
 ├── Average Output Tokens
 └── Total Tokens

Latency
 ├── Average Latency
 ├── P95 Latency
 ├── Retrieval Latency
 ├── Generation Latency
 └── TTFT
```

---

# 12. Kết luận

Langfuse thực hiện Token & Cost Tracking bằng cách ghi nhận usage trên các Generation/Embedding observation. Usage có thể được lấy trực tiếp từ provider hoặc được Langfuse suy ra dựa trên model definition và bảng giá. Khi sử dụng model custom, doanh nghiệp có thể tạo **Custom Model Definition** trong `Project Settings → Models` và khai báo giá input/output tương ứng.

Đối với RikkeiPay, cần theo dõi đồng thời **Cost, Token Usage và Latency**. Không nên chỉ nhìn tổng latency của toàn bộ request RAG mà phải chia trace thành các observation như **Embedding → Retrieval → Context Processing → Generation**. Nếu Retrieval chiếm phần lớn thời gian thì cần tối ưu Vector DB; nếu Generation chiếm phần lớn thời gian thì cần tối ưu model, prompt, context hoặc output length.

Đối với custom model không tự cung cấp token usage, ứng dụng Java có thể lấy `inputTokens` và `outputTokens` từ response của provider rồi gắn thủ công vào OpenTelemetry Generation span thông qua các thuộc tính `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens` và `gen_ai.usage.total_tokens`. Langfuse sẽ sử dụng usage này để theo dõi token và, nếu model đã được cấu hình giá, tính cost tương ứng.
