# Dịch vụ Tự động hóa & Web QR

Trang Portfolio + Bảng giá + Khung tạo yêu cầu báo giá nhanh (0đ vận hành trên GitHub Pages).

## Cách cập nhật thông tin cá nhân (chỉ sửa 1 file)
Mở [site-config.js](site-config.js) và điền:
- `brandName`: tên thương hiệu / tên hiển thị
- `zaloPhone`: số Zalo cá nhân (chỉ gồm chữ số, ví dụ `"0912345678"`)
- `telegramUsername`: username Telegram cá nhân (không gồm `@`)
- `zalopayQrImage`: lưu ảnh mã QR ZaloPay vào `assets/zalopay-qr.png` rồi điền `"assets/zalopay-qr.png"`

Sau đó push lại lên GitHub, trang web sẽ tự cập nhật sau vài chục giây.
