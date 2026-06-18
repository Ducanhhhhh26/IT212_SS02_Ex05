Ý đồ thiết kế quy trình 2 bước (Mô hình "Maker - Checker")
Quy trình 2 bước này áp dụng kỹ thuật Red Teaming (Phản biện độc lập) trong kỹ nghệ Prompt. Thông thường, nếu yêu cầu AI viết code và tự tìm lỗi trong cùng một phiên hội thoại hoặc cùng một prompt, AI thường mắc "thiên kiến xác nhận" (Confirmation Bias) – nó sẽ có xu hướng bảo vệ đoạn code do chính nó vừa viết ra và bỏ qua các lỗi logic.

Bằng cách tách bạch hai vai trò: Kỹ sư lập trình (Maker) và Chuyên gia kiểm thử (Checker) qua hai prompt riêng biệt, chúng ta ép AI phải thay đổi góc nhìn, khắt khe hơn và tập trung hoàn toàn vào việc tìm kiếm các lỗ hổng (edge cases, thread-safety, performance) để đưa ra bản đánh giá khách quan nhất trước khi tái cấu trúc.

Bước 1: Prompt sinh mã nguồn (Code Generation Prompt)
Prompt: > Đóng vai trò là một Java Backend Developer. Hãy viết một class TicketValidator để kiểm tra tính hợp lệ của mã vé xe khách (Ticket Code) cho hệ thống "GreenBus".

Quy tắc nghiệp vụ:

Bắt đầu bằng tiền tố: BUS-

Theo sau là 2 ký tự chữ cái in hoa đại diện cho tỉnh thành (Ví dụ: HN, SG).

Tiếp theo là dấu gạch ngang - và đúng 6 chữ số biểu diễn ngày đi theo định dạng YYMMDD.

Ngày đi xe bắt buộc phải lớn hơn hoặc bằng ngày hiện tại của hệ thống.

Yêu cầu kỹ thuật:

Xây dựng hàm boolean isValid(String ticketCode).

Phải xử lý chặt chẽ các trường hợp lỗi biên: mã vé truyền vào là null hoặc rỗng, định dạng ngày tháng không có thực (như 261332 - tháng 13 ngày 32), hoặc ngày đi nằm trong quá khứ.

Cung cấp mã nguồn dễ đọc và một hàm main để chạy thử nghiệm.

Bước 2: Prompt kiểm chứng độc lập (AI Auditing Prompt)
Prompt:
Cảm ơn bạn. Bây giờ, hãy rũ bỏ vai trò lập trình viên. Đóng vai trò là một Chuyên gia Kiểm thử Bảo mật và Hiệu năng (Senior QA & Security Auditor).

Nhiệm vụ của bạn là rà soát khắt khe đoạn mã TicketValidator vừa được sinh ra để tìm ra các lỗi chí mạng có thể làm sập hệ thống trên môi trường Production. Hãy soi xét kỹ các khía cạnh sau:

Có lỗi NullPointerException hoặc StringIndexOutOfBoundsException nếu tôi truyền vào một chuỗi quá ngắn (ví dụ: "BUS-H") không?

Các class xử lý ngày tháng (như Date hay SimpleDateFormat) có đảm bảo an toàn luồng (Thread-safe) trong môi trường Web đa luồng không?

Cách so sánh ngày tháng có đang bị ảnh hưởng bởi Múi giờ (Timezone) của máy chủ hệ thống không?

Logic có bị nhầm lẫn khi cắt chuỗi năm YY dẫn đến hiểu lầm thế kỷ (19xx thay vì 20xx) không?

Yêu cầu: Chỉ báo cáo các lỗ hổng tìm thấy và đề xuất công nghệ chuẩn xác hơn để thay thế (Ví dụ: java.time). KHÔNG viết lại toàn bộ code ngay lúc này.

Minh chứng thực tế (Log hội thoại mô phỏng)
1. Mã nguồn Java sinh ra lần đầu (Kết quả từ Bước 1)
Java
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;

public class TicketValidator {
    
    // VẤN ĐỀ TIỀM ẨN: SimpleDateFormat không thread-safe
    private static final SimpleDateFormat sdf = new SimpleDateFormat("yyMMdd");

    public static boolean isValid(String ticketCode) {
        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        // VẤN ĐỀ TIỀM ẨN: Lỗi IndexOutOfBounds nếu ticketCode.length() < 14
        if (!ticketCode.startsWith("BUS-")) return false;
        
        String cityCode = ticketCode.substring(4, 6);
        if (!cityCode.matches("[A-Z]{2}")) return false;
        
        if (ticketCode.charAt(6) != '-') return false;

        String dateStr = ticketCode.substring(7);
        if (dateStr.length() != 6 || !dateStr.matches("\\d{6}")) return false;

        try {
            sdf.setLenient(false);
            Date travelDate = sdf.parse(dateStr);
            Date currentDate = new Date(); // Lấy ngày giờ hiện tại có cả Giây/Phút
            
            // VẤN ĐỀ TIỀM ẨN: So sánh Date gốc sẽ tính cả giờ/phút/giây, dễ sai lệch logic ngày
            if (travelDate.before(currentDate)) {
                return false; 
            }
            return true;
        } catch (ParseException e) {
            return false;
        }
    }
}
2. Phần AI tự kiểm duyệt chỉ ra lỗi (Kết quả từ Bước 2)
[AI Auditor Report]
Sau khi rà soát mã nguồn, tôi phát hiện 4 lỗ hổng nghiêm trọng:

Lỗi Thread-Safety (Nghiêm trọng): Class đang dùng private static final SimpleDateFormat sdf. Trong môi trường đa luồng (như Spring Boot), nhiều user gọi hàm isValid cùng lúc sẽ gây race condition, dẫn đến ParseException sai lệch hoàn toàn.

Lỗi So sánh Thời gian (Logic Error): currentDate chứa cả giờ/phút/giây. Nếu một vé đi vào ngày hôm nay (260618), biến travelDate sẽ được parse là 2026-06-18 00:00:00. Nếu chạy hàm này lúc 15:35:36, travelDate.before(currentDate) sẽ trả về true (tức là vé bị coi là quá khứ và không hợp lệ), điều này sai quy tắc nghiệp vụ.

Rủi ro Ngoại lệ (Runtime Exception): Việc dùng substring mà không kiểm tra độ dài tổng thể của ticketCode từ ban đầu dễ dẫn đến StringIndexOutOfBoundsException nếu người dùng nhập mã dị dạng.

Thiếu xử lý Múi giờ (Timezone): Hệ thống không ấn định múi giờ. Nếu server đặt ở UTC nhưng khách hàng ở Việt Nam, logic ngày "hiện tại" sẽ bị lệch.

Đề xuất: Thay thế cấu trúc cũ bằng Regular Expression (Regex) để validate format ngay từ đầu và chuyển sang sử dụng API hiện đại java.time.LocalDate kết hợp DateTimeFormatter.

3. Mã nguồn Java tối ưu cuối cùng (Sau khi tiếp thu kiểm duyệt)
Java
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.format.ResolverStyle;
import java.util.regex.Pattern;

public class TicketValidator {

    // Regex gộp xử lý kiểm tra độ dài, tiền tố, mã tỉnh và chuỗi ngày
    private static final Pattern TICKET_PATTERN = Pattern.compile("^BUS-[A-Z]{2}-\\d{6}$");
    
    // Sử dụng DateTimeFormatter (Thread-safe) và bật Strict Mode để chặn ngày 32, tháng 13
    private static final DateTimeFormatter DATE_FORMATTER = DateTimeFormatter.ofPattern("uuMMdd")
            .withResolverStyle(ResolverStyle.STRICT);

    /**
     * Kiểm tra tính hợp lệ của mã vé xe GreenBus
     * @param ticketCode Mã vé đầu vào (VD: BUS-HN-260620)
     * @return true nếu hợp lệ, false nếu vi phạm bất kỳ quy tắc nào
     */
    public static boolean isValid(String ticketCode) {
        // 1. Chặn null và kiểm tra cấu trúc cơ bản ngay lập tức, chống IndexOutOfBounds
        if (ticketCode == null || !TICKET_PATTERN.matcher(ticketCode).matches()) {
            return false;
        }

        // 2. Trích xuất chuỗi ngày tháng
        String dateStr = ticketCode.substring(7, 13);

        try {
            // 3. Phân tích chuỗi thành LocalDate
            LocalDate travelDate = LocalDate.parse(dateStr, DATE_FORMATTER);

            // 4. Lấy ngày hiện tại theo đúng múi giờ hệ thống (Việt Nam)
            // Lọc bỏ yếu tố Giờ/Phút/Giây để so sánh chính xác mốc ngày
            LocalDate currentDate = LocalDate.now(ZoneId.of("Asia/Ho_Chi_Minh"));

            // 5. Ngày đi không được nhỏ hơn ngày hiện tại
            return !travelDate.isBefore(currentDate);

        } catch (DateTimeParseException e) {
            // Bắt lỗi các ngày không có thực (VD: 260230 - 30/02/2026)
            return false;
        }
    }

    public static void main(String[] args) {
        System.out.println("--- Kiểm thử TicketValidator ---");
        System.out.println("Hợp lệ (Tương lai): " + isValid("BUS-HN-261231")); // true
        System.out.println("Lỗi ngày quá khứ: " + isValid("BUS-SG-200101")); // false
        System.out.println("Lỗi tháng 13: " + isValid("BUS-DN-261301")); // false
        System.out.println("Lỗi chuỗi dị dạng: " + isValid("BUS-H")); // false
    }
}