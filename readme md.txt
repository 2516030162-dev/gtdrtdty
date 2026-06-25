# 🍔 FoodHub - Hệ Thống Đặt Thức Ăn Nhanh Trực Tuyến

Chào mừng đến với **FoodHub**, giải pháp giao diện Web App chuyên nghiệp, chuẩn responsive, tối ưu chuyển đổi dành cho các cửa hàng dịch vụ ăn uống (F&B).

---

## 🚀 Các Tính Năng Được Cài Đặt Chi Tiết
* **Real-time Search:** Tìm kiếm món ăn bất kỳ trong menu tức thì dựa trên luồng nhập ký tự của người dùng.
* **Category Filter Optimization:** Đồng bộ hóa bộ lọc danh mục (Burger, Pizza, Đồ uống) song song với công cụ tìm kiếm mà không gây xung đột dữ liệu.
* **Smart Shopping Cart Engine:** Giỏ hàng thông minh cho phép:
  * Tăng / Giảm số lượng trực tiếp trong Pop-up Sidebar.
  * Tự động tính toán Tạm tính, Cộng phí ship và hiển thị Tổng chi phí bằng định dạng tiền tệ `đ` (VND).
  * Tự động xóa sản phẩm ra khỏi danh sách nếu số lượng chỉnh sửa lùi về số 0.

---

## 🛠️ Công Nghệ Phát Triển
* **HTML5:** Cấu trúc layout Semantic tạo tiền đề chuẩn SEO.
* **CSS3 (Advanced):** Sử dụng thiết kế dạng lưới đa chiều (`CSS Grid`) phối hợp mượt mà cùng `Flexbox`. Ứng dụng `CSS Variables` giúp cấu trúc mã màu gọn gàng.
* **JavaScript (ES6+):** Xử lý mảng dữ liệu (Database Giả Lập), áp dụng cấu trúc lặp bậc cao `.map()`, `.filter()`, và `.reduce()` để tính toán hiệu năng giỏ hàng tối ưu.

---

## 📦 Các Bước Triển Khai Lên Github Pages Cá Nhân

1. Tạo một Repository mới trên GitHub cá nhân của bạn với tên: `foodhub-delivery`.
2. Sao chép 4 file mã nguồn (`index.html`, `style.css`, `script.js`, `README.md`) vào thư mục máy tính của bạn.
3. Chạy các lệnh Git sau để đẩy dự án lên đám mây:
   ```bash
   git init
   git add .
   git commit -m "feat: hoàn thành cấu trúc mã nguồn hệ thống bán đồ ăn FoodHub"
   git branch -M main
   git remote add origin [https://github.com/TEN_TAI_KHOAN_CUA_BAN/foodhub-delivery.git](https://github.com/TEN_TAI_KHOAN_CUA_BAN/foodhub-delivery.git)
   git push -u origin main