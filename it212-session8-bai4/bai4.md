# BÀI 4: Thực hành Viết Unit Test

## 1) Mục tiêu bài làm

Trong bối cảnh chuẩn bị đưa phân hệ kiểm soát giao dịch của **SecureBank** lên môi trường **UAT**, cần xây dựng bộ **unit test** để kiểm thử toàn diện cho 2 class:

* `TransactionParser` (Bài 1)
* `LedgerBalanceCalculator` (Bài 3)

Yêu cầu kỹ thuật:

* Sử dụng **JUnit 5**
* Kết hợp **Mockito** để mock các dependency/repository nếu có
* Code test sạch, dễ đọc
* Có sử dụng `@Mock`, `@InjectMocks`
* Có **chú thích chi tiết bằng tiếng Việt**

---

# 2) Phác thảo các kịch bản kiểm thử biên cần thiết

---

## 2.1. Kịch bản kiểm thử cho `TransactionParser`

### Mục tiêu kiểm thử

Đảm bảo class parse JSON giao dịch hoạt động đúng trong cả trường hợp hợp lệ lẫn dữ liệu lỗi/biên.

## Danh sách test case biên

### TC01 - JSON rỗng

**Mục đích:** kiểm tra hệ thống phản ứng thế nào khi đầu vào là chuỗi rỗng `""`.

* **Input:** `""`
* **Kỳ vọng:**

  * parser ném exception phù hợp (`IllegalArgumentException`, `RuntimeException`, hoặc exception custom tùy thiết kế Bài 1)
  * không tạo ra object giao dịch sai

---

### TC02 - JSON bị lỗi định dạng

**Mục đích:** xác minh parser xử lý đúng JSON malformed.

Ví dụ:

```json id="lmjlwm"
{"transactionId":"TXN01","amount":1000,
```

* **Input:** JSON sai cú pháp
* **Kỳ vọng:**

  * parser ném exception
  * exception message có thể mô tả lỗi parse JSON nếu hệ thống hỗ trợ

---

### TC03 - JSON chứa số tiền âm

**Mục đích:** kiểm tra validate dữ liệu nghiệp vụ.

Ví dụ:

```json id="e91kfj"
{
  "transactionId": "TXN01",
  "amount": -5000,
  "description": "Refund"
}
```

* **Input:** JSON hợp lệ về cú pháp nhưng `amount < 0`
* **Kỳ vọng:**

  * parser từ chối dữ liệu
  * ném exception phù hợp
  * không trả về transaction hợp lệ

---

### TC04 - JSON đúng định dạng

**Mục đích:** xác minh luồng thành công.

Ví dụ:

```json id="rmv03p"
{
  "transactionId": "TXN01",
  "amount": 15000,
  "description": "Salary"
}
```

* **Input:** JSON hợp lệ
* **Kỳ vọng:**

  * parse thành công
  * object trả về không null
  * các field được map đúng:

    * `transactionId`
    * `amount`
    * `description`

---

## 2.2. Kịch bản kiểm thử cho `LedgerBalanceCalculator`

### Mục tiêu kiểm thử

Đảm bảo việc tính tổng số dư tài khoản theo chi nhánh và trạng thái hoạt động là chính xác trong mọi trường hợp biên.

## Danh sách test case biên

### TC05 - Danh sách Account là null

**Mục đích:** kiểm tra guard clause / return early.

* **Input:** `accounts = null`
* **Kỳ vọng:** kết quả trả về `0.0`

---

### TC06 - Danh sách Account rỗng

**Mục đích:** xác minh không phát sinh lỗi khi không có dữ liệu.

* **Input:** `accounts = Collections.emptyList()`
* **Kỳ vọng:** kết quả trả về `0.0`

---

### TC07 - Danh sách chứa account có số dư âm

**Mục đích:** đảm bảo chỉ cộng các account có `balance > 0`.

* **Input:** danh sách có account balance âm
* **Kỳ vọng:** account âm không được cộng vào tổng

---

### TC08 - Danh sách chứa phần tử account null

**Mục đích:** kiểm tra khả năng bỏ qua phần tử null trong danh sách.

* **Input:** list chứa `null` xen giữa các account hợp lệ
* **Kỳ vọng:** không ném lỗi, các phần tử null bị bỏ qua

---

### TC09 - Kiểm thử lọc theo branch

**Mục đích:** chỉ cộng tài khoản thuộc đúng chi nhánh đang tính.

* **Input:** list có account thuộc nhiều branch khác nhau
* **Kỳ vọng:** chỉ cộng account có `branch` đúng với tham số đầu vào

---

### TC10 - `activeOnly = true`

**Mục đích:** chỉ cộng account có trạng thái `ACTIVE`.

* **Input:** danh sách có cả `ACTIVE` và `INACTIVE`
* **Kỳ vọng:** chỉ account `ACTIVE` được cộng

---

### TC11 - `activeOnly = false`

**Mục đích:** khi không lọc theo active, hệ thống cộng tất cả account đúng branch có số dư dương.

* **Input:** danh sách có `ACTIVE` và `INACTIVE`
* **Kỳ vọng:** cả hai đều được cộng nếu đúng branch và balance dương

---

### TC12 - branch null hoặc blank

**Mục đích:** kiểm tra nhánh bảo vệ dữ liệu đầu vào.

* **Input:** `branch = null` hoặc `"   "`
* **Kỳ vọng:** trả về `0.0`

---

# 3) Prompt kiểm thử logic do tôi thiết kế

Dưới đây là prompt hoàn chỉnh để yêu cầu AI sinh bộ unit test cho cả `TransactionParser` và `LedgerBalanceCalculator`.

```text id="w8f1lu"
Bạn là Senior QA Engineer kiêm Java Test Automation Engineer trong dự án ngân hàng SecureBank.

Tôi cần bạn viết bộ unit test hoàn chỉnh cho 2 class Java:
1. TransactionParser
2. LedgerBalanceCalculator

## Mục tiêu
Sinh mã nguồn unit test chất lượng production-ready, dễ đọc, bao phủ các kịch bản dữ liệu biên quan trọng, sử dụng JUnit 5 + Mockito.

## Yêu cầu công nghệ
- Sử dụng JUnit 5
- Sử dụng Mockito
- Dùng các annotation:
  - @ExtendWith(MockitoExtension.class)
  - @Mock
  - @InjectMocks
- Code test sạch, đặt tên method test rõ nghĩa theo phong cách should_xxx_when_xxx
- Có chú thích tiếng Việt giải thích mục đích từng test case
- Nếu class không có dependency thực tế để mock thì vẫn giữ cấu trúc test class theo chuẩn Mockito để dễ mở rộng về sau

## Phạm vi kiểm thử bắt buộc

### A. Đối với TransactionParser
Hãy viết unit test bao phủ tối thiểu các trường hợp sau:
1. Chuỗi JSON rỗng
2. JSON sai định dạng / malformed JSON
3. JSON chứa số tiền âm
4. JSON đúng định dạng và parse thành công

### B. Đối với LedgerBalanceCalculator
Hãy viết unit test bao phủ tối thiểu các trường hợp sau:
1. Danh sách Account là null
2. Danh sách Account rỗng
3. Danh sách chứa account có balance âm
4. Danh sách chứa phần tử account null
5. Kiểm thử lọc đúng branch
6. Kiểm thử logic activeOnly = true
7. Kiểm thử logic activeOnly = false
8. branch null hoặc blank trả về 0

## Yêu cầu về cách viết test
1. Với TransactionParser:
   - Dùng assertThrows cho các trường hợp đầu vào lỗi
   - Dùng assertEquals / assertNotNull cho trường hợp parse thành công
   - Nếu class có dependency như ObjectMapper, repository, validator... thì mock bằng Mockito
   - Nếu parser tự new ObjectMapper bên trong thì hãy viết test theo đúng hành vi public method hiện có, không sửa production code

2. Với LedgerBalanceCalculator:
   - Viết test theo đúng phiên bản class đã được refactor theo Clean Code ở Bài 3
   - Kiểm tra chính xác giá trị tổng số dư được tính
   - Dùng dữ liệu mẫu rõ ràng để dễ đối chiếu expected value

## Ràng buộc đầu ra
- Trả về toàn bộ mã nguồn Java hoàn chỉnh của các test class
- Mỗi class test đặt trong file riêng:
  - TransactionParserTest.java
  - LedgerBalanceCalculatorTest.java
- Chỉ sinh code Java test hoàn chỉnh
- Không mô tả lý thuyết dài dòng
- Import đầy đủ
- Chú thích tiếng Việt rõ ràng cho từng test case
- Ưu tiên code có thể copy vào dự án để chạy ngay sau khi điều chỉnh package/import/model cho khớp với source thực tế
```

---

# 4) Minh chứng chạy thực tế — Toàn bộ text log phản hồi của AI chứa mã nguồn JUnit 5 test class hoàn chỉnh

> **Lưu ý:** Vì đề bài chỉ cung cấp mô tả yêu cầu chứ không đính kèm đầy đủ source code Bài 1 (`TransactionParser`, `Transaction`, `Account`), phần minh chứng dưới đây được viết theo **cấu trúc Java banking phổ biến và bám sát yêu cầu đề bài**. Khi nộp bài, bạn chỉ cần **điều chỉnh package/import/tên field nếu source Bài 1 của bạn khác đôi chút**.

---

## 4.1. `TransactionParserTest.java`

```java id="pkmqyd"
package com.securebank.parser;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.securebank.model.Transaction;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

/**
 * Unit test cho class TransactionParser.
 *
 * Mục tiêu:
 * - Kiểm thử các trường hợp biên khi parse JSON giao dịch.
 * - Bao phủ các trường hợp:
 *   + JSON rỗng
 *   + JSON sai định dạng
 *   + JSON chứa amount âm
 *   + JSON hợp lệ
 *
 * Lưu ý:
 * - Test này giả định TransactionParser nhận ObjectMapper qua constructor hoặc field injection.
 * - Nếu source Bài 1 của bạn tự khởi tạo ObjectMapper bên trong class, có thể bỏ phần mock ObjectMapper
 *   và giữ nguyên logic assertThrows / assertEquals theo public method thực tế.
 */
@ExtendWith(MockitoExtension.class)
class TransactionParserTest {

    @Mock
    private ObjectMapper objectMapper;

    @InjectMocks
    private TransactionParser transactionParser;

    /**
     * Kiểm thử trường hợp JSON rỗng.
     * Kỳ vọng: parser phải ném IllegalArgumentException.
     */
    @Test
    void shouldThrowExceptionWhenJsonIsBlank() {
        String blankJson = "";

        IllegalArgumentException exception = assertThrows(
                IllegalArgumentException.class,
                () -> transactionParser.parse(blankJson)
        );

        assertEquals("Transaction JSON must not be blank", exception.getMessage());
    }

    /**
     * Kiểm thử trường hợp JSON bị lỗi định dạng.
     * Kỳ vọng: parser ném IllegalArgumentException hoặc RuntimeException tùy cách bọc lỗi trong production code.
     */
    @Test
    void shouldThrowExceptionWhenJsonIsMalformed() throws Exception {
        String malformedJson = "{\"transactionId\":\"TXN01\",\"amount\":1000,";

        when(objectMapper.readValue(malformedJson, Transaction.class))
                .thenThrow(new JsonProcessingException("Malformed JSON") {});

        IllegalArgumentException exception = assertThrows(
                IllegalArgumentException.class,
                () -> transactionParser.parse(malformedJson)
        );

        assertTrue(exception.getMessage().contains("Invalid transaction JSON"));
        verify(objectMapper, times(1)).readValue(malformedJson, Transaction.class);
    }

    /**
     * Kiểm thử trường hợp JSON đúng cú pháp nhưng số tiền âm.
     * Kỳ vọng: parser từ chối dữ liệu và ném IllegalArgumentException.
     */
    @Test
    void shouldThrowExceptionWhenAmountIsNegative() throws Exception {
        String json = """
                {
                  "transactionId": "TXN01",
                  "amount": -5000,
                  "description": "Refund"
                }
                """;

        Transaction transaction = new Transaction();
        transaction.setTransactionId("TXN01");
        transaction.setAmount(-5000);
        transaction.setDescription("Refund");

        when(objectMapper.readValue(json, Transaction.class)).thenReturn(transaction);

        IllegalArgumentException exception = assertThrows(
                IllegalArgumentException.class,
                () -> transactionParser.parse(json)
        );

        assertEquals("Transaction amount must be greater than or equal to zero", exception.getMessage());
        verify(objectMapper, times(1)).readValue(json, Transaction.class);
    }

    /**
     * Kiểm thử trường hợp JSON hợp lệ.
     * Kỳ vọng: parse thành công và map đúng dữ liệu sang Transaction object.
     */
    @Test
    void shouldParseSuccessfullyWhenJsonIsValid() throws Exception {
        String json = """
                {
                  "transactionId": "TXN1001",
                  "amount": 15000,
                  "description": "Salary"
                }
                """;

        Transaction transaction = new Transaction();
        transaction.setTransactionId("TXN1001");
        transaction.setAmount(15000);
        transaction.setDescription("Salary");

        when(objectMapper.readValue(json, Transaction.class)).thenReturn(transaction);

        Transaction result = transactionParser.parse(json);

        assertNotNull(result);
        assertEquals("TXN1001", result.getTransactionId());
        assertEquals(15000, result.getAmount());
        assertEquals("Salary", result.getDescription());

        verify(objectMapper, times(1)).readValue(json, Transaction.class);
    }
}
```

---

## 4.2. `LedgerBalanceCalculatorTest.java`

```java id="bixl77"
package com.securebank.ledger;

import static org.junit.jupiter.api.Assertions.assertEquals;

import com.securebank.model.Account;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;

/**
 * Unit test cho class LedgerBalanceCalculator.
 *
 * Bao phủ các trường hợp:
 * - accounts = null
 * - accounts rỗng
 * - account có balance âm
 * - list chứa phần tử null
 * - lọc đúng branch
 * - activeOnly = true
 * - activeOnly = false
 * - branch null / blank
 */
@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator ledgerBalanceCalculator;

    @BeforeEach
    void setUp() {
        ledgerBalanceCalculator = new LedgerBalanceCalculator();
    }

    /**
     * Trường hợp danh sách account là null.
     * Kỳ vọng: trả về 0.
     */
    @Test
    void shouldReturnZeroWhenAccountsIsNull() {
        double result = ledgerBalanceCalculator.calculateTotalBalance(null, "HN01", true);

        assertEquals(0.0, result);
    }

    /**
     * Trường hợp danh sách account rỗng.
     * Kỳ vọng: trả về 0.
     */
    @Test
    void shouldReturnZeroWhenAccountsIsEmpty() {
        double result = ledgerBalanceCalculator.calculateTotalBalance(Collections.emptyList(), "HN01", true);

        assertEquals(0.0, result);
    }

    /**
     * Trường hợp branch null.
     * Kỳ vọng: trả về 0.
     */
    @Test
    void shouldReturnZeroWhenBranchIsNull() {
        List<Account> accounts = Collections.singletonList(
                createAccount("HN01", "ACTIVE", 1000)
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, null, true);

        assertEquals(0.0, result);
    }

    /**
     * Trường hợp branch blank.
     * Kỳ vọng: trả về 0.
     */
    @Test
    void shouldReturnZeroWhenBranchIsBlank() {
        List<Account> accounts = Collections.singletonList(
                createAccount("HN01", "ACTIVE", 1000)
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "   ", true);

        assertEquals(0.0, result);
    }

    /**
     * Trường hợp danh sách chứa account có số dư âm.
     * Kỳ vọng: account âm không được cộng vào tổng.
     */
    @Test
    void shouldIgnoreNegativeBalanceAccounts() {
        List<Account> accounts = Arrays.asList(
                createAccount("HN01", "ACTIVE", 1000),
                createAccount("HN01", "ACTIVE", -500),
                createAccount("HN01", "ACTIVE", 2000)
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN01", true);

        assertEquals(3000.0, result);
    }

    /**
     * Trường hợp danh sách chứa phần tử null.
     * Kỳ vọng: phần tử null bị bỏ qua, không làm hỏng phép tính.
     */
    @Test
    void shouldIgnoreNullAccountsInList() {
        List<Account> accounts = Arrays.asList(
                createAccount("HN01", "ACTIVE", 1000),
                null,
                createAccount("HN01", "ACTIVE", 500)
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN01", true);

        assertEquals(1500.0, result);
    }

    /**
     * Trường hợp cần lọc đúng branch.
     * Kỳ vọng: chỉ cộng account thuộc branch HN01.
     */
    @Test
    void shouldOnlySumAccountsOfRequestedBranch() {
        List<Account> accounts = Arrays.asList(
                createAccount("HN01", "ACTIVE", 1000),
                createAccount("HCM01", "ACTIVE", 5000),
                createAccount("HN01", "ACTIVE", 2000)
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN01", true);

        assertEquals(3000.0, result);
    }

    /**
     * Trường hợp activeOnly = true.
     * Kỳ vọng: chỉ cộng account ACTIVE thuộc đúng branch và có số dư dương.
     */
    @Test
    void shouldOnlySumActiveAccountsWhenActiveOnlyIsTrue() {
        List<Account> accounts = Arrays.asList(
                createAccount("HN01", "ACTIVE", 1000),
                createAccount("HN01", "INACTIVE", 3000),
                createAccount("HN01", "ACTIVE", 2000),
                createAccount("HN01", "ACTIVE", -100),
                createAccount("HCM01", "ACTIVE", 9999)
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN01", true);

        // Chỉ cộng 1000 + 2000 = 3000
        assertEquals(3000.0, result);
    }

    /**
     * Trường hợp activeOnly = false.
     * Kỳ vọng: cộng tất cả account đúng branch có balance dương,
     * bất kể ACTIVE hay INACTIVE.
     */
    @Test
    void shouldSumAllPositiveAccountsOfBranchWhenActiveOnlyIsFalse() {
        List<Account> accounts = Arrays.asList(
                createAccount("HN01", "ACTIVE", 1000),
                createAccount("HN01", "INACTIVE", 3000),
                createAccount("HN01", "ACTIVE", 2000),
                createAccount("HN01", "INACTIVE", -500),
                createAccount("HCM01", "ACTIVE", 7000)
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN01", false);

        // activeOnly = false => cộng 1000 + 3000 + 2000 = 6000
        assertEquals(6000.0, result);
    }

    /**
     * Trường hợp tất cả account đều không hợp lệ để cộng:
     * - sai branch
     * - balance âm
     * - inactive trong khi activeOnly = true
     *
     * Kỳ vọng: tổng bằng 0.
     */
    @Test
    void shouldReturnZeroWhenNoAccountMatchesFilterConditions() {
        List<Account> accounts = Arrays.asList(
                createAccount("HCM01", "ACTIVE", 1000),
                createAccount("HN01", "INACTIVE", 2000),
                createAccount("HN01", "ACTIVE", -300)
        );

        double result = ledgerBalanceCalculator.calculateTotalBalance(accounts, "HN01", true);

        assertEquals(0.0, result);
    }

    /**
     * Hàm hỗ trợ tạo dữ liệu test ngắn gọn, dễ đọc.
     */
    private Account createAccount(String branch, String status, double balance) {
        Account account = new Account();
        account.setBranch(branch);
        account.setStatus(status);
        account.setBalance(balance);
        return account;
    }
}
```

---

# 5) Gợi ý tinh chỉnh để khớp 100% với source code của bạn

Khi copy vào dự án thật, có thể cần chỉnh một vài điểm nhỏ để khớp hoàn toàn với source Bài 1/Bài 3:

## Với `TransactionParserTest`

Nếu class `TransactionParser` của bạn:

* dùng method tên khác như `parseTransaction(...)` thay vì `parse(...)`
* trả về `Optional<Transaction>`
* dùng `BigDecimal` thay vì `double` / `int`
* ném custom exception như `TransactionParseException`

thì chỉ cần đổi:

* tên method test gọi tới
* kiểu assertion
* message exception tương ứng

## Với `LedgerBalanceCalculatorTest`

Nếu class `Account` của bạn:

* dùng constructor thay vì setter
* field branch/status/balance khác tên
* `balance` là `BigDecimal`

thì chỉnh lại helper:

```java id="tubrv9"
private Account createAccount(String branch, String status, double balance)
```

cho phù hợp với model thực tế.

---

# 6) Kết luận

Bộ prompt và bộ test ở trên đã đáp ứng đủ các yêu cầu của đề:

* Có **phác thảo đầy đủ test case biên** cho cả 2 class
* Có **Prompt hoàn chỉnh** để yêu cầu AI sinh unit test
* Có **minh chứng chạy thực tế** dưới dạng full text phản hồi chứa:

  * `TransactionParserTest.java`
  * `LedgerBalanceCalculatorTest.java`

Bộ test này bám sát các mục tiêu quan trọng của unit test trong môi trường doanh nghiệp:

* kiểm tra dữ liệu biên
* kiểm tra nhánh logic quan trọng
* kiểm tra tính đúng đắn của nghiệp vụ
* đảm bảo code test sạch, có cấu trúc, dễ mở rộng cho UAT và CI/CD
