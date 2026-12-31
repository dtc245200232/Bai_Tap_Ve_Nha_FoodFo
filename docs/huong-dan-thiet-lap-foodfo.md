# Hướng dẫn thiết lập Labels, Milestones & Bộ Issue mẫu cho Food Fo

Sau khi push toàn bộ file cấu hình lên GitHub, bạn thực hiện các bước sau trên giao diện web của repository:

## 1. Cập nhật link trong `.github/ISSUE_TEMPLATE/config.yml`
Thay `OWNER` bằng tên tài khoản GitHub (hoặc organization) của bạn, và kiểm tra tên repo (`Web_Food_Fo` hoặc `foodfo-requirements`).

---

## 2. Tạo bộ Labels (Tab `Issues` → `Labels` → `New label`)

| Nhóm | Tên Label | Mã màu gợi ý | Mô tả |
|---|---|---|---|
| **Loại yêu cầu** | `feature` | `#0E8A16` | FEAT — Tính năng sản phẩm |
| | `use-case` | `#1D76DB` | UC — Ca sử dụng / User Story |
| | `non-functional` | `#F9D0C4` | SUPL — Yêu cầu phi chức năng |
| | `bug` | `#D73A4A` | Bug report |
| | `change-request` | `#B60205` | CR — Yêu cầu thay đổi |
| **Mức NEED** | `NEED-01` | `#0B2E59` | Đặt món & thanh toán trực tuyến nhanh chóng |
| | `NEED-02` | `#0B2E59` | Theo dõi đơn hàng & giao nhận minh bạch |
| | `NEED-03` | `#0B2E59` | Quản lý thực đơn & đơn hàng cho nhà hàng |
| **Ưu tiên** | `P0-Critical` | `#B60205` | Must-have, blocker |
| | `P1-High` | `#D93F0B` | Must-have (không blocker) |
| | `P2-Medium` | `#FBCA04` | Should-have |
| | `P3-Low` | `#0E8A16` | Could-have / Nice-to-have |
| **Trạng thái** | `needs-analysis` | `#5319E7` | Cần BA phân tích |
| | `ready-for-dev` | `#006B75` | Đã có Acceptance Criteria, sẵn sàng dev |
| | `in-progress` | `#FBCA04` | Đang thực hiện |
| | `blocked` | `#D73A4A` | Bị chặn bởi dependency |
| **FURPS+** | `FURPS-F` | `#BFDADC` | Functionality |
| | `FURPS-U` | `#BFDADC` | Usability |
| | `FURPS-R` | `#BFDADC` | Reliability |
| | `FURPS-P` | `#BFDADC` | Performance |
| | `FURPS-S` | `#BFDADC` | Supportability |

---

## 3. Tạo Milestones (Tab `Issues` → `Milestones` → `New milestone`)
1. `Phase 1 — MVP`: Đăng ký/Đăng nhập, Tìm kiếm món, Giỏ hàng & Đặt món, Thanh toán cơ bản.
2. `Phase 2 — Enhanced`: Theo dõi shipper real-time, Đánh giá nhà hàng, Mã giảm giá/Voucher.
3. `Phase 3 — Advanced`: Gợi ý món ăn bằng AI, Báo cáo doanh thu cho chủ quán.

---

## 4. Danh sách 12+ Issues mẫu cho Food Fo (dùng Template để tạo)

1. **2 NEED (dùng Feature Request hoặc tạo Epic Issue):**
   - `[NEED-01] Đặt món và thanh toán trực tuyến nhanh chóng`
   - `[NEED-02] Theo dõi trạng thái đơn hàng và giao nhận minh bạch`
2. **4 FEAT (dùng template `Feature Request (FEAT)`):**
   - `[FEAT] FEAT-01: Tìm kiếm quán ăn & món ăn` (thuộc `NEED-01`)
   - `[FEAT] FEAT-02: Giỏ hàng & Đặt món trực tuyến` (thuộc `NEED-01`)
   - `[FEAT] FEAT-03: Thanh toán đa phương thức (Ví điện tử / COD)` (thuộc `NEED-01`)
   - `[FEAT] FEAT-04: Theo dõi trạng thái đơn hàng real-time` (thuộc `NEED-02`)
3. **5 UC (dùng template `User Story (UC)`):**
   - `[UC] UC-SEARCH-01: Khách hàng tìm kiếm món ăn theo từ khóa và bộ lọc` (`FEAT ID: FEAT-01`)
   - `[UC] UC-CART-01: Khách hàng thêm/sửa/xóa món trong giỏ hàng` (`FEAT ID: FEAT-02`)
   - `[UC] UC-ORDER-01: Khách hàng đặt đơn hàng từ giỏ hàng` (`FEAT ID: FEAT-02`)
   - `[UC] UC-PAY-01: Khách hàng thanh toán đơn hàng qua ví điện tử` (`FEAT ID: FEAT-03`)
   - `[UC] UC-TRACK-01: Khách hàng xem vị trí tài xế và trạng thái đơn hàng` (`FEAT ID: FEAT-04`)
4. **3 SUPL (tạo Issue với label `non-functional` + `FURPS-*`):**
   - `[SUPL] SUPL-P-01: Thời gian phản hồi tìm kiếm món ăn <= 2 giây với 2.000 CCU` (`FURPS-P`)
   - `[SUPL] SUPL-R-01: Hệ thống thanh toán đạt uptime 99.9%` (`FURPS-R`)
   - `[SUPL] SUPL-U-01: Giao diện đặt món thân thiện trên mobile (responsive, thao tác <= 3 chạm)` (`FURPS-U`)

> **Nhớ thiết lập Traceability:** Sau khi tạo xong các UC, quay lại sửa nội dung các issue `FEAT` để thêm Task List `- [ ] #...` trỏ tới các UC con tương ứng!

---

## 5. Thiết lập GitHub Projects (Kanban Board) & Automation
1. Tab **Projects** → **New project** → chọn template **Board (Kanban)** → đặt tên `Food Fo — Requirement Tracker`.
2. Đổi/tạo **6 cột**: `Backlog`, `In Analysis`, `Specified`, `In Development`, `In Review`, `Done`.
3. Thêm toàn bộ 14 issues vừa tạo vào board.
4. Vào mục **Workflows** (góc phải Project) bật **Built-in Automation**:
   - `Auto-add to project`: lọc `is:issue label:use-case` → thêm vào cột `Backlog`.
   - `Item closed`: tự động chuyển sang cột `Done`.
   - `Pull request merged`: tự động chuyển sang cột `In Review`.
