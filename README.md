# AI Study Assistant

Userscript đọc câu hỏi trên trang luyện tập, gửi cho AI (chuẩn OpenAI
Chat Completions) và hiện đáp án ngay trên màn hình. Kèm bộ bỏ chặn
anti-cheat của Wayground.

**Nút và thẻ đáp án không có nền**, kéo thả được, màu chữ tự lấy theo
theme của trang và mặc định hiển thị rõ. Tích **Làm mờ** để giảm độ rõ khi không
rê chuột; lựa chọn được lưu cho lần sau.

**Phiên bản hiện tại: 1.4.26.** Bảng điều khiển theo theme sáng/tối,
hỗ trợ dán ảnh chụp màn hình và xuất lịch sử thành PDF có ảnh.

- Cài trên máy tính: [docs/PC.md](docs/PC.md)
- Cài trên điện thoại: [docs/MOBILE.md](docs/MOBILE.md)

---

## Tính năng

| Nhóm | Chi tiết |
|---|---|
| Đọc câu hỏi | Chỉ tự đọc và gửi câu hỏi trên hostname đã bật **Tự động trên web này**; tự cập nhật khi chuyển câu (kể cả trang một-trang SPA) |
| Đọc ảnh | Chỉ lấy tối đa 3 ảnh trong khối câu hỏi/lựa chọn; không mở rộng quét toàn trang, bỏ header/footer và ảnh trang trí nhận diện được |
| Ảnh câu hỏi | Dán ảnh bằng Ctrl+V hoặc bấm **Chọn ảnh** để tải từ máy/thư viện; xem trước và xóa từng ảnh; tối đa 3 ảnh, 6 MB/ảnh; cần model hỗ trợ vision |
| Chế độ trả lời | Mặc định tích **Chỉ đáp án trắc nghiệm**: khi có lựa chọn, thẻ nổi chỉ hiện `B`, `A, C` hoặc `?`; khi có ô điền, chỉ hiện chính xác nội dung cần nhập; bỏ tích để giải thích nhanh trong bảng |
| Hiển thị lời giải | Markdown gọn: tiêu đề, chữ đậm/nghiêng, danh sách, bảng cuộn ngang và khối code; áp dụng cả khi xuất PDF |
| Công thức | Chỉ tải KaTeX 0.19.1 khi có công thức LaTeX; xuất MathML cho trình duyệt hiển thị, không tải bộ font/CSS KaTeX |
| Chuyển câu | Xóa đáp án/tô sáng cũ ngay khi nhận diện câu mới; đối chiếu câu hỏi, thứ tự lựa chọn và ảnh trước khi hiện kết quả API |
| Thẻ nổi | Luôn hiện dòng `ĐÁP ÁN:` và đáp án ngay dưới ở góc trên; chỉ chữ, không nền, kéo thả, màu theo theme trang; mặc định rõ, chỉ mờ khi tích **Làm mờ** |
| Bảng điều khiển | Nền, chữ, nút và ô nhập theo theme trang; bấm ra ngoài để thu gọn; các nút tự động nằm trên đầu |
| Nhập liệu | Enter trong ô nội dung để phân tích, Shift+Enter để xuống dòng; không gửi khi đang xác nhận IME. Cách ly sự kiện trong panel để phím tắt của trang không chặn nhập liệu |
| Tô đáp án | Viền quanh lựa chọn khớp chữ cái AI trả về; đổi màu bằng ô màu cạnh công tắc, tự lưu màu đã chọn |
| Chọn vùng | Nút **Vùng câu hỏi** để chỉ định chính xác khối chứa đề bài |
| Lịch sử | Lưu riêng qua Tampermonkey, không hiển thị toàn bộ trong bảng; tối đa 200 mục / 32 MB, tự bỏ mục cũ nhất khi đầy |
| Xuất PDF | Câu hỏi, lựa chọn A–D xuống dòng, đáp án, lời giải và ảnh hiển thị trực tiếp; không chèn URL nguồn hoặc thời gian từng câu |
| Xuất JSON | Sao lưu dữ liệu lịch sử, gồm lời giải và ảnh dạng base64 |
| Chống gọi trùng | Cache theo nội dung câu + lựa chọn + ảnh; giãn cách 2,5 giây; tối đa 15 lần/phút |
| Tiết kiệm tài nguyên | Lọc thay đổi theo vùng câu hỏi, gom mutation trong 80 ms, kiểm tra dự phòng mỗi 5 giây; ngừng observer/dò tự động khi tắt chế độ hoặc ẩn tab |
| Wayground | Bỏ cảnh báo thoát fullscreen, chặn request `playerinfraction` / `_anserver` / `sentry` |
| Sao chép | Cho phép bôi đen, Ctrl+C và menu chuột phải trên Wayground |

Chi tiết kỹ thuật: [docs/FEATURES.md](docs/FEATURES.md).

---

## Cài nhanh

### Máy tính

1. Cài [Tampermonkey](https://www.tampermonkey.net/) cho Chrome / Edge / Firefox.
2. Mở link raw của file userscript, Tampermonkey sẽ hỏi cài đặt:

```
https://raw.githubusercontent.com/ngngocatr/ai-study-assistant/main/AI_Study_Assistant_v1.user.js
```

3. Bấm **Cài đặt**.

Hướng dẫn đầy đủ (kèm ảnh chụp từng bước): [docs/PC.md](docs/PC.md)

### Điện thoại

| Nền tảng | Cách cài |
|---|---|
| Android | Kiwi Browser + Tampermonkey, hoặc Firefox + Violentmonkey |
| iOS / iPadOS | Safari + Userscripts (App Store) |

Hướng dẫn đầy đủ: [docs/MOBILE.md](docs/MOBILE.md)

---

## Cấu hình

Mở nút **AI Study** góc dưới phải, bấm **Cấu hình**:

| Trường | Ví dụ | Ghi chú |
|---|---|---|
| Base URL hoặc endpoint | `https://api.openai.com/v1` | Phải là HTTPS. Tự thêm `/chat/completions` nếu thiếu |
| API key | `sk-...` | Lưu bằng `GM_setValue`, không gửi đi đâu ngoài provider bạn chọn |
| Model | `gpt-4o-mini` | Phải hỗ trợ chuẩn Chat Completions |

Ví dụ provider:

```
OpenAI        https://api.openai.com/v1                gpt-4o-mini, gpt-4o, gpt-4.1
Groq          https://api.groq.com/openai/v1           llama-3.3-70b-versatile
OpenRouter    https://openrouter.ai/api/v1             tuỳ model
DeepSeek      https://api.deepseek.com/v1              deepseek-chat
Ollama (LAN)  http://localhost:11434/v1                llama3.2
```

> Base URL phải là `https://` với mọi host trừ `localhost` / `127.0.0.1`.

**Đọc được câu hỏi có ảnh?** Chỉ khi model hỗ trợ vision:
`gpt-4o`, `gpt-4.1`, `claude-3.5+`, `gemini-1.5+`.
Ở chế độ tự động, model từ chối ảnh thì script thử lại bằng chữ.
Ảnh dán thủ công cần model hỗ trợ vision; nếu API báo lỗi, ảnh được giữ lại để thử lại.

---

## Dùng hằng ngày

| Thao tác | Kết quả |
|---|---|
| Bấm **AI Study** | Mở/đóng bảng điều khiển |
| Bấm/chạm ngoài bảng | Thu gọn bảng, giữ nguyên nội dung đang nhập |
| Giữ và kéo nút / thẻ | Đổi vị trí, lưu lại cho lần sau |
| Bôi đen chữ rồi bấm **AI Study** | Đưa đoạn bôi đen vào ô câu hỏi |
| Tick **Tự động trên web này** | Cho phép tự đọc đề và gửi câu hỏi trên hostname hiện tại; website khác vẫn tắt cho đến khi được bật riêng |
| Tick **Tô đáp án** | Tô viền ngay nếu câu hiện tại đã có kết quả tự động; không tự bấm chọn đáp án |
| Tick **Làm mờ** | Làm mờ chữ **AI Study** và thẻ đáp án khi không rê chuột; bỏ tích để hiển thị rõ ngay. Mặc định không tích, tự lưu lựa chọn |
| Ô màu cạnh **Tô đáp án** | Đổi màu viền ngay và lưu cho lần sau |
| **Chỉ đáp án trắc nghiệm** | Mặc định bật; bỏ tích để yêu cầu AI giải thích nhanh trong bảng |
| **Vùng câu hỏi** | Bấm lên trang để chỉ định khối đề bài (Esc huỷ) |
| **Chép** trên thẻ | Chép đáp án gọn vào clipboard |
| Dán ảnh vào ô nội dung | Xem trước ảnh, bấm **Phân tích** để gửi AI |
| **Enter** / **Shift+Enter** trong ô nội dung | Phân tích / xuống dòng; không gửi lặp khi giữ Enter hoặc gửi thêm khi đang phân tích |
| **Xuất PDF** | Mở trang in lịch sử có ảnh, chọn **Lưu dưới dạng PDF** |
| **Xuất JSON** | Tải bản sao dữ liệu lịch sử |
| **Xóa lịch sử** | Xóa lịch sử đã lưu sau khi xác nhận |

Menu Tampermonkey cũng có: **AI Study: cấu hình** và **AI Study: bật/tắt tự động trên web này**.

### Tự động theo website

Mặc định, website chưa được cho phép không tự dò hoặc gửi câu hỏi đến API.
Mở website muốn dùng, tích **Tự động trên web này**; bỏ tích để dừng tự động trên
trang đang mở và lưu trạng thái tắt cho những lần mở lại hostname đó. Nút
**Phân tích** và phím Enter trong ô nội dung vẫn dùng thủ công trên mọi website.

Quyền tự động được lưu theo hostname chính xác, không theo từng đường dẫn.
Ví dụ, bật ở `wayground.com` không bật ở `example.com`, `www.wayground.com`
hoặc `quiz.wayground.com`. Các đường dẫn, giao thức và cổng trên cùng hostname
dùng chung lựa chọn. Nhiều website có thể được bật độc lập.

Sau khi cập nhật từ bản cũ, trạng thái bật chung **không** được chuyển thành
quyền tự động trên mọi website. Hãy bật lại từng website cần dùng. Với tab đã
mở từ trước, tải lại để nhận phiên bản và lựa chọn mới. Yêu cầu API đã gửi trước
khi tắt không bị hủy, nhưng kết quả trễ không được hiện lên câu khác.

### Hai chế độ trả lời

- **Tích Chỉ đáp án trắc nghiệm** (mặc định): bảng và thẻ nổi chỉ hiện chữ cái đáp án. Lời giải vẫn được lưu để xuất PDF/JSON.
- **Bỏ tích**: AI trả lời nhanh trong bảng, hỗ trợ cả câu hỏi tự luận không có lựa chọn A–D. Kết luận được đặt trước, sau đó là lý do hoặc bước giải cần thiết; mặc định 2–5 câu ngắn hoặc tối đa 3 gạch đầu dòng, không lặp ý hay tự thêm bảng và nhiều ví dụ. Khi dùng tự động, thẻ nổi vẫn là phần tóm tắt; mở bảng để đọc lời giải.

Muốn đọc kỹ hơn, nhập thêm **"giải chi tiết"**, **"giải từng bước"** hoặc
**"phân tích kỹ"** vào ô nội dung rồi bấm **Phân tích** với chế độ giải thích.
Bài nhiều ý vẫn cần trả đủ các ý; bài chứng minh được trình bày các bước cần thiết,
không ép vào giới hạn câu ngắn. Prompt yêu cầu kiểm tra dữ kiện, phép tính và lựa
chọn trước khi kết luận; thiếu dữ kiện hoặc chưa xác định được thì không đoán.
Đây là hướng dẫn cho AI, không phải bảo đảm đáp án luôn đúng. Giới hạn token không
bị hạ để ép ngắn và không có thêm lần gọi API chỉ để rút gọn câu trả lời.

Lựa chọn chế độ được lưu cho lần sau. Đổi chế độ không dùng lẫn cache hoặc
kết quả đang chờ của chế độ trước. Với câu hỏi nhập thủ công, bấm **Phân tích**
sau khi chọn chế độ; nếu bật **Tự động**, script hỏi lại câu hiện tại theo chế độ mới.

Lời giải được hiển thị thành tiêu đề, danh sách, bảng và khối code
thay vì chuỗi Markdown thô. Bảng lời giải tự rộng hơn trên PC và vẫn vừa màn
hình điện thoại. Bảng dữ liệu hoặc code dài có thể cuộn ngang.

Markdown thông thường không cần tải thư viện ngoài. Công thức có dấu phân cách
`$...$`, `$$...$$`, `\(...\)` hoặc `\[...\]` mới tải KaTeX từ jsDelivr,
với phiên bản và mã kiểm tra SRI cố định. Chỉ mã thư viện được tải; nội dung
lời giải không được gửi đến CDN. Công thức được chuyển sang MathML, không tải
thêm bộ font hoặc stylesheet. Nếu CDN/CSP chặn thư viện hoặc công thức không
hỗ trợ, script giữ nguyên công thức gốc để vẫn đọc được.

Script chỉ hỗ trợ nhóm cú pháp Markdown thông dụng, không phải toàn bộ CommonMark.
HTML từ AI không được thực thi; ảnh/iframe trong Markdown không tự tải.
Nội dung gốc vẫn được lưu trong JSON. Khi xuất PDF, lời giải cũng được định dạng
và công thức được xử lý trước khi mở hộp thoại in.

### Phân tích ảnh chụp màn hình

1. Trên Windows, nhấn **Win+Shift+S** và chụp vùng câu hỏi.
2. Mở **AI Study**, bấm vào ô **Nội dung luyện tập** rồi nhấn **Ctrl+V**.
3. Có thể nhập thêm yêu cầu hoặc xóa từng ảnh trước khi gửi.
4. Bấm **Phân tích**. Hỗ trợ chỉ ảnh hoặc chữ kèm ảnh, định dạng PNG, JPEG, WebP và GIF.

Ảnh chỉ gửi đến API đã cấu hình khi bấm **Phân tích**. Sau khi phân tích
thành công và lưu lịch sử, ảnh đính kèm tự xóa khỏi khung để không gửi nhầm
sang câu tiếp theo. Nếu API lỗi, ảnh vẫn giữ để thử lại.

### Xuất PDF có ảnh

1. Bấm **Xuất PDF**. Cho phép cửa sổ bật lên nếu trình duyệt yêu cầu.
2. Script dựng trang lịch sử theo thứ tự cũ đến mới và đợi ảnh tải xong.
3. Trong hộp thoại in, chọn **Lưu dưới dạng PDF**, khổ **A4**, rồi bấm **Lưu**.
4. Nếu đã đóng hộp thoại, bấm **In / Lưu PDF** trên trang xuất để mở lại.

PDF hiển thị ảnh trực tiếp, không in chuỗi base64. Các lựa chọn A, B, C, D
nằm trên từng dòng; dữ liệu lịch sử cũ có đủ nhãn A–D cùng dòng cũng được
tách khi nhận diện được. Chữ trong tài liệu vẫn chọn và sao chép được.
Nếu trình duyệt tự thêm địa chỉ vào đầu/chân trang, tắt **Đầu trang và chân trang** trong cài đặt in.

Lịch sử gồm câu hỏi, lựa chọn nếu có, đáp án, lời giải và ảnh đã lưu.
Ảnh của các mục cũ chưa lưu ảnh không thể khôi phục. **Xuất JSON** giữ
ảnh dưới dạng base64 để sao lưu; **Xuất PDF** dùng để đọc và in.
Lịch sử không được gửi lên máy chủ riêng để tạo PDF; hãy bảo vệ file xuất
nếu nội dung câu hỏi hoặc ảnh có thông tin cá nhân.

---

## Giới hạn đã biết

- **Trang vẽ đề bằng `<canvas>`**: không tự đọc được; có thể chụp màn hình rồi dán ảnh để phân tích.
- **Ảnh ngoài khối câu hỏi/lựa chọn**: không tự thu thập; dùng **Vùng câu hỏi** chọn riêng khối đề hoặc dán ảnh thủ công.
- **Trang chặn CSP mạnh**: vẫn chạy vì panel nằm trong closed shadow root, nhưng có thể bị chặn ở vài site.
- **Đổi theme bằng biến CSS không phát mutation**: màu chữ làm mới chậm nhất 4 giây.
- **Nền là ảnh/gradient**: lấy màu khối cha gần nhất có `background-color`, có thể lệch tông.
- **Công thức toán**: cần trình duyệt hỗ trợ MathML và tải được thư viện KaTeX; nếu không, công thức giữ dạng LaTeX gốc.

---

## Cấu trúc repo

```
AI_Study_Assistant_v1.user.js   Script chính (kéo thả được vào Tampermonkey)
AI_Study_Assistant_v1.meta.js   Metadata phiên bản cho trình quản lý userscript
Ai_v2.user.js                   Bản cũ, chỉ để tham khảo
LICENSE                         GPL-3.0
docs/
  PC.md                         Hướng dẫn cài trên máy tính
  MOBILE.md                     Hướng dẫn cài trên điện thoại
  FEATURES.md                   Chi tiết kỹ thuật và luồng xử lý
```

---

## Ghi công

Phần bỏ chặn Wayground dựa trên
[quizizz_cheat](https://github.com/kumiyuki/quizizz_cheat) của **kumiyuki** (GPL-3.0).

## Giấy phép

GPL-3.0. Xem [LICENSE](LICENSE).

## Lưu ý sử dụng

Công cụ này đọc đề và đưa ra đáp án thay bạn. Dùng để **ôn tập** thì hợp lý:
tắt **Tự động**, chỉ bấm **Phân tích** khi muốn đối chiếu lời giải sau khi
đã tự trả lời.

Dùng để làm bài kiểm tra đang tính điểm, hoặc để né cơ chế chống gian lận
của trường, là vi phạm quy chế học vụ và có thể bị kỷ luật. Tác giả không
chịu trách nhiệm cho việc dùng sai mục đích.
