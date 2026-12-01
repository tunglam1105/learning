# Bài 1 — Làm trang web / webgame bằng Claude Code (không cần biết code)

## 1. Ý tưởng chính
Bạn **không viết code**. Bạn **mô tả** điều mình muốn bằng tiếng Việt, Claude viết code,
bạn **xem kết quả** rồi **nói chỗ cần sửa**. Lặp lại vòng này:

```
Mô tả  →  Claude làm  →  Bạn xem thử  →  Nói chỗ muốn sửa  →  (lặp lại)
```

## 2. Vài khái niệm (chỉ cần hiểu sơ)
| Từ | Nghĩa dễ hiểu |
|---|---|
| **HTML** | Khung của trang: chữ, nút, hình |
| **CSS** | Trang trí: màu, cỡ chữ, bố cục |
| **JavaScript** | Làm trang "sống": bấm nút, nhân vật di chuyển, tính điểm |
| **File `index.html`** | Một file duy nhất chứa cả 3 thứ trên — mở bằng trình duyệt là chạy |
| **Repo / commit / push** | Kho lưu trên GitHub / "lưu lại một phiên bản" / "đẩy lên mạng" |

## 3. Cách viết yêu cầu tốt (quan trọng nhất)
Một yêu cầu tốt có 4 phần: **Làm gì – Trông thế nào – Chơi ra sao – Chạy ở đâu**.

❌ Kém: `làm game`

✅ Tốt:
> Làm một webgame tên "Hái Sao" trong 1 file HTML. Sao rơi từ trên xuống, mình kéo
> cái giỏ để hứng. Hứng được +1 điểm, rơi mất thì mất 1 mạng, có 3 mạng. Thỉnh thoảng
> có bom, hứng bom mất mạng. Nền tối, chữ tiếng Việt, chơi được trên điện thoại.

Mẹo:
- **Mỗi lần sửa một thứ**: "Cho giỏ to hơn", "Thêm âm thanh khi hứng sao".
- **Tả lỗi bằng những gì bạn thấy**: "Bấm Bắt đầu mà không có gì rơi" — không cần biết nguyên nhân.
- **Nhờ giải thích**: "Giải thích đoạn này như cho người không biết code".
- **Xin xem thử**: "Đăng lên cho mình chơi thử" (Claude có thể tạo link xem trực tiếp).
- **Lưu lại**: "Commit và push giúp mình".

## 4. Ví dụ có sẵn: game "Hái Sao"
File: `projects/hai-sao/index.html` — Claude đã làm sẵn từ đúng câu yêu cầu ở trên.

Mở file, tìm phần **CÀI ĐẶT GAME** ở đầu đoạn script:
```js
const TOC_DO_ROI = 2;     // sao rơi nhanh cỡ nào
const TANG_TOC = 0.1;     // mỗi điểm làm sao rơi nhanh thêm
const TI_LE_BOM = 0.2;    // 20% vật rơi là bom
const SO_MANG = 3;
```
Đây là chỗ duy nhất bạn có thể tự sửa bằng tay mà không sợ hỏng — chỉ đổi con số.

## 5. Bài tập hôm nay
Gõ lần lượt từng câu cho Claude (mỗi lần một câu, chơi thử xong mới gõ câu sau):

1. "Cho mình chơi thử game Hái Sao."
2. "Đổi số mạng thành 5 và cho sao rơi chậm hơn."
3. "Thêm loại sao vàng to, hứng được +5 điểm, hiếm gặp."
4. "Lưu điểm cao nhất, hiện ở góc trên."
5. **Tự nghĩ**: một thay đổi bạn thích (đổi hình giỏ thành con mèo 🐱, thêm nhạc, thêm màn chơi…).
6. "Commit và push giúp mình."

Bài thêm (tuỳ chọn): Thử yêu cầu một **trang web giới thiệu bản thân** — tên, sở thích,
ảnh đại diện bằng emoji, một nút "Liên hệ". Dùng công thức 4 phần ở mục 3.

## 6. Bài sau (gợi ý)
- Bài 2: Đưa game lên mạng để bạn bè chơi (GitHub Pages).
- Bài 3: Cân bằng độ khó game bằng skill `game-balance-analysis`.
