1. Đáp án lựa chọn
   Đáp án đúng: B

2. Phân tích lý do Phương án B tối ưu nhất
   Phương án B tuân thủ hoàn hảo các nguyên tắc của Prompt Engineering để áp dụng vào kiểm thử phần mềm nhờ các yếu tố sau:

Thiết lập vai trò rõ ràng (Role Prompting): Chỉ định AI đóng vai trò là một "chuyên gia kiểm thử phần mềm (Senior QA Engineer)". Điều này giúp định hình tư duy của AI, tập trung vào tính nghiêm ngặt, bao phủ (coverage) và tuân thủ các best practices trong kiểm thử.

Bối cảnh và Ràng buộc cụ thể (Context & Constraints): Prompt chỉ rõ công nghệ cần dùng là JUnit 5, Assertions, và đặc biệt là phương pháp Parameterized Test (@ParameterizedTest, @ValueSource).

Định hướng kiểm thử kỹ lưỡng các trường hợp biên (Edge Cases): Thay vì để AI tự đoán, prompt đã liệt kê chi tiết các kịch bản biên cần kiểm tra (mật khẩu null, rỗng, khoảng trắng, độ dài biên 7 và 21 ký tự, thiếu từng điều kiện thành phần). Điều này đảm bảo bộ test case sinh ra không bị sót lỗi logic.

Yêu cầu đầu ra rõ ràng: Yêu cầu định dạng cụ thể bao gồm mã nguồn Java hoàn chỉnh và giải thích bằng tiếng Việt, giúp người dùng dễ dàng đọc hiểu và áp dụng trực tiếp vào dự án.

3. Phân tích lý do loại trừ các phương án còn lại
   Phương án A: Loại
   Nhược điểm: Quá chung chung và mơ hồ (Vague prompt).

Hệ quả: AI sẽ sinh ra các test case rất cơ bản, ngẫu nhiên và thiếu đi tính bao phủ logic. Nó có thể viết theo kiểu JUnit 4 truyền thống, không áp dụng Parameterized Test như yêu cầu của đề bài, và bỏ sót các trường hợp biên phức tạp như chuỗi null, khoảng trắng hay độ dài cận biên (7 và 21 ký tự).

Phương án C: Loại
Nhược điểm: Sai lệch hoàn toàn về mặt tư duy phát triển phần mềm (Anti-pattern).

Hệ quả: * Thứ nhất: Rút ngắn Regex không đồng nghĩa với việc mã nguồn không có lỗi logic. Regex càng ngắn và phức tạp thì càng khó bảo trì và dễ sai sót.

Thứ hai: Việc "không phải viết unit test" là một tư duy cực kỳ nguy hiểm trong công nghệ phần mềm. Unit test là bắt buộc để đảm bảo hệ thống chạy đúng và không bị lỗi (regression) khi nâng cấp sau này. Prompt này né tránh việc giải quyết bài toán cốt lõi.

4. Mã nguồn JUnit 5 hoàn chỉnh sinh bởi Prompt B
   Dưới đây là mã nguồn của class PasswordValidatorTest được thiết kế chuẩn xác, bao phủ toàn bộ các trường hợp biên theo yêu cầu nghiêm ngặt của Phương án B:

Java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

/**
* Class kiểm thử PasswordValidator sử dụng JUnit 5 Parameterized Test.
* Đảm bảo bao phủ toàn bộ các trường hợp biên (Edge Cases).
  */
  class PasswordValidatorTest {

  // Giả định lớp PasswordValidator có phương thức static isValid(String password)
  // Nếu là phương thức thực thể, ta sẽ khởi tạo object trong bộ test.

  @ParameterizedTest
  @ValueSource(strings = {
  "Abcd@123",       // Vừa đủ độ dài tối thiểu (8 ký tự), hợp lệ
  "StrongPass#2026", // Thỏa mãn tất cả các điều kiện, hợp lệ
  "A@1bC$2dE#3fG*4hI$5j" // Vừa đủ độ dài tối đa (20 ký tự), hợp lệ
  })
  @DisplayName("Gặp mật khẩu hợp lệ - Kết quả mong đợi: TRUE")
  void testValidPasswords(String password) {
  assertTrue(PasswordValidator.isValid(password),
  String.format("Mật khẩu hợp lệ nhưng bị đánh giá sai: %s", password));
  }

  @ParameterizedTest
  @NullAndEmptySource // Kiểm thử trường hợp mật khẩu là null và chuỗi rỗng ""
  @ValueSource(strings = {
  "   ",           // Chuỗi chỉ chứa khoảng trắng
  "Ab@1 abc"       // Mật khẩu chứa khoảng trắng bên trong
  })
  @DisplayName("Biên rỗng, Null và Khoảng trắng - Kết quả mong đợi: FALSE")
  void testEmptyAndWhitespacePasswords(String password) {
  assertFalse(PasswordValidator.isValid(password),
  String.format("Mật khẩu null/rỗng/khoảng trắng phải bị từ chối: %s", password));
  }

  @ParameterizedTest
  @ValueSource(strings = {
  "Ab@1234",  // Độ dài biên dưới thiếu: 7 ký tự (Yêu cầu từ 8-20)
  "A@1bC$2dE#3fG*4hI$5jK" // Độ dài biên trên thừa: 21 ký tự
  })
  @DisplayName("Biên độ dài (Quá ngắn hoặc Quá dài) - Kết quả mong đợi: FALSE")
  void testLengthEdgeCases(String password) {
  assertFalse(PasswordValidator.isValid(password),
  String.format("Mật khẩu sai độ dài biên phải bị từ chối: %s", password));
  }

  @ParameterizedTest
  @ValueSource(strings = {
  "abcdef@1",    // Thiếu chữ HOA (Uppercase)
  "ABCDEF@1",    // Thiếu chữ thường (Lowercase)
  "Abcdefgh@",   // Thiếu chữ số (Digit)
  "Abcdefg12"    // Thiếu ký tự đặc biệt (Special Character)
  })
  @DisplayName("Thiếu các thành phần bắt buộc - Kết quả mong đợi: FALSE")
  void testMissingRequiredComponents(String password) {
  assertFalse(PasswordValidator.isValid(password),
  String.format("Mật khẩu thiếu thành phần bắt buộc phải bị từ chối: %s", password));
  }
  }
  Giải thích mã nguồn:
  @ParameterizedTest & @ValueSource: Giúp chạy một phương thức kiểm thử nhiều lần với các tập dữ liệu đầu vào khác nhau. Tránh việc phải viết lặp đi lặp lại hàm assertEquals hay assertFalse cho từng chuỗi, làm code gọn gàng, sạch sẽ.

@NullAndEmptySource: Một tính năng rất mạnh của JUnit 5 hỗ trợ truyền cả giá trị null và chuỗi rỗng "" vào test case chỉ với một annotation, bao phủ trực tiếp lỗi NullPointerException.

Chia nhóm kiểm thử rõ ràng: Chia bộ dữ liệu thành 4 nhóm tương ứng với các hàm test: Hợp lệ, Rỗng/Null, Sai độ dài biên (7 và 21), và Thiếu điều kiện đặc tả. Việc chia tách này giúp lập trình viên khi nhìn vào kết quả Test Report sẽ biết ngay logic nào của PasswordValidator đang bị chạy sai.