# flutter_moviex_app

# MovieX - Ứng dụng Khám phá Phim ảnh

**MovieX** là một ứng dụng di động được xây dựng bằng **Flutter**, cho phép người dùng khám phá thế giới phim ảnh rộng lớn thông qua API của TMDB. Ứng dụng tích hợp các tính năng hiện đại như dịch nội dung tự động bằng AI, quản lý yêu thích qua Firebase và giao diện người dùng tối ưu.

---

## 🚀 Các Tính Năng Chính

* **Khám phá Phim:** Xem danh sách phim đang thịnh hành (Trending), phổ biến (Popular), sắp ra mắt (Upcoming) và đang chiếu (Now Playing).
* **Tìm kiếm:** Tìm kiếm phim nhanh chóng theo tên.
* **Chi tiết Phim:** Xem thông tin chi tiết, điểm đánh giá, ngày phát hành và xem trailer trực tiếp từ YouTube.
* **Dịch AI tự động:** Tích hợp **Google ML Kit** để dịch tóm tắt phim từ tiếng Anh sang tiếng Việt trực tiếp trên thiết bị.
* **Quản lý Tài khoản:** Đăng ký, đăng nhập và xác thực người dùng thông qua **Firebase Authentication**.
* **Danh sách Yêu thích:** Lưu trữ các bộ phim yêu thích vào đám mây (**Firestore**) để truy cập từ bất kỳ thiết bị nào.
* **Giao diện Dark Mode:** Thiết kế hiện đại với tông màu đen và cam chủ đạo, mang lại trải nghiệm xem phim chuyên nghiệp.

---

## 🛠 Công Nghệ Sử Dụng

| Thành phần | Công nghệ |
| :--- | :--- |
| **Framework** | [Flutter](https://flutter.dev/) |
| **Backend / Auth** | [Firebase](https://firebase.google.com/) |
| **Database** | Cloud Firestore |
| **API Phim** | [TMDB API](https://www.themoviedb.org/documentation/api) |
| **AI Translation** | Google ML Kit (On-device translation) |
| **Video Playback** | URL Launcher (YouTube) |

---

## 📦 Cấu trúc Thư mục Chính

* `lib/main.dart`: Điểm khởi đầu của ứng dụng và cấu hình Theme.
* `lib/screens/`: Chứa các màn hình giao diện (Splash, Login, Home, Movie Detail, v.v.).
* `lib/services/`: Các lớp xử lý logic API (MovieService), Firebase (AuthService, FavoriteService).
* `lib/models/`: Định nghĩa các đối tượng dữ liệu (Movie).
* `lib/constants/`: Lưu trữ API Key và các hằng số hệ thống.

---

## ⚙️ Cài đặt

1.  **Clone dự án:**
    ```bash
    git clone <url-cua-repo>
    ```

2.  **Cài đặt dependencies:**
    ```bash
    flutter pub get
    ```

3.  **Cấu hình Firebase:**
    * Thay thế hoặc cập nhật tệp `firebase_options.dart` với cấu hình từ Firebase Console của bạn.
    * Đảm bảo đã kích hoạt *Email/Password Authentication* và *Firestore* trên Firebase.

4.  **Cấu hình API TMDB:**
    * Mở `lib/constants/api_constants.dart` và thêm `apiKey` của bạn từ TMDB.

5.  **Chạy ứng dụng:**
    ```bash
    flutter run
    ```

---

## 

Dự án này được tạo ra cho mục đích học tập và tham khảo.

---

**Phát triển bởi Khánh Linh** *Chúc bạn có những giây phút xem phim vui vẻ với MovieX!*
