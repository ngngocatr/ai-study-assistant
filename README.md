# AI Study Assistant

Userscript đọc câu hỏi trên trang luyện tập, gửi cho AI (chuẩn OpenAI
Chat Completions) và hiện đáp án ngay trên màn hình. Kèm bộ bỏ chặn
anti-cheat của Wayground.

**Nút và thẻ đáp án không có nền**, kéo thả được, màu chữ tự lấy theo
theme của trang nên chỉ hiện rõ khi rê chuột vào.

- Cài trên máy tính: [docs/PC.md](docs/PC.md)
- Cài trên điện thoại: [docs/MOBILE.md](docs/MOBILE.md)

---

## Tính năng

| Nhóm | Chi tiết |
|---|---|
| Đọc câu hỏi | Bắt câu hỏi trên trang, tự cập nhật khi chuyển câu (kể cả trang một-trang SPA) |
| Đọc ảnh | Gửi kèm tối đa 3 ảnh trong vùng câu hỏi (`<img>`, `srcset`, `background-image`, `<svg>` inline) |
| Trả lời | Dòng đầu luôn là `Đáp án: B` hoặc `Đáp án: A, C`; giải thích chỉ lưu vào lịch sử |
| Thẻ nổi | Chỉ chữ, không nền, kéo thả, màu theo theme trang, mờ khi rảnh — rê chuột mới rõ |
| Tô đáp án | Viền xanh quanh lựa chọn khớp chữ cái AI trả về |
| Chọn vùng | Nút **Vùng câu hỏi** để chỉ định chính xác khối chứa đề bài |
| Lịch sử | 200 mục gần nhất, xuất JSON, có lời giải đầy đủ |
| Chống gọi trùng | Cache theo nội dung câu + lựa chọn + ảnh; giãn cách 2,5 giây; tối đa 15 lần/phút |
| Wayground | Bỏ cảnh báo thoát fullscreen, chặn request `playerinfraction` / `_anserver` / `sentry` |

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
Model chỉ-text thì script tự bỏ ảnh, đọc phần chữ; nếu đề nằm hết
trong hình thì trả `?`.

---

## Dùng hằng ngày

| Thao tác | Kết quả |
|---|---|
| Bấm **AI Study** | Mở/đóng bảng điều khiển |
| Giữ và kéo nút / thẻ | Đổi vị trí, lưu lại cho lần sau |
| Bôi đen chữ rồi bấm **AI Study** | Đưa đoạn bôi đen vào ô câu hỏi |
| Tick **Tự động** | Tự đọc đề và tự hỏi mỗi khi câu đổi |
| Tick **Tô đáp án** | Viền xanh quanh lựa chọn đúng |
| **Vùng câu hỏi** | Bấm lên trang để chỉ định khối đề bài (Esc huỷ) |
| **Chép** trên thẻ | Chép đáp án gọn vào clipboard |
| **Lịch sử** | Xem lời giải đầy đủ của các lần trước |

Menu Tampermonkey cũng có: **AI Study: cấu hình** và **AI Study: bật/tắt tự động**.

---

## Giới hạn đã biết

- **Trang vẽ đề bằng `<canvas>`**: không đọc được (không có URL ảnh để tải).
- **Ảnh cách khối đề hơn 3 cấp DOM**: bỏ sót.
- **Trang chặn CSP mạnh**: vẫn chạy vì panel nằm trong closed shadow root, nhưng có thể bị chặn ở vài site.
- **Đổi theme bằng biến CSS không phát mutation**: màu chữ làm mới chậm nhất 4 giây.
- **Nền là ảnh/gradient**: lấy màu khối cha gần nhất có `background-color`, có thể lệch tông.

---

## Cấu trúc repo

```
AI_Study_Assistant_v1.user.js   Script chính (kéo thả được vào Tampermonkey)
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
