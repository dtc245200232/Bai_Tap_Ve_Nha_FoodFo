# Food Fo — Hệ thống Quản lý Yêu cầu (Requirements Management)

## Thông tin dự án
- **Tên dự án:** Food Fo (Ứng dụng/Website Đặt đồ ăn trực tuyến)
- **Môn học:** Phân tích và Quản lý Yêu cầu
- **Mô hình phát triển:** Agile / Scrum (2 tuần / sprint)
- **Công cụ RM:** GitHub Issues & Projects + GitHub Actions

---

## Cấu trúc quản lý yêu cầu

### 1. Phân cấp yêu cầu (NEED → FEAT → UC → SUPL)
- **NEED (Nhu cầu nghiệp vụ)** → Milestone & Epic Issue (label `feature` + `NEED-xx`)
- **FEAT (Tính năng sản phẩm)** → Epic Issue dùng template `Feature Request (FEAT)` (label `feature`)
- **UC (Ca sử dụng / User Story)** → Issue dùng template `User Story (UC)` (label `use-case`)
- **SUPL (Yêu cầu bổ sung / Phi chức năng)** → Issue với label `non-functional` + nhóm `FURPS+`
- **CR (Yêu cầu thay đổi)** → Issue dùng template `Change Request` (label `change-request`)

### 2. Trạng thái yêu cầu trên Kanban Board (GitHub Projects)

| Cột Projects | Ý nghĩa |
|---|---|
| **Backlog** | Yêu cầu đã được ghi nhận nhưng chưa ưu tiên cho sprint hiện tại |
| **In Analysis** | BA đang phân tích, làm rõ nghiệp vụ và viết Acceptance Criteria |
| **Specified** | Đã đặc tả đầy đủ, sẵn sàng cho Developer thực hiện (Ready for Dev) |
| **In Development** | Developer đang code (có branch / Pull Request liên kết) |
| **In Review** | QA đang kiểm thử; Pull Request đang được review |
| **Done** | Đã merge code, deploy staging/production và verify đạt yêu cầu |

### 3. Quy ước Traceability
- Mỗi **FEAT** issue phải chứa Task List (`- [ ] #...`) liên kết đến tất cả **UC** con.
- Mỗi **UC** issue phải ghi rõ `FEAT ID` cha và `NEED ID` liên quan.
- Mỗi **Pull Request** khi merge bắt buộc mention ít nhất 1 issue (vd: `Closes #12`) để tự động liên kết code và cập nhật trạng thái.
- Workflow **Check Traceability** chạy định kỳ hàng tuần để phát hiện các UC chưa liên kết FEAT (orphan UC).

---

## Liên kết nhanh
- **Kanban Board:** Tab `Projects` trong repository
- **Tạo yêu cầu mới:** Tab `Issues` → `New issue` (chọn đúng Template)
- **Hướng dẫn thiết lập Labels, Milestones & Bộ Issue mẫu Food Fo:** Xem [docs/huong-dan-thiet-lap-foodfo.md](docs/huong-dan-thiet-lap-foodfo.md)
