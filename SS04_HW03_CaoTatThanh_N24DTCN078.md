BÀI 3: Đọc hiểu & Dò lỗi qua Prompt
Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code
1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu
Đoạn mã ReportGenerator ban đầu tuy có thể chạy được trong một số trường hợp đơn giản, nhưng nếu đưa vào dự án lớn thì tiềm ẩn nhiều rủi ro về bảo trì, mở rộng và vận hành. Các lỗi nghiêm trọng gồm:

1.1. Vi phạm nguyên tắc SRP - Single Responsibility Principle
Class ReportGenerator đang làm quá nhiều nhiệm vụ trong một phương thức duy nhất:

Đọc dữ liệu từ file.
Phân tích từng dòng dữ liệu.
Kiểm tra trạng thái đơn hàng.
Tính tổng tiền.
Ghi báo cáo ra file.
In log ra màn hình.
Điều này khiến code khó kiểm thử, khó mở rộng và khó sửa lỗi. Nếu sau này muốn đổi nguồn dữ liệu từ file sang database hoặc đổi định dạng báo cáo từ .txt sang .csv, toàn bộ phương thức gen() sẽ phải sửa lại.

1.2. Đặt tên biến không rõ nghĩa
Các biến như f, out, r, l, t, p, w quá ngắn và không thể hiện đúng ý nghĩa. Người đọc phải tự suy đoán:

f là input file.
out là output file.
t là tổng tiền.
p là mảng dữ liệu sau khi split.
Trong dự án doanh nghiệp, tên biến cần rõ ràng như inputFilePath, outputFilePath, totalAmount, orderFields, completedOrderIds.

1.3. Không kiểm tra dữ liệu đầu vào
Phương thức gen(String f, String out) không kiểm tra:

Đường dẫn file input có null hay không.
Đường dẫn file output có null hay không.
Chuỗi đường dẫn có rỗng hay không.
File có tồn tại hay không.
Nếu truyền dữ liệu không hợp lệ, chương trình có thể lỗi ngay lập tức.

1.4. Xử lý ngoại lệ không an toàn
Phương thức khai báo throws Exception, đây là cách xử lý quá chung chung. Người gọi không biết chính xác lỗi có thể là:

IOException khi đọc/ghi file.
NumberFormatException khi số tiền không đúng định dạng.
ArrayIndexOutOfBoundsException khi dòng dữ liệu thiếu cột.
Ngoài ra, nếu một dòng dữ liệu bị lỗi, chương trình có thể bị sập toàn bộ thay vì bỏ qua dòng sai và tiếp tục xử lý các dòng còn lại.

1.5. Quản lý tài nguyên chưa tốt
Code dùng BufferedReader và PrintWriter nhưng đóng thủ công bằng close(). Nếu xảy ra exception trước khi gọi close(), tài nguyên file có thể không được giải phóng. Cách tốt hơn là dùng try-with-resources.

1.6. Hardcode giá trị nghiệp vụ
Đoạn code hardcode các giá trị:

Trạng thái COMPLETED.
Mức tiền tối thiểu 100.
Dấu phân cách ,.
Format báo cáo Total: và Order ID:.
Các giá trị này nên được đưa thành hằng số, cấu hình hoặc tham số truyền vào để dễ thay đổi.

1.7. Không có logging chuyên nghiệp
Code dùng:

System.out.println("Done processing " + f);
Trong dự án Spring Boot, cách này không phù hợp vì không hỗ trợ phân cấp log, không quản lý được output log theo môi trường và không dễ tích hợp với hệ thống giám sát. Nên dùng Lombok @Slf4j.

1.8. Dùng double để tính tiền
double có thể gây sai số khi xử lý tiền tệ. Trong dự án thực tế, nên dùng BigDecimal. Tuy nhiên, trong bài này yêu cầu chính tập trung vào Clean Code, Robustness và Logging, nên phần code tối ưu sẽ dùng BigDecimal để an toàn hơn.

2. Chuỗi Prompt Cải tiến đầu ra nâng cao gồm 3 vòng
Vòng 1: Robustness
Prompt vòng 1
Hãy đóng vai trò là một Java Developer chuyên xử lý mã nguồn cũ. Tôi có một class ReportGenerator dùng để đọc file đơn hàng, tính tổng tiền và ghi báo cáo. Đoạn code hiện tại có thể bị lỗi khi dữ liệu đầu vào null, rỗng hoặc khi file chứa dòng dữ liệu sai định dạng.

Nhiệm vụ của bạn ở vòng 1 là cải thiện độ bền vững của mã nguồn, chưa cần tách class quá nhiều.

Yêu cầu cụ thể:
1. Kiểm tra inputFilePath và outputFilePath không được null hoặc rỗng.
2. Dùng try-with-resources khi đọc và ghi file.
3. Xử lý IOException an toàn khi đọc/ghi file.
4. Khi đọc từng dòng, nếu dòng bị thiếu cột, amount không parse được, hoặc dữ liệu không hợp lệ thì bỏ qua dòng đó, không làm sập toàn bộ chương trình.
5. Thay vì throws Exception chung chung, hãy dùng exception cụ thể hơn hoặc ghi chú rõ lỗi.
6. Giữ nguyên nghiệp vụ hiện tại: chỉ lấy đơn hàng có status COMPLETED và amount > 100.

Hãy trả về mã Java đã cải tiến và giải thích ngắn gọn các lỗi đã xử lý.
Vòng 2: Clean Code & SRP
Prompt vòng 2
Tiếp tục từ mã nguồn đã cải tiến ở vòng 1. Bây giờ hãy refactor theo tiêu chuẩn Clean Code và nguyên tắc SRP - Single Responsibility Principle.

Yêu cầu:
1. Tách trách nhiệm rõ ràng thành các phương thức hoặc class riêng:
   - Đọc dữ liệu đơn hàng từ file.
   - Parse từng dòng dữ liệu thành đối tượng OrderRecord.
   - Lọc các đơn hàng hợp lệ.
   - Tính tổng tiền và danh sách mã đơn hàng.
   - Ghi báo cáo ra file.
2. Đổi tên biến rõ nghĩa theo chuẩn camelCase.
3. Tránh dùng biến viết tắt như f, out, r, l, t, p, temp.
4. Dùng BigDecimal cho dữ liệu tiền tệ thay vì double.
5. Dùng hằng số hoặc tham số cho các giá trị như status COMPLETED và minimum amount.
6. Code phải dễ đọc, dễ test, dễ mở rộng.

Hãy trả về mã Java sau khi refactor và giải thích ngắn gọn cấu trúc mới.
Vòng 3: Logging & Context Tuning
Prompt vòng 3
Tiếp tục từ mã nguồn đã refactor ở vòng 2. Hãy tinh chỉnh mã nguồn theo hướng production-ready cho dự án Spring Boot.

Yêu cầu:
1. Tích hợp Lombok @Slf4j để thay thế toàn bộ System.out.println().
2. Ghi log ở mức INFO khi bắt đầu xử lý file, khi ghi báo cáo thành công và khi hoàn tất.
3. Ghi log ở mức WARN khi bỏ qua dòng dữ liệu lỗi.
4. Ghi log ở mức ERROR khi đọc hoặc ghi file thất bại.
5. Trích xuất các giá trị hardcode như status cần lọc, số tiền tối thiểu và delimiter thành tham số cấu hình hoặc truyền động qua constructor.
6. Giữ code rõ ràng, dễ bảo trì, đúng nguyên tắc Clean Code.
7. Cung cấp mã nguồn Java hoàn chỉnh gồm các class cần thiết.

Hãy trả về mã nguồn Java hoàn chỉnh sau tối ưu.
3. Mã nguồn Java hoàn chỉnh sau tối ưu do AI sinh ra
package com.speedycart.report;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.math.BigDecimal;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;
import java.util.Optional;

@Slf4j
@RequiredArgsConstructor
public class ReportGenerator {

    private final String completedStatus;
    private final BigDecimal minimumAmount;
    private final String delimiter;

    public void generateReport(String inputFilePath, String outputFilePath) {
        validateFilePath(inputFilePath, "Input file path");
        validateFilePath(outputFilePath, "Output file path");

        log.info("Starting report generation. inputFilePath={}, outputFilePath={}", inputFilePath, outputFilePath);

        try {
            List<OrderRecord> orderRecords = readOrderRecords(Path.of(inputFilePath));
            ReportSummary reportSummary = calculateReportSummary(orderRecords);
            writeReport(Path.of(outputFilePath), reportSummary);

            log.info("Report generated successfully. outputFilePath={}, totalAmount={}, totalOrders={}",
                    outputFilePath,
                    reportSummary.totalAmount(),
                    reportSummary.completedOrderIds().size());
        } catch (IOException exception) {
            log.error("Failed to generate report. inputFilePath={}, outputFilePath={}",
                    inputFilePath,
                    outputFilePath,
                    exception);
            throw new ReportGenerationException("Failed to generate report", exception);
        }

        log.info("Finished processing report. inputFilePath={}", inputFilePath);
    }

    private void validateFilePath(String filePath, String fieldName) {
        if (filePath == null || filePath.trim().isEmpty()) {
            throw new IllegalArgumentException(fieldName + " must not be null or empty");
        }
    }

    private List<OrderRecord> readOrderRecords(Path inputPath) throws IOException {
        List<OrderRecord> orderRecords = new ArrayList<>();

        try (BufferedReader reader = Files.newBufferedReader(inputPath)) {
            String line;
            int lineNumber = 0;

            while ((line = reader.readLine()) != null) {
                lineNumber++;
                parseOrderLine(line, lineNumber)
                        .ifPresent(orderRecords::add);
            }
        }

        log.info("Finished reading order records. filePath={}, validRecords={}", inputPath, orderRecords.size());
        return orderRecords;
    }

    private Optional<OrderRecord> parseOrderLine(String line, int lineNumber) {
        if (line == null || line.trim().isEmpty()) {
            log.warn("Skipping empty line. lineNumber={}", lineNumber);
            return Optional.empty();
        }

        String[] fields = line.split(delimiter);

        if (fields.length < 3) {
            log.warn("Skipping invalid line because it has fewer than 3 columns. lineNumber={}, line={}",
                    lineNumber,
                    line);
            return Optional.empty();
        }

        String orderId = fields[0].trim();
        String amountText = fields[1].trim();
        String status = fields[2].trim();

        if (orderId.isEmpty()) {
            log.warn("Skipping line because orderId is empty. lineNumber={}, line={}", lineNumber, line);
            return Optional.empty();
        }

        try {
            BigDecimal amount = new BigDecimal(amountText);
            return Optional.of(new OrderRecord(orderId, amount, status));
        } catch (NumberFormatException exception) {
            log.warn("Skipping line because amount is invalid. lineNumber={}, amount={}, line={}",
                    lineNumber,
                    amountText,
                    line);
            return Optional.empty();
        }
    }

    private ReportSummary calculateReportSummary(List<OrderRecord> orderRecords) {
        Objects.requireNonNull(orderRecords, "orderRecords must not be null");

        BigDecimal totalAmount = BigDecimal.ZERO;
        List<String> completedOrderIds = new ArrayList<>();

        for (OrderRecord orderRecord : orderRecords) {
            if (isQualifiedOrder(orderRecord)) {
                totalAmount = totalAmount.add(orderRecord.amount());
                completedOrderIds.add(orderRecord.orderId());
            }
        }

        return new ReportSummary(totalAmount, completedOrderIds);
    }

    private boolean isQualifiedOrder(OrderRecord orderRecord) {
        return completedStatus.equalsIgnoreCase(orderRecord.status())
                && orderRecord.amount().compareTo(minimumAmount) > 0;
    }

    private void writeReport(Path outputPath, ReportSummary reportSummary) throws IOException {
        try (BufferedWriter writer = Files.newBufferedWriter(outputPath)) {
            writer.write("Total: " + reportSummary.totalAmount());
            writer.newLine();

            for (String orderId : reportSummary.completedOrderIds()) {
                writer.write("Order ID: " + orderId);
                writer.newLine();
            }
        }

        log.info("Report file written successfully. outputPath={}", outputPath);
    }
}
package com.speedycart.report;

import java.math.BigDecimal;

public record OrderRecord(
        String orderId,
        BigDecimal amount,
        String status
) {
}
package com.speedycart.report;

import java.math.BigDecimal;
import java.util.List;

public record ReportSummary(
        BigDecimal totalAmount,
        List<String> completedOrderIds
) {
}
package com.speedycart.report;

public class ReportGenerationException extends RuntimeException {

    public ReportGenerationException(String message, Throwable cause) {
        super(message, cause);
    }
}
4. Ví dụ sử dụng class đã tối ưu
package com.speedycart.report;

import java.math.BigDecimal;

public class ReportApplication {

    public static void main(String[] args) {
        ReportGenerator reportGenerator = new ReportGenerator(
                "COMPLETED",
                new BigDecimal("100"),
                ","
        );

        reportGenerator.generateReport(
                "orders.csv",
                "order-report.txt"
        );
    }
}
5. Giải thích mã nguồn sau tối ưu
Mã nguồn sau tối ưu đã cải thiện đáng kể so với phiên bản ban đầu:

Không còn đặt tên biến mơ hồ như f, out, r, l, t, p.
Không còn dùng System.out.println() mà thay bằng @Slf4j.
Có log INFO khi bắt đầu, kết thúc và ghi file thành công.
Có log WARN khi bỏ qua dòng dữ liệu lỗi.
Có log ERROR khi đọc hoặc ghi file thất bại.
Dùng try-with-resources để tự động đóng file.
Dùng BigDecimal để xử lý tiền tệ an toàn hơn.
Tách logic thành nhiều phương thức nhỏ, mỗi phương thức có một trách nhiệm rõ ràng.
Các giá trị hardcode như COMPLETED, 100, , được truyền qua constructor, giúp dễ thay đổi theo từng ngữ cảnh.
6. Kết luận
Chuỗi Prompt Cải tiến đầu ra gồm 3 vòng giúp AI không chỉ sửa lỗi bề mặt mà còn nâng cấp mã nguồn theo từng lớp chất lượng:

Vòng 1 giúp chương trình bền vững hơn trước dữ liệu lỗi.
Vòng 2 giúp code sạch hơn, dễ đọc hơn và đúng nguyên tắc SRP.
Vòng 3 giúp mã nguồn phù hợp hơn với môi trường doanh nghiệp thông qua logging và cấu hình linh hoạt.
Nhờ đó, đoạn code ban đầu từ một phương thức khó bảo trì đã được refactor thành mã nguồn rõ ràng, an toàn và dễ mở rộng hơn.