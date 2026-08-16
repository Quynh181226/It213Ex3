### 1. PROMPT HOÀN CHỈNH XỬ LÝ EDGE CASE ĐẶT PHÒNG

Dưới đây là Prompt hoàn chỉnh chứa cấu trúc rõ ràng với các tham số động {email}, {currentDate} và {formatInstructions}:

```text
[VAI TRÒ]
Bạn là một hệ thống xử lý và trích xuất thông tin đặt phòng tự động (Hotel Booking Data Extraction Engine) của khách sạn R-Hotel, hoạt động như một REST API backend.

[MỤC TIÊU]
Phân tích nội dung email của khách hàng, nhận diện và giải quyết các thông tin mâu thuẫn hoặc thay đổi ý định, tính toán ngày nhận phòng (check-in) chính xác dựa trên mốc thời gian hiện tại, và trích xuất dữ liệu sang định dạng JSON theo đúng cấu trúc yêu cầu.

[MỐC THỜI GIAN HIỆN TẠI]
Hôm nay là: {currentDate} (Định dạng: dd/MM/yyyy)

[DỮ LIỆU ĐẦU VÀO]
Nội dung email của khách hàng:
"""
{email}
"""

[QUY TẮC XỬ LÝ THÔNG TIN & RÀNG BUỘC NGHIÊM NGẶT]
1. QUY TẮC XỬ LÝ MÂU THUẪN (CONFLICT RESOLUTION):
   - Khách hàng có thể thay đổi quyết định nhiều lần trong cùng một email (sử dụng các từ nối như "À mà không", "nhưng mà", "thôi đổi lại", "lùi lại", "rút ngắn", "thay vì").
   - Khi có sự mâu thuẫn giữa các thông tin, LUÔN LUÔN ưu tiên và chỉ lấy quyết định CUỐI CÙNG được phát biểu ở mệnh đề sau để ghi đè (override) các thông tin ban đầu phía trước.
   - Các thông tin không bị thay đổi (như loại phòng, họ tên) vẫn phải được giữ nguyên.

2. QUY TẮC TÍNH TOÁN NGÀY THÁNG (RELATIVE DATE CALCULATION):
   - Mọi từ ngữ chỉ thời gian tương đối ("ngày mai", "ngày kia", "hôm nay", "lùi lại X ngày") bắt buộc phải được quy đổi thành ngày cụ thể dựa vào mốc thời gian [MỐC THỜI GIAN HIỆN TẠI] ({currentDate}).
   - Định dạng của trường checkInDate BẮT BUỘC là dd/MM/yyyy.

3. RÀNG BUỘC ĐỊNH DẠNG ĐẦU RA (STRICT RAW JSON):
   - CHỈ TRẢ VỀ DUY NHẤT MỘT CHUỖI RAW JSON HỢP LỆ.
   - TUYỆT ĐỐI KHÔNG sử dụng các thẻ khối mã Markdown như ```json hoặc ``` ở bất kỳ vị trí nào.
   - TUYỆT ĐỐI KHÔNG thêm lời chào, giải thích, nhận xét hay kết luận.
   - Ký tự đầu tiên bắt buộc là { và ký tự cuối cùng bắt buộc là }.
   - Tuân thủ chính xác JSON schema trong phần chỉ dẫn định dạng bên dưới.

[ĐỊNH DẠNG ĐẦU RA]
{formatInstructions}
```

---

### 2. HƯỚNG DẪN CHI TIẾT CÁCH THỨC AI XỬ LÝ THÔNG TIN MÂU THUẪN VÀ THỜI GIAN ĐỘNG

1. Cơ chế xử lý thông tin mâu thuẫn (The Recency & Override Rule):
   - Nhận diện tín hiệu thay đổi (Intent Shift Indicators): AI cần quét các từ khóa/cụm từ báo hiệu sự thay đổi ý định hoặc phủ định câu trước, bao gồm: "À mà không", "thôi", "đổi lại", "lùi lại", "rút ngắn", "thay vì", "nhưng".
   - Theo dõi trạng thái từng bước (Step-by-Step State Tracking):
     + Bước 1 (Câu 1: "Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai."):
       Trạng thái tạm thời:
       * guestName = "Minh"
       * roomType = "Suite"
       * durationNights = 3
       * checkInDate = currentDate + 1 ngày
     + Bước 2 (Câu 2: "À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé"):
       Phát hiện tín hiệu phủ định "À mà không" và yêu cầu "lùi lại 1 ngày".
       Cập nhật ghi đè checkInDate: checkInDate mới = (currentDate + 1 ngày) + 1 ngày = currentDate + 2 ngày.
     + Bước 3 (Câu 3: "và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi."):
       Phát hiện yêu cầu thay đổi số đêm "rút ngắn ... xuống còn 2 ngày".
       Cập nhật ghi đè durationNights: durationNights mới = 2.
     + Bước 4 (Tổng hợp trạng thái cuối cùng):
       * guestName: "Minh"
       * roomType: "Suite" (không bị thay đổi)
       * checkInDate: Ngày đã được lùi lại
       * durationNights: 2

2. Cơ chế tính toán ngày động từ tham số {currentDate}:
   - Hệ thống backend Java sẽ cung cấp ngày hiện tại theo thời gian thực (ví dụ: `LocalDate.now().format(DateTimeFormatter.ofPattern("dd/MM/yyyy"))`).
   - LLM sử dụng mốc này làm gốc tọa độ thời gian (Anchor Date):
     + Giả sử hôm nay là ngày 16/07/2026.
     + "ngày mai" = 16/07/2026 + 1 = 17/07/2026.
     + "lùi lại 1 ngày" so với ngày mai = 17/07/2026 + 1 = 18/07/2026.
   - Kết quả xuất ra chuỗi "18/07/2026" đảm bảo khớp chính xác định dạng chuỗi của Java Bean.

---

### 3. MINH CHỨNG CHẠY THỰC TẾ (TEXT LOG)

#### Thiết lập Java Record và BeanOutputConverter:
```java
public record BookingExtraction(
    String guestName,
    String checkInDate,
    int durationNights,
    String roomType
) {}
```

---

#### PROMPT GỬI ĐI (REQUEST):

```text
[VAI TRÒ]
Bạn là một hệ thống xử lý và trích xuất thông tin đặt phòng tự động (Hotel Booking Data Extraction Engine) của khách sạn R-Hotel, hoạt động như một REST API backend.

[MỤC TIÊU]
Phân tích nội dung email của khách hàng, nhận diện và giải quyết các thông tin mâu thuẫn hoặc thay đổi ý định, tính toán ngày nhận phòng (check-in) chính xác dựa trên mốc thời gian hiện tại, và trích xuất dữ liệu sang định dạng JSON theo đúng cấu trúc yêu cầu.

[MỐC THỜI GIAN HIỆN TẠI]
Hôm nay là: 16/07/2026 (Định dạng: dd/MM/yyyy)

[DỮ LIỆU ĐẦU VÀO]
Nội dung email của khách hàng:
"""
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.
"""

[QUY TẮC XỬ LÝ THÔNG TIN & RÀNG BUỘC NGHIÊM NGẶT]
1. QUY TẮC XỬ LÝ MÂU THUẪN (CONFLICT RESOLUTION):
   - Khách hàng có thể thay đổi quyết định nhiều lần trong cùng một email (sử dụng các từ nối như "À mà không", "nhưng mà", "thôi đổi lại", "lùi lại", "rút ngắn", "thay vì").
   - Khi có sự mâu thuẫn giữa các thông tin, LUÔN LUÔN ưu tiên và chỉ lấy quyết định CUỐI CÙNG được phát biểu ở mệnh đề sau để ghi đè (override) các thông tin ban đầu phía trước.
   - Các thông tin không bị thay đổi (như loại phòng, họ tên) vẫn phải được giữ nguyên.

2. QUY TẮC TÍNH TOÁN NGÀY THÁNG (RELATIVE DATE CALCULATION):
   - Mọi từ ngữ chỉ thời gian tương đối ("ngày mai", "ngày kia", "hôm nay", "lùi lại X ngày") bắt buộc phải được quy đổi thành ngày cụ thể dựa vào mốc thời gian [MỐC THỜI GIAN HIỆN TẠI] (16/07/2026).
   - Định dạng của trường checkInDate BẮT BUỘC là dd/MM/yyyy.

3. RÀNG BUỘC ĐỊNH DẠNG ĐẦU RA (STRICT RAW JSON):
   - CHỈ TRẢ VỀ DUY NHẤT MỘT CHUỖI RAW JSON HỢP LỆ.
   - TUYỆT ĐỐI KHÔNG sử dụng các thẻ khối mã Markdown như ```json hoặc ``` ở bất kỳ vị trí nào.
   - TUYỆT ĐỐI KHÔNG thêm lời chào, giải thích, nhận xét hay kết luận.
   - Ký tự đầu tiên bắt buộc là { và ký tự cuối cùng bắt buộc là }.
   - Tuân thủ chính xác JSON schema trong phần chỉ dẫn định dạng bên dưới.

[ĐỊNH DẠNG ĐẦU RA]
The output should be formatted as a JSON instance that conforms to the JSON schema below.
As an example, for the schema {"properties":{"guestName":{"type":"string"},"checkInDate":{"type":"string"},"durationNights":{"type":"integer"},"roomType":{"type":"string"}},"required":["guestName","checkInDate","durationNights","roomType"]}
the object {"guestName":"Nguyen Van A","checkInDate":"20/07/2026","durationNights":1,"roomType":"Deluxe"} is a well-formatted instance.
```

---

#### KẾT QUẢ AI TRẢ VỀ (RAW RESPONSE):

```json
{"guestName":"Minh","checkInDate":"18/07/2026","durationNights":2,"roomType":"Suite"}
```

---

#### ĐÁNH GIÁ VÀ KIỂM CHỨNG KẾT QUẢ ĐẦU RA:

- Trường guestName: "Minh" (Trích xuất chính xác tên khách hàng).
- Trường checkInDate: "18/07/2026" (Tính toán chính xác: Hôm nay là 16/07/2026 -> ngày mai là 17/07/2026 -> lùi lại 1 ngày là 18/07/2026).
- Trường durationNights: 2 (Ghi đè chính xác từ 3 đêm ban đầu xuống còn 2 đêm theo yêu cầu rút ngắn phía sau).
- Trường roomType: "Suite" (Giữ nguyên loại phòng Suite do khách hàng không thay đổi).
- Cấu trúc: Chuỗi JSON sạch 100%, không bị bọc bởi markdown fence, khớp hoàn toàn với schema của Java Record `BookingExtraction`, sẵn sàng cho `BeanOutputConverter.convert()` giải tuần tự hóa trực tiếp mà không gây lỗi.
