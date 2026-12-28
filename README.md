# CarFlex

[**Thêm nguồn vào Sileo hoặc Zebra**](https://phucluis1402-cyber.github.io/carflex/)

Mở liên kết trên iPhone sử dụng Dopamine RootHide, chọn trình quản lý gói và xác nhận thêm nguồn. Bạn cũng có thể sao chép địa chỉ sau vào mục Sources.

```text
https://phucluis1402-cyber.github.io/carflex/
```

Làm mới nguồn **CarFlex**, tìm **CarFlex Workspace** rồi chọn cài đặt. Trình mô phỏng dùng ứng dụng mẫu. Mặc định tốc độ là dữ liệu mẫu. Có thể thử giao diện trên iPhone khi chưa kết nối ô tô.

**0.1.0~simulator9-1 (9.1)** có hai gói cài riêng. **CarFlex Workspace** hoạt động độc lập. Chỉ cài thêm **CarFlex Bench** nếu muốn thử trao đổi dữ liệu. Nếu đã cài cả hai bản 9, chọn cập nhật từng gói. Nếu đã có đúng 9.1 từ tệp DEB, bạn không cần cài lại.

Khi xe đã đỗ, mở **Trên xe → Chẩn đoán → Thử kết nối Bench → Thử nhanh**. Chỉnh thanh màu trong Bench, chọn **Gửi mẫu → Về Workspace**, rồi đối chiếu trên hai màn hình. Không cần nhập mã ghép hoặc cấp GPS. Đây là một mẫu gửi khi ứng dụng ở tiền cảnh. Chưa xác minh truyền liên tục trong nền. Không chia sẻ mã của chế độ ghép liên tục.

Mục **Ứng dụng → Trên máy** chỉ đọc gói cùng thư mục nếu được phép. Tệp USB là bản nhập tùy chọn có thể cũ. Danh mục không mở ứng dụng khác. Chưa kiểm thử bản này trên iPhone. Chưa có hosting từ app khác, WYN hay CarPlay thật.

Bản này có hồ sơ xe, bảy ứng dụng mẫu và GPS iPhone tùy chọn. GPS thật mặc định tắt. Bật quyền vị trí trong khi dùng nếu chọn GPS iPhone. Chỉ bật GPS nền nếu cần. Thoát mô phỏng để dừng. Thử **Mô phỏng → Xác nhận đã đỗ → Chia → Bản đồ và Nhạc → Áp dụng bố cục** khi xe đỗ an toàn. Chạm tên ở đầu từng cửa sổ để đổi ứng dụng.

Nếu gặp lỗi trùng tệp với CarFlex cũ, hãy làm mới nguồn, bỏ bản `0.1.0~simulator1` khỏi hàng đợi và chọn bản `0.1.0~simulator9-1` hoặc mới hơn. Giữ nguyên ứng dụng CarFlex cũ. [Chi tiết bản sửa](CHANGELOG.md).

- [Chỉ mục gói](https://phucluis1402-cyber.github.io/carflex/Packages) · [Thông tin nguồn](https://phucluis1402-cyber.github.io/carflex/Release)
- [Gói phân phối và trang chủ](https://github.com/phucluis1402-cyber/carflex/tree/gh-pages) · [Kiểm tra HTTPS và SHA-256](https://github.com/phucluis1402-cyber/carflex/actions/workflows/verify.yml)

Gói thử nghiệm dành cho RootHide `iphoneos-arm64e`, dùng tệp thực thi arm64. Chưa xác minh thao tác trên CarPlay thật.
