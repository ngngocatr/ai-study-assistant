# Cài trên máy tính (PC)

Hướng dẫn cho Windows, macOS và Linux — dùng Chrome, Edge, Firefox
hoặc Brave. Chọn **Tampermonkey** làm trình quản lý userscript.

Quay lại: [README chính](../README.md) · Bản điện thoại: [MOBILE.md](MOBILE.md)

---

## 1. Cài trình quản lý userscript

### Chrome / Edge / Brave / Cốc Cốc

1. Mở Chrome Web Store:
   <https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo>
2. Bấm **Thêm vào Chrome** → **Thêm tiện ích**.
<img src="./images/2026-11-27-08-29-23.png" style="display: block; margin: 0 auto;">

3. Bấm biểu tượng mảnh ghép trên thanh địa chỉ → **Ghim** Tampermonkey
   để thấy icon trên toolbar. 

### Firefox

1. Mở <https://addons.mozilla.org/firefox/addon/tampermonkey/>
2. Bấm **Add to Firefox** → **Add**.
3. Nếu Firefox hỏi quyền, chọn **Allow**.

### Kiểm tra

Bấm icon Tampermonkey trên toolbar. Nếu thấy bảng điều khiển có chữ
**Dashboard** là đã cài xong.
<img src="./images/2026-11-27-08-30-26.png" style="display: block; margin: 0 auto;">

---

## 2. Bật chế độ cho phép userscript

### Chrome / Edge (bắt buộc từ Chrome 138+)

Chrome mặc định tắt userscript của tiện ích chưa được kiểm duyệt.

1. Mở `chrome://extensions` (hoặc `edge://extensions`).
2. Bật **Developer mode** (góc trên phải).
<img src="./images/2026-11-27-08-31-30.png" style="display: block; margin: 0 auto;">

3. Tìm **Tampermonkey** → bật công tắc.
<img src="./images/2026-11-27-08-31-47.png" style="display: block; margin: 0 auto;">

Tiếp theo là bước **QUAN TRỌNG**: cho phép chạy script JS, không bật thì không chạy được
<img src="./images/2026-11-27-08-36-52.png" style="display: block; margin: 0 auto;">
<br>
Bật Tamper:
<img src="./images/2026-11-27-08-42-54.png" style="display: block; margin: 0 auto;">

4. Khởi động lại trình duyệt.
<img src="./images/2026-11-27-08-43-21.png" style="display: block; margin: 0 auto;">

Thấy có số ở đây là thành công

Nếu bỏ qua bước này, script sẽ cài nhưng **không chạy**.

### Firefox

Không cần làm gì thêm.

---

## 3. Cài script

### Cách A — Cài bằng link raw (khuyến nghị)

1. Mở link raw của file script:

   ```
   https://raw.githubusercontent.com/ngngocatr/ai-study-assistant/main/AI_Study_Assistant_v1.user.js
   ```

   

2. Tampermonkey hiện trang cài đặt với tên
   **AI Study Assistant + Wayground Bypass**.
<img src="./images/2026-11-27-08-33-19.png" style="display: block; margin: 0 auto;">

3. Bấm **Cài đặt** (Install).
4. Đóng tab vừa mở.
<img src="./images/2026-11-27-08-33-56.png" style="display: block; margin: 0 auto;">

### Cách B — Cài từ file đã tải

1. Tải file `AI_Study_Assistant_v1.user.js`.
2. Bấm icon Tampermonkey → **Dashboard**.
3. Chọn tab **Utilities** (Tiện ích).
4. Ở mục **Import from file**, bấm **Chọn tệp** → chọn file vừa tải.
5. Bấm **Import**.

### Cách C — Dán trực tiếp

1. Tampermonkey → **Dashboard** → dấu **+** cạnh **Installed Userscripts**.
2. Xoá nội dung mẫu, dán toàn bộ nội dung file `.user.js`.
3. `Ctrl + S` để lưu.

---

## 4. Kiểm tra script đã chạy

1. Mở bất kỳ trang `https://` nào.
2. Đợi 1–2 giây, nhìn góc dưới phải: có chữ **AI Study** rất mờ.
3. Rê chuột vào chữ đó, chữ sáng lên và bấm được.
<img src="./images/2026-11-27-08-44-01.png" style="display: block; margin: 0 auto;">

Nếu không thấy:

| Triệu chứng | Cách xử lý |
|---|---|
| Không có chữ nào | Kiểm tra Developer mode ở bước 2 |
| Có icon Tampermonkey nhưng không đếm số script | Mở Dashboard xem script có trong danh sách không |
| Chữ hiện nhưng bấm không ra bảng | Mở Console (`F12`) xem có lỗi `GM_` không — thiếu quyền `@grant` |
| Chỉ chạy trên vài trang | Trang dùng `http://` — script chỉ chạy `https://` (trừ localhost) |

---

## 5. Cấu hình API

1. Bấm **AI Study**.
2. Bảng điều khiển mở ra, phần **Cấu hình** tự bung ở lần đầu.
<img src="./images/2026-11-27-08-44-22.png" style="display: block; margin: 0 auto;">

3. Điền:

   ```
   Base URL hoặc endpoint : https://api.openai.com/v1
   API key                : sk-...            (dán vào, bị ẩn dạng chấm)
   Model                  : gpt-4o-mini
   ```

4. Bấm **Lưu cấu hình**.

Ô kết quả hiện `Đã lưu cấu hình.` là xong. Key được lưu trong
`GM_setValue`, chỉ script này đọc được; rời máy thì người khác không
lấy lại được key.

### Lấy API key nhanh

| Provider | Trang lấy key | Base URL |
|---|---|---|
| OpenAI | <https://platform.openai.com/api-keys> | `https://api.openai.com/v1` |
| Groq (miễn phí) | <https://console.groq.com/keys> | `https://api.groq.com/openai/v1` |
| DeepSeek | <https://platform.deepseek.com/api_keys> | `https://api.deepseek.com/v1` |
| OpenRouter | <https://openrouter.ai/keys> | `https://openrouter.ai/api/v1` |

---

## 6. Dùng thử

1. Mở một trang có câu hỏi trắc nghiệm (ví dụ đề ôn tập của bạn).
2. Bôi đen câu hỏi.
3. Bấm **AI Study** → ô nội dung tự điền đoạn bôi đen.
4. Bấm **Phân tích**.
5. Đáp án hiện trong ô kết quả, đồng thời lưu vào **Lịch sử**.

Muốn thử chế độ tự động:

1. Bấm **Vùng câu hỏi** → bấm lên khối đề bài trên trang.
2. Tick **Tự động trên web này**. Lựa chọn chỉ áp dụng cho hostname hiện tại;
   website hoặc subdomain khác cần bật riêng. Bản cập nhật không kế thừa trạng thái bật chung cũ.
3. Chuyển sang câu khác — thẻ đáp án góc trên phải tự hiện chữ cái.

**Chú ý**: khi hiện lên thông báo như thế này thì cứ chọn **Luôn cho phép**
<img src="./images/2026-11-27-08-51-05.png" style="display: block; margin: 0 auto;">

Text hơi mờ nên cố gắng nhìn kĩ ở các vị trí góc
<img src="./images/2026-11-27-08-52-58.png" style="display: block; margin: 0 auto;">
---

## 7. Cập nhật script

| Cách | Thao tác |
|---|---|
| Tự động | Tampermonkey mặc định kiểm tra cập nhật mỗi 24 giờ |
| Thủ công | Dashboard → tab **Installed** → bấm **Check for updates** |
| Cài đè | Mở lại link raw ở bước 3, bấm **Cập nhật** |

Vị trí nút/thẻ và cấu hình API **giữ nguyên** qua các lần cập nhật.

---

## 8. Gỡ cài đặt

1. Tampermonkey → **Dashboard** → tab **Installed**.
2. Bấm icon thùng rác cạnh **AI Study Assistant + Wayground Bypass**.

Xoá luôn key và lịch sử: trước khi xoá script, mở panel → **Xóa lịch sử**,
và xoá key bằng cách lưu đè cấu hình trống.

---

## Sự cố thường gặp

**`Lỗi: HTTP 401`**
Key sai hoặc hết hạn. Lấy key mới, lưu lại.

**`Lỗi: HTTP 404`**
Base URL sai. Phải là `https://api.openai.com/v1`, không phải
`https://api.openai.com/v1/chat/completions/chat/completions`.

**`Lỗi: HTTP 429`**
Hết quota hoặc gọi quá nhanh. Script đã giới hạn 15 lần/phút; giảm tần
suất bằng cách tắt **Tự động**.

**`URL phải là HTTPS...`**
Endpoint có query string, fragment hoặc user:pass. Bỏ hết, chỉ giữ
`https://host/path`.

**`Provider không trả nội dung theo chuẩn Chat Completions.`**
Model không theo chuẩn OpenAI. Đổi sang model khác hoặc dùng provider
tương thích.

**Đáp án trả `?`**
AI không đủ dữ kiện. Câu này có thể nằm trong ảnh (`<canvas>`) mà
script không đọc được — dùng **Vùng câu hỏi** hoặc dán nội dung thủ công.

**Thẻ đáp án không khớp màu nền**
Nền là ảnh/gradient. Kéo thẻ sang vùng nền phẳng, màu tự cập nhật.
