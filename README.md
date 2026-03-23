# ABCNews - Hệ Thống Tin Tức Báo Chí (Assignment Dự Án Final)

Dự án trang tin tức điện tử, bao gồm quản lý danh mục biểu đồ, tin tức báo chí, người dùng và đăng ký nhận bản tin (Newsletter). Phân quyền giữa phóng viên và quản trị viên, giao diện tin tức nổi bật và trang chủ.

## 🚀 Công nghệ sử dụng
- **Backend:** Java 17, Servlet / JSP (Jakarta EE)
- **Cơ sở dữ liệu:** Microsoft SQL Server
- **Build Tool:** Maven

## 🗄️ Cấu trúc Model (Database)
- `Categories`: Thể loại tin tức (Thời sự, Giải trí...).
- `Users`: Người dùng (Admin, Phóng viên) cùng giới tính và thông tin cá nhân.
- `News`: Quản lý bài viết (Tiêu đề, ảnh, ngày đăng, lượt xem, tin Nổi bật).
- `Newsletter`: Đăng ký theo dõi nhận bản tin qua Email.

## 🔧 Hướng dẫn Cài đặt & Khởi chạy

### 1. Chuẩn bị Cơ sở dữ liệu
* Tạo database `ABCNews` trong SQL Server.
* Copy chạy Script SQL tạo bảng và thêm Insert Data mẫu.

### 2. Cấu hình kết nối SQL (JdbcHelper.java)
Vào file `src/main/java/utils/JdbcHelper.java` để chỉnh lại user/pass nếu cần thiết:
```java
private static final String URL = "jdbc:sqlserver://localhost:1433;databaseName=ABCNews;encrypt=true;trustServerCertificate=true;";
private static final String USER = "sa";        // Hoặc tên đăng nhập của máy bạn
private static final String PASS = "123456";    // Mật khẩu SQL của bạn
```

### 3. Tài khoản Đăng nhập Mẫu (Test Accounts)
Sau khi run database, bạn có thể sử dụng các tài khoản có sẵn sau để đăng nhập:
- **Quản trị viên (Admin):**
  - Username: `admin`
  - Password: `123`
- **Phóng viên (Reporter):**
  - Username: `rep1` | Password: `123`
  - Username: `rep2` | Password: `123`

### 4. Khởi chạy với Tomcat
* Import project vào **Eclipse IDE**.
* Cấu hình Server **Apache Tomcat 10.x** (Bắt buộc dùng bản 10+ vì sử dụng Servlet 5 - 6 (jakarta)).
* Chuột phải -> Run As -> Run on Server.

---
*Developed for Java Web Final Assignment.*
