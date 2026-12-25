# GoMac

**Feel Every Keystroke.**

GoMac mang tiếng bàn phím cơ đến MacBook, Magic Keyboard và bàn phím rời. Bạn có thể chọn một trong 15 kiểu switch, điều chỉnh độ nảy và nghe tiếng từng phím khi làm việc trong các ứng dụng khác.

**Phiên bản 1.2** · macOS 13 Ventura trở lên · Apple Silicon và Intel

[Cài đặt](#cài-đặt) · [Thư viện switch](#thư-viện-switch) · [Quyền riêng tư](#quyền-riêng-tư) · [Cập nhật](#cập-nhật)

## Cài đặt

1. Trong mục **Releases** của kho GitHub, tải tệp ZIP Universal tương ứng với phiên bản bạn muốn dùng. Tệp của bản 1.2 có tên `GoMac-1.2-Universal.zip`.
2. Giải nén rồi kéo `GoMac.app` vào thư mục **Applications**.
3. Mở GoMac và chọn một switch để nghe thử. Bạn có thể thử âm thanh trước khi cấp quyền bàn phím.
4. Để nghe tiếng gõ trong các ứng dụng khác, chọn **Bật tiếng gõ**.
5. Vào **System Settings → Privacy & Security → Input Monitoring** và bật GoMac. Nếu chưa thấy GoMac, nhấn **+** rồi chọn ứng dụng trong **Applications**.
6. Nếu macOS yêu cầu, nhấn **⌘Q** để thoát hẳn, mở lại GoMac và bật tiếng gõ.

> [!IMPORTANT]
> GoMac 1.2 được ký cục bộ và chưa được Apple công chứng (notarization). macOS có thể chặn lần mở đầu tiên. Chỉ mở ứng dụng khi bạn tin cậy nguồn tải. Xem [hướng dẫn của Apple](https://support.apple.com/en-us/102445).

## Thử âm thanh trong một phút

Mở tab **Gõ thử**, chọn **Cream**, đặt âm lượng khoảng **40%** và độ nảy khoảng **60%**. Bật **Tiếng nhả phím** trong **Cài đặt**. Gõ vài chữ, giữ rồi thả phím Space và thử tiếp với Return. Dùng tai nghe để nghe rõ sự khác biệt giữa hai bên bàn phím.

| Bạn muốn | Cách thực hiện |
| --- | --- |
| Nghe tiếng gõ gọn hơn | Bật **Tiêu âm** hoặc tắt **Tiếng nhả phím** |
| So sánh các switch | Chọn từng thẻ trong tab **Switch** và nhấn biểu tượng sóng âm để nghe một chuỗi phím |
| Lưu kiểu âm thanh thường dùng | Nhấn trái tim cạnh tên switch rồi mở **Yêu thích** |
| Thử phím số | Chọn **Gõ thử → Cụm số** |
| Đổi switch hoặc tạm dừng khi làm việc | Nhấn biểu tượng bàn phím trên thanh menu |
| Giữ tiếng gõ khi đóng cửa sổ | Đóng cửa sổ bằng **⌘W**. Nhấn **⌘Q** khi muốn thoát hẳn |

## GoMac mô phỏng bàn phím như thế nào?

- **Nhấn và nhả phím** — GoMac phát hai âm riêng theo thao tác thực tế. Giữ một phím sẽ không phát lặp tiếng nhấn theo tốc độ lặp ký tự của macOS.
- **Độ nảy** — Mô hình lò xo và giảm chấn điều khiển chuyển động phím trong tab **Gõ thử** và sắc thái âm thanh khi nhả. Thanh trượt không thay đổi lực nhấn của bàn phím vật lý.
- **Kích thước và vị trí** — Phím dài như Space, Shift và Return có thêm âm mô phỏng thanh cân bằng. Vị trí phím ảnh hưởng đến phân bố âm thanh giữa hai kênh trái và phải.
- **Gõ nhanh** — Bộ trộn xử lý tối đa 32 âm đồng thời, giảm âm lượng khi nhiều tiếng chồng lên nhau và giới hạn đỉnh tín hiệu để hạn chế méo tiếng.
- **Bàn phím tương tác** — GoMac ánh xạ 119 vị trí phím. Một số phím hệ thống có thể không gửi sự kiện cho ứng dụng. Bạn có thể dùng chuột để thử các phím có trên bàn phím ảo.

## Thư viện switch

GoMac có 360 mẫu âm thanh, gồm 15 kiểu switch, hai chế độ tiêu âm, hai thao tác nhấn và nhả cùng sáu biến thể cho mỗi tổ hợp. Các mẫu mô phỏng đặc trưng của từng loại switch. Âm thực tế của bàn phím cơ còn phụ thuộc vào vỏ, tấm định vị và keycap.

| Switch | Loại mô phỏng | Chất âm |
| --- | --- | --- |
| Red | Linear | Nhẹ, gọn |
| Brown | Tactile | Khấc nhẹ, cân bằng |
| Black | Linear | Trầm, chắc |
| Blue | Clicky | Trong, giòn |
| Cream | Linear | Êm, tròn tiếng |
| Lavender Purple | Tactile | Sáng, khấc rõ |
| BOX Jade | Clicky | Đanh, dày |
| FIZZ | Từ tính | Gọn, nhanh |
| Silent Latte | Silent Linear | Êm, ấm |
| Penguin Silent | Silent Tactile | Khấc nhẹ, ít vang |
| Holy Panda | Tactile | Dày, khấc rõ rệt |
| Space Invader | Clicky cổ điển | Âm cao |
| Alps Blue | Clicky cổ điển | Âm kim loại ngân |
| Yogurt | Linear | Mềm, mượt |
| Topre | Điện dung | Trầm, đục |

## Quyền riêng tư

GoMac dùng quyền **Input Monitoring** để nhận sự kiện nhấn và nhả khi bạn đang dùng ứng dụng khác. Ứng dụng xử lý vị trí phím và thời điểm nhấn trên máy để chọn âm thanh, không lưu nội dung bạn nhập hoặc gửi dữ liệu bàn phím lên mạng.

Bạn có thể dùng âm thanh ngoại tuyến. GoMac lưu tùy chọn cá nhân và địa chỉ kho cập nhật trên máy. Khi bạn nhấn **Kiểm tra**, GoMac gửi yêu cầu đến GitHub để lấy thông tin phát hành của kho đã chọn.

## Cập nhật

### Qua GitHub Releases

1. Mở **Cài đặt → GitHub Releases** hoặc chọn **Cập nhật qua GitHub…** trên thanh menu.
2. Nhập URL kho công khai mà bạn tin cậy theo dạng `https://github.com/OWNER/REPO`, rồi nhấn **Kiểm tra**.
3. Nếu có phiên bản mới, nhấn **Tải bản…** để mở liên kết tải trong trình duyệt. Nếu không có tệp ZIP Universal phù hợp, GoMac sẽ đưa bạn đến trang phát hành.
4. Giải nén tệp tải về rồi làm theo hướng dẫn cập nhật từ tệp bên dưới.

GoMac 1.2 chưa đặt sẵn kho phát hành. Tính năng kiểm tra GitHub chỉ chạy khi bạn yêu cầu, và bạn xác nhận trước khi cài đặt.

### Từ tệp trên máy

Từ GoMac 1.1 trở lên, chọn **Cài đặt → Cập nhật từ tệp…**, chọn `GoMac.app` mới đã giải nén rồi xác nhận. Ứng dụng kiểm tra mã định danh, số bản dựng và tính toàn vẹn của gói. Sau khi thay thế thành công, GoMac giữ một bản sao cũ trong cùng thư mục. Mở lại GoMac để dùng phiên bản mới.

Nếu đang dùng phiên bản 1.0, hãy thoát bằng **⌘Q**, kéo bản mới vào **Applications** và chọn **Replace**.

## Khắc phục sự cố

| Hiện tượng | Cách kiểm tra |
| --- | --- |
| Nghe thử được nhưng gõ ở ứng dụng khác không có tiếng | Kiểm tra **Bật tiếng gõ** và quyền **Input Monitoring**, sau đó thoát hẳn và mở lại GoMac |
| Nghe hai tiếng cho mỗi lần gõ | Tắt **Tiếng nhả phím** để chỉ nghe âm khi nhấn xuống |
| Âm thanh bị trễ | Thử loa tích hợp của Mac để so sánh với tai nghe Bluetooth |
| GitHub không tìm thấy phiên bản | Kiểm tra địa chỉ kho, quyền truy cập công khai và bản phát hành ổn định trong **Releases** |

## Hướng phát triển

- [ ] Nhập bộ âm thanh WAV cá nhân
- [ ] Tự khởi động khi đăng nhập
- [ ] Tạm tắt âm thanh theo ứng dụng
- [ ] Tùy chỉnh bố cục bàn phím
- [ ] Tự động tải và cài bản cập nhật
- [ ] Hoàn tất quy trình công chứng ứng dụng của Apple

---

**Võ Gia Phúc** · Made in Vietnam 🇻🇳
