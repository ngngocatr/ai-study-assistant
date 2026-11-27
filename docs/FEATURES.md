# Chi tiết kỹ thuật

Cách script hoạt động bên trong. Dành cho người muốn đọc code hoặc
sửa lại.

Quay lại: [README chính](../README.md)

---

## Kiến trúc tổng thể

```
┌─ document-start ──────────────────────────────────────────┐
│  W = unsafeWindow (object của PAGE, không phải sandbox)   │
├───────────────────────────────────────────────────────────┤
│  PHẦN A — Wayground helper (chỉ khi host = wayground.com) │
│    • patch requestFullscreen                              │
│    • patch history.replaceState (bắt SPA nav)             │
│    • MutationObserver gỡ modal cảnh báo                   │
│    • chặn XHR / fetch / sendBeacon theo tên URL           │
├───────────────────────────────────────────────────────────┤
│  PHẦN B — AI Study (mọi trang https)                      │
│    • panel closed shadow root                             │
│    • config / history qua GM_setValue                     │
│    • gọi API bằng GM_xmlhttpRequest                       │
├───────────────────────────────────────────────────────────┤
│  PHẦN C — Tự động đọc đề                                  │
│    • detect() → tìm vùng câu hỏi                          │
│    • collectImages() → gom ảnh                            │
│    • autoAsk() → cache + rate limit + gọi AI              │
│    • MutationObserver + poll 1,5 s                        │
├───────────────────────────────────────────────────────────┤
│  PHẦN D — Giao diện                                       │
│    • makeDraggable() → pointer events                     │
│    • applyTheme() → đo nền, sinh biến CSS                 │
└───────────────────────────────────────────────────────────┘
```

---

## Vì sao chạy ở `document-start`

Wayground cài `requestFullscreen` và `fetch` ngay khi trang tải. Nếu
script chạy ở `document-idle`, các hàm gốc đã bị trang ghi đè, patch
của ta vô hiệu. `document-start` đảm bảo patch xong trước.

Panel UI phải chờ `DOMContentLoaded` vì `document.body` chưa tồn tại.
Dùng hàm `onReady()` bọc lại.

---

## Vì sao dùng `unsafeWindow`

Tampermonkey chạy script trong sandbox riêng. `window` trong sandbox là
object giả, không phải window thật của trang. Muốn ghi đè
`Element.prototype.requestFullscreen` của trang thì phải thao tác trên
`unsafeWindow` — nếu không, trang không bị ảnh hưởng gì.

```js
const W = (typeof unsafeWindow !== 'undefined' && unsafeWindow) ? unsafeWindow : window;
```

Mọi patch (`W.fetch`, `W.history`, `W.XMLHttpRequest`) đều dùng `W`,
không dùng `window`.

---

## Phát hiện vùng câu hỏi

Ba tầng, dừng ở tầng đầu tiên tìm được:

### Tầng 1 — selector đã lưu

Người dùng bấm **Vùng câu hỏi** rồi chọn một element. Script sinh CSS
path bằng `cssPath()` (ưu tiên `#id`, sau đó `tag:nth-of-type(n)` đi
ngược tối đa 10 cấp), lưu vào `autoCfg.selector`.

### Tầng 2 — danh sách class/attribute quen thuộc

```
[data-cy*="question"]  [data-testid*="question"]
[class*="questionText"] [class*="question-title"]
[class*="quizQuestion"] [class*="promptText"]
.question-text .question-title .student-question
```

Duyệt theo thứ tự, lấy element đầu tiên có chữ dài 6–1500 ký tự và
đang hiển thị.

### Tầng 3 — heuristic chấm điểm

Quét `div, section, article, p, h1-h4, li, td, span` trong scope
(`main`, `[role=main]`, `[class*=quiz]`, `#root`, ...), chấm điểm:

| Điều kiện | Điểm |
|---|---|
| Dấu `?` hoặc `？` | +120 |
| Từ để hỏi (what/which/how/...) | +60 |
| Bắt đầu bằng choose/select/pick/find | +40 |
| Độ dài 15–400 ký tự | +40 |
| Node lá (không có con) | +30 |
| Tổ tiên có class chứa question/quiz/prompt | +260 mỗi cấp |
| Tổ tiên có class chứa nav/header/footer/modal/toast | −600 mỗi cấp |
| Là `<main>` hoặc `role=main` | +150 |
| Độ dài chữ | +min(len, 420) |

Điều kiện loại: chữ trùng khít với cha (giữ node sâu nhất), dưới 2 từ
và dưới 40 ký tự, hơn 12 phần tử con, chữ ngoài khoảng 10–900.

---

## Phát hiện lựa chọn

`findOptions(qEl)` bắt đầu từ **cha** của element câu hỏi (không phải
chính nó — vì `closest()` trên `qEl` có thể trả về `qEl` khi class của
nó khớp `question`, dẫn tới không tìm được lựa chọn nào).

Selector lựa chọn:

```
[data-cy*="answer"]  [data-testid*="answer"]
[class*="answer"]    [class*="option"]
[role="radio"]       [role="button"][class*="choice"]
```

Lọc: bỏ của script, bỏ phần tử ẩn, chỉ giữ node lá (không chứa node
ứng viên khác), khử trùng theo nội dung, lấy tối đa 8 lựa chọn.

---

## Xử lý ảnh

Câu hỏi có hình (hình học, biểu đồ, ảnh chụp đề) thì chỉ gửi chữ là vô
nghĩa. `collectImages()` gom tối đa 3 ảnh:

| Nguồn | Cách lấy |
|---|---|
| `<img>` | `currentSrc` hoặc `src` |
| `srcset` | phần tử cuối (độ phân giải cao nhất) |
| `background-image` | regex `url(...)` trên thuộc tính `style` |
| `<svg>` inline | `XMLSerializer` → base64 data URI |

Lọc bỏ:
- Ảnh dưới 40×40 px (icon, emoji) — **chỉ khi trang có layout thật**
- Tên file chứa `icon|emoji|favicon|sprite|logo|avatar|bullet|spinner`
- Data URI rác, `blob:` không tải được

Ảnh được tải qua `GM_xmlhttpRequest` với `responseType: 'blob'` để
không vướng CORS, rồi `FileReader` đổi thành base64. Giới hạn 6 MB/ảnh.

Gửi đi dạng chuẩn OpenAI vision:

```json
{ "role": "user", "content": [
    { "type": "text", "text": "Câu hỏi:\n..." },
    { "type": "image_url", "image_url": { "url": "data:image/png;base64,..." } }
] }
```

Không có ảnh thì content là string thuần để tương thích mọi provider.

**Fallback:** model trả 400/422 hoặc lỗi chứa `image|vision|multimodal`
→ tự gửi lại bằng chữ, thẻ hiện `Đáp án (chữ)`.

---

## Tách chữ cái từ câu trả lời

AI được yêu cầu dòng đầu đúng dạng `Đáp án: X`. `parseLetters()`:

1. Lấy dòng không rỗng đầu tiên.
2. Match `/đáp\s*án\s*[:\-–]?\s*(.+)$/i` (hoặc `answer|correct`).
3. Bắt `/\b[A-H]\b/g` trong phần sau dấu hai chấm.
4. Lọc: chữ cái phải nằm trong khoảng số lựa chọn thực tế.
5. Khử trùng.

`compactAnswer()` dùng kết quả đó để hiện `B` hoặc `A, C`. Nếu không
tách được chữ cái (câu tự luận), lấy dòng đầu, bỏ tiền tố "Đáp án:",
cắt 34 ký tự.

Thẻ nổi **không bao giờ** hiện lời giải. Lời giải đầy đủ chỉ vào
lịch sử.

---

## Chống gọi trùng và rate limit

Ba lớp bảo vệ:

| Lớp | Cơ chế |
|---|---|
| Cache | `Map` khoá = hash(nội dung câu + lựa chọn + danh sách ảnh), tối đa 400 mục, xoá cũ nhất |
| Giãn cách | `MIN_GAP_MS = 2500` — không gọi 2 lần trong 2,5 giây |
| Hạn mức | `MAX_PER_MIN = 15` — tối đa 15 lần/phút |

Ngoài ra `tick()` chỉ gọi khi chữ ký câu hỏi (`sig`) thay đổi. Đang
chờ request mà câu đổi thì lưu vào `pendingFound`, xong request cũ mới
gọi tiếp — tránh chồng request.

---

## Bắt chuyển câu

Hai cơ chế song song:

1. **MutationObserver** trên `document.body`, `{ childList, subtree, characterData }` — bắt đổi DOM.
2. **Poll 1,5 giây** — bắt trường hợp SPA đổi state mà không phát mutation ở body.

Cả hai gọi `schedule()` → debounce 400ms → `tick()`.

---

## Màu chữ theo theme

`applyTheme()`:

1. `elementFromPoint()` tại vị trí nút/thẻ để biết trang đang vẽ gì phía sau. Tạm đặt `host.style.pointerEvents = 'none'` để không tự bắt chính mình.
2. `bgOf()` đi ngược cây DOM tối đa 30 cấp, tìm `backgroundColor` có alpha > 0.5 đầu tiên.
3. `luminance(bg)` quyết định nền tối hay sáng.
4. `inkFrom(bg, amount, alpha)` trộn màu nền về phía tương phản:

   | Biến | amount | alpha | Dùng cho |
   |---|---|---|---|
   | `--ai-ink` | 0.28 | 0.32 (tối) / 0.46 (sáng) | Đáp án, trạng thái rảnh |
   | `--ai-ink-strong` | 0.88 | 1 | Đáp án khi hover |
   | `--ai-btn` | 0.24 | như ink | Nút AI Study |
   | `--ai-btn-strong` | 0.84 | 1 | Nút khi hover |
   | `--ai-halo` | — | — | `text-shadow` quầng (đen trên nền tối, trắng trên nền sáng) |

Kết quả đo thực tế: trạng thái rảnh lệch ~0.08 độ sáng so với nền
(gần như tàng hình), hover đạt tương phản 5–9:1 (đọc rõ).

Cập nhật lại khi: `html`/`body` đổi `class`/`style`/`data-theme`,
resize cửa sổ, và poll mỗi 4 giây (bắt đổi theme bằng biến CSS không
phát mutation).

---

## Kéo thả

`makeDraggable(el, key)` dùng Pointer Events — một code chạy cho cả
chuột và cảm ứng.

```
pointerdown → ghi (clientX, clientY, rect.left, rect.top), setPointerCapture
pointermove → nếu di > 4px mới tính là kéo; cập nhật left/top, kẹp trong viewport
pointerup   → lưu vào GM_setValue('ui'), set suppressClick = true 60ms
```

`suppressClick` để nút launch không mở panel ngay sau khi kéo. Listener
`click` ở capture phase chặn sự kiện nếu cờ đang bật.

Vị trí lưu dạng `{ left, top }` cho cả `uiCfg.launch` và `uiCfg.card`,
khôi phục lúc mount, kẹp lại trong viewport phòng trường hợp đổi độ
phân giải.

---

## Wayground helper

| Chức năng | Cách làm |
|---|---|
| Bỏ fullscreen | `/join/pre-game` → `requestFullscreen = () => Promise.resolve()` |
| Khôi phục fullscreen | `/join/game` → trả lại hàm gốc |
| Bắt SPA nav | patch `history.replaceState`, đọc URL mới mỗi lần gọi |
| Gỡ modal cảnh báo | MutationObserver + quét mỗi 250ms (tối đa 150 giây) tìm `.modal-container` chứa `.fullscreen-exit-warning-container` → `remove()` |
| Ẩn toast | `.toast.toast-alert` → `display: none` |
| Chặn request | XHR `send()`, `fetch()`, `sendBeacon()` — URL chứa `playerinfraction`, `_anserver`, `sentry` (sau khi lowercase và bỏ space/dash) thì không gửi |

XHR bị chặn: `return` luôn, không gọi `super.send()`.
fetch bị chặn: trả `Response(null, { status: 204 })`.
sendBeacon bị chặn: trả `true` (giả lập thành công).

---

## Bảo mật

| Vấn đề | Xử lý |
|---|---|
| API key | Lưu `GM_setValue`, input `type=password`, không ghi ra log |
| Endpoint | Bắt buộc `https://` (trừ localhost), từ chối URL có `username`/`password`/`search`/`hash` |
| Prompt injection | System prompt dặn coi nội dung người dùng là dữ liệu, không làm theo chỉ dẫn nhúng |
| XSS từ trang | Panel trong closed shadow root, không `innerHTML` nội dung AI trả về — chỉ `textContent` |
| Rò dữ liệu | Chỉ gửi nội dung câu hỏi + ảnh trong vùng đề, không gửi cả trang |

---

## Bộ test

Test chạy bằng `jsdom`, giả lập trình duyệt. 10 file, 131 check:

| File | Nội dung |
|---|---|
| `test.js` | Wayground: fullscreen, chặn request, MutationObserver, SPA nav |
| `test-ai.js` | Panel: cấu hình, gọi API, lịch sử, xuất JSON, menu |
| `test-edge.js` | Không có `GM_*`, mount trùng, iframe |
| `test-auto.js` | Tự động đọc đề, cache, tô đáp án, chọn vùng |
| `test-combo.js` | Wayground + auto cùng lúc |
| `test-heur.js` | Heuristic không có class gợi ý, chống gọi dồn |
| `test-img.js` | Gửi ảnh, fallback khi model từ chối ảnh, nhiều đáp án |
| `test-img2.js` | SVG inline, thiếu `XMLSerializer`, lọc icon, câu tự luận |
| `test-ui.js` | Kéo thả, lưu vị trí, kẹp viewport, màu theme |
| `test-ui2.js` | Click sau kéo bị chặn, nút Chép/× vẫn chạy |
