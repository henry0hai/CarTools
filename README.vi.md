# CarTools cho Jaecoo J5

[English](README.md) · **Tiếng Việt**

[![Platform](https://img.shields.io/badge/Android%20Automotive-12%20(x9h__ms)-1f6feb?style=flat-square)](https://sweet-violet-587d.henryhairisk.workers.dev/)
[![Release](https://img.shields.io/badge/C%E1%BB%99ng%20%C4%91%E1%BB%93ng-v1.53%20Signed-2ea043?style=flat-square)](https://sweet-violet-587d.henryhairisk.workers.dev/apk)
[![Language](https://img.shields.io/badge/Ng%C3%B4n%20ng%E1%BB%AF-Ti%E1%BA%BFng%20Vi%E1%BB%87t%20%7C%20English-8957e5?style=flat-square)](https://sweet-violet-587d.henryhairisk.workers.dev/)
[![Install](https://img.shields.io/badge/C%C3%A0i%20%C4%91%E1%BA%B7t-WebADB%201%20ch%E1%BA%A1m-0969da?style=flat-square)](https://sweet-violet-587d.henryhairisk.workers.dev/install)

> [!WARNING]
> **An toàn khi lái xe: vui lòng đọc.** Người lái **không được** sử dụng CarTools khi đang lái xe. CarTools dành cho **hành khách** và cho lúc xe **đã dừng**: đỗ xe, nghỉ ngơi hoặc sạc pin. Hãy luôn tập trung quan sát đường và tuân thủ luật giao thông. Nhà phát triển **không chịu trách nhiệm** về tai nạn, thương tích, tiền phạt hay thiệt hại xảy ra khi sử dụng CarTools trong lúc lái xe. Bạn tự chịu trách nhiệm khi sử dụng ứng dụng.

CarTools là bộ điều khiển thông minh cho màn hình Jaecoo J5 (BEV & HEV): theo dõi xe với Hỗ trợ lái mở rộng và cảnh báo mở cửa, ghi nhật ký hành trình/sạc pin/V2L, nghe nhạc với EQ phần cứng DSP 21 băng tần, xem YouTube PiP, cài ứng dụng J5 từ kho tích hợp và dùng HUD nổi kèm giới hạn tốc độ & điều hòa tự động — tối ưu cho màn hình dọc của xe.

<p align="center">
  <a href="https://sweet-violet-587d.henryhairisk.workers.dev/install"><b>➜ Cài đặt qua WebADB</b></a>
  &nbsp;·&nbsp;
  <a href="https://sweet-violet-587d.henryhairisk.workers.dev/">Trang web</a>
  &nbsp;·&nbsp;
  <a href="https://sweet-violet-587d.henryhairisk.workers.dev/apk">APK đã ký (v1.53)</a>
  &nbsp;·&nbsp;
  <a href="docs/INSTALL.vi.md">Hướng dẫn cài đặt</a>
  &nbsp;·&nbsp;
  <a href="docs/TROUBLESHOOTING.vi.md">Xử lý sự cố</a>
</p>

<p align="center"><img src="docs/screenshots/dashboard.webp" width="360" alt="Bảng lái CarTools với Hỗ trợ lái mở rộng"></p>

## Tính năng

| | |
|---|---|
| **Lái xe & Hỗ trợ lái** | Khung làn đường mở rộng với xe, xe máy và xe đạp (có người lái/ghi-đông, nhãn khoảng cách trắng lớn), cảnh báo mở cửa/nắp capo/cốp màu đỏ, tốc độ xe/GPS, giới hạn tốc độ, số, hồi năng, pin và quãng đường. Tự giãn đầy màn hình dọc khi tắt bản đồ trực tiếp. |
| **HUD nổi & Điều hòa tự động** | 4 kiểu giao diện HUD (Đồng hồ kép, Biển tốc độ, Viên tối giản, Bong bóng điều hòa). Chỉnh nhiệt độ hai bên, quạt, thông gió ghế và mức tái tạo năng lượng không rời bản đồ. Điều hòa tự động tự học theo ngày/đêm. |
| **Ghi nhớ mức tái tạo năng lượng** | J5 đặt lại mức tái tạo năng lượng (regen) mỗi lần khởi động. CarTools lưu lựa chọn của bạn (Thấp, Trung bình hoặc Cao) và tự đặt lại khi xe khởi động, không cần chỉnh tay mỗi chuyến. |
| **Hành trình, Sạc pin & V2L tự động** | Ghi quãng đường, năng lượng, hiệu suất và mức hao pin khi đỗ. Tổng kết **Sạc pin** và **V2L** theo Tất cả / Tuần / Tháng / Năm kèm bộ lọc và chi tiết từng phiên (biểu đồ công suất & SOC, loại sạc DC/AC, tỷ lệ điện V2L cấp thiết bị so với xe tự dùng, chọn đơn giá riêng, ghi chú và mở bản đồ). |
| **Kho ứng dụng J5 tích hợp** | Cài và cập nhật một chạm **VietMap Live**, **Waze**, **NCT Flow**, **Litube**, **ReVanced YouTube**, **MicroG RE**, **Google Maps** và **CarTools EQ Lite** (hỗ trợ cả gói XAPK nhiều APK). |
| **Wi-Fi luôn bật** | Khi cài qua WebADB, xe được thiết lập để tự bật Wi-Fi sau mỗi lần khởi động và giữ Wi-Fi luôn bật, để nhạc, bản đồ và cập nhật sẵn sàng ngay. Thẻ **Wi-Fi & Ứng dụng** cho biết mạng đang kết nối và mở cài đặt Wi-Fi một chạm. |
| **YouTube thu nhỏ (PiP)** | Xem video trong cửa sổ nhỏ nổi trên Waze hoặc VietMap, kèm HUD giới hạn tốc độ. Chất lượng thích ứng giúp phát mượt trên J5. |
| **Nhạc & EQ DSP 21 băng tần** | Nhạc USB/cục bộ theo nhóm tiền tố, chế độ **Baby Sleep** và phát tiếp bằng nút vô lăng, cùng ZingMP3, NhacCuaTui, YouTube Music. Tinh chỉnh EQ phần cứng 21 băng tần (có bản độc lập **CarTools EQ Lite**). |
| **Song ngữ Việt / Anh & cỡ chữ `Aa`** | Chuyển nhanh Tiếng Việt / English, hỗ trợ cỡ chữ **Bình thường / Lớn / Rất lớn** cho toàn bộ giao diện và hộp thoại. |
| **Chặn popup** | Ẩn popup "Cancel · Check" mà J5 hiện cho thông báo ứng dụng (Waze Mod và các ứng dụng bạn tự cài). Ứng dụng cài sau cũng được chặn, vẫn hoạt động bình thường. Chỉ cần làm một lần từ trang WebADB. |
| **Cập nhật qua mạng (OTA)** | Sau lần cài đầu tiên qua USB, bản mới đã ký được cập nhật ngay trong ứng dụng. Không cần dùng lại máy tính. |

## Tối ưu riêng cho Jaecoo J5

Màn hình J5 có CPU và RAM hạn chế, nên CarTools được thiết kế và tối ưu **chỉ cho J5**. Giao diện, chất lượng video (YouTube phát ở 480p), HUD nổi và các dịch vụ chạy nền đều được giữ nhẹ để không làm chậm hệ thống, dẫn đường hay nhạc của xe. Đây cũng là lý do trang cài đặt không cho cài trên xe hoặc màn hình khác.

Mỗi bản cập nhật đều tiếp tục cải thiện điều này: giúp CarTools chạy hiệu quả hơn và mượt hơn trên J5. Nếu thấy ứng dụng chạy chậm trên xe của bạn, hãy [báo cho chúng tôi](../../issues/new/choose).

## Ảnh chụp màn hình

Ảnh chụp thực tế trên màn hình Jaecoo J5 kết hợp bản xem trước trực tiếp từ bản cộng đồng v1.53. Thông tin bản đồ và hành trình cá nhân đã được làm mờ.

| | | |
|---|---|---|
| <img src="docs/screenshots/dashboard.webp" width="240" alt="Bảng lái"><br>Lái xe & Hỗ trợ lái | <img src="docs/screenshots/door-alerts.webp" width="240" alt="Cảnh báo mở cửa và cốp"><br>Cảnh báo mở cửa & cốp | <img src="docs/screenshots/apps-store.webp" width="240" alt="Kho ứng dụng J5"><br>Kho ứng dụng J5 |
| <img src="docs/screenshots/hud-navigation.webp" width="240" alt="Điều hòa nổi trên dẫn đường"><br>Điều hòa nổi trên dẫn đường | <img src="docs/screenshots/youtube-pip-navigation.webp" width="240" alt="YouTube trên bản đồ"><br>YouTube trên bản đồ | <img src="docs/screenshots/youtube-pip-home.webp" width="240" alt="Màn hình chính với PiP"><br>Màn hình chính với PiP |
| <img src="docs/screenshots/youtube-fullscreen.webp" width="240" alt="Video toàn màn hình"><br>Video toàn màn hình | <img src="docs/screenshots/media-zingmp3.webp" width="240" alt="Nhạc trực tuyến: ZingMP3"><br>Nhạc trực tuyến: ZingMP3 | <img src="docs/screenshots/media-nhaccuatui.webp" width="240" alt="NhacCuaTui và hơn thế"><br>NhacCuaTui và hơn thế |
| <img src="docs/screenshots/trips.webp" width="240" alt="Hành trình tự động"><br>Hành trình tự động | <img src="docs/screenshots/hud-settings.webp" width="240" alt="HUD nổi & Điều hòa tự động"><br>HUD nổi & Điều hòa tự động | <img src="docs/screenshots/eq-lite.webp" width="240" alt="CarTools EQ Lite"><br>CarTools EQ Lite (EQ 21 băng tần) |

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
- File APK được ký số (`97B50FAA261A655ACF339B68F0871D95A506B3708E15F1EF22EF2EB51A4137D9`) và trang cài đặt kiểm tra trước khi cài.
- Khi kiểm tra cập nhật, CarTools gửi mã cài đặt ẩn danh, phiên bản ứng dụng và cách cài đặt. Máy chủ lưu thêm vị trí tương đối (quốc gia, thành phố) và địa chỉ IP đã được băm, không lưu IP gốc. Việc này giúp nhà phát triển biết phiên bản nào đang được dùng.
- Nếu ứng dụng bị lỗi, CarTools gửi báo cáo lỗi: nội dung lỗi, phiên bản ứng dụng và Android, mẫu xe. Báo cáo lỗi không chứa hành trình, lịch sử GPS hay tài khoản.
- Để hiện giới hạn tốc độ, CarTools tra cứu các con đường gần đó trên dịch vụ công khai OpenStreetMap (overpass-api.de) bằng vị trí hiện tại của xe.
- Mặc định, CarTools chia sẻ các điểm giới hạn tốc độ ẩn danh (vị trí, tên đường và mức giới hạn, không kèm mã cài đặt) để cải thiện dữ liệu giới hạn tốc độ cộng đồng. Có thể tắt bằng **Đóng góp ẩn danh** trong phần cài đặt HUD. Lịch sử hành trình chỉ lưu trên xe.

## Báo lỗi

Tạo một [issue](../../issues/new/choose), kèm phiên bản CarTools và ảnh chụp trang WebADB hoặc màn hình ứng dụng.

---

CarTools là dự án độc lập, không liên kết với Chery hay Jaecoo, được cung cấp nguyên trạng, không kèm bảo đảm. Không sử dụng khi đang lái xe; bạn tự chịu trách nhiệm khi sử dụng.
