# Tiệm Trà Nhỏ Nhàn Nhã (tiemtranhonhan)

## Chạy thử trên điện thoại
- Giải nén ZIP bằng ứng dụng Tệp/Files trên Android.
- Mở thư mục `tiemtranhonhan`, chạm `index.html` để xem thử bằng trình duyệt (một số trình duyệt có thể hạn chế lưu tiến trình khi mở tệp trực tiếp).

## Đưa lên website miễn phí bằng GitHub Pages
1. Truy cập https://github.com/new và tạo repository tên `tiemtranhonhan`.
2. Tải lên toàn bộ 5 tệp: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
3. Vào Settings → Pages → chọn Deploy from a branch, branch `main`, folder `/(root)`, rồi Save.
4. Website sẽ có dạng `https://TEN_GITHUB.github.io/tiemtranhonhan/`.

## Cài lên màn hình Android
Sau khi website chạy bằng HTTPS, mở bằng Chrome → menu ⋮ → Install app hoặc Add to Home screen.

## Tạo APK
Có thể đưa URL website vào https://www.pwabuilder.com/ và làm theo hướng dẫn Android. APK tạo ra cần được kiểm tra trên thiết bị; muốn phát hành Play Store còn có các bước và yêu cầu riêng.

## Lưu tiến trình
Trò chơi lưu tiến trình trên trình duyệt của thiết bị bằng localStorage. Xóa dữ liệu trình duyệt có thể làm mất tiến trình; dữ liệu không tự đồng bộ giữa các thiết bị.
