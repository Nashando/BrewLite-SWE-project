# SRS rút gọn — BrewLite

Tài liệu đặc tả yêu cầu phần mềm (rút gọn) cho BrewLite, hệ thống đặt đồ uống trước và nhận tại quầy. Tài liệu xác định các yêu cầu chức năng (FR) và phi chức năng (NFR), mức ưu tiên theo MoSCoW và tiêu chí chấp nhận có thể kiểm chứng cho từng yêu cầu. Các tiêu chí này là cơ sở cho thiết kế (Task 2–3), hiện thực (Task 4–5) và kiểm thử.

Tài liệu liên quan: [bối cảnh và phạm vi](context-and-scope.md), [đặc tả use-case UC-CHECKOUT](use-case-checkout.md), [ma trận truy vết](../traceability-matrix.md).

## 1. Phạm vi và quy ước

Luồng nghiệp vụ tối thiểu (MVP): xem menu → chọn tùy chọn (size, topping) → giỏ hàng → đặt đơn → thanh toán Ví/Thẻ mô phỏng → theo dõi trạng thái đơn; khách nhận đồ tại quầy, không có giao hàng.

- **Vai trò người dùng:** Khách hàng (CUSTOMER), Nhân viên quầy (STAFF), Quản lý cửa hàng (MANAGER).
- **Phạm vi mở rộng:** trả tiền mặt tại quầy (CASH), quản lý menu/tồn kho và báo cáo doanh thu; mức ưu tiên theo bảng dưới.
- **Mô hình domain mở rộng:** Promotion và LoyaltyTransaction được mô hình hóa trong class diagram (Task 2.3) nhưng không thuộc phạm vi hiện thực (xem W-03).
- **Quy ước tiền tệ:** mọi số tiền tính bằng VND, số nguyên.

## 2. Yêu cầu chức năng

| Mã | Yêu cầu | MoSCoW | Tiêu chí chấp nhận |
|---|---|---|---|
| FR-01 | Xem menu | Must | Hiển thị các món đang bán với tên, giá và danh mục. Khi đang tải hiển thị trạng thái chờ; menu trống hiển thị thông báo; lỗi tải hiển thị "Không tải được menu" kèm nút Thử lại. Món hết hàng được đánh dấu và không cho thêm vào giỏ. |
| FR-02 | Xem chi tiết và chọn tùy chọn | Must | Trang chi tiết hiển thị mô tả, danh sách size và topping. Khi đổi size, topping hoặc số lượng, giá hiển thị cập nhật ngay = (giá gốc + phụ thu size + tổng giá topping) × số lượng. Món không tồn tại hoặc đã ngừng bán hiển thị trang "Không tìm thấy". |
| FR-03 | Giỏ hàng | Must | Thêm, sửa số lượng, xóa món; tổng tiền giỏ = tổng các dòng. Cùng món, cùng size và cùng bộ topping được gộp thành một dòng. Giỏ được giữ sau khi tải lại trang hoặc đăng nhập. Trước khi đặt đơn, giỏ được đối chiếu với menu: món ngừng bán bị bỏ và khách được thông báo, giá được cập nhật theo giá mới. |
| FR-04 | Đăng ký và đăng nhập | Must | Đăng ký với email hợp lệ, chưa tồn tại và mật khẩu đủ điều kiện sẽ tạo tài khoản Khách hàng có ví mô phỏng 200.000đ. Đăng nhập đúng thông tin nhận phiên đăng nhập (JWT). Email trùng, dữ liệu sai định dạng, sai mật khẩu đều bị từ chối và hiển thị lỗi, giữ nguyên dữ liệu đã nhập. Phiên hết hạn yêu cầu đăng nhập lại, giỏ hàng không bị mất. |
| FR-05 | Đặt đơn và thanh toán | Must | Gồm FR-05.1 và FR-05.2 bên dưới; tiêu chí chi tiết AC-01 đến AC-09 trong [UC-CHECKOUT](use-case-checkout.md). |
| FR-05.1 | Đặt đơn | Must | Chỉ Khách hàng đã đăng nhập được đặt đơn. Hệ thống tính lại giá từ dữ liệu món, không dùng giá do client gửi. Đơn được tạo ở trạng thái Chờ thanh toán (PENDING_PAYMENT) và giữ tồn kho tối đa 15 phút. Nếu một món không đủ hàng thì không tạo đơn, không trừ kho món nào và báo tên món hết hàng. Tồn kho không bao giờ âm, kể cả khi nhiều khách đặt cùng lúc. |
| FR-05.2 | Thanh toán Ví/Thẻ mô phỏng | Must | Thanh toán thành công: đơn chuyển Đã thanh toán (PAID), giao dịch Thành công, giỏ hàng được làm trống, hiển thị mã đơn. Ví không đủ tiền hoặc thẻ bị từ chối: không trừ tiền, đơn bị hủy và hoàn kho, giỏ hàng giữ nguyên, khách thử lại sẽ tạo đơn mới. Gửi lại cùng một yêu cầu thanh toán (cùng Idempotency-Key) chỉ trừ tiền một lần và trả về kết quả lần trước. Thẻ chỉ lưu 4 số cuối. |
| FR-06 | Lịch sử và theo dõi đơn | Should | Khách hàng xem danh sách đơn của mình và chi tiết từng đơn, gồm món, tổng tiền và trạng thái hiện tại. Khách không xem được đơn của người khác. Chưa đăng nhập thì được yêu cầu đăng nhập. |
| FR-07 | Quản lý trạng thái đơn tại quầy | Should | Nhân viên và Quản lý xem toàn bộ đơn. Trạng thái chỉ chuyển theo thứ tự Đã thanh toán → Đang pha chế → Sẵn sàng → Hoàn tất; chuyển sai thứ tự bị từ chối. Đơn trả tiền mặt chỉ chuyển sang Đã thanh toán khi nhân viên xác nhận đã thu tiền. Khách hàng không được thực hiện các thao tác này. |
| FR-08 | Hủy đơn trước khi pha chế | Should | Khách hủy được đơn của mình khi đơn đang Chờ thanh toán hoặc Đã thanh toán; hệ thống hoàn kho và hoàn tiền vào ví nếu đã trả bằng ví. Hủy lặp lại không hoàn tiền hai lần. Đơn đã Đang pha chế trở đi thì không hủy được. |
| FR-09 | Tìm kiếm và lọc menu | Should | Tìm theo tên món không phân biệt hoa/thường và có/không dấu; lọc theo danh mục. Không có kết quả thì hiển thị thông báo. |
| FR-10 | Quản lý menu và tồn kho | Could | Quản lý thêm, sửa, ẩn món và topping; cập nhật danh sách size; điều chỉnh tồn kho, tồn kho không được âm. Món bị ẩn không còn hiển thị trên menu khách nhưng đơn cũ vẫn giữ nguyên tên và giá lúc đặt. Người không phải Quản lý bị từ chối. |
| FR-11 | Báo cáo doanh thu | Could | Quản lý xem doanh thu, số đơn và món bán chạy theo khoảng thời gian. Chỉ tính đơn đã thanh toán; không tính đơn chờ thanh toán hoặc đã hủy. Người không phải Quản lý bị từ chối. |

## 3. Yêu cầu phi chức năng

| Mã | Yêu cầu | MoSCoW | Tiêu chí chấp nhận và cách kiểm chứng |
|---|---|---|---|
| NFR-01 | Hiệu năng | Should | Trang menu có Largest Contentful Paint (LCP) dưới 2 giây ở bản build production, viewport 375×812, đo bằng Lighthouse hoặc Playwright (trung vị của 3 lần đo, ghi rõ môi trường đo). |
| NFR-02 | Bảo mật | Must | Mật khẩu lưu dạng băm bcrypt, không lưu bản rõ. Access token hết hạn sau 1 ngày, refresh token sau 7 ngày (cấu hình qua biến môi trường). Mỗi API kiểm tra vai trò và quyền sở hữu đơn; truy cập trái phép trả 401/403. Secret không xuất hiện trong mã nguồn, log CI hoặc biến NEXT_PUBLIC_*; kiểm tra bằng secret scan trên mọi lần push. |
| NFR-03 | Tính dễ sử dụng trên thiết bị di động | Should | Ở viewport 375×812 và 1440×900, các trang menu, chi tiết, giỏ hàng và thanh toán không bị cuộn ngang và hoàn thành được luồng đặt hàng. Ứng dụng có web app manifest hợp lệ để thêm vào màn hình chính. Kiểm chứng bằng E2E trên cả hai kích thước và phép đo bố cục. |
| NFR-04 | Khả năng triển khai | Must | Web và API production truy cập được qua HTTPS. Có hướng dẫn chạy local, test, build, deploy và rollback; triển khai tự động bằng pipeline CI/CD khi gắn tag phiên bản; migration cơ sở dữ liệu chạy trước khi API nhận request. Database production không truy cập được từ Internet. |
| NFR-05 | Tính sẵn sàng (availability) | Must | API có endpoint `GET /health` trả 200 và trạng thái database up khi hệ thống hoạt động, trả lỗi 503 khi mất kết nối database. Sau mỗi lần triển khai, smoke test kiểm tra health, menu API và trang web; nếu thất bại thì có hướng dẫn rollback về bản ổn định trước đó. |

## 4. Mức ưu tiên MoSCoW

- **Must:** FR-01, FR-02, FR-03, FR-04, FR-05 (FR-05.1, FR-05.2), NFR-02, NFR-04, NFR-05.
- **Should:** FR-06, FR-07, FR-08, FR-09, NFR-01, NFR-03.
- **Could:** FR-10, FR-11.
- **Won't (ngoài phạm vi MVP):**

| Mã | Nội dung |
|---|---|
| W-01 | Giao hàng tận nơi |
| W-02 | Tích hợp thanh toán thật (ngân hàng, MoMo, VNPay) |
| W-03 | Mã khuyến mãi (Promotion) và tích điểm thành viên (LoyaltyTransaction) |
| W-04 | Quản lý nhân sự, ca làm việc |

## 5. Sơ đồ use-case tổng quát

Sơ đồ: [usecase.svg](../diagrams/usecase.svg) · nguồn PlantUML: [usecase.puml](../diagrams/usecase.puml).

| Use-case | Tác nhân chính | Yêu cầu |
|---|---|---|
| UC-MENU — Xem, tìm, lọc menu | Khách hàng | FR-01, FR-09 |
| UC-DETAIL — Xem chi tiết, chọn size/topping | Khách hàng | FR-02 |
| UC-CART — Quản lý giỏ hàng | Khách hàng | FR-03 |
| UC-AUTH — Đăng ký, đăng nhập | Khách hàng | FR-04 |
| UC-CHECKOUT — Đặt và thanh toán đơn | Khách hàng; Dịch vụ thanh toán mô phỏng | FR-05; liên quan FR-03, FR-04, FR-07 |
| UC-HISTORY — Lịch sử, theo dõi đơn | Khách hàng | FR-06 |
| UC-COUNTER — Xử lý đơn, xác nhận tiền mặt | Nhân viên quầy, Quản lý | FR-07 |
| UC-CANCEL — Hủy đơn trước khi pha chế | Khách hàng | FR-08 |
| UC-CATALOG — Quản lý menu, topping, tồn kho | Quản lý | FR-10 |
| UC-REVENUE — Xem doanh thu | Quản lý | FR-11 |

Kiểm tra phiên đăng nhập (JWT) và vai trò là bước bắt buộc trước các use-case cần xác thực; đăng nhập là luồng thay thế khi khách chưa có phiên, không bắt đăng nhập lại ở mỗi lần đặt đơn.
