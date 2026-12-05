# Bộ tạo prompt video hàng loạt (bản có Claude)

Gồm 2 file chính:
- `index.html`: giao diện cho khách dùng.
- `server.js`: máy chủ nhỏ giữ khoá API của bạn và gọi Claude giúp khách. Không cần cài thêm thư viện, chỉ cần Node.js 18 trở lên.

Khách chỉ mở link là dùng, không cần tài khoản Claude. Mỗi lần khách bấm đọc chữ từ ảnh, viết content hoặc đọc mô tả ảnh là một lượt gọi Claude và **bạn trả phí** theo bảng giá API của Anthropic.

## 1. Lấy khoá API
1. Vào console.anthropic.com, đăng nhập, mở mục **API Keys** và tạo khoá mới.
2. Nạp tiền và **đặt hạn mức chi tiêu hằng tháng** trong phần Billing/Limits để không bị tốn quá ý.
3. Giữ khoá bí mật. Không dán vào `index.html`, không đưa lên GitHub công khai.

## 2. Chạy thử trên máy
Cài Node.js 18+, mở terminal trong thư mục này:

```
ANTHROPIC_API_KEY=khoá-của-bạn node server.js
```
Trên Windows (PowerShell):
```
$env:ANTHROPIC_API_KEY="khoá-của-bạn"; node server.js
```
Mở http://localhost:3000 để thử.

## 3. Đưa lên web
Cách dễ nhất là dùng dịch vụ chạy Node.js như Render, Railway hoặc Fly.io:
1. Đưa thư mục này lên một kho GitHub **riêng tư** (file `.gitignore` đã chặn `.env`).
2. Tạo "Web Service" mới từ kho đó. Lệnh khởi động: `node server.js`. Không cần lệnh build.
3. Trong phần **Environment/Variables**, thêm `ANTHROPIC_API_KEY` và các biến bên dưới nếu cần.
4. Dịch vụ sẽ cấp link `https://...`. Muốn dùng tên miền riêng, thêm trong mục Custom Domain của dịch vụ và trỏ DNS theo hướng dẫn của họ. HTTPS thường được cấp tự động.

Nếu bạn có máy chủ riêng (VPS), chạy `node server.js` cùng một công cụ giữ tiến trình (pm2 hoặc systemd) và đặt sau Nginx/Caddy để có HTTPS.

## 4. Biến cấu hình
| Biến | Ý nghĩa | Mặc định |
|---|---|---|
| `ANTHROPIC_API_KEY` | Khoá API (bắt buộc) | không có |
| `ACCESS_CODE` | Mã truy cập. Nếu đặt, khách phải nhập mã trước khi dùng nút Claude. Hợp khi chỉ cấp cho khách đã trả tiền | tắt |
| `RATE_LIMIT_PER_HOUR` | Số lượt Claude tối đa mỗi địa chỉ mạng mỗi giờ | 30 |
| `DAILY_LIMIT` | Tổng lượt Claude tối đa mỗi ngày cho cả hệ thống, để chặn tốn phí | 500 |
| `CLAUDE_MODEL` | Tên mô hình Claude | claude-sonnet-5-5 |
| `PORT` | Cổng chạy (hosting thường tự đặt) | 3000 |

## 5. Lưu ý bảo mật và chi phí
- Nên đặt `ACCESS_CODE` nếu bạn không muốn ai có link cũng dùng được.
- Theo dõi mức dùng trong console.anthropic.com. Chỉnh `DAILY_LIMIT` theo ngân sách.
- Dữ liệu khách nhập (nhân vật, sản phẩm, ảnh) lưu trong trình duyệt của chính họ. Máy chủ không lưu lại, nhưng nội dung gửi tới Claude (chữ và ảnh khi bấm các nút Claude) đi qua máy chủ của bạn và Anthropic. Bạn nên nói rõ điều này với khách.
- Máy chủ giới hạn theo địa chỉ mạng khi chạy sau proxy của nhà cung cấp hosting. Nếu chạy trực tiếp ra internet không qua proxy, hãy đặt sau Nginx/Caddy.

## 6. Cập nhật
Muốn đổi giao diện, sửa `index.html` rồi triển khai lại. Khoá API không nằm trong file này nên không bị lộ khi khách xem mã nguồn.
