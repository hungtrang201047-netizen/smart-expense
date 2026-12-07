# Smart Expense – bản chia sẻ

Ứng dụng quản lý chi tiêu cá nhân chạy trên trình duyệt (một tệp HTML), đồng bộ giữa điện thoại và máy tính qua Google Drive của chính người dùng.

- Ứng dụng: https://hungtrang201047-netizen.github.io/smart-expense/
- Giới thiệu: https://hungtrang201047-netizen.github.io/smart-expense/gioi-thieu.html
- Hướng dẫn sử dụng: https://hungtrang201047-netizen.github.io/smart-expense/huong-dan.html
- Chính sách quyền riêng tư: https://hungtrang201047-netizen.github.io/smart-expense/privacy.html
- Mã QR của ứng dụng: `qr-smart-expense.png`

Phiên bản hiện hành: **v1.0.0** (07/12/2026)

## Tính năng

- Ghi thu chi, danh mục riêng, ngân sách theo tháng và theo danh mục.
- Báo cáo theo tháng/năm; xuất Excel (.xlsx) và CSV.
- Sao lưu JSON (có thể mã hoá bằng mật khẩu) và khôi phục/gộp từ tệp.
- Đồng bộ Google Drive: dữ liệu lưu thành tệp `smart-expense.json` trong vùng riêng của ứng dụng (`appDataFolder`) trong Drive của người dùng; app chỉ xin quyền `drive.appdata`.

## Cách đồng bộ hoạt động

1. Người dùng bấm "Đăng nhập Google và đồng bộ" (Cài đặt → ☁️ Đồng bộ với Google Drive).
2. App tải tệp từ Drive, gộp với dữ liệu trên máy (giữ bản sửa mới nhất, tôn trọng khoản đã xoá), lưu lại trên máy rồi ghi bản đã gộp lên Drive.
3. Tệp trên Drive bị hỏng thì app **không ghi đè**, chỉ báo lỗi.
4. Token đăng nhập Google chỉ nằm trong bộ nhớ trang (khoảng 1 giờ), không lưu vào trình duyệt. Mỗi lần mở lại app hoặc khi hết hạn, người dùng chạm nút "Chạm để đồng bộ tiếp".
5. Dữ liệu trên Drive là JSON thường (không mã hoá thêm); nó nằm trong thư mục ẩn của ứng dụng, người dùng không thấy trong danh sách Drive thường.

## Đã kiểm thử và chưa kiểm thử

Đã kiểm thử (iPhone, 06–07/12/2026): đăng nhập và đồng bộ ở Safari và ở chế độ Màn hình chính; mở lại app; xin lại token sau thời gian dài; đăng nhập bằng một tài khoản Gmail không thuộc nhóm tester khi app ở chế độ Production.

**Chưa kiểm thử:** điện thoại Android, các trình duyệt máy tính, tài khoản Google Workspace (email trường/cơ quan, quản trị viên có thể chặn ứng dụng bên ngoài), đồng bộ đồng thời nhiều thiết bị với khối lượng dữ liệu lớn.

## Giới hạn đã biết

- Thương hiệu (tên/logo) trên màn hình cấp quyền của Google **chưa được xác minh** (Google yêu cầu xác minh quyền sở hữu trang chủ qua Search Console). Việc này không ảnh hưởng chức năng; Console ghi nhận ứng dụng không cần xác minh quyền truy cập vì chỉ dùng scope không nhạy cảm.
- Safari có thể xoá dữ liệu của trang web lâu không mở; nên thêm vào Màn hình chính, bật đồng bộ và sao lưu JSON định kỳ.

## Dành cho người bảo trì

- Lưu trữ cục bộ dùng tiền tố `seShare.` (khoá `seShare.v1`, `seShare.v1.prev`, `seShare.truocDongBo`, `seShare.driveOn`). Mọi trang trên cùng tên miền `github.io` dùng chung localStorage, nên **không đổi sang khoá của bản gốc**.
- Đăng nhập: Google Identity Services (token client), scope `https://www.googleapis.com/auth/drive.appdata`. Client ID nằm trong `index.html` (không phải bí mật). Không có client secret, không có token cứng.
- Origin được phép trong Google Cloud: `https://hungtrang201047-netizen.github.io`. Trạng thái xuất bản: Production (không cần danh sách tester).
- Link trang chủ và chính sách khai trong Google Auth Platform → Branding phải trỏ tới `gioi-thieu.html` và `privacy.html` của kho này.
- Triển khai: GitHub Pages, nhánh `main`, thư mục gốc.

## Cấu trúc kho

| Tệp | Nội dung |
|---|---|
| `index.html` | Ứng dụng |
| `gioi-thieu.html` | Trang giới thiệu (trang chủ khai với Google) |
| `huong-dan.html` | Hướng dẫn sử dụng cho người dùng |
| `privacy.html` | Chính sách quyền riêng tư |
| `qr-smart-expense.png` | Mã QR trỏ tới ứng dụng |

## Lịch sử phiên bản

- **v1.0.0 – 07/12/2026:** bản chia sẻ đầu tiên, đồng bộ Google Drive, lưu trữ tách khỏi bản gốc.
