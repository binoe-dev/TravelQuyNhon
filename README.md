# Quy Nhơn 28/11

Trang web tĩnh một file cho lịch trình một ngày ở Quy Nhơn (Thứ Bảy 28/11/2026). Bấm từng điểm để xem ảnh, giờ mở cửa và mở Google Maps.

## Cấu trúc

```
index.html   toàn bộ giao diện, CSS và JavaScript trong một file
img/         ảnh của từng địa điểm (JPG đã nén)
```

Không cần cài đặt hay build. Mở `index.html` bằng trình duyệt là chạy. Trang chỉ tải thêm font từ Google Fonts nên cần có mạng để hiện đúng font.

## Đăng lên GitHub Pages

1. Tạo repository mới và đẩy toàn bộ thư mục này lên nhánh `main`.
2. Vào Settings, chọn Pages.
3. Ở mục Build and deployment, chọn Deploy from a branch, nhánh `main`, thư mục `/ (root)`, rồi Save.
4. Sau vài phút trang chạy tại `https://<tên-tài-khoản>.github.io/<tên-repo>/`.

## Chỉnh sửa

- Mỗi điểm là một thẻ `<details class="stop">` trong `index.html`. Đổi giờ, mô tả hoặc link Google Maps trực tiếp trong thẻ đó.
- Màu và font nằm ở khối `:root` đầu phần `<style>`.
- Thay ảnh bằng cách ghi đè file cùng tên trong `img/`.

## Lưu ý về ảnh

Ảnh được lấy từ Google Maps, do người dùng đóng góp. Nếu để repository công khai, nên thay bằng ảnh của chính bạn hoặc ảnh có giấy phép sử dụng.

## Bản đồ bên trái

Sơ đồ 2D vẽ bằng SVG ngay trong `index.html`, không cần thư viện hay bản đồ nền bên ngoài. Vị trí các điểm lấy từ tọa độ Google Maps; đường bờ biển là nét vẽ đơn giản hóa. Cháo lòng và chè là vị trí ước lượng (viền đứt). Tọa độ nằm trong biến `stops` trong đoạn script cuối file, sửa ở đó nếu đổi quán.
