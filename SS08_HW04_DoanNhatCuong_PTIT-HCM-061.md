# BÀI 4: Thực hành Viết Unit Test

## 1. Phác thảo kịch bản kiểm thử biên cần thiết

### Với TransactionParser:
| # | Kịch bản | Kết quả kỳ vọng |
|---|----------|-----------------|
| 1 | JSON null hoặc rỗng | Trả về List rỗng, không ném exception |
| 2 | JSON lỗi cú pháp (thiếu `}`) | Trả về List rỗng, ghi log error |
| 3 | JSON có 1 phần tử amount âm (-100) | List trỗng (phần tử bị bỏ qua) |
| 4 | JSON có status = "PENDING" (không hợp lệ) | List rỗng (phần tử bị bỏ qua) |
| 5 | JSON đúng định dạng, hợp lệ | Trả về List 1 phần tử TransactionDTO đúng |
| 6 | JSON hỗn hợp 2 hợp lệ + 3 lỗi | Trả về List 2 phần tử |

### Với LedgerBalanceCalculator:
| # | Kịch bản | Kết quả kỳ vọng |
|---|----------|-----------------|
| 1 | accounts = null | Trả về 0.0 |
| 2 | accounts = danh sách rỗng | Trả về 0.0 |
| 3 | Có tài khoản branch khác | Không được tính vào tổng |
| 4 | activeOnly=true, tài khoản INACTIVE | Không được tính |
| 5 | Tài khoản có balance âm | Không được tính |
| 6 | activeOnly=false, tài khoản INACTIVE balance dương | Được tính vào tổng |

## 2. Nội dung Prompt kiểm thử logic

```text
Hãy đóng vai trò là một Senior QA Engineer với chuyên môn viết unit test theo TDD.

Nhiệm vụ: Viết bộ JUnit 5 unit test toàn diện cho 2 class sau: TransactionParser và LedgerBalanceCalculator (mã nguồn đã được cung cấp ở trên).

Ràng buộc kỹ thuật:
- Sử dụng JUnit 5 + Mockito (@Mock, @InjectMocks, @ExtendWith(MockitoExtension.class)).
- Mỗi test case phải có tên phương thức mô tả rõ kịch bản theo pattern: methodName_ShouldExpectedBehavior_WhenCondition.
- Phải bao phủ ĐẦY ĐỦ các trường hợp biên được liệt kê.
- Có chú thích giải thích ý nghĩa từng test case bằng tiếng Việt.
- Sử dụng @ParameterizedTest khi có nhiều ca đầu vào tương tự nhau.
- Code JUnit 5 phải sạch, không lặp lại logic setup.
```

## 3. Minh chứng chạy thực tế (Kết quả từ AI)

**[AI Response]**

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.*;
import org.junit.jupiter.api.extension.ExtendWith;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

// =====================================================================
// TEST CLASS 1: TransactionParser
// =====================================================================
@ExtendWith(MockitoExtension.class)
public class TransactionParserTest {

    @InjectMocks
    private TransactionParser transactionParser;

    // -- Ca 1: JSON null -> trả về list rỗng, không ném exception --
    @Test
    void parseTransactions_ShouldReturnEmptyList_WhenInputIsNull() {
        List<TransactionDTO> result = transactionParser.parseTransactions(null);
        assertNotNull(result, "Kết quả không được null");
        assertTrue(result.isEmpty(), "Kết quả phải là list rỗng khi đầu vào null");
    }

    // -- Ca 2: JSON rỗng -> trả về list rỗng --
    @Test
    void parseTransactions_ShouldReturnEmptyList_WhenInputIsBlank() {
        List<TransactionDTO> result = transactionParser.parseTransactions("   ");
        assertTrue(result.isEmpty(), "Kết quả phải là list rỗng khi đầu vào là chuỗi trắng");
    }

    // -- Ca 3: JSON lỗi cú pháp -> trả về list rỗng, không crash --
    @Test
    void parseTransactions_ShouldReturnEmptyList_WhenJsonIsMalformed() {
        String malformedJson = "[{\"id\": \"TXN001\", \"amount\": 100"; // Thiếu dấu đóng
        List<TransactionDTO> result = transactionParser.parseTransactions(malformedJson);
        assertTrue(result.isEmpty(), "Phải trả về list rỗng khi JSON bị lỗi cú pháp");
    }

    // -- Ca 4: Nhiều loại dữ liệu lỗi biên -> tất cả bị bỏ qua --
    @ParameterizedTest(name = "JSON không hợp lệ [{0}] phải bị bỏ qua")
    @ValueSource(strings = {
        "[{\"id\": \"\",      \"amount\": 200, \"status\": \"SUCCESS\", \"transactionDate\": \"2026-07-13T10:00:00\"}]",  // id rỗng
        "[{\"id\": \"T001\",  \"amount\": -50, \"status\": \"SUCCESS\", \"transactionDate\": \"2026-07-13T10:00:00\"}]",  // amount âm
        "[{\"id\": \"T002\",  \"amount\": 300, \"status\": \"PENDING\", \"transactionDate\": \"2026-07-13T10:00:00\"}]"   // status không hợp lệ
    })
    void parseTransactions_ShouldReturnEmptyList_WhenTransactionIsInvalid(String invalidJson) {
        List<TransactionDTO> result = transactionParser.parseTransactions(invalidJson);
        assertTrue(result.isEmpty(), "Giao dịch không hợp lệ phải bị bỏ qua");
    }

    // -- Ca 5: JSON hợp lệ -> trả về đúng 1 TransactionDTO --
    @Test
    void parseTransactions_ShouldReturnOneDTO_WhenJsonIsValid() {
        String validJson = "[{\"id\": \"TXN001\", \"amount\": 500.0, \"status\": \"SUCCESS\", \"transactionDate\": \"2026-07-13T10:00:00\"}]";
        List<TransactionDTO> result = transactionParser.parseTransactions(validJson);
        assertEquals(1, result.size(), "Phải có đúng 1 giao dịch hợp lệ");
        assertEquals("TXN001", result.get(0).id());
        assertEquals(500.0, result.get(0).amount());
        assertEquals("SUCCESS", result.get(0).status());
    }

    // -- Ca 6: Hỗn hợp hợp lệ và lỗi -> chỉ trả về các phần tử hợp lệ --
    @Test
    void parseTransactions_ShouldReturnOnlyValidDTOs_WhenJsonIsMixed() {
        String mixedJson = """
            [
              {"id": "TXN001", "amount": 500.0, "status": "SUCCESS", "transactionDate": "2026-07-13T10:00:00"},
              {"id": "",       "amount": 200.0, "status": "SUCCESS", "transactionDate": "2026-07-13T11:00:00"},
              {"id": "TXN003", "amount": 750.0, "status": "FAILED",  "transactionDate": "2026-07-13T12:00:00"}
            ]""";
        List<TransactionDTO> result = transactionParser.parseTransactions(mixedJson);
        assertEquals(2, result.size(), "Chỉ 2 trong 3 phần tử là hợp lệ");
    }
}

// =====================================================================
// TEST CLASS 2: LedgerBalanceCalculator
// =====================================================================
@ExtendWith(MockitoExtension.class)
public class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    private Account makeAccount(String branch, String status, double balance) {
        Account a = new Account();
        a.setBranch(branch);
        a.setStatus(status);
        a.setBalance(balance);
        return a;
    }

    // -- Ca 1: Danh sách accounts null -> trả về 0.0 --
    @Test
    void calculateBranchBalance_ShouldReturnZero_WhenAccountsIsNull() {
        double result = calculator.calculateBranchBalance(null, "HCM", false);
        assertEquals(0.0, result, "Danh sách null phải trả về 0");
    }

    // -- Ca 2: Danh sách accounts rỗng -> trả về 0.0 --
    @Test
    void calculateBranchBalance_ShouldReturnZero_WhenAccountsIsEmpty() {
        double result = calculator.calculateBranchBalance(List.of(), "HCM", false);
        assertEquals(0.0, result, "Danh sách rỗng phải trả về 0");
    }

    // -- Ca 3: Tài khoản branch khác không được tính --
    @Test
    void calculateBranchBalance_ShouldExclude_WhenAccountHasDifferentBranch() {
        List<Account> accounts = List.of(
            makeAccount("HN", "ACTIVE", 1000.0),  // Chi nhánh khác
            makeAccount("HCM", "ACTIVE", 500.0)   // Đúng chi nhánh
        );
        double result = calculator.calculateBranchBalance(accounts, "HCM", false);
        assertEquals(500.0, result, "Chỉ tính tài khoản đúng chi nhánh HCM");
    }

    // -- Ca 4: activeOnly=true, tài khoản INACTIVE không được tính --
    @Test
    void calculateBranchBalance_ShouldExcludeInactive_WhenActiveOnlyIsTrue() {
        List<Account> accounts = List.of(
            makeAccount("HCM", "INACTIVE", 2000.0),
            makeAccount("HCM", "ACTIVE", 800.0)
        );
        double result = calculator.calculateBranchBalance(accounts, "HCM", true);
        assertEquals(800.0, result, "Khi activeOnly=true, chỉ tính tài khoản ACTIVE");
    }

    // -- Ca 5: Tài khoản có balance âm không được tính --
    @Test
    void calculateBranchBalance_ShouldExclude_WhenBalanceIsNegative() {
        List<Account> accounts = List.of(
            makeAccount("HCM", "ACTIVE", -500.0),
            makeAccount("HCM", "ACTIVE", 1200.0)
        );
        double result = calculator.calculateBranchBalance(accounts, "HCM", false);
        assertEquals(1200.0, result, "Tài khoản số dư âm phải bị loại trừ");
    }

    // -- Ca 6: activeOnly=false, tài khoản INACTIVE balance dương vẫn được tính --
    @Test
    void calculateBranchBalance_ShouldIncludeInactive_WhenActiveOnlyIsFalse() {
        List<Account> accounts = List.of(
            makeAccount("HCM", "INACTIVE", 3000.0),
            makeAccount("HCM", "ACTIVE", 1000.0)
        );
        double result = calculator.calculateBranchBalance(accounts, "HCM", false);
        assertEquals(4000.0, result, "Khi activeOnly=false, tài khoản INACTIVE balance dương vẫn được tính");
    }
}
```
