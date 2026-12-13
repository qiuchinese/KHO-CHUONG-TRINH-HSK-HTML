# Hướng dẫn đưa game HSK 1 lên GitHub

Thư mục `HSK1/` gồm 37 file, xếp theo thứ tự sau:

```
HSK1/
├── index.html                  ← file mở game (trang chính)
├── HUONG_DAN_GITHUB.md         ← hướng dẫn này
├── data/                       ← ảnh đã đóng gói, mỗi file nhỏ hơn 1 MB
│   ├── hsk1_img_01.js … hsk1_img_06.js   (ảnh 3D, tranh cắt từ sách, ảnh từ vựng)
│   └── LICENSE-FluentEmoji-MIT.txt       (giấy phép bộ ảnh 3D)
├── assets/images/
│   ├── emoji3d-map.js, scenes-map.js, vocab-map.js   (bảng tra ảnh)
│   └── brand/                  ← logo Qiu Chinese (logo, logo nhỏ, biểu tượng tab, logo cho ảnh báo cáo)
├── levels/HSK1/
│   ├── hsk1-game.js            ← nội dung & trò chơi HSK 1
│   └── hsk1.css                ← màu sắc, giao diện game
├── shared/                     ← phần dùng chung: đăng ký học viên, lưu điểm, báo cáo, âm thanh…
└── documentation/              ← tài liệu kỹ thuật (không bắt buộc)
```

**Luôn giữ nguyên cấu trúc này.** Các thư mục `data/`, `assets/`, `levels/`, `shared/` phải nằm cạnh `index.html`.

## Tải lên GitHub (trên trình duyệt)
1. Giải nén `HSK1_GitHub.zip`, sẽ có thư mục `HSK1`.
2. Vào kho (repository) trên GitHub (có thể dùng chung kho với `YCT2`), bấm **Add file → Upload files**.
3. Kéo **cả thư mục `HSK1`** (không phải từng file) vào ô tải lên, rồi bấm **Commit changes**.
   Thư mục chỉ có 37 file (GitHub cho tối đa 100 file mỗi lần), nên tải một lần là đủ.
4. Khi cập nhật bản mới: kéo lại cả thư mục `HSK1` vào kho, các file trùng tên sẽ được thay.

## Bật GitHub Pages để học viên học qua đường link
1. Trong kho: **Settings → Pages**.
2. Mục *Build and deployment*: Source = **Deploy from a branch**, Branch = **main**, thư mục **/(root)**, bấm **Save**.
3. Sau 1–2 phút, link game sẽ là:
   `https://<tên-tài-khoản>.github.io/<tên-kho>/HSK1/`
   Gửi link này cho học viên. Mở được trên máy tính, máy tính bảng và điện thoại.

Lưu ý: GitHub Pages miễn phí yêu cầu kho để chế độ **Public**.

## Dùng không cần mạng
Giải nén thư mục rồi mở `index.html` trực tiếp cũng chạy đầy đủ: ảnh, giọng đọc của trình duyệt, đăng ký học viên, lưu kết quả, tạo ảnh báo cáo.

## Học viên dùng thế nào
1. Mở link → nhập **Họ và tên** + **Tên lớp** → **Bắt đầu học** (lần sau chỉ cần chạm vào tên mình).
2. Học trên bản đồ HSK 1. Mỗi lượt làm bài tự lưu trên máy.
3. Bấm **📊 Kết quả của em** để xem điểm, hoặc **🖼 Ảnh gửi giáo viên** để tạo ảnh PNG rồi gửi qua Zalo / Messenger.

Kết quả học tập lưu trên từng thiết bị/trình duyệt, không gửi lên GitHub hay máy chủ nào.
