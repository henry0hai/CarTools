# Cài CarTools qua WebADB

[English](INSTALL.md) · **Tiếng Việt**

> [!WARNING]
> **An toàn khi lái xe: vui lòng đọc.** Người lái **không được** sử dụng CarTools khi đang lái xe. CarTools dành cho **hành khách** và cho lúc xe **đã dừng**: đỗ xe, nghỉ ngơi hoặc sạc pin. Hãy luôn tập trung quan sát đường và tuân thủ luật giao thông. Nhà phát triển **không chịu trách nhiệm** về tai nạn, thương tích, tiền phạt hay thiệt hại xảy ra khi sử dụng CarTools trong lúc lái xe. Bạn tự chịu trách nhiệm khi sử dụng ứng dụng.

Mỗi xe chỉ cần làm một lần. Sau đó CarTools tự cập nhật trong thẻ **Cập nhật** của ứng dụng.

Trang cài đặt: **https://sweet-violet-587d.henryhairisk.workers.dev/install**

## Chuẩn bị

- **Jaecoo J5** chạy Android 12 và có **ADB root**.
- **Máy tính** có **Chrome hoặc Edge**. Safari và Firefox không hỗ trợ WebUSB.
- **Cáp USB truyền dữ liệu** cắm vào cổng USB-A của xe (cổng CarPlay/Android Auto).
- Khoảng **15 phút**. Màn hình xe sẽ khởi động lại một lần trong lúc cài.

## 1. Chuẩn bị xe

1. Về số **P** và kéo **phanh tay**.
2. Giữ màn hình bật. Màn hình xe phải có điện ít nhất 10 phút.
3. Bật **ADB** trong Menu kỹ thuật J5.
4. Cắm cáp từ máy tính vào cổng USB-A của xe.

## 2. Xác nhận an toàn

Mở trang cài đặt và chọn đủ 4 ô trong mục **1. Xác nhận an toàn**:

- [ ] Xe đang ở số P và đã kéo phanh tay.
- [ ] Màn hình xe có điện ít nhất 10 phút; giữ cáp USB.
- [ ] Đã bật ADB trong Menu kỹ thuật J5 và cho phép USB debugging.
- [ ] Tôi sở hữu/được ủy quyền và chấp nhận cài CarTools vào /system.

Nút **Cài CarTools** và **Hoàn tất cài đặt** chỉ bấm được khi đã chọn đủ 4 ô.

## 3. Kết nối và kiểm tra

1. Bấm **Kết nối màn hình xe** và chọn xe trong cửa sổ USB của Chrome.
2. Nếu màn hình xe hỏi **cho phép USB debugging**, chọn **Allow** (Cho phép).
3. Trang tự kiểm tra xe. Xem dòng **CarTools**:
   - **Chưa cài**: chuyển sang bước 4.
   - **Giá trị khác**: xe đã có CarTools. Đừng cài lại. Xem [Xử lý sự cố](TROUBLESHOOTING.vi.md#nút-cài-cartools-bị-mờ).

## 4. Cài đặt

1. Trong mục **3. Cài đặt lần đầu**, bấm **Cài CarTools**.
2. Trang tải APK, kiểm tra chữ ký, cài CarTools làm ứng dụng hệ thống và khởi động lại màn hình xe.
3. **Không rút cáp USB và không đóng trang** trong lúc xe khởi động lại.

## 5. Hoàn tất

1. Khi màn hình chính của xe hiện lại, bấm **Kết nối màn hình xe** lần nữa.
2. Bấm **Hoàn tất cài đặt**. Trang sẽ cấp quyền cho CarTools và thiết lập cập nhật qua mạng.
3. Mở **CarTools** trên xe.

## Sau khi cài

- **Cập nhật**: mở CarTools → thẻ **Cập nhật**. Không cần dùng lại máy tính.
- **Kiểm tra quyền**: nếu một tính năng ngừng hoạt động sau khi cập nhật, hãy kết nối lại và dùng **Kiểm tra quyền** trên trang cài đặt. Nếu thiếu quyền, chọn ô sửa quyền và bấm **Sao lưu và sửa quyền**.
- **Popup từ ứng dụng**: nếu hay thấy popup "Cancel · Check", hãy kết nối và bấm **Ẩn popup của mọi ứng dụng**. Thao tác này tắt thông báo của mọi ứng dụng bạn tự cài, kể cả ứng dụng cài sau này. Ứng dụng gốc của xe, cuộc gọi và CarTools không bị ảnh hưởng. Đánh dấu ứng dụng trước nếu muốn giữ thông báo của nó. Bấm **Tắt chặn popup** để hoàn tác. Nếu chỉ muốn xử lý Waze, dùng **Ẩn popup Waze**; bấm **Cho phép thông báo Waze** để hoàn tác.

Gặp khó khăn? Xem **[Xử lý sự cố](TROUBLESHOOTING.vi.md)**.
