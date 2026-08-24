# Bài 2: Dò Lỗi & Tối Ưu Code Tích Hợp SDK Tracing

## 1. Phân tích các lỗi bảo mật và lỗi logic

### 1.1. Hardcode API Key trong mã nguồn

Trong `LangfuseConfig`, Public Key và Secret Key được ghi trực tiếp trong Java source code:

```java
return new LangfuseClient(
    "pk-lf-1234567890abcdef",
    "sk-lf-0987654321fedcba",
    "https://cloud.langfuse.com"
);
```

Đây là một lỗ hổng bảo mật nghiêm trọng vì:

* Secret Key có thể bị commit lên Git.
* Người có quyền truy cập repository có thể lấy được credential.
* Khi chia sẻ source code hoặc log build/deploy, API Key có thể bị lộ.
* Việc thay đổi key phải sửa source code và build lại ứng dụng.
* Nếu key bị lộ, attacker có thể sử dụng credential để gửi hoặc truy cập dữ liệu Langfuse tùy theo quyền của key.

**Cách khắc phục:** Không hardcode Secret Key trong Java. Cấu hình phải được đưa ra ngoài source code, sử dụng `application.yml` kết hợp với biến môi trường hoặc secret manager.

---

### 1.2. Rò rỉ PII và thông tin giao dịch tài chính

Code cũ đưa trực tiếp thông tin người dùng và tài khoản vào trace:

```java
.input("User " + user + " chuyển tiền cho " + toAccount + " số tiền " + amount)
```

và:

```java
trace.output("Thành công chuyển khoản " + amount + " từ " + user + " sang " + toAccount);
```

Các thông tin như:

* Tên hoặc định danh khách hàng.
* Số tài khoản người gửi.
* Số tài khoản người nhận.
* Số tiền giao dịch.

đều có thể là dữ liệu nhạy cảm hoặc PII/financial data.

Việc gửi nguyên bản các thông tin này lên hệ thống telemetry làm tăng nguy cơ rò rỉ dữ liệu khách hàng, đặc biệt khi trace được sử dụng cho debugging, monitoring hoặc được nhiều nhân viên truy cập.

**Cách khắc phục:** Không gửi dữ liệu gốc lên Langfuse. Thực hiện PII Masking trước khi tạo trace, ví dụ:

* User ID → hash/mã hóa hoặc chỉ giữ định danh kỹ thuật.
* Account Number → chỉ giữ một phần cuối hoặc hash.
* Số tiền → không cần ghi trực tiếp nếu không phục vụ mục đích debugging.
* Input/Output → chỉ chứa thông tin cần thiết cho observability.

---

### 1.3. Không có `userId`

Code cũ chỉ đưa `user` vào chuỗi input:

```java
.input("User " + user + " chuyển tiền...")
```

Điều này không giúp Langfuse quản lý và truy vấn user một cách có cấu trúc.

Langfuse hỗ trợ các thuộc tính trace như `userId` và `sessionId`, giúp nhóm các observations/traces theo người dùng và session.

**Cách khắc phục:** Gán `userId` vào trace bằng một định danh đã được masking hoặc pseudonymization.

---

### 1.4. Không có `sessionId`

Mỗi giao dịch được tạo trace nhưng không có session identifier:

```java
Trace trace = langfuseClient.trace(...)
```

Do đó rất khó nhóm nhiều giao dịch hoặc nhiều thao tác thuộc cùng một phiên làm việc của khách hàng.

**Cách khắc phục:** Sinh hoặc nhận `sessionId` từ tầng API/service và gán vào trace. Các trace có cùng `sessionId` sẽ có thể được nhóm lại để phục vụ việc truy vết tập trung.

---

### 1.5. Thiếu kiểm soát dữ liệu telemetry

Code cũ đưa toàn bộ thông tin giao dịch vào `input` và `output`:

```java
.input(...)
trace.output(...)
```

Telemetry chỉ nên chứa dữ liệu cần thiết cho monitoring và debugging. Không nên biến Langfuse thành nơi lưu trữ dữ liệu giao dịch đầy đủ.

**Cách khắc phục:** Áp dụng nguyên tắc data minimization, chỉ gửi dữ liệu đã masking và cần thiết cho observability.

---

### 1.6. Dependency Injection chưa tối ưu

Code sử dụng field injection:

```java
@Autowired
private LangfuseClient langfuseClient;
```

Field injection làm dependency khó kiểm soát và khó test hơn.

**Cách khắc phục:** Sử dụng constructor injection để dependency được khai báo rõ ràng và thuận tiện cho unit test.

---

## 2. Kiến trúc sau khi refactor

Luồng xử lý sau khi refactor:

```text
Client Request
      |
      v
TransferService
      |
      +--> Nhận userId + sessionId
      |
      +--> Masking / Pseudonymization
      |
      v
Tạo Langfuse Trace
      |
      +--> userId = maskedUserId
      +--> sessionId = sessionId
      +--> input = dữ liệu đã masking
      |
      v
Process Transfer
      |
      v
Trace Output = dữ liệu đã masking
```

Mục tiêu là **không đưa PII và dữ liệu tài chính nguyên bản vào telemetry**.

---

# 3. Mã nguồn sau khi refactor

## 3.1. `LangfuseProperties.java`

```java
package com.rikkeipay.config;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "langfuse")
public class LangfuseProperties {

    private String publicKey;
    private String secretKey;
    private String baseUrl;

    public String getPublicKey() {
        return publicKey;
    }

    public void setPublicKey(String publicKey) {
        this.publicKey = publicKey;
    }

    public String getSecretKey() {
        return secretKey;
    }

    public void setSecretKey(String secretKey) {
        this.secretKey = secretKey;
    }

    public String getBaseUrl() {
        return baseUrl;
    }

    public void setBaseUrl(String baseUrl) {
        this.baseUrl = baseUrl;
    }
}
```

---

## 3.2. `LangfuseConfig.java`

```java
package com.rikkeipay.config;

import io.langfuse.client.LangfuseClient;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
@EnableConfigurationProperties(LangfuseProperties.class)
public class LangfuseConfig {

    @Bean
    public LangfuseClient langfuseClient(LangfuseProperties properties) {
        return new LangfuseClient(
                properties.getPublicKey(),
                properties.getSecretKey(),
                properties.getBaseUrl()
        );
    }
}
```

---

## 3.3. `TransferService.java`

```java
package com.rikkeipay.service;

import io.langfuse.client.LangfuseClient;
import io.langfuse.client.model.Trace;
import org.springframework.stereotype.Service;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;

@Service
public class TransferService {

    private final LangfuseClient langfuseClient;

    public TransferService(LangfuseClient langfuseClient) {
        this.langfuseClient = langfuseClient;
    }

    public void processTransfer(
            String user,
            String toAccount,
            double amount,
            String sessionId
    ) {

        // Mask/Pseudonymize thông tin khách hàng trước khi gửi telemetry
        String maskedUserId = maskUserId(user);
        String maskedToAccount = maskAccount(toAccount);

        // Chỉ gửi dữ liệu đã được masking lên Langfuse
        Trace trace = langfuseClient.trace(new Trace()
                .name("bank-transfer")
                .userId(maskedUserId)
                .sessionId(sessionId)
                .input(
                        "Transfer from user="
                                + maskedUserId
                                + " to account="
                                + maskedToAccount
                ));

        try {
            System.out.println("Processing transfer...");

            // Business logic xử lý giao dịch
            boolean success = true;

            if (success) {
                trace.output(
                        "Transfer completed successfully"
                                + ", user=" + maskedUserId
                                + ", destination=" + maskedToAccount
                );
            } else {
                trace.output("Transfer failed");
            }

        } catch (Exception ex) {

            // Không đưa exception có thể chứa PII vào trace
            trace.output("Transfer failed due to internal processing error");

            throw ex;
        }
    }

    /**
     * Pseudonymize user identifier bằng SHA-256.
     * Không gửi user identifier gốc lên Langfuse.
     */
    private String maskUserId(String userId) {
        return sha256(userId);
    }

    /**
     * Chỉ giữ lại 4 ký tự cuối của account number.
     * Ví dụ: 1234567890 -> ********7890
     */
    private String maskAccount(String account) {

        if (account == null || account.length() <= 4) {
            return "****";
        }

        int visibleCharacters = 4;
        int maskedCharacters = account.length() - visibleCharacters;

        return "*".repeat(maskedCharacters)
                + account.substring(maskedCharacters);
    }

    private String sha256(String value) {

        try {
            MessageDigest digest = MessageDigest.getInstance("SHA-256");

            byte[] hash = digest.digest(
                    value.getBytes(StandardCharsets.UTF_8)
            );

            StringBuilder hex = new StringBuilder();

            for (byte b : hash) {
                hex.append(String.format("%02x", b));
            }

            return hex.toString();

        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(
                    "SHA-256 algorithm is not available",
                    e
            );
        }
    }
}
```

---

# 4. `application.yml`

```yaml
spring:
  application:
    name: rikkeipay-assistant

langfuse:
  public-key: ${LANGFUSE_PUBLIC_KEY}
  secret-key: ${LANGFUSE_SECRET_KEY}
  base-url: ${LANGFUSE_BASE_URL:https://cloud.langfuse.com}
```

Các giá trị nhạy cảm được lấy từ environment variables:

```text
LANGFUSE_PUBLIC_KEY
LANGFUSE_SECRET_KEY
LANGFUSE_BASE_URL
```

Ví dụ khi chạy ứng dụng:

```bash
export LANGFUSE_PUBLIC_KEY="pk-lf-xxxxxxxx"
export LANGFUSE_SECRET_KEY="sk-lf-xxxxxxxx"
export LANGFUSE_BASE_URL="https://cloud.langfuse.com"
```

Không commit Secret Key thật vào Git repository.

---

# 5. Kết quả sau khi refactor

Sau khi refactor, hệ thống đạt được các yêu cầu:

| Yêu cầu                                     | Code cũ | Code mới  |
| ------------------------------------------- | ------- | --------- |
| API Key không hardcode                      | ❌       | ✅         |
| Sử dụng `application.yml`                   | ❌       | ✅         |
| Sử dụng `@ConfigurationProperties`          | ❌       | ✅         |
| Masking User ID                             | ❌       | ✅ SHA-256 |
| Masking Account Number                      | ❌       | ✅         |
| Có `userId`                                 | ❌       | ✅         |
| Có `sessionId`                              | ❌       | ✅         |
| Hạn chế PII trong telemetry                 | ❌       | ✅         |
| Constructor Injection                       | ❌       | ✅         |
| Có thể truy vết giao dịch theo user/session | ❌       | ✅         |

## Kết luận

Đoạn code cũ tồn tại ba vấn đề nghiêm trọng nhất: **hardcode Secret Key, gửi trực tiếp PII/dữ liệu giao dịch lên telemetry và thiếu `userId`/`sessionId` để truy vết tập trung**.

Sau khi refactor, credential được quản lý bằng `ConfigurationProperties` và environment variables, dữ liệu khách hàng được masking trước khi gửi sang Langfuse, đồng thời mỗi trace được gắn `userId` và `sessionId`.

Thiết kế này giúp hệ thống vừa đảm bảo yêu cầu **LLMOps/Tracing**, vừa giảm nguy cơ rò rỉ **PII và dữ liệu giao dịch tài chính**.
