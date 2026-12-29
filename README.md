# CarFlex

[**Thêm nguồn vào Sileo hoặc Zebra**](https://phucluis1402-cyber.github.io/carflex/)

Mở liên kết trên iPhone sử dụng Dopamine RootHide, chọn trình quản lý gói và xác nhận thêm nguồn. Bạn cũng có thể sao chép địa chỉ sau vào mục Sources.

```text
https://phucluis1402-cyber.github.io/carflex/
```

Làm mới nguồn **CarFlex**, tìm **CarFlex Workspace** rồi chọn cài đặt. Trình mô phỏng dùng ứng dụng mẫu. Mặc định tốc độ là dữ liệu mẫu. Có thể thử giao diện trên iPhone khi chưa kết nối ô tô.

**0.1.0~simulator10-1** cập nhật CarFlex Workspace. Chọn cập nhật trong Sileo hoặc Zebra. Giữ hồ sơ cũ và CarFlex đã cài. **CarFlex Bench 9.1** vẫn là gói tùy chọn, cài và gỡ riêng. Đã có Bench 9.1 thì không cần cài lại để thử nhanh.

Bản dựng 10.1 có sáu phép tự kiểm tra cục bộ. Các kết quả này tách khỏi 18 bước thử trên thiết bị. Bảng sống cần bản Bench 10.1 thử nghiệm riêng, chưa phân phối qua Sileo. Bench 9.1 vẫn dùng được cho thử nhanh.

Chỉ thử khi đã đỗ an toàn. Vào **Trên xe → Chẩn đoán → Kiểm thử tổng hợp Simulator 10 → Bắt đầu**. Chọn từng mục rồi quay về bảng để xem kết quả. Có thể dùng mô phỏng chia hai cửa sổ, thay đổi tỷ lệ và đổi trục trên/dưới khi đủ chiều cao. Chọn **Dừng → Xuất báo cáo** để xem trước khi chia sẻ.

Thử nhanh trả về một mẫu do người dùng xác nhận. Chế độ ghép liên tục là thử nghiệm riêng. Hãy chọn cùng chế độ ở hai ứng dụng, chỉ nhập mã trong Bench và chuyển về Workspace ngay sau khi ghép. Không chia sẻ mã. iOS có thể giới hạn chạy nền. Không dùng để lái xe.

Mục **Ứng dụng → Trên máy** chỉ đọc metadata gói trong các thư mục Applications được phép. Bản USB có thể cũ. Mở Bench riêng qua đường mở ứng dụng không chứng minh đã nhúng được nội dung sống. Chưa nghiệm thu bản 10.1 trên iPhone, GPS nền liên tục, WYN, hosting ứng dụng khác hay CarPlay thật.

Bản này có hồ sơ xe, bảy ứng dụng mẫu và GPS iPhone tùy chọn. GPS thật mặc định tắt. Bật quyền vị trí trong khi dùng nếu chọn GPS iPhone. Chỉ bật GPS nền nếu cần. Thoát mô phỏng để dừng. Thử **Mô phỏng → Xác nhận đã đỗ → Chia → Bản đồ và Nhạc → Áp dụng bố cục** khi xe đỗ an toàn. Chạm tên ở đầu từng cửa sổ để đổi ứng dụng.

Nếu gặp lỗi trùng tệp với CarFlex cũ, hãy làm mới nguồn, bỏ bản `0.1.0~simulator1` khỏi hàng đợi và chọn bản `0.1.0~simulator10` hoặc mới hơn. Giữ nguyên ứng dụng CarFlex cũ. [Chi tiết bản sửa](CHANGELOG.md).

- [Chỉ mục gói](https://phucluis1402-cyber.github.io/carflex/Packages) · [Thông tin nguồn](https://phucluis1402-cyber.github.io/carflex/Release)
- [Gói phân phối và trang chủ](https://github.com/phucluis1402-cyber/carflex/tree/gh-pages) · [Kiểm tra HTTPS và SHA-256](https://github.com/phucluis1402-cyber/carflex/actions/workflows/verify.yml)

Gói thử nghiệm dành cho RootHide `iphoneos-arm64e`, dùng tệp thực thi arm64. Chưa xác minh thao tác trên CarPlay thật.
