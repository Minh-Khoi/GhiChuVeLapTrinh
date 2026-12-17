# Bộ Quy Tắc Vận Hành (SOP): Tối Ưu Prompt Cho Gemini Ở Ngưỡng "Ngắn & Nhẹ"

Mục tiêu của bộ quy tắc này là giữ mọi truy vấn gửi lên Gemini luôn nằm trong vùng **tác vụ siêu nhẹ (< 1.500 tokens, không kích hoạt sandbox thực thi nặng)**, giúp quy trình phân tích dữ liệu và lập trình vận hành ổn định, hạn chế tối đa việc chạm trần hạn mức (quota/rate limit) ngay cả khi các gói miễn phí bị thắt chặt tối đa.

---

## 1. Nguyên tắc "Tách não khỏi cơ bắp" (Không đẩy dữ liệu thô lên Cloud)
* **Tuyệt đối không upload file dữ liệu lớn** (CSV, Excel hàng trăm nghìn đến hàng triệu bản ghi) lên giao diện chat để yêu cầu tính toán hay vẽ biểu đồ. Hành động này buộc hạ tầng đám mây phải cấp phát máy ảo sandbox, tiêu tốn RAM/CPU và làm cạn quỹ tài nguyên cực nhanh.
* **Chỉ gửi "bản thiết kế" của dữ liệu (~300 – 600 tokens):**
  * Chạy trên máy cá nhân lệnh trích xuất cấu trúc: `df.info()`, `df.isna().sum()` và `df.head(15)` (ẩn danh các cột nhạy cảm nếu cần).
  * Dán đoạn văn bản tóm tắt này lên Gemini để yêu cầu xuất ra kịch bản code Python hoàn chỉnh.
  * Thực thi toàn bộ quá trình xử lý 1 triệu bản ghi và xuất ảnh biểu đồ trực tiếp trên máy tính cục bộ.

## 2. Nguyên tắc "Một việc – Một phiên" (Chống phình ngữ cảnh tích lũy)
* Trong một chuỗi hội thoại kéo dài, mỗi lượt hỏi mới đều buộc mô hình phải đọc lại toàn bộ lịch sử trò chuyện từ đầu. Một phiên chat 15–20 lượt có thể âm thầm biến một câu hỏi ngắn sau cùng thành một truy vấn nặng hàng chục nghìn token.
* **Quy tắc thực hành:** Mỗi lỗi kỹ thuật độc lập, mỗi lần soi schema mới hoặc mỗi chức năng riêng biệt nên mở một **phiên chat mới (New Chat)** hoặc một **lượt tìm kiếm mới**. Khi đã có kết quả, kết thúc phiên ngay thay vì hỏi nối đuôi lan man.

## 3. Nguyên tắc "Tỉa gọn đầu vào" (Giữ Input dưới ngưỡng 1.500 tokens)
* **Với log lỗi:** Chỉ cắt đúng **10 – 15 dòng quanh điểm gãy** (`ERROR`, `Exception`, `SIGSEGV`, `OOMKilled`) kèm thông tin phiên bản thư viện/môi trường; loại bỏ toàn bộ các dòng `[INFO]` khởi tạo lặp lại phía trên.
* **Với mã nguồn cần sửa/tối ưu:** Chỉ trích xuất đúng **hàm hoặc khối logic đang gặp vấn đề** (khoảng 30 – 80 dòng code) cùng định dạng đầu vào/đầu ra mong muốn, không dán cả tệp dài hàng nghìn dòng hay toàn bộ cấu trúc dự án.
* **Với ảnh chụp màn hình:** Chỉ sử dụng khi thông tin nằm trên giao diện đồ họa khó sao chép văn bản, và **luôn cắt gọn (crop) sát khung nội dung cần hỏi** (giữ kích thước gọn để chỉ tiêu tốn ~258 – 516 tokens thay vì chụp toàn màn hình tốn >1.000 tokens).

## 4. Nguyên tắc "Chia nhỏ yêu cầu cho mô hình gọn nhẹ"
* Khi tầng miễn phí giới hạn ở các mô hình siêu nhẹ (như dòng `Flash-Lite`), khả năng suy luận đa bước phức tạp trong một lần gọi sẽ bị thu hẹp.
* **Thay vì ra lệnh ôm đồm trong 1 prompt**, hãy chia thành **2 – 3 bước độc lập, mỗi bước 1 mục tiêu rõ ràng**:
  1. *Bước 1:* Viết hàm làm sạch và chuẩn hóa kiểu dữ liệu (ép kiểu tường minh, xử lý giá trị thiếu).
  2. *Bước 2:* Viết hàm tính toán, gom nhóm và xuất bảng tổng hợp.
  3. *Bước 3:* Viết hàm trực quan hóa và lưu biểu đồ trực tiếp ra tệp ảnh `.png` trên ổ cứng.

## 5. Nguyên tắc "Định tuyến đúng kênh" (Giảm tải cho Gemini App)
Phân bổ đúng tác vụ vào đúng công cụ để không lãng phí hạn mức của nhau:

| Kênh công cụ | Vai trò tối ưu | Tác vụ nên giao |
| :--- | :--- | :--- |
| **Google Search / AI Mode** | Lớp tra cứu nhanh (được bù chéo bởi tìm kiếm web) | Tra cứu lỗi hệ thống, xung đột phiên bản Docker/thư viện, tìm tài liệu kỹ thuật mới. |
| **Local LLM trên máy cá nhân** | Lớp xử lý lặp lại tần suất cao (0 đồng, không giới hạn lượt) | Nhắc cú pháp `pandas`/`SQL`, viết regex, format dữ liệu, giải thích lỗi cơ bản. |
| **Gemini Cloud (Web / CLI / AI Studio)** | Lớp thiết kế kiến trúc & logic khó | Soi schema sinh khung code Python chuẩn, xử lý ca biên phức tạp, đối chiếu thuật toán. |

## 6. Nguyên tắc "Giãn nhịp & Tái sử dụng" (Tránh chạm trần RPM/RPD)
* **Không gửi truy vấn dồn dập trong vài giây:** Các gói miễn phí thường áp trần số lượt theo phút (RPM) khá chặt. Hãy gom đủ ý trong một prompt mạch lạc rồi mới gửi, tránh nhắn rời rạc 4 – 5 câu liên tiếp trong cùng một phút.
* **Biến code sinh ra thành tài sản tái sử dụng:** Lưu lại các hàm xử lý dữ liệu chuẩn hóa thành module trên máy để dùng lại cho các bộ dữ liệu tương tự về sau, giảm dần số lần phải hỏi lại cùng một cấu trúc bài toán.

---

## Bảng Kiểm Nhanh Trước Khi Gửi Prompt (Checklist 5 Giây)

- [ ] **Dữ liệu đã được tóm tắt chưa?** *(Không đính kèm file lớn; không dán quá ~50 dòng text thô).*                         **=> Rút gọn file**
- [ ] **Phiên chat này có đang quá dài không?** *(Nếu đã qua 4 – 5 lượt cho vấn đề cũ => mở New Chat).*            **=> Tóm tắt Session**
- [ ] **Yêu cầu đã đủ rõ để giải quyết gọn trong 1 lượt chưa?** *(Tránh hỏi chung chung gây phát sinh nhiều vòng hỏi lại).*   **=> Chuẩn hóa prompt**
- [ ] **Tác vụ này có thực sự cần đến Cloud không?** *(Nếu chỉ là cú pháp cơ bản => đẩy về Local LLM).*            **=> phân phối local**
