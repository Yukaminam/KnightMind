# KnightMind

Ứng dụng hỗ trợ phân tích thế cờ, nhận diện bàn cờ thời gian thực và gợi ý nước đi trên Windows, sử dụng xử lý ảnh (Computer Vision) kết hợp engine **Stockfish 19**.

## Tải xuống & Cài đặt (Windows)

[![Tải KnightMind Installer](https://img.shields.io/badge/Tai_ngay-KnightMind_Installer-2ea44f?style=for-the-badge&logo=windows)](https://github.com/Yukaminam/KnightMind/releases/latest/download/KnightMind_WebInstaller.zip)

1. Bấm nút **Tải ngay** ở trên để tải `KnightMind_WebInstaller.zip`.
2. Giải nén toàn bộ file vào một thư mục riêng.
3. Mở `KnightMind.exe`, chọn **Accept** để trình cài đặt tự động tải bản mới nhất cùng Stockfish.
4. Các lần mở sau, ứng dụng sẽ tự kiểm tra và cập nhật phiên bản mới nếu có.

## Tính năng chính

- **Tương thích mọi skin bàn cờ (2D & 3D):** Tự động học đặc điểm 32 quân cờ và ô trống ngay khi bắt đầu ván đấu, kết hợp nhận diện ô highlight nước đi nên không bị phụ thuộc vào bộ template cố định.
- **Tự động phân biệt lượt đi:** Chỉ hiển thị mũi tên gợi ý (hoặc hỗ trợ đi cờ khi bấm `F2`) vào lượt của bạn. Khi đến lượt đối thủ, ứng dụng tự ẩn mũi tên và chờ đối thủ đi xong để đồng bộ ngay nước tiếp theo.
- **Đầy đủ luật cờ đặc biệt:** Hỗ trợ nhập thành (`O-O`, `O-O-O`), bắt tốt qua đường (`En-passant`) và phong cấp (`Promotion`).
- **Tự phục hồi sai lệch vị trí:** Liên tục đối chiếu sự hiện diện của quân cờ trên 64 ô để tự đồng bộ lại nếu bị lỡ nước đi, kèm phím `F10` để quét kiểm tra toàn bộ bàn cờ.
- **Hai chế độ hoạt động:**
  - **Đấu với đối thủ:** Chỉ gợi ý khi đến lượt bạn.
  - **Phân tích 2 bên:** Gợi ý liên tục cho bên sắp đi.
- **Nhập thế cờ linh hoạt:** Hỗ trợ dán danh sách nước đi (`PGN`), chuỗi `FEN`, đổi lượt hoặc đồng bộ nhanh nước vừa đánh.
- **Luôn nổi trên cùng (Always on Top):** Cửa sổ không bị ẩn xuống dưới trình duyệt khi bạn thao tác trên bàn cờ.

## Hướng dẫn sử dụng nhanh

1. Mở ván cờ trên trình duyệt hoặc ứng dụng cờ của bạn (Chess.com, Lichess,...).
2. Chạy `KnightMind.exe`.
3. **Chọn vùng bàn cờ:** Bấm `F8` để tự động tìm bàn cờ, hoặc dùng công cụ **Chọn vùng (Snip)** kéo bao quanh 64 ô cờ.
4. **Bắt đầu ván đấu:**
   - Cầm **Trắng**: Bấm `F6` để nhận gợi ý nước mở màn.
   - Cầm **Đen**: Bấm `F7` để chuyển sang trạng thái chờ Trắng đi nước đầu.
   - Ván đang chơi dở: Chọn **Nhập nước đi / PGN...** hoặc **Nhập FEN...** để đồng bộ thế cờ hiện tại.
5. Bấm **Bắt đầu giám sát thời gian thực** để theo dõi gợi ý xuyên suốt ván đấu.

## Phím tắt

| Phím tắt | Tác vụ |
|---|---|
| `F6` | Ván mới — Cầm **Trắng** |
| `F7` | Ván mới — Cầm **Đen** (chờ đối thủ đi nước 1) |
| `F2` | Thực hiện 1 nước đi gợi ý (khi đến lượt bạn) |
| `F3` | Chuyển đổi giữa chế độ *Chỉ gợi ý* và *Tự động đi cờ* |
| `F4` | Đặt lại bàn cờ (Reset) |
| `F8` | Tự động quét và tìm bàn cờ 8x8 trên màn hình |
| `F9` | Bật / Tắt hiển thị mũi tên gợi ý |
| `F10` | Quét kiểm tra 64 ô cờ và tự sửa nước bị lỡ |
| `F11` | Mở file log (`logs/cheatchess.log`) |
| `F` *(khi Snip)* | Đổi góc nhìn Trắng / Đen |
| `A` *(khi Snip)* | Tự động bám khớp vào bàn cờ |
