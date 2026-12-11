# CarTools cho Jaecoo J5

[English](README.md) · **Tiếng Việt**

> [!WARNING]
> **An toàn khi lái xe: vui lòng đọc.** Người lái **không được** sử dụng CarTools khi đang lái xe. CarTools dành cho **hành khách** và cho lúc xe **đã dừng**: đỗ xe, nghỉ ngơi hoặc sạc pin. Hãy luôn tập trung quan sát đường và tuân thủ luật giao thông. Nhà phát triển **không chịu trách nhiệm** về tai nạn, thương tích, tiền phạt hay thiệt hại xảy ra khi sử dụng CarTools trong lúc lái xe. Bạn tự chịu trách nhiệm khi sử dụng ứng dụng.

CarTools là bộ điều khiển thông minh cho màn hình Jaecoo J5: theo dõi xe, hành trình và năng lượng; nghe nhạc và xem YouTube; dùng HUD nổi với giới hạn tốc độ và điều hòa, tất cả trong một ứng dụng tối ưu cho màn hình dọc của xe.

<p align="center">
  <a href="https://sweet-violet-587d.henryhairisk.workers.dev/install"><b>➜ Cài đặt qua WebADB</b></a>
  &nbsp;·&nbsp;
  <a href="https://sweet-violet-587d.henryhairisk.workers.dev/">Trang web</a>
  &nbsp;·&nbsp;
  <a href="docs/INSTALL.vi.md">Hướng dẫn cài đặt</a>
  &nbsp;·&nbsp;
  <a href="docs/TROUBLESHOOTING.vi.md">Xử lý sự cố</a>
</p>

<p align="center"><img src="docs/screenshots/dashboard.webp" width="360" alt="Bảng lái CarTools"></p>

## Tính năng

| | |
|---|---|
| **Bảng lái** | Tốc độ GPS, giới hạn tốc độ của đường, pin và quãng đường còn lại, bản đồ trực tiếp kèm giới hạn phía trước. |
| **HUD nổi và điều hòa** | Chỉnh nhiệt độ hai bên, quạt, thông gió ghế và mức tái tạo năng lượng mà không rời bản đồ. |
| **Ghi nhớ mức tái tạo năng lượng** | J5 đặt lại mức tái tạo năng lượng (regen) mỗi lần khởi động. CarTools lưu lựa chọn của bạn (Thấp, Trung bình hoặc Cao) và tự đặt lại khi xe khởi động, không cần chỉnh tay mỗi chuyến. |
| **Wi-Fi luôn bật** | Khi cài qua WebADB, xe được thiết lập để tự bật Wi-Fi sau mỗi lần khởi động và giữ Wi-Fi luôn bật, để nhạc, bản đồ và cập nhật sẵn sàng ngay. Thẻ **Wi-Fi & ứng dụng** cho biết xe đang kết nối mạng nào và mở cài đặt Wi-Fi của xe chỉ với một chạm. Thẻ này cũng có danh sách ứng dụng đã cài và mở App Store. |
| **YouTube thu nhỏ (PiP)** | Xem video trong cửa sổ nhỏ nổi trên Waze hoặc VietMap, kèm HUD giới hạn tốc độ. |
| **Nhạc trực tuyến** | Phát ZingMP3, NhacCuaTui, YouTube Music và nhiều trang khác ngay trong CarTools. Thanh nhạc hiện đúng bài đang phát ở mọi màn hình. |
| **Hành trình tự động** | Mỗi chuyến đi được ghi lại với quãng đường, năng lượng, hiệu suất và mức hao pin khi đỗ xe. |
| **Chặn popup** | Ẩn popup "Cancel · Check" mà J5 hiện cho thông báo ứng dụng (Waze Mod và các ứng dụng bạn tự cài). Ứng dụng cài sau cũng được chặn, và các ứng dụng vẫn hoạt động bình thường. Đánh dấu ứng dụng nào muốn giữ thông báo. Chỉ cần làm một lần từ trang WebADB. |
| **Cập nhật qua mạng** | Sau lần cài đầu tiên, bản mới được cập nhật ngay trong ứng dụng. Không cần dùng lại máy tính. |

## Tối ưu riêng cho Jaecoo J5

Màn hình J5 có CPU và RAM hạn chế, nên CarTools được thiết kế và tối ưu **chỉ cho J5**. Giao diện, chất lượng video (YouTube phát ở 480p), HUD nổi và các dịch vụ chạy nền đều được giữ nhẹ để không làm chậm hệ thống, dẫn đường hay nhạc của xe. Đây cũng là lý do trang cài đặt không cho cài trên xe hoặc màn hình khác.

Mỗi bản cập nhật đều tiếp tục cải thiện điều này: giúp CarTools chạy hiệu quả hơn và mượt hơn trên J5. Nếu thấy ứng dụng chạy chậm trên xe của bạn, hãy [báo cho chúng tôi](../../issues/new/choose).

## Ảnh chụp màn hình

Chụp trực tiếp trên màn hình Jaecoo J5 thật. Thông tin bản đồ và hành trình cá nhân đã được làm mờ.

| | | |
|---|---|---|
| <img src="docs/screenshots/hud-navigation.webp" width="240"><br>Điều hòa nổi trên dẫn đường | <img src="docs/screenshots/youtube-pip-navigation.webp" width="240"><br>YouTube trên bản đồ | <img src="docs/screenshots/youtube-pip-home.webp" width="240"><br>Màn hình chính với PiP |
| <img src="docs/screenshots/youtube-fullscreen.webp" width="240"><br>Video toàn màn hình | <img src="docs/screenshots/media-zingmp3.webp" width="240"><br>Nhạc trực tuyến: ZingMP3 | <img src="docs/screenshots/media-nhaccuatui.webp" width="240"><br>NhacCuaTui và hơn thế |
| <img src="docs/screenshots/trips.webp" width="240"><br>Hành trình tự động | <img src="docs/screenshots/hud-settings.webp" width="240"><br>HUD nổi và điều khiển | |

## Yêu cầu

- **Jaecoo J5** chạy **Android 12 (Automotive)** và có **ADB root**. Trang cài đặt kiểm tra mã nhận dạng của xe và sẽ không cài trên xe khác.
- **Máy tính có Chrome hoặc Edge**. WebUSB không chạy trên Safari hoặc Firefox.
- **Cáp USB truyền dữ liệu** cắm vào cổng USB-A dùng cho CarPlay/Android Auto. Cáp chỉ sạc sẽ không dùng được.
- Khoảng **15 phút**, xe ở số **P**, kéo phanh tay và bật màn hình.

## Cài đặt

1. Để xe ở số P và bật ADB trong Menu kỹ thuật J5.
2. Cắm cáp USB vào máy tính và mở **[trang cài WebADB](https://sweet-violet-587d.henryhairisk.workers.dev/install)** bằng Chrome hoặc Edge.
3. Bấm **Kết nối màn hình xe**, cho phép USB debugging trên xe, rồi chọn đủ 4 ô xác nhận an toàn.
4. Bấm **Cài CarTools**. Màn hình xe sẽ khởi động lại một lần.
5. Kết nối lại và bấm **Hoàn tất cài đặt**.

Hướng dẫn đầy đủ: **[docs/INSTALL.vi.md](docs/INSTALL.vi.md)**. Nếu nút vẫn bị mờ hoặc có lỗi, xem **[docs/TROUBLESHOOTING.vi.md](docs/TROUBLESHOOTING.vi.md)**.

## An toàn và quyền riêng tư

- CarTools chỉ thay đổi **ứng dụng của chính nó**. Không bao giờ flash ECU hay firmware của xe.
- WebADB chạy **trên máy tính của bạn**. Dữ liệu ADB không đi qua máy chủ.
- File APK được ký số và trang cài đặt kiểm tra trước khi cài.
- Khi kiểm tra cập nhật, CarTools gửi mã cài đặt ẩn danh, phiên bản ứng dụng và cách cài đặt. Máy chủ lưu thêm vị trí tương đối (quốc gia, thành phố) và địa chỉ IP đã được băm, không lưu IP gốc. Việc này giúp nhà phát triển biết phiên bản nào đang được dùng.
- Nếu ứng dụng bị lỗi, CarTools gửi báo cáo lỗi: nội dung lỗi, phiên bản ứng dụng và Android, mẫu xe. Báo cáo lỗi không chứa hành trình, lịch sử GPS hay tài khoản.
- Để hiện giới hạn tốc độ, CarTools tra cứu các con đường gần đó trên dịch vụ công khai OpenStreetMap (overpass-api.de) bằng vị trí hiện tại của xe.
- Mặc định, CarTools chia sẻ các điểm giới hạn tốc độ ẩn danh (vị trí, tên đường và mức giới hạn, không kèm mã cài đặt) để cải thiện dữ liệu giới hạn tốc độ cộng đồng. Có thể tắt bằng **Đóng góp ẩn danh** trong phần cài đặt HUD. Lịch sử hành trình chỉ lưu trên xe.

## Báo lỗi

Tạo một [issue](../../issues/new/choose), kèm phiên bản CarTools và ảnh chụp trang WebADB hoặc màn hình ứng dụng.

---

CarTools là dự án độc lập, không liên kết với Chery hay Jaecoo, được cung cấp nguyên trạng, không kèm bảo đảm. Không sử dụng khi đang lái xe; bạn tự chịu trách nhiệm khi sử dụng.
