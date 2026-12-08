# chromix

**Mô-đun LSPosed giúp Google Chrome chính thức trên Android có trải nghiệm tiện ích mở rộng như trên máy tính.**

Không cần chuyển sang trình duyệt bản sửa đổi, chromix tích hợp trực tiếp vào Google Chrome gốc (`com.android.chrome`) các tính năng **userscript, chặn quảng cáo bằng uBlock Origin, chuyển giao trình tải xuống bên ngoài, tăng cường quyền riêng tư mạng gốc** và **điều khiển AI cục bộ tùy chọn (MCP)**.

---

## Tính năng chính

### 1. Userscript
- **Cài đặt và quản lý một chạm**: khi duyệt Greasy Fork và các trang script khác, liên kết `.user.js` được chặn để xem trước và cài đặt; hỗ trợ nhập cục bộ, trình soạn thảo tích hợp có tô sáng cú pháp, bật/tắt theo từng trang web và quy tắc loại trừ tùy chỉnh.
- **Chạy với khả năng tương thích cao**: triển khai các API `GM_*` / `GM.*` thường dùng theo ngữ nghĩa Violentmonkey (lưu trữ dữ liệu, request cross-origin, tải file, clipboard, thông báo, tab, menu, Cookie, v.v.); hỗ trợ `document-start` / `document-body` / `document-end`, môi trường trang (page) và môi trường cô lập (isolated), cũng như iframe same-origin/cross-origin.

### 2. Chặn quảng cáo (dựa trên lõi uBlock Origin)
- **Sẵn sàng sử dụng**: tích hợp sẵn các nguồn đăng ký chặn quảng cáo di động phổ biến; hỗ trợ nguồn đăng ký tùy chỉnh, quy tắc tùy chỉnh và cho phép trang web hiện tại bằng một chạm.
- **Bộ lọc đầy đủ**: hỗ trợ chặn request mạng, dọn tham số theo dõi trong URL (`removeparam`), ẩn phần tử quảng cáo, tài nguyên redirect tích hợp, Scriptlet injection, và **chọn trực tiếp trên trang web để chặn phần tử**.

### 3. Tăng cường Chrome gốc
- **Chuyển giao trình tải xuống bên ngoài**: chặn tải xuống từ trang web và chuyển tiếp đến ADM, 1DM, Aria2 và các trình tải xuống bên thứ ba khác; có thể chuyển về tải xuống hệ thống bất cứ lúc nào.
- **Tắt WebRTC / Tắt QUIC**: áp dụng trực tiếp qua cấu hình gốc của Chromium (ngăn rò rỉ IP thật qua UDP không qua proxy của WebRTC, áp dụng cho tab thường và tab ẩn danh; tắt HTTP/3 QUIC để buộc quay về TCP), không phụ thuộc vào script injection.
- **Hòa nhập giao diện gốc**: tất cả điểm truy cập được nhúng trực tiếp vào Cài đặt Chrome, nút điều khiển trang web bên trái thanh địa chỉ và menu `⋮` ở góc trên bên phải trang web; hỗ trợ chế độ sáng/tối và Material Design 3.

### 4. Sao lưu và khôi phục theo phần
- Xuất **Userscript**, **Chặn quảng cáo**, **Cài đặt Chrome** thành file sao lưu ZIP có manifest; khi khôi phục, có thể xem trước nội dung, chọn từng phần, và chọn **Ghi đè thay thế** hoặc **Nhập và hợp nhất**.

### 5. Điều khiển AI cục bộ (MCP, mặc định tắt)
- Có thể bật dịch vụ MCP cục bộ để AI client trên máy tính hoặc thiết bị điều khiển tab thường của Chrome; hỗ trợ Streamable HTTP / SSE hoặc bridge qua `adb forward` + [tools/mcp_stdio.py](https://github.com/sa-yuyu/chromix/blob/main/tools/mcp_stdio.py).

---

## Môi trường chạy

| Hạng mục | Yêu cầu |
| :--- | :--- |
| Trình duyệt mục tiêu | Google Chrome (`com.android.chrome`) |
| Kiến trúc thiết bị | `arm64-v8a` |
| Phiên bản hệ thống | Android 9.0 trở lên (`minSdk 28`) |
| Khung Xposed | LSPosed (API 102) |
| Phiên bản đã kiểm tra gần nhất | Chrome `158.0.8127.107` |

> Khi khởi động lần đầu, chromix tự phân tích các điểm truy cập nội bộ của Chrome từ cấu trúc DEX offline, không phụ thuộc vào tên obfuscation hard-coded; sau khi Chrome cập nhật thông thường, thường vẫn có thể tự điều chỉnh.

---

## Bắt đầu nhanh

1. Tại **Releases** trên trang này (hoặc [Releases của kho mã nguồn](https://github.com/sa-yuyu/chromix/releases)), tải xuống và cài đặt APK.
2. Mở **trình quản lý LSPosed** → bật `chromix` → trong phạm vi chỉ chọn **Chrome (`com.android.chrome`)**.
3. Buộc dừng và mở lại Chrome.
4. Sử dụng trong Chrome:
   - **Toàn bộ cài đặt và quản lý**: `⋮` ở góc trên bên phải → **Cài đặt** → **chromix**
   - **Điều khiển nhanh trang hiện tại**: nhấn biểu tượng **điều khiển trang web** bên trái thanh địa chỉ (hoặc menu `⋮` ở góc trên bên phải) → **Userscript** / **Chặn quảng cáo**

---

## Gợi ý sử dụng

- **Trước khi tắt hoặc gỡ cài đặt mô-đun**: nếu bạn đã bật **Tắt WebRTC** hoặc **Tắt QUIC**, vì hai tính năng này ghi trực tiếp vào cấu hình gốc của Chrome, hãy tắt các công tắc tương ứng trong **Cài đặt → chromix → Cài đặt Chrome** trước khi tắt hoặc gỡ cài đặt mô-đun để khôi phục mặc định.
- **Chế độ ẩn danh**: Userscript và chặn quảng cáo mặc định chỉ hoạt động trên tab thường; **Tắt WebRTC** / **Tắt QUIC** gốc hoạt động trên cả tab thường và tab ẩn danh.
- **Khắc phục sự cố**: sau khi Chrome cập nhật, nếu có bất thường về điểm truy cập, hãy xem **Trạng thái Hook** và **Nhật ký mô-đun** trong **Cài đặt → chromix → Gỡ lỗi**.

---

## Biên dịch từ mã nguồn

```bash
# 1. Biên dịch và kiểm tra mô-đun Android (gồm native bridge arm64, JVM unit test và Lint)
./gradlew :app:testDebugUnitTest :app:assembleDebug :app:lintDebug

# 2. Đóng gói lại và kiểm tra uBlock Origin adblock engine
cd adblock && node tools/bundle_android.mjs && npm run verify-vendor && npm test
```

---

## Giấy phép mã nguồn mở

Dự án này phát hành theo [GNU General Public License v3.0 or later](https://github.com/sa-yuyu/chromix/blob/main/LICENSE.txt). Xem [THIRD_PARTY_NOTICES.md](https://github.com/sa-yuyu/chromix/blob/main/THIRD_PARTY_NOTICES.md) và [adblock/THIRD_PARTY_NOTICES.md](https://github.com/sa-yuyu/chromix/blob/main/adblock/THIRD_PARTY_NOTICES.md) để biết thành phần bên thứ ba và thông báo giấy phép.

---

[Bản gốc tiếng Trung](README.zh-CN.md)
