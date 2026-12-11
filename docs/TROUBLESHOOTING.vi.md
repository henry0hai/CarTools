# Xử lý sự cố

[English](TROUBLESHOOTING.md) · **Tiếng Việt**

Một số cách sửa bên dưới dùng lệnh `adb`. Bạn cần cài [Android platform-tools](https://developer.android.com/tools/releases/platform-tools) trên máy tính và cắm cáp USB vào xe. **Đóng trang WebADB trước.** Mỗi lúc chỉ một chương trình được dùng kết nối ADB của xe.

## Không thấy xe khi bấm Kết nối màn hình xe

- Dùng **Chrome hoặc Edge**. Safari và Firefox không hỗ trợ WebUSB.
- Dùng cáp **truyền dữ liệu**, không phải cáp chỉ sạc, cắm vào cổng **USB-A** dùng cho CarPlay/Android Auto.
- Kiểm tra đã **bật ADB** trong Menu kỹ thuật J5.
- **Đóng các chương trình ADB khác.** Thoát Android Studio, scrcpy, và chạy `adb kill-server`. Chỉ một chương trình được giữ kết nối.
- Trên **Windows**, lần đầu có thể cần cài driver USB cho xe.

## "Mã thiết bị/sản phẩm không khớp"

Trang chỉ cài trên màn hình Jaecoo J5 (`x9h_ms`). Xe khác và màn hình khác bị chặn có chủ đích.

## "Thiếu Android 12+, Automotive, root ADB hoặc chưa hoàn tất boot"

- Đợi xe khởi động xong hẳn, rồi bấm **Kiểm tra lại**.
- Dòng **Quyền ADB** phải là **root (uid 0)**. Nếu hiện uid khác, ADB của xe chưa có root và không thể cài CarTools.

## Nút Cài CarTools bị mờ

Nút chỉ bấm được khi **tất cả** điều sau đều đúng:

1. Xe đã được kết nối.
2. Dòng **CarTools** hiện **Chưa cài**.
3. Đã chọn đủ 4 ô xác nhận an toàn.

Nếu trang báo **"Xe đã có CarTools. Trang này không cài đè."**, trên xe vẫn còn một phần CarTools. Chạy hai lệnh sau:

```bash
adb shell pm list packages -u -f com.cartools.ctrl
```

```bash
adb shell ls -l /system/priv-app/CarCtrl/
```

Rồi tìm trường hợp của bạn:

| Lệnh 1 hiện | Lệnh 2 hiện | Ý nghĩa | Cần làm |
|---|---|---|---|
| `package:/system/priv-app/CarCtrl/CarCtrl.apk=…` | `CarCtrl.apk` | CarTools đã cài đúng. | Không cần cài. Cập nhật trong thẻ **Cập nhật** của ứng dụng. |
| `package:/data/app/…` | `CarCtrl.apk` | Một bản cập nhật đang chạy đè lên bản hệ thống. Thường vẫn ổn. | Xem [Sửa quyền báo cần bản cài đặc quyền](#sửa-quyền-báo-cần-bản-cài-đặc-quyền). |
| `package:/system/…`, nhưng không thấy biểu tượng CarTools trên xe | `CarCtrl.apk` | CarTools bị ẩn với người dùng, chưa bị xóa. | `adb shell cmd package install-existing com.cartools.ctrl` |
| `package:/data/app/…` | `No such file or directory` | CarTools được cài như ứng dụng thường, không phải ứng dụng hệ thống. | Chạy `adb uninstall com.cartools.ctrl`, rồi dùng **Cài CarTools** trên trang. |
| *(không có gì)* | `No such file or directory` | CarTools đã được gỡ hoàn toàn. | Bấm **Kiểm tra lại**. Nút **Cài CarTools** sẽ bấm được. |

## Sửa quyền báo cần bản cài đặc quyền

Bạn thấy thông báo: **"Sửa quyền cần J5 Android 12 root với CarTools hệ thống đang hoạt động."**

Kiểm tra Android đang nhận CarTools thế nào:

```bash
adb shell dumpsys package com.cartools.ctrl | grep -E "codePath|versionName|pkgFlags|privateFlags|installed="
```

- **`privateFlags` có `PRIVILEGED`.** Bản cài vẫn tốt. Kết nối lại, bấm **Kiểm tra lại**, rồi **Kiểm tra quyền**.
- **Không có `PRIVILEGED`.** Một bản `/data` thường đang che bản hệ thống. Gỡ bản `/data` và khởi động lại:

  ```bash
  adb uninstall com.cartools.ctrl
  ```

  ```bash
  adb reboot
  ```

  Sau khi khởi động lại, CarTools chạy lại từ `/system`. Có thể là phiên bản cũ hơn. Sau đó:
  1. Mở CarTools → thẻ **Cập nhật**, cài bản mới nhất.
  2. Trên trang WebADB: **Kết nối màn hình xe** → **Kiểm tra lại**. Dòng **CarTools** phải hiện **system / privileged**.
  3. Chọn đủ 4 ô xác nhận và bấm **Kiểm tra quyền**. Nếu thiếu quyền, chọn ô sửa quyền và bấm **Sao lưu và sửa quyền**.

  > ⚠️ `adb uninstall` sẽ xóa cài đặt và lịch sử hành trình của CarTools trên xe.

## Xe đã khởi động lại nhưng không thấy nút Hoàn tất cài đặt

- Bấm **Kết nối màn hình xe** lần nữa sau khi màn hình chính của xe hiện lại.
- Dùng **cùng trình duyệt và cùng máy tính** lúc bắt đầu. Trang ghi nhớ quá trình cài trên máy đó.
- Nếu vẫn không thấy, mở CarTools trên xe. Nếu ứng dụng mở được và thẻ **Cập nhật** hoạt động, việc cài đặt đã xong.

## Popup "Cancel · Check" hay hiện

Đây là popup riêng của J5 cho thông báo ứng dụng, không phải lỗi CarTools. Thường do dịch vụ nền của Waze Mod, nhưng ứng dụng nào bạn tự cài cũng có thể gây ra. Biểu tượng của ứng dụng nằm giữa Cancel và Check.

Trên trang WebADB, kết nối rồi bấm **Ẩn popup của mọi ứng dụng**. Thao tác này tắt thông báo của mọi ứng dụng bạn tự cài. Ứng dụng cài sau sẽ được chặn trong khoảng 15 giây. Ứng dụng gốc của xe, cuộc gọi và CarTools không bị ảnh hưởng, và các ứng dụng vẫn chạy bình thường. Đánh dấu ứng dụng trước khi bấm nếu muốn giữ thông báo của nó. Bấm **Tắt chặn popup** để hoàn tác.

Nếu chỉ muốn xử lý Waze, dùng **Ẩn popup Waze**. Waze và bong bóng nổi vẫn hoạt động. Bấm **Cho phép thông báo Waze** để hoàn tác. Cài lại Waze cũng sẽ đặt lại.

## Vẫn chưa được?

[Tạo issue](../../../issues/new/choose), kèm:
- ảnh chụp trang WebADB, gồm bảng kiểm tra và thông báo bên dưới
- kết quả các lệnh ở trên, nếu đã chạy
- phiên bản CarTools, nếu ứng dụng mở được
