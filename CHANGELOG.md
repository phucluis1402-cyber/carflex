# CarFlex Workspace

## 0.2.0-0~nativealpha4

- Sửa việc xác nhận lại ứng dụng khi bấm mở từ danh sách hoặc ô xem trước. Dùng danh sách mới từ iOS và kiểm tra phiên trước khi mở.
- Mở Bản đồ Apple riêng bằng MapKit. Chưa xác minh trên iPhone hoặc đầu xe. Không cần cài ứng dụng phụ.
- SHA-256 50752d7f6ccd9babf0188149d3fd5e496736e17f29bebd146c96176dd641fdd8

## 0.2.0-0~nativealpha3

- Tích hợp Runtime vào tệp chạy của Workspace để bỏ bước nạp thư viện riêng từng gây lỗi trên iPhone.
- Giữ nguyên cấu hình. Không cần Bench. Chỉ bật đọc danh mục khi người dùng đồng ý.
- Phân biệt phản hồi của Runtime với quyền đọc danh sách trên iOS. Cần kiểm tra thực tế trên thiết bị.
- SHA-256 1dfb95653c22e116384d4440e662054089400d4f5db3cc7c5dc48067a3b1958d

## 0.2.0-0~nativealpha2

- Mở riêng ứng dụng được hỗ trợ khi đã đỗ, ghim từng xe và chỉnh khung xem trước cho mỗi ứng dụng.
- Lưu cặp ứng dụng, hướng chia, tỷ lệ và ô đang chọn. Giữ phiên cũ nếu một ứng dụng không còn khả dụng.
- Bổ sung cài đặt nhanh, pin, ngày và quản lý độ sáng theo phiên GPS tiền cảnh. Kiểm tra và khôi phục Runtime có xác nhận.
- Chưa nhúng scene ngoài, chưa điều khiển đầu xe hoặc nhận dữ liệu tốc độ bên thứ ba. Giữ Alpha 1 để hạ cấp.
- SHA-256 8f4c66c91ac306c89a4be78ce636371cf386fd7a16348633074768229747ae48

## 0.2.0-0~nativealpha1

- Tự làm mới danh mục sau khi quay về, tìm nhiều từ và vuốt để lưu yêu thích.
- Bong bóng nhận GPS iPhone khi người dùng bật trong Workspace, có đồng hồ và cài đặt nhanh.
- Tách thông tin kết nối xe khỏi khả năng hiển thị trên xe. Giữ Runtime Alpha 0.1.0 để hạ cấp.
- SHA-256 7bf35f2c343f3d494bd7254df773b70f17f04a287f0fedb31e15e9881b2ce091

## 0.1.0-0~runtimealpha1

- Một bản cài Workspace có kiểm tra GPS iPhone, tín hiệu xe và mở ứng dụng riêng. Quyền từ iOS còn chờ kiểm tra trên thiết bị. Không có hosting hoặc điều khiển đầu xe.
- Bỏ công cụ nội bộ khỏi nguồn. Giữ bản Workspace 11.2 để hạ cấp.
- Workspace Runtime Alpha 270182 byte · SHA-256 `fff8d9df78cf310f49c292bd53524d673f264456c4f5229fb9deac35fa16ea08`.

## 0.1.0~simulator11-2

- Đưa tùy chọn mở riêng vào lưới iPhone và ô xem trước của ứng dụng được hỗ trợ. Tách yêu cầu mở khỏi hàng đợi tải biểu tượng.
- Bổ sung cách mở Máy tính qua uiopen trên máy phù hợp. Thêm thông báo khi vẫn ở Workspace và kết quả trong Chẩn đoán. Còn chờ xác nhận trên iPhone.
- Workspace 264162 byte · SHA-256 `6a7eb2518417b86e6b097a6d2fa2aa50c27a4107f802e41fe9c65e2481da6c4a`. Giữ nguyên Bench 9.1 tùy chọn.

## 0.1.0~simulator11-1

- Nút bật hoặc xem danh sách ứng dụng iPhone nằm ngay đầu Trang chủ. Quản lý ứng dụng mở danh sách trên máy. Ví dụ được tách riêng trong lưới mô phỏng.
- Bản 11.1 có thêm dòng Giao diện đang chạy trong Chẩn đoán. Quyền liệt kê và mở ứng dụng trên thiết bị còn trong giai đoạn thử nghiệm.
- Workspace 260502 byte · SHA-256 `abaebdf859f885e36e25c9d382ca99598bc88c0abbf87350453ec583e131f8a0`. Giữ nguyên Bench 9.1 tùy chọn.

## 0.1.0~simulator11

- Cài một gói CarFlex Workspace. GPS iPhone là nguồn mặc định. Công cụ thử riêng nằm trong Chẩn đoán nâng cao.
- Danh sách ứng dụng trên iPhone và yêu cầu mở riêng đang thử nghiệm. Có công tắc tắt. Bố cục hai ô chỉ để xem trước. Chưa xác minh CarPlay thật.
- Workspace 257554 byte · SHA-256 `b201a4a25c9e5c589b6a4b4667a12376fe1ab8fa6c7cbf47bad028ce86642cac`. Giữ nguyên Bench 9.1 tùy chọn.

## 0.1.0~simulator10-1

- Workspace bản dựng 10.1 có tự kiểm tra logic, danh mục USB giới hạn, trạng thái cửa sổ và đo chuỗi GPS nền. Bảng thử cần Bench 10.1 riêng. Chưa xác minh hosting ứng dụng hoặc CarPlay thật.
- Workspace 241.502 byte. SHA-256 `a7e2d98af9f2d6c45d2804e989d51a72cbe168facd02d21a633d63525a00ba5c`.
- Giữ gói tùy chọn Bench 9.1 trên nguồn, SHA-256 `267ccc3d0e05b5b809c8c936ed4d43e77742eda823acecca1c731775e173ce95`.

## 0.1.0~simulator10

- Cập nhật CarFlex Workspace. Có bảng kiểm thử tổng hợp, luồng thử Bench, GPS dự phòng, lựa chọn chia trên/dưới và báo cáo trên iPhone. Chưa nghiệm thu trên thiết bị.
- Workspace 232.640 byte. SHA-256 `5de99e6e8c618de43d5828f547bf9f1ef30824d10c173dc7e82f601c266ea75f`.
- Giữ nguyên gói Bench 9.1 tùy chọn, SHA-256 `267ccc3d0e05b5b809c8c936ed4d43e77742eda823acecca1c731775e173ce95`.

## 0.1.0~simulator9-1

- Cập nhật Workspace 9.1 và thêm Bench 9.1 dưới dạng gói tùy chọn. Thử nhanh cho phép đối chiếu một mẫu giữa hai ứng dụng khi xe đỗ. Chưa xác minh trên iPhone.
- Workspace 218.474 byte. SHA-256 `c83c79ff2c0759c927f01455982c8c23971a002799e5987955a01a8bd9071ee2`.
- Bench 31.002 byte. SHA-256 `267ccc3d0e05b5b809c8c936ed4d43e77742eda823acecca1c731775e173ce95`.

## 0.1.0~simulator9

- Cô lập trạng thái hai cửa sổ mô phỏng, theo dõi lỗi và khôi phục từng phiên. Chẩn đoán có CPU, RAM và nguồn tốc độ.
- Thêm phép thử trao đổi dữ liệu cục bộ tự nguyện với ứng dụng thử riêng. Không cần ghép để chạy Workspace. Chưa xác minh trên iPhone, chưa có hosting scene ngoài hay CarPlay thật.
- Gói RootHide 214.416 byte. SHA-256 `cc008612b3c3029cce8283b474554ef2c71b3b4a8958ded36a160dd2aa065468`.

## 0.1.0~simulator8

- Thử cửa sổ UIKit nội bộ khi đã đỗ. Đổi cỡ, thu nhỏ, khôi phục, chạm, cuộn, đổi màu và thử chuyển nguồn tốc độ mẫu. Mặc định tắt.
- Danh mục hỗ trợ tên bản địa hóa, cập nhật theo thư mục đọc được và nhập tệp USB tùy chọn. Không cần nhập tệp để chạy phòng thử.
- Nâng cấp tại chỗ. Giữ nguyên CarFlex cũ. Chưa xác minh trên iPhone, chưa có hosting ứng dụng khác, chạm từ xa hay WYN.
- Gói RootHide 202.378 byte. SHA-256 `c76ac2d05126b1854ad8759a6f0bc20e966e011e7ae60c6d44966f461cfeb94f`.

## 0.1.0~simulator7

- Điều khiển từng cửa sổ, thu nhỏ, khôi phục, đổi chỗ và chọn cửa sổ đang thao tác. Hỗ trợ xem trước dọc và sắp xếp thêm thao tác trong menu bong bóng.
- Mục Trên máy thử đọc metadata gói ứng dụng khi có quyền. Kết quả có thể trống. Thẻ xem trước không chạy app thật. Bản nhập và ứng dụng mẫu được tách riêng.
- Chẩn đoán có kiểm tra metadata theo yêu cầu. Chưa xác minh trên iPhone hoặc CarPlay. Chỉ thao tác khi đã đỗ an toàn.
- Gói RootHide 188.314 byte. SHA-256 `2063ea6aefd3f1c27b2237dc4da9c147ac56a3597239ebbc1c766860b3ab3238`.

## 0.1.0~simulator6

- Sửa thứ tự khởi tạo sau báo cáo simulator5 văng khi chạm biểu tượng. Tạo tab sau khi có phiên làm việc. Kiểm tra màn hình Cài đặt trước khi thêm vào danh sách tab.
- Nâng cấp trực tiếp từ simulator5, giữ nguyên cấu hình. Chưa xác minh trên iPhone. Nếu xuất hiện mã CF-START-01, ghi lại mã để chẩn đoán.
- Gói RootHide 169.192 byte. SHA-256 `02cd288aecfc8a372270c40991bd53265e3e1e70e0223a3257c54243c40e55de`.

## 0.1.0~simulator5

- Thay đổi hai lối vào Cài đặt và cách đọc cấu hình cũ sau báo cáo văng trên simulator4. Chưa xác nhận trên iPhone. Nâng cấp trực tiếp, giữ CarFlex cũ và hồ sơ hiện có.
- Khôi phục từng nhóm, xem trước bong bóng, kiểm tra GPS iPhone theo yêu cầu. Xem báo cáo trước khi chia sẻ tại Trên xe → Chẩn đoán.
- Danh sách tự nhập chỉ đọc thông tin bạn chọn. Chưa có kết nối WYN hoặc khả năng mở ứng dụng thật trên CarPlay.
- Gói RootHide 168.566 byte. SHA-256 `160d091d9e2d7c19b4bb982438b1907fff78f57284b24f2997983c19edb3f305`.

## 0.1.0~simulator4

- Hồ sơ xe độc lập, ghim cặp ứng dụng mẫu, tùy chọn khi ngắt, Dock trái hoặc phải hoặc ẩn, lề và kích thước tùy chỉnh.
- Bong bóng tròn, viên thuốc và thẻ ngang. Thử ngắt tín hiệu, chuyển nguồn và cảnh báo với dữ liệu mẫu trong Cài đặt → Nguồn tốc độ.
- GPS iPhone mặc định tắt. Nguồn thật cần quyền vị trí. GPS nền chỉ dùng khi bật riêng trong phiên. Không lưu tọa độ. Không suy đoán giới hạn đường. WYN và CarFlex Drive chưa có kênh tích hợp đã xác minh.
- Danh sách tự nhập không mở ứng dụng thật. Chưa xác minh trên thiết bị hoặc CarPlay. Chỉ thử khi xe đỗ.

[Tải DEB RootHide](https://phucluis1402-cyber.github.io/carflex/debs/local.carflex.workspace.simulator_0.1.0~simulator4_iphoneos-arm64e.deb) · [Bản phát hành](https://github.com/phucluis1402-cyber/carflex/commit/d5058fdd9d3195293b7185439fb0c6a596afadbf)

Kích thước 156.304 byte. SHA-256 `c9f77878c3d882a236c4a1acc859e01ae50fdea6f9d2d70956e96d78acf5730f`.

## 0.1.0~simulator3

- Năm tab tiếng Việt với thẻ kết nối mô phỏng, lối tắt, phiên gần nhất và cài đặt.
- Chọn **Mô phỏng → Chia** để ghép hai trong bảy ứng dụng mẫu. Chọn 50/50, 60/40 hoặc 70/30, kéo vạch chia và hoán đổi hai bên.
- Thư viện cho phép tìm kiếm, lọc nhóm, gán trái hoặc phải, xem Yêu thích và Gần đây.
- Bản đồ, Nhạc, Video, Điều khiển và GPS đều dùng dữ liệu mẫu. Nhạc và Video mô phỏng điều khiển bằng hình vẽ và dòng thời gian. Không phát âm thanh thật.
- Giữ nguyên đường dẫn riêng của Workspace. Đã kiểm tra nâng cấp khi có gói cũ mô phỏng bằng dpkg. Cần kiểm thử mở và xoay màn hình trên iPhone.

[Tải DEB RootHide](https://phucluis1402-cyber.github.io/carflex/debs/local.carflex.workspace.simulator_0.1.0~simulator3_iphoneos-arm64e.deb) · [Bản phát hành](https://github.com/phucluis1402-cyber/carflex/commit/cb6d971a6feb7a457b2a1d6d59d8a1d1d3323908)

Kích thước 126.556 byte. SHA-256 `8739438e2932b67e9cc7aa77ad3ca850c5db29b9c47e7cd0474126f534990798`.

## 0.1.0~simulator2

- Đổi thư mục thành `/Applications/CarFlexWorkspace.app` và tên tệp thực thi thành `CarFlexWorkspace` để tránh xung đột với `com.carflex.adaptive 0.1.0-12`.
- Giữ ID `local.carflex.workspace.simulator` và tên hiển thị **CarFlex Workspace**. Không cần gỡ CarFlex cũ.
- Đã tái hiện lỗi rồi thử cài lại, nâng cấp và gỡ riêng Workspace bằng dpkg với gói mô phỏng CarFlex cũ. Còn chờ kiểm tra trên iPhone.

Kích thước 93.634 byte. SHA-256 `622685d7bba6c269f893920a67fdeea73cb868bb4942d064621a0e800adae43c`.
