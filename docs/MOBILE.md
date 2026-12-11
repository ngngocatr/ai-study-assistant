# Cài trên điện thoại

Android và iOS. Cách cài khác nhau vì iOS không cho chạy extension
kiểu Chrome.

Quay lại: [README chính](../README.md) · Bản máy tính: [PC.md](PC.md)

---

## Android

Hai lựa chọn. **Kiwi Browser** dễ nhất, **Firefox** ổn định nhất.

### Cách A — Kiwi Browser (khuyến nghị, dễ nhất)

Kiwi là Chromium trên Android, cài được extension của Chrome Web Store.

1. Cài **Kiwi Browser** từ Google Play:
   <https://play.google.com/store/apps/details?id=com.kiwibrowser.browser>
2. Mở Kiwi → menu **⋮** → **Extensions**.
3. Bấm **+ (from store)** → tìm **Tampermonkey** → **Add to Chrome**.
4. Mở link raw của script:

   ```
   https://raw.githubusercontent.com/ngngocatr/ai-study-assistant/main/AI_Study_Assistant_v1.user.js
   ```

5. Tampermonkey hiện trang cài → bấm **Cài đặt**.
6. Mở trang luyện tập. Nút **AI Study** mờ hiện ở góc dưới phải.

> Kiwi đã ngừng phát triển nhưng vẫn dùng tốt. Nếu Play Store báo
> không tương thích, tải APK từ <https://kiwibrowser.com>.

### Cách B — Firefox cho Android

1. Cài **Firefox** từ Google Play.
2. Menu **⋮** → **Add-ons** → tìm **Violentmonkey** → **Add**.
3. Mở <https://addons.mozilla.org/android/addon/violentmonkey/> nếu
   tìm trong app không ra.
4. Mở link raw của script → Violentmonkey hiện trang cài → **Install**.
5. Cấp quyền truy cập trang khi được hỏi.

> Dùng **Violentmonkey**, không dùng Tampermonkey — bản Tampermonkey
> cho Firefox Android đã ngừng hỗ trợ.

### Cách C — Edge Canary (thử nghiệm)

Edge Canary trên Android cho bật extension. Cài đặt phức tạp hơn hai
cách trên, chỉ dùng khi đã quen.

---

## iOS / iPadOS

Safari không cài được extension kiểu Chrome. Phải dùng app
**Userscripts** — app này biến Safari thành trình chạy userscript.

Yêu cầu: **iOS 15+** (khuyến nghị iOS 16+).

### 1. Cài app Userscripts

1. Mở App Store → tìm **Userscripts** (tác giả *Justin Wasack*).
2. Cài app, mở lên một lần rồi đóng.

### 2. Bật extension trong Safari

1. **Cài đặt** (Settings) → **Safari** → **Tiện ích mở rộng** (Extensions).
2. Bật **Userscripts**.
3. Bấm vào **Userscripts** → **Tất cả trang web** (All Websites) →
   chọn **Cho phép** (Allow).

### 3. Trỏ app về thư mục lưu script

1. Mở app **Files** (Tệp) → **On My iPhone** → tạo thư mục **Userscripts**
   nếu chưa có.
2. Mở app **Userscripts** → **Settings** → **Script directory** →
   chọn thư mục vừa tạo.
3. Bật **Update remote scripts** nếu muốn tự cập nhật.

### 4. Thêm script

**Cách nhanh — qua link:**

1. Mở Safari, vào link raw:

   ```
   https://raw.githubusercontent.com/ngngocatr/ai-study-assistant/main/AI_Study_Assistant_v1.user.js
   ```

2. Bấm nút **Chia sẻ** (Share) → **Userscripts** → **Save script**.
3. Đặt tên `AI_Study_Assistant_v1.user.js` → **Save**.

**Cách chắc chắn — qua app Files:**

1. Tải file `.user.js` về máy (Safari → Chia sẻ → **Lưu vào Tệp**).
2. Trong app Files, chuyển file vào thư mục **Userscripts** đã tạo.
3. Mở app Userscripts, bấm **↻** (Refresh) — script hiện trong danh sách.

### 5. Kiểm tra

1. Mở Safari, vào một trang `https://` bất kỳ.
2. Bấm biểu tượng **aA** trên thanh địa chỉ → **Userscripts** →
   phải thấy script đang chạy (dấu ✓).
3. Nút **AI Study** mờ hiện ở góc dưới phải trang.

---

## Dùng trên điện thoại

Giao diện giống hệt bản máy tính, chỉ khác thao tác chạm:

| Thao tác PC | Thay bằng |
|---|---|
| Rê chuột để thẻ sáng lên | **Chạm** vào thẻ (hover giả lập) |
| Giữ chuột trái kéo | **Giữ ngón tay 0,3 giây rồi kéo** |
| Bôi đen chữ | **Nhấn giữ** vào chữ → kéo 2 đầu chọn vùng |
| Chuột phải | Nhấn giữ 0,5 giây |

Lưu ý khi dùng điện thoại:

- **Kéo thẻ đáp án** dễ trượt vì màn hình nhỏ — kéo bằng dòng nhãn
  **ĐÁP ÁN** thay vì kéo chữ cái.
- **Bàn phím ảo** che mất panel khi nhập API key — dùng chế độ ngang
  hoặc cuộn panel lên.
- **Chạm nhầm** vào thẻ đang kéo sẽ bị chặn 60ms, không mở bảng điều khiển.

---

## Sự cố trên điện thoại

| Triệu chứng | Nền tảng | Cách xử lý |
|---|---|---|
| Nút AI Study không hiện | iOS | Chưa bật extension cho *Tất cả trang web* ở bước 2 |
| Script hiện trong app nhưng Safari không chạy | iOS | Xoá script, thêm lại qua app Userscripts (không qua Files) |
| Tampermonkey không cài được | Android | Play Store chặn — dùng Kiwi tải APK, hoặc chuyển sang Firefox + Violentmonkey |
| Không tìm thấy Violentmonkey trong Add-ons | Android | Firefox mới đã ẩn add-on; mở link addons.mozilla.org trực tiếp |
| Bảng điều khiển bị bàn phím che | Cả hai | Xoay ngang máy, hoặc cuộn panel lên |
| Chữ đáp án quá nhỏ | Cả hai | Phóng to trang bằng 2 ngón tay — chữ trong shadow root vẫn theo tỉ lệ trang |
| Provider trả phản hồi rỗng / sai định dạng | Cả hai | Cập nhật script; lỗi từ provider như quota hoặc model không tồn tại sẽ hiện nội dung cụ thể |

---

## Cập nhật trên điện thoại

**Android (Kiwi/Firefox):** giống PC — Tampermonkey/Violentmonkey tự
kiểm tra sau 24 giờ, hoặc mở **Dashboard** → **Check for updates**.

**iOS (Userscripts):** script tự lấy bản mới nếu đã bật
*Update remote scripts* và script được thêm bằng link raw. Nếu thêm
bằng file thì tải lại file mới rồi ghi đè trong thư mục Userscripts.

---

## Gỡ cài đặt

**Android:** mở Tampermonkey/Violentmonkey → xoá script. Gỡ luôn
extension nếu không dùng nữa.

**iOS:** mở app Userscripts → vuốt trái script → **Delete**.
Muốn tắt hẳn: **Cài đặt** → **Safari** → **Tiện ích mở rộng** → tắt
**Userscripts**.
