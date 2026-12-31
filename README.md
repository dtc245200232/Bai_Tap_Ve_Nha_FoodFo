# FoodGo – Hệ thống Quản lý Yêu cầu (Requirements Management)

Repository này được xây dựng để quản lý toàn bộ vòng đời yêu cầu cho dự án **FoodGo (Ứng dụng đặt đồ ăn trực tuyến)** bằng **GitHub Issues & Projects**, áp dụng kiến thức **Chương 5 – Công cụ hỗ trợ quản lý yêu cầu**.

---

## 1. Thông tin chung về dự án

* **Tên dự án:** FoodGo – Ứng dụng đặt đồ ăn trực tuyến
* **Môn học:** Phân tích và Quản lý Yêu cầu (Ngành Công nghệ Thông tin)
* **Quy mô nhóm:** 8 thành viên (Scrum Team)
* **Mô hình phát triển:** Agile / Scrum (2 tuần / Sprint)
* **Công cụ RM chính:** GitHub Issues & Projects (tích hợp GitHub Actions & Wiki)
* **Cơ sở lựa chọn công cụ:** Phù hợp dự án quy mô nhỏ–vừa (< 100 yêu cầu), miễn phí cho startup/ngân sách hạn chế, tích hợp trực tiếp với mã nguồn trên GitHub.

---

## 2. Cấu trúc phân cấp yêu cầu (Requirements Hierarchy)

Hệ thống tổ chức yêu cầu theo tháp phân rã **NEED → FEAT → UC → SUPL** và kiểm soát thay đổi thông qua **CR (Change Request)**:

| Tầng | Ý nghĩa | Cách thể hiện trên GitHub |
| :--- | :--- | :--- |
| **NEED** | Nhu cầu nghiệp vụ cốt lõi | Epic Issue (label `NEED-xx`) hoặc Milestone |
| **FEAT** | Tính năng sản phẩm | Issue dùng template `Feature Request` (label `feature`) |
| **UC** | Ca sử dụng / User Story | Issue dùng template `User Story` (label `use-case`) |
| **SUPL** | Yêu cầu phi chức năng (FURPS+) | Issue có label `non-functional` + nhóm `FURPS-*` |
| **BUG** | Lỗi phát sinh khi kiểm thử/vận hành | Issue dùng template `Bug Report` (label `bug`) |
| **CR** | Yêu cầu thay đổi sau khi chốt baseline | Issue dùng template `Change Request` (label `change-request`) |

---

## 3. Quy trình trạng thái trên Kanban Board (5 cột)

Bảng **GitHub Projects (FoodGo Requirement Tracker)** theo dõi vòng đời yêu cầu qua 5 cột:

| Cột Kanban | Ý nghĩa | Điều kiện chuyển trạng thái |
| :--- | :--- | :--- |
| **Backlog** | Yêu cầu mới ghi nhận, chưa ưu tiên cho sprint hiện tại | Tạo mới từ Issue Template |
| **In Analysis** | BA đang phân tích, làm rõ nghiệp vụ & ràng buộc | Đã được gán cho BA |
| **Specified** | Đã đặc tả đầy đủ (có Acceptance Criteria, liên kết FEAT) | Sẵn sàng để Developer bắt đầu |
| **In Review** | Đang phát triển/review Pull Request hoặc QA đang kiểm thử | Có nhánh code / PR liên kết |
| **Done** | Đã merge code, kiểm thử đạt và nghiệm thu | Issue ở trạng thái `Closed` |

---

## 4. Hệ thống nhãn (Labels)

Các nhãn được chia thành 5 nhóm để lọc và báo cáo nhanh:

* **Loại yêu cầu:** `feature`, `use-case`, `non-functional`, `bug`, `change-request`
* **Nhóm NEED:**
  * `NEED-01`: Đặt món và giao hàng nhanh chóng
  * `NEED-02`: Thanh toán an toàn và theo dõi đơn hàng minh bạch
* **Mức độ ưu tiên:** `P0-Critical`, `P1-High`, `P2-Medium`, `P3-Low`
* **Trạng thái chi tiết:** `needs-analysis`, `ready-for-dev`, `in-progress`, `blocked`
* **Phân loại FURPS+:** `FURPS-F`, `FURPS-U`, `FURPS-R`, `FURPS-P`, `FURPS-S`

---

## 5. Quy tắc truy vết (Traceability)

Để đảm bảo truy vết hai chiều từ yêu cầu nghiệp vụ đến mã nguồn:

1. **NEED → FEAT → UC:**
   * Trong mỗi Epic/FEAT Issue, liệt kê danh sách các UC con bằng **Task List**:
     ```markdown
     - [ ] #12 UC-DH-01: Tìm kiếm món ăn theo bộ lọc
     - [ ] #13 UC-DH-02: Thêm và chỉnh sửa món trong giỏ hàng
     ```
   * Trong mỗi UC Issue, bắt buộc ghi rõ trường `FEAT ID:` (ví dụ: `FEAT ID: FEAT-01`).
2. **SUPL → FEAT / UC:** Ghi rõ các `FEAT` hoặc `UC` chịu tác động bởi yêu cầu phi chức năng.
3. **Code / PR → Issue:** Mọi commit hoặc Pull Request phải đính kèm mã issue (ví dụ: `Closes #12`, `Fixes #15`) để GitHub tự động liên kết và đóng issue khi merge.
4. **Kiểm tra GAP tự động:** Workflow `.github/workflows/check-traceability.yml` chạy định kỳ hàng tuần để phát hiện các `use-case` chưa điền `FEAT ID`.

---

## 6. Cấu trúc thư mục Repository

```text
foodgo-requirements/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── feature-request.md    # Mẫu tạo FEAT
│   │   ├── user-story.md         # Mẫu tạo UC
│   │   ├── bug-report.md         # Mẫu báo lỗi
│   │   └── config.yml            # Cấu hình trang tạo Issue & liên kết nhanh
│   └── workflows/
│       └── check-traceability.yml # Tự động kiểm tra UC thiếu FEAT ID (nâng cao)
└── README.md                     # Tài liệu tổng quan hệ thống RM
```

---

## 7. Hướng dẫn đóng góp (Tạo yêu cầu mới)

1. Vào tab **Issues** → nhấn **New Issue**.
2. Chọn đúng mẫu (`Feature Request`, `User Story` hoặc `Bug Report`).
3. Điền đầy đủ các mục bắt buộc (đặc biệt là `NEED ID` / `FEAT ID` và `Acceptance Criteria`).
4. Gán **Labels** (loại, ưu tiên, `NEED-*`) và **Milestone** tương ứng.
5. Kiểm tra issue đã tự động xuất hiện trên **Kanban Board** ở cột `Backlog`.

---

## 8. Liên kết nhanh

* [Bảng Kanban (GitHub Projects)](./projects)
* [Danh sách Issues](./issues)
* [Tạo Issue mới từ Template](./issues/new/choose)
* [Ma trận Traceability (Wiki)](./wiki/Traceability-Matrix)