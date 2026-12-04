# Release notes — BrewLite

Ghi chú được cập nhật ngày **05/12/2026** theo main tại [b0d8258](https://github.com/Nashando/BrewLite-SWE-project/commit/b0d8258907f4ccc67deb6980a98ebe8a3854a2b6). Mỗi mục có tag ghi đúng mốc Git tương ứng; phần **Chưa phát hành** không tự tạo một phiên bản semver hoặc GitHub Release mới. Không ghi đè các tag đã có (`v1.0.0` → `v1.0.3`).

## Chưa phát hành — sau v1.0.3 (main b0d8258)

Sáu commit sau tag `v1.0.3`, **không đổi code ứng dụng, Prisma schema, migration hay workflow CI/CD**, nên không cần gắn tag hoặc deploy lại. Production vẫn chạy bản `v1.0.3`.

- `af053b6` (15/11): cập nhật Sprint Retrospective.
- `1ac32b2` (29/11): sửa test integration INT-T04 tính mốc quá hạn theo UTC, không còn phụ thuộc múi giờ của PostgreSQL (finding F3); thêm log chạy Docker Compose trên Codespaces ngày 29/11.
- `54f2bd1` (29/11): chạy lại toàn bộ test — máy local 285/285 test chức năng đạt, Docker Compose trên Codespaces 66/66 đạt; cập nhật [báo cáo QA](testing/qa-report-2026-11-15.md) với findings F1–F4.
- `4288224` (29/11): viết lại [SRS](requirements/SRS.md) (tách FR-05.1/FR-05.2, NFR-05 Tính sẵn sàng, mã Won't W-01–W-04) và [ma trận truy vết](traceability-matrix.md) theo mẫu mục 8.1.
- `b184b80` (29/11): thêm `.gitleaksignore` cho một báo nhầm của secret scan (Docker image ID trong log `docker compose ps`).
- `b0d8258` (04/12): merge [PR #29](https://github.com/Nashando/BrewLite-SWE-project/pull/29).
- 05/12: cập nhật release notes cho v1.0.3; Product Backlog ghi PB-22 và PB-24 là Done; bỏ `docs/delivery/sprint-retrospective.md` khỏi repo, Sprint Retrospective nằm trong báo cáo Assignment 2.

## v1.0.3 — tag tại 24d3ef9 (bản nộp Assignment 2)

- **Commit:** `24d3ef9493f849689f63f6385d721bef63e3bd79` (merge [PR #28](https://github.com/Nashando/BrewLite-SWE-project/pull/28)), ngày 15/11/2026.
- **GitHub Release:** [BrewLite v1.0.3](https://github.com/Nashando/BrewLite-SWE-project/releases/tag/v1.0.3), phát hành ngày 05/12/2026.
- **CD:** [run 43704464168](https://github.com/Nashando/BrewLite-SWE-project/actions/runs/43704464168) thành công: `quality` → `image` → `deploy-api` → `smoke-test` đều đạt; `rollback-guide` được bỏ qua vì không có job lỗi. Đây là lần đầu job `image` chạy.
- **Docker image API (GHCR, công khai):** repository `ghcr.io/nashando/brewlite-api`, hai tag `1.0.3` và `sha-24d3ef9493f849689f63f6385d721bef63e3bd79`, cùng digest `sha256:dc047c492a6236b1674c0c702a9210313bf5beef8bdbe999ac36338fc502455a`. Render vẫn build Node runtime từ Git đúng commit này (Hướng A trong [ADR 007](architecture/adr/007-cicd-and-deployment-strategy.md)); image là artifact có phiên bản để truy vết và rollback.
- **Code ứng dụng:** không đổi so với `v1.0.2` (và so với `9808d37` ngày 14/11). Thay đổi chỉ ở workflow, README và tài liệu.

### Thay đổi so với v1.0.2

- **CD đủ chuỗi của Task 5.3:** thêm job `image` build Docker image API, gắn tag `X.Y.Z` và `sha-<commit>`, push lên `ghcr.io/nashando/brewlite-api`; smoke test kiểm tra thêm database `up` và menu không rỗng; job `rollback-guide` chạy khi pipeline lỗi và ghi hướng dẫn rollback vào summary. Tuỳ chọn deploy Render từ image qua biến `RENDER_DEPLOY_FROM_IMAGE`.
- **CI:** PR chỉ sửa tài liệu cũng chạy CI để status check bắt buộc không bị kẹt; hướng dẫn bật ruleset cho `main` trong [deployment.md](deployment.md) mục 3.4.
- **Docker Compose chạy thật (Task 5.2):** trên GitHub Codespaces ngày 15/11, 3 container healthy, migration + seed 21 món, `/health` database up; unit QA 8/8, integration 38/38, E2E 20/20 — [compose-codespaces](testing/evidence/compose-codespaces/README.md). Thay trạng thái BLOCKED trước đó.
- **Tài liệu đồng bộ với CD mới:** ADR 007, Architecture Document, deployment diagram (thêm job `image`, GHCR, rollback-guide), deployment.md, ma trận truy vết NFR-04/NFR-05, đối chiếu Assignment.
- **Bàn giao:** thêm Product Backlog và Sprint Retrospective trong `docs/delivery/`, minh chứng CI [ci-evidence.md](testing/ci-evidence.md); README liệt kê đủ 7 ADR, URL production bấm được.

### Chức năng trong bản bàn giao

- **Khách hàng:** xem menu/tìm món/lọc danh mục, xem chi tiết, chọn size/topping và quản lý giỏ. Giỏ lưu trong trình duyệt, được đối chiếu lại với menu để loại món không còn bán hoặc cập nhật giá.
- **Tài khoản:** đăng ký/đăng nhập, JWT và phân quyền CUSTOMER/STAFF/MANAGER. Chỉ CUSTOMER được tạo đơn và thanh toán.
- **Đặt đơn:** `POST /orders`; server tính lại giá, kiểm tra tùy chọn và cập nhật tồn kho có điều kiện trong transaction. Lịch sử đơn dùng `GET /orders`.
- **Ví/Thẻ mô phỏng:** gửi `Idempotency-Key` để trả lại kết quả cũ khi gửi trùng, tránh thu tiền lặp. Thất bại nghiệp vụ `402` hủy đơn, hoàn kho, ghi giao dịch FAILED và giữ giỏ; lần thử sau tạo đơn mới. Lỗi validate `400` có thể giữ đơn chờ; lỗi mạng/5xx cần xác minh kết quả với cùng đơn/khóa.
- **Tiền mặt:** đơn chờ thanh toán và giao dịch PENDING; STAFF/MANAGER xác nhận đã thu tiền qua `POST /orders/:id/confirm-cash` mới chuyển đơn PAID.
- **Màn hình quầy:** UI `/staff`, xem toàn bộ đơn qua `GET /orders/all`, chuyển trạng thái bằng `PATCH /orders/:id/status`: PAID → PREPARING → READY → COMPLETED. Quầy tự làm mới theo chu kỳ 15 giây.
- **Theo dõi/hủy đơn:** khách xem lịch sử và chi tiết; hủy khi chưa pha chế. Hệ thống hoàn kho, hoàn số dư ví nếu đã thu bằng ví và cập nhật trạng thái hoàn tiền mô phỏng cho giao dịch liên quan.
- **Quản lý:** MANAGER có UI `/admin/products`, `/admin/toppings`, `/admin/revenue` cho món/size/topping, tồn kho và doanh thu.
- **Vận hành:** PostgreSQL/Prisma, 4 migration, seed, log và `GET /health` kiểm tra API cùng kết nối database.

### CI/CD

```text
Push tag vX.Y.Z
  → quality: gọi lại CI để lint/test/typecheck/build API và web
  → image: build Docker image API, tag X.Y.Z + sha-<commit>, push GHCR
  → deploy-api: gọi Render Deploy Hook với ref=GITHUB_SHA (secret của CI)
  → smoke-test: /health có database up, /products không rỗng, web /menu
  → rollback-guide: chỉ chạy khi có job lỗi, ghi hướng dẫn rollback vào summary
```

- Vercel triển khai web độc lập qua Git Integration khi merge vào `main`; job CD không upload bundle web lên Vercel.
- HTTP smoke thành công không tự xác nhận SHA đang phục vụ hoặc luồng giao dịch production đã được nghiệm thu.

### Minh chứng kiểm thử

| Lượt | Kết quả |
|---|---|
| CI của PR #28 | `ci (api -> web)` đạt: lint, unit test (56 API + 163 web), typecheck, build. |
| Docker Compose, Codespaces 15/11 | 3 container healthy; unit QA 8/8, integration 38/38, E2E 20/20 — [compose-codespaces](testing/evidence/compose-codespaces/README.md). |
| Máy local và Docker Compose 29/11 (sau tag, cùng code ứng dụng) | Local 285/285 test chức năng đạt; Compose 66/66 — chi tiết trong [báo cáo QA](testing/qa-report-2026-11-15.md). |
| CD v1.0.3 | [run 43704464168](https://github.com/Nashando/BrewLite-SWE-project/actions/runs/43704464168): image push GHCR, deploy, smoke test đạt. |
| Demo | Video ngày 14/11 trên `ba3b7f6`, cùng code ứng dụng: Ví đi hết luồng đến Hoàn tất; thẻ bị từ chối rồi thử lại bằng đơn mới; tiền mặt được quầy xác nhận — [demo-evidence](delivery/demo-evidence.md). |

### Nâng cấp, migration và rollback

1. Không thêm hoặc sửa Prisma schema/migration so với `v1.0.2`; bộ source vẫn có 4 migration. API dùng `npm run start:migrate` để áp dụng migration trước khi mở server.
2. Production không tự seed. Khi có chủ đích nạp dữ liệu demo, dùng `npm run seed` trong Shell của service Render. Seed cập nhật giá topping và giá/mô tả/danh mục món trùng tên; không dùng seed để rollback dữ liệu.
3. Rollback API: trên Render chọn deploy ổn định trước đó, hoặc deploy lại image theo tag `sha-<commit>` trên GHCR. Rollback web: Vercel → Deployments → Promote to Production. Rollback ứng dụng không tự hoàn tác schema, đơn hàng, tồn kho hoặc số dư ví.
4. Xem [hướng dẫn triển khai và rollback](deployment.md) mục 5.

### Hạn chế đã biết

- Trang chi tiết món tràn ngang ở viewport 375 px (397 > 375 px) — finding F1 trong báo cáo QA, chưa sửa.
- Ví/Thẻ/tiền mặt là mô phỏng, không kết nối ngân hàng thật. Promotion/Loyalty, giao hàng và WebSocket chưa hiện thực.
- Đơn chưa trả tiền giữ hàng mặc định 15 phút; việc hủy/hoàn kho xảy ra khi request liên quan kích hoạt kiểm tra quá hạn, không có cron/timer nền hủy đúng phút thứ 15.
- Backend có refresh endpoint, nhưng frontend hiện chỉ lưu access token và đăng xuất khi nhận 401; chưa tự refresh.
- Giỏ hàng lưu trong trình duyệt; Cart API có sẵn nhưng giỏ UI chưa đồng bộ giữa thiết bị.
- Cấu hình chặn truy cập ngoài của database production, backup và ruleset bắt buộc CI cho `main` cần được xác minh trên Dashboard; tài liệu hoặc run thành công không tự chứng minh các phần này.

## v1.0.2 — tag tại fe94ad7

- Commit: `fe94ad7`, ngày 15/11/2026 — bản tài liệu "publish Sprint Review, traceability and updated diagrams"; code ứng dụng như `9808d37`.
- [CD run 43701713777](https://github.com/Nashando/BrewLite-SWE-project/actions/runs/43701713777) thành công với pipeline cũ: quality → deploy-api → smoke-test. Tag này **chưa có** job build/push image GHCR.

### Thay đổi giữa v1.0.1 và v1.0.2

Ghi lại theo mốc main `f832448` ngày 14/11 và các commit tài liệu trước tag `v1.0.2`.

- **Yêu cầu và truy vết (14/11):** `9475b9e`, `bcccd94`, `6a11834`, `f832448` bổ sung FR-08–11 và MoSCoW trong SRS; làm rõ phạm vi MVP, mở rộng và ngoài phạm vi; ma trận sửa API tạo đơn thành `POST /orders`, thêm `PATCH /orders/:id/status`, các dòng FR-08–11 và NFR-05.
- **Tài liệu và kiến trúc từ [PR #27](https://github.com/Nashando/BrewLite-SWE-project/pull/27):** cập nhật README và hướng dẫn triển khai/rollback theo mô hình Vercel Git Integration và Render deploy từ Git qua Deploy Hook; thêm ADR 007; chỉnh tài liệu kiến trúc và deployment diagram. PR #27 không đổi code ứng dụng, bộ test, migration hoặc workflow.
- **Giao diện, seed và E2E (sau v1.0.1):** bố cục tablet/máy tính cho menu, chi tiết món, giỏ hàng, checkout, màn hình quầy và quản lý; seed thêm 11 món, tổng **21 món** trên database mới; Playwright thêm project `desktop-chromium` bên cạnh `mobile-chromium` (10 kịch bản × 2 cấu hình).
- **Kiểm thử thời điểm đó:** CI của PR #27 ([run 43464677033](https://github.com/Nashando/BrewLite-SWE-project/actions/runs/43464677033)) đạt 56 test Jest API và 163 test frontend; integration PostgreSQL thật chạy local ngày 13/11 trên `72eec2b` đạt 38/38; E2E 10/10 mobile + 10/10 desktop.

## v1.0.1 — tag tại 2a544e7

- Commit: `2a544e7e946bc75f171c9873afd24152954ca685`, ngày 12/11/2026.
- Đổi CD sang yêu cầu Render deploy theo Git SHA qua Deploy Hook; các job là quality → deploy-api → smoke-test.
- [CD run 43180620060](https://github.com/Nashando/BrewLite-SWE-project/actions/runs/43180620060) thành công, gồm smoke health/products/web menu.
- Cấu hình Playwright trong tag này chỉ có mobile-chromium.

## v1.0.0 — 07/11/2026

- Mốc lịch sử: commit `25f710da802f62d6f6c9e6e8054d97ddcba03e5f`.
- Có [GitHub Release v1.0.0](https://github.com/Nashando/BrewLite-SWE-project/releases/tag/v1.0.0).
- Dùng source ở tag này để đối chiếu phiên bản cũ; không gán tính năng, kết quả test hoặc cơ chế CD của main mới ngược về v1.0.0.
