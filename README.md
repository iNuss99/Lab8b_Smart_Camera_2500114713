# VLSC Smart Camera — Lab 8b

Ứng dụng chụp ảnh bằng CameraX và hỏi Gemini về ảnh vừa chụp.

## Cài đặt
1. Tạo khóa tại https://aistudio.google.com
2. Thêm vào `local.properties` (không commit file này):
   GEMINI_API_KEY=KHOA_CUA_BAN
   GEMINI_MODEL=gemini-2.5-flash
3. Chạy **Build → Rebuild Project**, sau đó chạy trên thiết bị thật.

## Ảnh chụp màn hình
![Màn hình chính](screenshots/anh1.png)
![Kết quả Gemini](screenshots/anh2.png)

## Giới hạn đã biết
- Cần kết nối Internet.
- Ảnh được thu nhỏ còn tối đa 1024 px trước khi gửi; chữ nhỏ có thể đọc sai.
