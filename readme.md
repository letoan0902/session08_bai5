# Bài 5: Thực hành Thiết kế Cổng Kiểm toán đối soát giao dịch

## 1. Ý đồ thiết kế quy trình đối soát giao dịch

Mục tiêu của hệ thống đối soát là so sánh dữ liệu giao dịch giữa SecureBank Core Banking và đối tác Visa/Mastercard để phát hiện sai lệch trước khi quyết toán. Quy trình thiết kế gồm ba bước:

- Bước 1 phân tích phương án kỹ thuật để chọn hướng đối soát phù hợp với quy mô 5 triệu giao dịch mỗi ngày.
- Bước 2 xử lý rủi ro lệch múi giờ giữa Core Banking GMT+7 và đối tác GMT+0 bằng cách chuẩn hóa thời gian về UTC.
- Bước 3 sinh mã nguồn dịch vụ đối soát trong Java Spring Boot, so khớp theo ID giao dịch, kiểm tra số tiền, trạng thái và thời gian đã chuẩn hóa.

## 2. Nội dung 3 Prompt tương ứng với 3 bước

### Prompt bước 1: Options và Trade-offs

```text
Bạn là System Designer cho hệ thống SecureBank Reconciliation System.

SecureBank mỗi ngày nhận hai tập dữ liệu:
1. Danh sách giao dịch từ Core Banking.
2. Danh sách giao dịch đối soát từ Visa/Mastercard.

Hãy tư vấn và so sánh 2 phương án đối soát:
- Phương án 1: Đối soát trực tiếp trong bộ nhớ bằng cách nạp toàn bộ 2 danh sách vào Java Collection.
- Phương án 2: Đối soát ở tầng database bằng SQL Join.

Yêu cầu:
- Lập bảng so sánh về hiệu năng, mức tiêu thụ RAM, độ phức tạp triển khai, khả năng mở rộng và mức phù hợp khi số lượng giao dịch lên tới 5 triệu giao dịch/ngày.
- Nêu trade-off của từng phương án.
- Đề xuất phương án phù hợp cho hệ thống ngân hàng khi dữ liệu tăng trưởng lớn.
```

### Prompt bước 2: What-if lệch múi giờ

```text
Tiếp tục vai trò System Designer.

Giả định phát sinh lỗi: Core Banking lưu thời gian giao dịch theo GMT+7, trong khi Visa/Mastercard gửi thời gian theo GMT+0. Nếu so sánh trực tiếp chuỗi ngày giờ hoặc LocalDateTime thì cùng một giao dịch có thể bị xem là lệch ngày hoặc lệch giờ.

Hãy phân tích:
- Vì sao so sánh LocalDateTime trực tiếp có thể sai.
- Cách xử lý bằng Java 8 Date Time API, đặc biệt là ZonedDateTime.
- Cách chuẩn hóa cả hai nguồn dữ liệu về UTC trước khi đối soát.
- Đưa ví dụ minh họa Core Banking GMT+7 và Visa GMT+0 nhưng thực chất là cùng một thời điểm.
```

### Prompt bước 3: Code Generation with CoT

```text
Bạn là Senior Java Developer trong dự án Spring Boot SecureBank.

Hãy áp dụng cấu trúc CoT dạng tóm tắt cấp cao để thiết kế thuật toán, sau đó viết mã nguồn Java cho ReconciliationService.

Yêu cầu nghiệp vụ:
- Method chính: reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns).
- So khớp giao dịch theo ID.
- Chuẩn hóa thời gian của Core Banking và Partner về UTC trước khi so sánh.
- Nếu lệch số tiền, lệch trạng thái hoặc lệch thời gian thì tạo bản ghi lỗi đối soát.
- Nếu giao dịch tồn tại ở Core Banking nhưng không có ở Partner hoặc ngược lại thì cũng tạo bản ghi lỗi.
- Ghi log chi tiết bằng Lombok @Slf4j.

Yêu cầu kỹ thuật:
- Dùng Java 17.
- Dùng Spring Boot @Service.
- Dùng BigDecimal để so sánh số tiền.
- Dùng ZonedDateTime và Instant để chuẩn hóa UTC.
- Code rõ ràng, tách method nhỏ, dễ kiểm thử.
- Xuất mã nguồn hoàn chỉnh gồm ReconciliationService, Transaction record, ReconciliationResult record, Discrepancy record và enum DiscrepancyType.
```

## 3. Minh chứng thực tế với AI

### Log chat bước 1

````text
User:
Bạn là System Designer cho hệ thống SecureBank Reconciliation System.

SecureBank mỗi ngày nhận hai tập dữ liệu:
1. Danh sách giao dịch từ Core Banking.
2. Danh sách giao dịch đối soát từ Visa/Mastercard.

Hãy tư vấn và so sánh 2 phương án đối soát:
- Phương án 1: Đối soát trực tiếp trong bộ nhớ bằng cách nạp toàn bộ 2 danh sách vào Java Collection.
- Phương án 2: Đối soát ở tầng database bằng SQL Join.

Yêu cầu:
- Lập bảng so sánh về hiệu năng, mức tiêu thụ RAM, độ phức tạp triển khai, khả năng mở rộng và mức phù hợp khi số lượng giao dịch lên tới 5 triệu giao dịch/ngày.
- Nêu trade-off của từng phương án.
- Đề xuất phương án phù hợp cho hệ thống ngân hàng khi dữ liệu tăng trưởng lớn.

AI:
Dưới đây là phân tích hai phương án đối soát giao dịch cho SecureBank.

| Tiêu chí | Phương án 1: Java Collection trong bộ nhớ | Phương án 2: SQL Join ở database |
|---|---|---|
| Cách hoạt động | Nạp toàn bộ giao dịch Core Banking và Partner vào RAM, tạo Map theo transactionId rồi so sánh | Import dữ liệu vào bảng tạm hoặc staging table, sau đó dùng SQL Join để tìm sai lệch |
| Hiệu năng với dữ liệu nhỏ | Rất nhanh vì truy cập HashMap O(1) | Tốt nhưng có thêm chi phí import hoặc truy vấn database |
| Hiệu năng với 5 triệu giao dịch/ngày | Có thể nhanh nếu server đủ RAM, nhưng dễ gặp áp lực bộ nhớ và GC | Phù hợp hơn nếu database được index tốt và có khả năng xử lý dữ liệu lớn |
| Mức tiêu thụ RAM | Cao vì phải giữ cả hai danh sách trong JVM | Thấp hơn ở tầng ứng dụng, RAM chủ yếu nằm ở database engine |
| Khả năng mở rộng | Khó mở rộng khi dữ liệu tăng mạnh, cần chia batch hoặc tăng heap JVM | Tốt hơn, có thể dùng index, partition, batch query, materialized view hoặc data warehouse |
| Độ phức tạp triển khai | Dễ triển khai ban đầu, ít phụ thuộc database | Phức tạp hơn do cần staging table, index, kế hoạch truy vấn và quản lý transaction |
| Khả năng quan sát và audit | Cần tự ghi log và lưu kết quả đối soát | Dễ lưu kết quả đối soát, truy vấn lại và audit bằng SQL |
| Rủi ro vận hành | OutOfMemoryError, GC pause, timeout nếu file quá lớn | Query chậm nếu thiếu index, khóa bảng nếu thiết kế staging không tốt |
| Mức phù hợp với 5 triệu giao dịch/ngày | Phù hợp cho batch nhỏ hoặc kiểm thử | Phù hợp hơn cho môi trường production ngân hàng |

Trade-off phương án 1:
- Ưu điểm: đơn giản, dễ viết code, dễ test unit, tốc độ tốt với dữ liệu nhỏ và trung bình.
- Nhược điểm: tiêu thụ RAM lớn, dễ bị OutOfMemoryError khi dữ liệu tăng, khó audit nếu không lưu kết quả trung gian.

Trade-off phương án 2:
- Ưu điểm: tận dụng database engine, index và SQL optimizer; phù hợp dữ liệu lớn; dễ lưu dấu vết audit.
- Nhược điểm: cần thiết kế bảng staging, index, lịch batch, xử lý khóa và tối ưu câu SQL.

Đề xuất:
Với quy mô 5 triệu giao dịch/ngày, SecureBank nên ưu tiên phương án 2: đối soát ở tầng database bằng SQL Join hoặc staging table. Phương án Java Collection chỉ nên dùng cho dữ liệu nhỏ, chạy thử, hoặc xử lý batch đã được chia nhỏ. Trong hệ thống ngân hàng cần audit rõ ràng, phương án database tốt hơn vì có thể lưu dữ liệu nguồn, kết quả đối soát và lịch sử xử lý.
````

### Log chat bước 2

````text
User:
Tiếp tục vai trò System Designer.

Giả định phát sinh lỗi: Core Banking lưu thời gian giao dịch theo GMT+7, trong khi Visa/Mastercard gửi thời gian theo GMT+0. Nếu so sánh trực tiếp chuỗi ngày giờ hoặc LocalDateTime thì cùng một giao dịch có thể bị xem là lệch ngày hoặc lệch giờ.

Hãy phân tích:
- Vì sao so sánh LocalDateTime trực tiếp có thể sai.
- Cách xử lý bằng Java 8 Date Time API, đặc biệt là ZonedDateTime.
- Cách chuẩn hóa cả hai nguồn dữ liệu về UTC trước khi đối soát.
- Đưa ví dụ minh họa Core Banking GMT+7 và Visa GMT+0 nhưng thực chất là cùng một thời điểm.

AI:
Vấn đề lệch múi giờ là một rủi ro rất quan trọng trong hệ thống đối soát giao dịch quốc tế.

Vì sao so sánh LocalDateTime trực tiếp có thể sai:
- LocalDateTime chỉ biểu diễn ngày và giờ, không chứa thông tin múi giờ.
- Nếu Core Banking ghi nhận `2026-06-24T08:30:00` theo GMT+7, còn Visa ghi nhận `2026-06-24T01:30:00` theo GMT+0, hai giá trị LocalDateTime này trông khác nhau.
- Thực tế đây có thể là cùng một thời điểm tuyệt đối trên dòng thời gian.
- Nếu so sánh trực tiếp LocalDateTime, hệ thống sẽ báo lệch giờ dù giao dịch không sai.

Cách xử lý bằng ZonedDateTime:
- Khi đọc dữ liệu Core Banking, gắn zone `Asia/Ho_Chi_Minh` hoặc `GMT+7`.
- Khi đọc dữ liệu Partner, gắn zone `UTC` hoặc `GMT+0`.
- Chuyển cả hai về cùng chuẩn UTC bằng `withZoneSameInstant(ZoneOffset.UTC)`.
- Sau đó so sánh bằng `Instant`, vì Instant đại diện cho một thời điểm tuyệt đối.

Ví dụ:

```java
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;

public class TimezoneExample {

    public static void main(String[] args) {
        LocalDateTime coreLocalTime = LocalDateTime.parse("2026-06-24T08:30:00");
        LocalDateTime visaLocalTime = LocalDateTime.parse("2026-06-24T01:30:00");

        ZonedDateTime coreTime = coreLocalTime.atZone(ZoneId.of("Asia/Ho_Chi_Minh"));
        ZonedDateTime visaTime = visaLocalTime.atZone(ZoneOffset.UTC);

        Instant coreUtcInstant = coreTime.withZoneSameInstant(ZoneOffset.UTC).toInstant();
        Instant visaUtcInstant = visaTime.withZoneSameInstant(ZoneOffset.UTC).toInstant();

        System.out.println(coreUtcInstant);
        System.out.println(visaUtcInstant);
        System.out.println(coreUtcInstant.equals(visaUtcInstant));
    }
}
```

Kết quả:

```text
2026-06-24T01:30:00Z
2026-06-24T01:30:00Z
true
```

Kết luận:
Không nên so sánh chuỗi ngày giờ hoặc LocalDateTime trực tiếp trong bài toán đối soát quốc tế. Hệ thống nên chuẩn hóa thời gian từ từng nguồn dữ liệu về UTC, sau đó so sánh bằng Instant. Cách này giúp tránh báo sai lệch do khác múi giờ.
````

### Log chat bước 3

````text
User:
Bạn là Senior Java Developer trong dự án Spring Boot SecureBank.

Hãy áp dụng cấu trúc CoT dạng tóm tắt cấp cao để thiết kế thuật toán, sau đó viết mã nguồn Java cho ReconciliationService.

Yêu cầu nghiệp vụ:
- Method chính: reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns).
- So khớp giao dịch theo ID.
- Chuẩn hóa thời gian của Core Banking và Partner về UTC trước khi so sánh.
- Nếu lệch số tiền, lệch trạng thái hoặc lệch thời gian thì tạo bản ghi lỗi đối soát.
- Nếu giao dịch tồn tại ở Core Banking nhưng không có ở Partner hoặc ngược lại thì cũng tạo bản ghi lỗi.
- Ghi log chi tiết bằng Lombok @Slf4j.

Yêu cầu kỹ thuật:
- Dùng Java 17.
- Dùng Spring Boot @Service.
- Dùng BigDecimal để so sánh số tiền.
- Dùng ZonedDateTime và Instant để chuẩn hóa UTC.
- Code rõ ràng, tách method nhỏ, dễ kiểm thử.
- Xuất mã nguồn hoàn chỉnh gồm ReconciliationService, Transaction record, ReconciliationResult record, Discrepancy record và enum DiscrepancyType.

AI:
CoT dạng tóm tắt cấp cao:

1. Chuẩn hóa input:
   - Nếu danh sách null thì xem như danh sách rỗng.
   - Bỏ qua hoặc ghi nhận lỗi với giao dịch null, id rỗng hoặc thiếu thời gian.

2. Tạo index cho dữ liệu partner:
   - Dùng Map với key là transactionId để tra cứu nhanh.
   - Nếu có trùng ID ở partner, ghi log cảnh báo và giữ bản ghi đầu tiên để tránh ghi đè âm thầm.

3. Duyệt giao dịch Core Banking:
   - Tìm giao dịch partner theo cùng ID.
   - Nếu không tìm thấy, tạo discrepancy MISSING_IN_PARTNER.
   - Nếu tìm thấy, so sánh amount, status và thời gian UTC.

4. Chuẩn hóa thời gian:
   - Dữ liệu đầu vào dùng ZonedDateTime nên đã có zone.
   - Chuyển sang Instant để so sánh cùng một chuẩn UTC.

5. Ghi nhận kết quả:
   - Mỗi lỗi được biểu diễn bằng Discrepancy.
   - Không dừng toàn bộ batch khi gặp lỗi từng giao dịch.
   - Log tổng số giao dịch và số lỗi đối soát.

Mã nguồn Java hoàn chỉnh:

```java
package com.securebank.reconciliation;

import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.Instant;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.util.ArrayList;
import java.util.Collections;
import java.util.HashSet;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.function.Function;
import java.util.stream.Collectors;

@Slf4j
@Service
public class ReconciliationService {

    public ReconciliationResult reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns) {
        List<Transaction> safeCoreTxns = safeList(coreTxns);
        List<Transaction> safePartnerTxns = safeList(partnerTxns);

        log.info("Start reconciliation: coreCount={}, partnerCount={}",
                safeCoreTxns.size(), safePartnerTxns.size());

        Map<String, Transaction> partnerIndex = buildPartnerIndex(safePartnerTxns);
        Set<String> matchedPartnerIds = new HashSet<>();
        List<Discrepancy> discrepancies = new ArrayList<>();

        for (Transaction coreTxn : safeCoreTxns) {
            if (!isValidTransaction(coreTxn)) {
                discrepancies.add(new Discrepancy(
                        null,
                        DiscrepancyType.INVALID_RECORD,
                        "Core transaction is null or missing required fields",
                        coreTxn,
                        null
                ));
                continue;
            }

            Transaction partnerTxn = partnerIndex.get(coreTxn.id());
            if (partnerTxn == null) {
                discrepancies.add(new Discrepancy(
                        coreTxn.id(),
                        DiscrepancyType.MISSING_IN_PARTNER,
                        "Transaction exists in Core Banking but not in Partner data",
                        coreTxn,
                        null
                ));
                continue;
            }

            matchedPartnerIds.add(partnerTxn.id());
            compareMatchedTransactions(coreTxn, partnerTxn, discrepancies);
        }

        addPartnerOnlyDiscrepancies(safePartnerTxns, matchedPartnerIds, discrepancies);

        log.info("Finish reconciliation: coreCount={}, partnerCount={}, discrepancyCount={}",
                safeCoreTxns.size(), safePartnerTxns.size(), discrepancies.size());

        return new ReconciliationResult(
                safeCoreTxns.size(),
                safePartnerTxns.size(),
                discrepancies.size(),
                List.copyOf(discrepancies)
        );
    }

    private Map<String, Transaction> buildPartnerIndex(List<Transaction> partnerTxns) {
        return partnerTxns.stream()
                .filter(this::isValidTransaction)
                .collect(Collectors.toMap(
                        Transaction::id,
                        Function.identity(),
                        (first, duplicated) -> {
                            log.warn("Duplicated partner transaction id={}, keep the first record", first.id());
                            return first;
                        },
                        LinkedHashMap::new
                ));
    }

    private void compareMatchedTransactions(
            Transaction coreTxn,
            Transaction partnerTxn,
            List<Discrepancy> discrepancies
    ) {
        if (isAmountMismatch(coreTxn, partnerTxn)) {
            discrepancies.add(new Discrepancy(
                    coreTxn.id(),
                    DiscrepancyType.AMOUNT_MISMATCH,
                    "Amount mismatch between Core Banking and Partner",
                    coreTxn,
                    partnerTxn
            ));
            log.warn("Amount mismatch transactionId={}, coreAmount={}, partnerAmount={}",
                    coreTxn.id(), coreTxn.amount(), partnerTxn.amount());
        }

        if (isStatusMismatch(coreTxn, partnerTxn)) {
            discrepancies.add(new Discrepancy(
                    coreTxn.id(),
                    DiscrepancyType.STATUS_MISMATCH,
                    "Status mismatch between Core Banking and Partner",
                    coreTxn,
                    partnerTxn
            ));
            log.warn("Status mismatch transactionId={}, coreStatus={}, partnerStatus={}",
                    coreTxn.id(), coreTxn.status(), partnerTxn.status());
        }

        if (isTimeMismatch(coreTxn, partnerTxn)) {
            discrepancies.add(new Discrepancy(
                    coreTxn.id(),
                    DiscrepancyType.TIME_MISMATCH,
                    "Transaction time mismatch after UTC normalization",
                    coreTxn,
                    partnerTxn
            ));
            log.warn("Time mismatch transactionId={}, coreUtc={}, partnerUtc={}",
                    coreTxn.id(), toUtcInstant(coreTxn.transactionTime()), toUtcInstant(partnerTxn.transactionTime()));
        }
    }

    private void addPartnerOnlyDiscrepancies(
            List<Transaction> partnerTxns,
            Set<String> matchedPartnerIds,
            List<Discrepancy> discrepancies
    ) {
        partnerTxns.stream()
                .filter(this::isValidTransaction)
                .filter(partnerTxn -> !matchedPartnerIds.contains(partnerTxn.id()))
                .forEach(partnerTxn -> discrepancies.add(new Discrepancy(
                        partnerTxn.id(),
                        DiscrepancyType.MISSING_IN_CORE,
                        "Transaction exists in Partner data but not in Core Banking",
                        null,
                        partnerTxn
                )));
    }

    private boolean isAmountMismatch(Transaction coreTxn, Transaction partnerTxn) {
        return coreTxn.amount().compareTo(partnerTxn.amount()) != 0;
    }

    private boolean isStatusMismatch(Transaction coreTxn, Transaction partnerTxn) {
        return !Objects.equals(normalizeStatus(coreTxn.status()), normalizeStatus(partnerTxn.status()));
    }

    private boolean isTimeMismatch(Transaction coreTxn, Transaction partnerTxn) {
        return !Objects.equals(
                toUtcInstant(coreTxn.transactionTime()),
                toUtcInstant(partnerTxn.transactionTime())
        );
    }

    private Instant toUtcInstant(ZonedDateTime zonedDateTime) {
        return zonedDateTime.withZoneSameInstant(ZoneOffset.UTC).toInstant();
    }

    private String normalizeStatus(String status) {
        return status == null ? null : status.trim().toUpperCase();
    }

    private boolean isValidTransaction(Transaction transaction) {
        return transaction != null
                && transaction.id() != null
                && !transaction.id().isBlank()
                && transaction.amount() != null
                && transaction.status() != null
                && transaction.transactionTime() != null;
    }

    private List<Transaction> safeList(List<Transaction> transactions) {
        return transactions == null ? Collections.emptyList() : transactions;
    }
}
```

```java
package com.securebank.reconciliation;

import java.math.BigDecimal;
import java.time.ZonedDateTime;

public record Transaction(
        String id,
        BigDecimal amount,
        String status,
        ZonedDateTime transactionTime
) {
}
```

```java
package com.securebank.reconciliation;

import java.util.List;

public record ReconciliationResult(
        int totalCoreRecords,
        int totalPartnerRecords,
        int discrepancyCount,
        List<Discrepancy> discrepancies
) {
}
```

```java
package com.securebank.reconciliation;

public record Discrepancy(
        String transactionId,
        DiscrepancyType type,
        String message,
        Transaction coreTransaction,
        Transaction partnerTransaction
) {
}
```

```java
package com.securebank.reconciliation;

public enum DiscrepancyType {
    INVALID_RECORD,
    MISSING_IN_PARTNER,
    MISSING_IN_CORE,
    AMOUNT_MISMATCH,
    STATUS_MISMATCH,
    TIME_MISMATCH
}
```

Ví dụ đối soát thời gian:
- Core Banking: `2026-06-24T08:30:00+07:00`
- Partner: `2026-06-24T01:30:00Z`
- Sau khi chuẩn hóa UTC, cả hai đều là `2026-06-24T01:30:00Z`, nên không bị xem là lệch thời gian.

Kết luận:
ReconciliationService trên phù hợp cho batch đối soát ở tầng service, đặc biệt khi dữ liệu đã được chia nhỏ theo ngày hoặc theo batch. Với dữ liệu rất lớn như 5 triệu giao dịch/ngày, có thể kết hợp thêm staging table và SQL Join để giảm tải RAM cho JVM.
````
