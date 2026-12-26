# Tiên_Vũ_Kara cho TV Android (.apk)

Bản viết lại cho **Android TV / Google TV / TV box Android**. Đã bỏ mic, echo/reverb, chống hú, vang số.

## Dùng thế nào
- Mở ứng dụng trên TV: màn hình chờ có **mã QR**. Khách quét bằng điện thoại (cùng Wi-Fi với TV) để tìm bài và thêm vào hàng chờ.
- Bấm **OK** trên remote: mở bảng điều khiển (tìm bài ngay trên TV, phát/dừng, qua bài, hát lại, âm lượng, hàng chờ, cài đặt tên quán/chữ chạy/mã QR).
- Remote: Play/Pause, Next hoạt động khi bảng điều khiển đóng. Nút **Back** đóng bảng; bấm Back 2 lần để thoát.
- Nhạc là video **YouTube** (tìm tự động thêm chữ "karaoke"), phát qua trình phát YouTube nhúng nên **không cần tải về**.

## Đổi tone + cân bằng âm lượng (bản 1.1)
- Phát bằng **trình phát gốc** (ExoPlayer) với luồng YouTube lấy bằng NewPipeExtractor: video tới 1080p + âm thanh tốt nhất, không bị giới hạn "cấm phát nhúng".
- **Đổi tone** -12..+12 nửa cung theo thời gian thực, giữ nguyên tốc độ, đổi tức thì. Remote: **mũi tên Lên/Xuống**; bảng OK có nút ♭ Hạ / ♯ Nâng; điện thoại có ♭ ♯ Tone.
- **Cân bằng âm lượng** tự động: đo mức to của bài đang phát và tăng/giảm (tối đa +12/-10 dB) về mức chuẩn, có chống vỡ tiếng. Hơi chậm vài giây đầu bài.
- Kết quả tìm kiếm xếp **bài chất lượng cao** lên đầu (★).
- Nếu trình phát gốc không khởi tạo được, app tự dùng YouTube nhúng dự phòng (khi đó không đổi tone được).

## Giới hạn
- NewPipeExtractor phụ thuộc YouTube: nếu YouTube đổi cách chặn, bài sẽ báo lỗi "Không phát được" và tự qua bài; khi đó cần cập nhật số phiên bản `NewPipeExtractor` trong `app/build.gradle.kts` rồi build lại.
- Cân bằng âm lượng là thời gian thực (không đo trước toàn bài như bản server).
- Không có bài trong máy/USB, không chấm điểm (bản này chưa làm).
- Tìm kiếm đọc trang YouTube, nếu YouTube đổi cấu trúc có thể cần cập nhật app.
- Hát nơi kinh doanh cần giấy phép bài hát; dùng YouTube phải theo điều khoản của YouTube.

## Tạo file APK (chọn 1 cách)
### Cách 1 - GitHub (không cần cài gì)
1. Tạo tài khoản GitHub, tạo repository mới (private cũng được).
2. Tải **toàn bộ** nội dung thư mục này lên (Add file -> Upload files; nhớ cả thư mục `.github`).
3. Vào tab **Actions** -> "Build APK" -> chờ ~5 phút (xanh) -> mở lần chạy đó -> mục **Artifacts** tải `Tien_Vu_Kara-apk` (zip chứa file `.apk`).
### Cách 2 - Android Studio
Mở thư mục này bằng Android Studio -> Build -> Build APK(s).

## Cài lên TV
- Chép file `.apk` vào USB, cắm TV, mở bằng trình quản lý file (bật "Cài đặt từ nguồn không xác định" cho app đó); hoặc
- Dùng app **Send Files to TV** (điện thoại -> TV) rồi mở file; hoặc
- `adb connect <IP-TV>` rồi `adb install Tien_Vu_Kara.apk`.
Cần TV có mạng Internet và điện thoại cùng mạng Wi-Fi/LAN với TV.

## Kiểm thử đã làm
Giao diện TV + trang điện thoại đã kiểm bằng trình duyệt giả lập (thêm bài, trùng bài, ưu tiên, dừng, qua bài, tự sang bài, tắt điều khiển điện thoại, bảng điều khiển bằng phím). Đường điều khiển đổi tone/qua bài/tự sang bài của giao diện đã kiểm với cầu Android giả. Phần Kotlin (ExoPlayer, NewPipeExtractor, AutoGain) **chưa được biên dịch hay chạy trên TV thật**; rất có thể lần build đầu báo lỗi nhỏ, gửi dòng lỗi để sửa.
