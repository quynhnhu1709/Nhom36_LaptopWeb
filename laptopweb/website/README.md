# Website Bán Laptop
(Dự án môn Phát triển Web Nâng cao)

Đây là một dự án website thương mại điện tử hoàn chỉnh, xây dựng trên nền tảng **PHP thuần** và **MySQL**. Trang web cho phép người dùng xem, tìm kiếm, đặt hàng và quản lý giỏ hàng. Trang web cũng bao gồm một trang quản trị (Admin Dashboard) đầy đủ chức năng để quản lý toàn bộ hệ thống.

## Tính năng nổi bật

### 1. Phía Người dùng (Client)
* **Trang chủ động:** Slider giới thiệu sản phẩm, danh mục nổi bật và các sản phẩm mới nhất.
* **Quản lý sản phẩm:** Xem sản phẩm theo danh mục, xem chi tiết sản phẩm.
* **Tìm kiếm:** Tìm kiếm sản phẩm theo tên.
* **Tài khoản:** Đăng ký, đăng nhập và quản lý thông tin cá nhân, cập nhật địa chỉ.
* **Giỏ hàng:** Thêm/xóa/cập nhật số lượng sản phẩm trong giỏ hàng.
* **Đặt hàng:** Quy trình thanh toán và xem lại lịch sử đơn hàng đã đặt.
* **Liên hệ:** Gửi phản hồi, lời nhắn cho quản trị viên.

### 2. Phía Quản trị (Admin)
* **Đăng nhập an toàn:** Trang đăng nhập riêng biệt cho quản trị viên.
* **Dashboard tổng quan:** Thống kê nhanh tổng doanh thu (chờ xử lý, đã hoàn thành), tổng số đơn hàng, số lượng sản phẩm, và tài khoản.
* **Quản lý Sản phẩm:** Thêm, sửa, xóa sản phẩm (bao gồm tên, giá, danh mục và hình ảnh).
* **Quản lý Đơn hàng:** Xem tất cả đơn đặt hàng và cập nhật trạng thái thanh toán (ví dụ: từ "Chưa giải quyết" sang "Hoàn thành").
* **Quản lý Tài khoản:** Xem, xóa các tài khoản người dùng và tài khoản admin khác.
* **Phản hồi:** Đọc và xóa các lời nhắn từ trang liên hệ của người dùng.

## Công nghệ sử dụng
* **Backend:** PHP 8 (thuần)
* **Database:** MySQL
* **Frontend:** HTML5, CSS3, JavaScript
* **Web Server:** Apache (thông qua XAMPP)

## Hướng dẫn cài đặt và chạy dự án

### Yêu cầu
* Đã cài đặt **XAMPP** (với Apache và MySQL).

### Các bước cài đặt
1.  **Sao chép mã nguồn:**
    * Sao chép toàn bộ thư mục dự án (tên là `laptopweb`) vào thư mục `htdocs` của XAMPP.
    * Đường dẫn đầy đủ sẽ là: `D:\xampp\htdocs\laptopweb`

2.  **Khởi động Server:**
    * Mở **XAMPP Control Panel**.
    * Nhấn **Start** cho hai module: **Apache** và **MySQL**.

3.  **Nhập Cơ sở dữ liệu:**
    * Mở trình duyệt và truy cập `http://localhost/phpmyadmin`.
    * Tạo một cơ sở dữ liệu mới với tên chính xác là `laptop_db`.
    * Chọn cơ sở dữ liệu `laptop_db` vừa tạo, vào tab **Import**.
    * Nhấn "Choose File" và chọn tệp `db_laptopshop.sql` (nằm trong thư mục `D:\xampp\htdocs\laptopweb`).
    * Nhấn **Import** để tải dữ liệu.

4.  **Khắc phục lỗi tên tệp ảnh (Rất quan trọng):**
    * Để ảnh sản phẩm hiển thị đúng, hãy vào thư mục `D:\xampp\htdocs\laptopweb\uploaded_img\`
    * Đảm bảo tên các tệp ảnh khớp với cơ sở dữ liệu. Cụ thể:
        * `dell-xps-15.jpg`
        * `hp-spectre-x360.png`
        * `asus-zephyrus-g14.jpg`
        * `surface-laptop-5.png`
        * *(Và các tệp khác như `lenovo-legion-5.jpg`, `macbook-pro-14.png`...)*

5.  **Hoàn tất!**

## Truy cập trang web
Sau khi hoàn tất cài đặt, bạn có thể truy cập:

* **Trang người dùng:**
    `http://localhost/laptopweb/home.php`
* **Trang quản trị (Admin):**
    `http://localhost/laptopweb/admin/admin_login.php`

### Tài khoản Admin (Mặc định)
Sử dụng một trong các tài khoản sau để đăng nhập trang Admin:

**Tài khoản 1:**
* **Tên đăng nhập:** `admin`
* **Mật khẩu:** `123456`

**Tài khoản 2:**
* **Tên đăng nhập:** `quynhnhu`
* **Mật khẩu:** `123456`

### Hình ảnh demo <br/>
![Trang chủ](./img_demo/Home.png?raw=true "Home")<br/>
![Giới thiệu](/img_demo/About.png?raw=true "About")<br/>
![Sản phẩm](./img_demo/Product.png?raw=true "Product")<br/>
![Đặt hàng](./img_demo/Orders.png?raw=true "Orders")<br/>
![Liên hệ](./img_demo/Contact.png?raw=true "Contact")<br/>
![Giỏ hàng](./img_demo/Cart.png?raw=true "Cart")<br/>
![Thông tin cá nhân](./img_demo/Profile.png?raw=true "Profile")<br/>
