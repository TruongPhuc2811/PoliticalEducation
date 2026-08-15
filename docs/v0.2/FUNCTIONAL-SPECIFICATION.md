# FUNCTIONAL SPECIFICATION — V0.2

**Project:** Hệ thống Giáo dục Chính trị  
**Document ID:** PES-FS-V0.2  
**Version:** 0.2  
**Date:** 2026-08-14  
**Status:** Draft  
**Depends on:** `docs/v0.1/BUSINESS-REQUIREMENTS.md`

---

# 1. Mục đích

Tài liệu này chuyển các Business Requirement ở V0.1 thành đặc tả chức năng có thể dùng trực tiếp cho:
- Wireframe.
- UI/UX specification.
- System Design.
- Database Design.
- GitHub Issues.
- Backend/Frontend implementation.
- Test Case và Playwright E2E.

Mọi chức năng trong V0.2 phải trace ngược được về Requirement ID của V0.1.

---

# 2. Quy ước ID

| Loại | Quy ước | Ví dụ |
|---|---|---|
| Business requirement | `{MODULE}-NNN` | `QUIZ-004` |
| Use case | `UC-{MODULE}-NNN` | `UC-QUIZ-004` |
| Screen | `SCR-{MODULE}-NNN` | `SCR-QUIZ-003` |
| Validation | `VAL-{MODULE}-NNN` | `VAL-AUTH-002` |
| Error | `ERR-{MODULE}-NNN` | `ERR-QUIZ-003` |
| Acceptance Criteria | `AC-{MODULE}-NNN-NN` | `AC-QUIZ-004-01` |
| API | `API-{MODULE}-NNN` | Xác định ở V0.3 |
| DB | `DB-{MODULE}-NNN` | Xác định ở V0.4 |
| E2E | `E2E-{MODULE}-NNN` | Xác định chi tiết ở V0.6 |

---

# 3. Actors

## ACT-001 — SUPER_ADMIN

Có toàn quyền quản trị trong baseline hiện tại.

Quyền chính:
- Quản lý tài khoản.
- Quản lý toàn bộ nội dung.
- Quản lý cấu hình.
- Quản lý ngân hàng câu hỏi.
- Quản lý kỳ kiểm tra.
- Quản lý thi đua.
- Xem dashboard/báo cáo.

## ACT-002 — ADMIN

Trong V1, ADMIN có phạm vi gần tương đương SUPER_ADMIN đối với nghiệp vụ của một đơn vị.

## ACT-003 — USER

Có thể:
- Đăng nhập.
- Xem nội dung.
- Tìm kiếm trong Cẩm nang.
- Làm bài kiểm tra.
- Trả lời câu hỏi tuần.
- Xem kết quả và bảng xếp hạng.
- Tải tài liệu được phép.

---

# 4. Ma trận quyền mức chức năng

| Chức năng | SUPER_ADMIN | ADMIN | USER |
|---|---:|---:|---:|
| Đăng nhập | ✓ | ✓ | ✓ |
| Tự đăng ký | - | - | ✓ |
| Xem nội dung | ✓ | ✓ | ✓ |
| Quản trị nội dung | ✓ | ✓ | - |
| Quản lý người dùng | ✓ | ✓ | - |
| Quản lý mã giới thiệu | ✓ | ✓ | - |
| Quản lý ngân hàng câu hỏi | ✓ | ✓ | - |
| Quản lý kỳ kiểm tra | ✓ | ✓ | - |
| Làm bài kiểm tra | Có thể | Có thể | ✓ |
| Quản lý câu hỏi tuần | ✓ | ✓ | - |
| Trả lời câu hỏi tuần | Có thể | Có thể | ✓ |
| Quản lý thi đua | ✓ | ✓ | - |
| Xem xếp hạng | ✓ | ✓ | ✓ |
| Quản lý cấu hình | ✓ | ✓ | - |
| Xuất báo cáo | ✓ | ✓ | - |

> V1 không triển khai permission CRUD chi tiết hơn role.

---

# 5. Navigation / Information Architecture

## 5.1 User Portal

```text
Login
├── Register
└── Home
    ├── Cẩm nang người lính
    │   ├── Danh mục
    │   ├── Danh sách bài
    │   └── Chi tiết bài
    ├── Học tập nghị quyết
    │   ├── Danh sách nghị quyết
    │   ├── Chuyên đề
    │   └── Chi tiết
    ├── Đọc báo & nghe tin
    │   ├── Chuyên mục
    │   ├── Danh sách tin
    │   └── Chi tiết
    ├── Kho tàng âm nhạc
    │   ├── Danh mục
    │   └── Trình phát
    ├── Kiểm tra trắc nghiệm
    │   ├── Danh sách kỳ kiểm tra
    │   ├── Hướng dẫn
    │   ├── Làm bài
    │   ├── Kết quả
    │   └── Xếp hạng
    ├── Giáo dục chính trị
    │   ├── Chương trình
    │   ├── Chủ đề
    │   ├── Bài giảng
    │   └── Chi tiết
    ├── Lời Bác Hồ dạy
    │   ├── Hôm nay
    │   └── Chi tiết
    ├── Mỗi tuần một câu hỏi
    │   ├── Câu hỏi tuần
    │   └── Kết quả/đáp án
    └── Chấm điểm thi đua
        ├── Điểm cá nhân
        └── Bảng xếp hạng
```

## 5.2 Admin Portal

```text
Admin
├── Dashboard
├── Người dùng
├── Mã giới thiệu
├── Cẩm nang
├── Nghị quyết
├── Tin tức
├── Âm nhạc
├── Ngân hàng câu hỏi
├── Kỳ kiểm tra
├── Giáo dục chính trị
├── Lời Bác Hồ dạy
├── Câu hỏi tuần
├── Thi đua
├── Báo cáo
└── Cấu hình
```

---

# 6. Screen Catalog

## 6.1 Authentication

| Screen ID | Tên màn hình | Actor |
|---|---|---|
| SCR-AUTH-001 | Đăng nhập | All |
| SCR-AUTH-002 | Đăng ký | USER |

## 6.2 User Portal

| Screen ID | Tên màn hình |
|---|---|
| SCR-HOME-001 | Trang chủ |
| SCR-HAN-001 | Danh mục Cẩm nang |
| SCR-HAN-002 | Danh sách bài Cẩm nang |
| SCR-HAN-003 | Chi tiết Cẩm nang |
| SCR-RES-001 | Danh sách nghị quyết |
| SCR-RES-002 | Chi tiết nghị quyết |
| SCR-NEWS-001 | Danh sách tin |
| SCR-NEWS-002 | Chi tiết tin |
| SCR-MUS-001 | Kho âm nhạc |
| SCR-MUS-002 | Trình phát nội dung |
| SCR-QUIZ-001 | Danh sách kỳ kiểm tra |
| SCR-QUIZ-002 | Hướng dẫn/Thông tin kỳ kiểm tra |
| SCR-QUIZ-003 | Làm bài kiểm tra |
| SCR-QUIZ-004 | Kết quả kiểm tra |
| SCR-QUIZ-005 | Bảng xếp hạng kiểm tra |
| SCR-EDU-001 | Chương trình giáo dục chính trị |
| SCR-EDU-002 | Chủ đề/Bài giảng |
| SCR-EDU-003 | Chi tiết bài giảng |
| SCR-HCM-001 | Lời Bác Hồ dạy hôm nay |
| SCR-HCM-002 | Chi tiết lời dạy |
| SCR-WEEK-001 | Câu hỏi tuần |
| SCR-WEEK-002 | Kết quả/đáp án câu hỏi tuần |
| SCR-COMP-001 | Điểm thi đua cá nhân |
| SCR-COMP-002 | Bảng xếp hạng thi đua |

## 6.3 Admin Portal

| Screen ID | Tên màn hình |
|---|---|
| SCR-ADM-001 | Admin Dashboard |
| SCR-ADM-002 | Quản lý người dùng |
| SCR-ADM-003 | Quản lý mã giới thiệu |
| SCR-ADM-004 | Quản lý Cẩm nang |
| SCR-ADM-005 | Quản lý nghị quyết |
| SCR-ADM-006 | Quản lý tin tức |
| SCR-ADM-007 | Quản lý âm nhạc |
| SCR-ADM-008 | Ngân hàng câu hỏi |
| SCR-ADM-009 | Quản lý kỳ kiểm tra |
| SCR-ADM-010 | Quản lý Giáo dục chính trị |
| SCR-ADM-011 | Quản lý Lời Bác Hồ dạy |
| SCR-ADM-012 | Quản lý câu hỏi tuần |
| SCR-ADM-013 | Quản lý thi đua |
| SCR-ADM-014 | Báo cáo |
| SCR-ADM-015 | Cấu hình hệ thống |

---

# 7. Authentication & Account

## UC-AUTH-001 — Đăng nhập

**Trace:** `USR-001`, `NFR-004`

### Actor
SUPER_ADMIN, ADMIN, USER.

### Preconditions
- Tài khoản tồn tại.
- Tài khoản có thông tin xác thực hợp lệ.

### Trigger
Người dùng truy cập `SCR-AUTH-001`.

### Input
- Username.
- Password.

### Main Flow
1. Người dùng nhập username.
2. Người dùng nhập password.
3. Người dùng chọn “Đăng nhập”.
4. Frontend kiểm tra dữ liệu bắt buộc.
5. Backend xác thực tài khoản.
6. Nếu hợp lệ, tạo phiên đăng nhập.
7. Backend trả về thông tin user/role.
8. Frontend chuyển tới `SCR-HOME-001` hoặc `SCR-ADM-001` tùy ngữ cảnh.

### Alternative Flow
- Nếu người dùng đã có session hợp lệ, hệ thống có thể chuyển thẳng tới trang phù hợp.

### Exception Flow
- Sai username/password → `ERR-AUTH-001`.
- Thiếu trường → validation tại frontend và backend.
- Lỗi server → `ERR-COMMON-001`.

### Validation
- `VAL-AUTH-001`: username bắt buộc.
- `VAL-AUTH-002`: password bắt buộc.
- Không phân biệt thông báo “username không tồn tại” và “password sai” để tránh lộ thông tin tài khoản.

### Acceptance Criteria
- `AC-AUTH-001-01`: thông tin đúng → login thành công.
- `AC-AUTH-001-02`: thông tin sai → không tạo session.
- `AC-AUTH-001-03`: USER không được truy cập route Admin.
- `AC-AUTH-001-04`: ADMIN/SUPER_ADMIN truy cập được Admin Portal.

---

## UC-AUTH-002 — Đăng ký bằng mã giới thiệu

**Trace:** `USR-002`, `USR-003`, `RULE-002`

### Actor
USER.

### Screen
`SCR-AUTH-002`.

### Input tối thiểu
- Username.
- Password.
- Xác nhận password.
- Mã giới thiệu.
- Nhóm người dùng: Cán bộ / Chiến sĩ.
- Tên hiển thị.

### Main Flow
1. Người dùng mở màn hình đăng ký.
2. Nhập thông tin.
3. Hệ thống validate dữ liệu.
4. Hệ thống kiểm tra username chưa tồn tại.
5. Hệ thống kiểm tra mã giới thiệu hợp lệ.
6. Tạo tài khoản USER.
7. Hiển thị đăng ký thành công.
8. Chuyển tới màn hình đăng nhập hoặc đăng nhập tự động theo quyết định UI sau này.

### Validation
- `VAL-AUTH-003`: username không trùng.
- `VAL-AUTH-004`: password và xác nhận password phải khớp.
- `VAL-AUTH-005`: mã giới thiệu phải tồn tại và còn hiệu lực.
- `VAL-AUTH-006`: nhóm người dùng phải thuộc tập giá trị hợp lệ.

### Acceptance Criteria
- `AC-AUTH-002-01`: không có mã hợp lệ → không tạo user.
- `AC-AUTH-002-02`: username trùng → không tạo user.
- `AC-AUTH-002-03`: đăng ký hợp lệ → user được tạo với role USER.

---

# 8. Home

## UC-HOME-001 — Xem trang chủ

**Trace:** `HOME-001`, `HOME-002`, `HOME-003`, `HOME-004`, `HOME-005`

### Actor
Authenticated user.

### Screen
`SCR-HOME-001`.

### Main Components
1. Header.
2. Logo/tên hệ thống.
3. User profile/logout.
4. Banner/thông báo.
5. 9 module cards.
6. Lời Bác Hồ dạy hôm nay.
7. Khu vực nội dung nổi bật có thể gồm tin/câu hỏi tuần/xếp hạng.

### Business Rule
9 module cards phải là điểm truy cập chính.

### Responsive
- Desktop: ưu tiên 3 cột.
- Tablet: 2–3 cột tùy breakpoint.
- Mobile: 1–2 cột.
- Không được mất chức năng khi thu nhỏ.

### Acceptance Criteria
- `AC-HOME-001-01`: hiển thị đủ 9 module.
- `AC-HOME-001-02`: card điều hướng đúng module.
- `AC-HOME-001-03`: hiển thị Lời Bác Hồ dạy hôm nay nếu có dữ liệu.
- `AC-HOME-001-04`: hoạt động ở desktop và mobile.

---

# 9. Cẩm nang người lính

## UC-HAN-001 — Xem danh mục và danh sách bài

**Trace:** `HAN-001`, `HAN-004`

### Screens
`SCR-HAN-001`, `SCR-HAN-002`.

### Main Flow
1. USER mở Cẩm nang.
2. Hệ thống hiển thị danh mục.
3. USER chọn danh mục.
4. Hệ thống hiển thị danh sách bài.
5. USER chọn bài.
6. Chuyển `SCR-HAN-003`.

### Acceptance Criteria
- `AC-HAN-001-01`: danh sách chỉ hiển thị nội dung đang được công khai.
- `AC-HAN-001-02`: bài thuộc đúng danh mục.

## UC-HAN-002 — Xem chi tiết bài

**Trace:** `HAN-002`, `HAN-003`

### Screen
`SCR-HAN-003`.

### Supported content
- Text.
- Image.
- Video.

### Acceptance Criteria
- `AC-HAN-002-01`: render được nội dung bài.
- `AC-HAN-002-02`: media lỗi không làm hỏng toàn màn hình.

## UC-HAN-003 — Tìm kiếm Cẩm nang

**Trace:** `HAN-005`

### Input
Keyword.

### Main Flow
1. USER nhập từ khóa.
2. Hệ thống tìm trong dữ liệu Cẩm nang.
3. Trả danh sách kết quả.
4. USER chọn kết quả.

### Validation
- Trim keyword.
- Keyword rỗng → hiển thị danh sách mặc định hoặc không tìm kiếm.

---

# 10. Học tập nghị quyết

## UC-RES-001 — Xem danh sách nghị quyết

**Trace:** `RES-001`, `RES-004`

### Screen
`SCR-RES-001`.

### Display
- Tên.
- Số/ký hiệu.
- Ngày ban hành.
- Cơ quan ban hành.
- Tóm tắt nếu có.

## UC-RES-002 — Xem chi tiết nghị quyết

**Trace:** `RES-002`, `RES-003`, `RES-004`

### Screen
`SCR-RES-002`.

### Content
- Metadata.
- Nội dung.
- Chuyên đề/bài học.
- File tài liệu.
- Video.
- Tài liệu liên quan.

### Acceptance Criteria
- `AC-RES-002-01`: USER xem được toàn bộ dữ liệu được Admin công khai.
- `AC-RES-002-02`: không phát sinh trạng thái tiến độ học trong MVP.

---

# 11. Đọc báo và nghe tin

## UC-NEWS-001 — Xem tin theo chuyên mục

**Trace:** `NEWS-001`, `NEWS-003`

### Screen
`SCR-NEWS-001`.

### Main Flow
1. USER vào module.
2. Hệ thống hiển thị chuyên mục.
3. USER lọc/chọn chuyên mục.
4. Hệ thống hiển thị danh sách tin.

## UC-NEWS-002 — Xem chi tiết tin

**Trace:** `NEWS-002`, `NEWS-005`

### Screen
`SCR-NEWS-002`.

### Supported types
- Nội dung chữ.
- Video.
- Link nguồn ngoài.

### Business Rule
MVP không lưu lịch sử đọc/nghe.

## UC-NEWS-003 — Đồng bộ nguồn ngoài

**Trace:** `NEWS-004`

**Status:** Deferred/Blocked by `OI-001`.

V0.2 chỉ định nghĩa extension point, chưa đặc tả nguồn hoặc cơ chế crawl/API cụ thể.

---

# 12. Kho tàng âm nhạc

## UC-MUS-001 — Duyệt kho âm nhạc

**Trace:** `MUS-001`, `MUS-003`

### Screen
`SCR-MUS-001`.

### Filter
- Nhóm chủ đề.

## UC-MUS-002 — Phát nội dung

**Trace:** `MUS-002`, `MUS-003`

### Screen
`SCR-MUS-002`.

### Source types
- Uploaded video/media.
- YouTube embed/link.

### Acceptance Criteria
- `AC-MUS-002-01`: nội dung nguồn hợp lệ có thể phát/xem.
- `AC-MUS-002-02`: không có playlist cá nhân trong MVP.

---

# 13. Kiểm tra trắc nghiệm

## UC-QUIZ-001 — Admin quản lý ngân hàng câu hỏi

**Trace:** `QUIZ-001`, `QUIZ-002`, `QUIZ-003`

### Actor
ADMIN/SUPER_ADMIN.

### Screen
`SCR-ADM-008`.

### Functions
- List.
- Create.
- Edit.
- Delete.
- Filter theo chủ đề.

### Question Types
1. SINGLE_CHOICE.
2. TRUE_FALSE.

### Required fields
- Nội dung câu hỏi.
- Loại câu hỏi.
- Chủ đề.
- Danh sách lựa chọn.
- Đáp án đúng.

### Validation
- `VAL-QUIZ-001`: câu hỏi bắt buộc có nội dung.
- `VAL-QUIZ-002`: SINGLE_CHOICE phải có đúng một đáp án đúng.
- `VAL-QUIZ-003`: TRUE_FALSE chỉ có hai lựa chọn logic.
- `VAL-QUIZ-004`: phải thuộc một chủ đề hợp lệ.

### Acceptance Criteria
- `AC-QUIZ-001-01`: Admin CRUD được câu hỏi.
- `AC-QUIZ-001-02`: câu hỏi không hợp lệ không được lưu.

---

## UC-QUIZ-002 — Admin tạo/cấu hình kỳ kiểm tra

**Trace:** `QUIZ-004`, `QUIZ-005`

### Screen
`SCR-ADM-009`.

### Configuration
- Tên kỳ kiểm tra.
- Chủ đề/nguồn câu hỏi.
- Số lượng câu.
- Thời gian làm bài.
- Điểm đạt.
- Trạng thái mở/đóng.

### Validation
- `VAL-QUIZ-005`: số lượng câu > 0.
- `VAL-QUIZ-006`: thời gian > 0.
- `VAL-QUIZ-007`: điểm đạt nằm trong thang điểm hợp lệ.
- `VAL-QUIZ-008`: ngân hàng đủ số câu theo cấu hình.

### Acceptance Criteria
- `AC-QUIZ-002-01`: không tạo được kỳ thi nếu ngân hàng không đủ câu.
- `AC-QUIZ-002-02`: cấu hình được lưu và dùng khi sinh đề.

---

## UC-QUIZ-003 — USER xem danh sách kỳ kiểm tra

**Trace:** `QUIZ-005`

### Screen
`SCR-QUIZ-001`.

### Display
- Tên.
- Số câu.
- Thời gian.
- Điểm đạt.
- Trạng thái.

---

## UC-QUIZ-004 — Bắt đầu bài kiểm tra

**Trace:** `QUIZ-004`, `QUIZ-006`

### Screens
`SCR-QUIZ-002` → `SCR-QUIZ-003`.

### Main Flow
1. USER chọn kỳ kiểm tra.
2. Hệ thống hiển thị thông tin kỳ kiểm tra.
3. USER chọn “Bắt đầu”.
4. Backend kiểm tra kỳ kiểm tra hợp lệ.
5. Hệ thống sinh attempt.
6. Hệ thống lấy ngẫu nhiên số câu theo cấu hình.
7. Hệ thống random thứ tự câu.
8. Hệ thống random thứ tự đáp án nếu phù hợp.
9. Bắt đầu bộ đếm thời gian.
10. Hiển thị bài làm.

### Business Rules
- Bộ câu hỏi của một attempt phải được cố định sau khi bắt đầu.
- Refresh trang không được sinh một bộ câu hỏi mới cho cùng attempt.
- Thời gian phải dựa trên server timestamp để hạn chế thao tác client.

### Acceptance Criteria
- `AC-QUIZ-004-01`: attempt có đúng số câu cấu hình.
- `AC-QUIZ-004-02`: refresh không thay đề.
- `AC-QUIZ-004-03`: mỗi attempt có thể có thứ tự câu/đáp án khác nhau.

---

## UC-QUIZ-005 — Làm bài và nộp bài

**Trace:** `QUIZ-007`, `QUIZ-008`

### Screen
`SCR-QUIZ-003`.

### Main Flow
1. USER chọn đáp án.
2. Hệ thống lưu trạng thái câu trả lời ở client và/hoặc server theo thiết kế V0.3.
3. USER chuyển câu.
4. USER chọn “Nộp bài”.
5. Hệ thống yêu cầu xác nhận.
6. Backend khóa attempt.
7. Backend chấm bài.
8. Tính kết quả Đạt/Không đạt.
9. Chuyển `SCR-QUIZ-004`.

### Timeout Flow
1. Hết thời gian.
2. Hệ thống tự động submit.
3. Backend chấm dữ liệu đã có.

### Validation
- Attempt đã submit → không submit lần 2.
- Attempt hết thời gian → không nhận thay đổi câu trả lời mới.

### Acceptance Criteria
- `AC-QUIZ-005-01`: submit chỉ thực hiện một lần.
- `AC-QUIZ-005-02`: hết giờ tự nộp.
- `AC-QUIZ-005-03`: kết quả được tính phía backend.
- `AC-QUIZ-005-04`: UI hiển thị Đạt/Không đạt.

---

## UC-QUIZ-006 — Xem bảng xếp hạng kiểm tra

**Trace:** `QUIZ-010`

### Screen
`SCR-QUIZ-005`.

### Display
- Thứ hạng.
- Người dùng.
- Kết quả/điểm phù hợp với rule hiển thị.
- Kỳ kiểm tra.

Chi tiết tie-breaker sẽ được xác định khi thiết kế scoring.

---

# 14. Giáo dục chính trị

## UC-EDU-001 — Duyệt chương trình

**Trace:** `EDU-001`, `EDU-003`

### Screens
`SCR-EDU-001`, `SCR-EDU-002`.

### Hierarchy
Chương trình → Chủ đề → Bài giảng.

## UC-EDU-002 — Xem bài giảng

**Trace:** `EDU-002`, `EDU-003`, `EDU-004`

### Screen
`SCR-EDU-003`.

### Content
- Article.
- PowerPoint.
- Video.
- Related material.

### Business Rule
Không theo dõi % hoàn thành trong MVP.

---

# 15. Lời Bác Hồ dạy

## UC-HCM-001 — Xem lời dạy hôm nay

**Trace:** `HCM-001`, `HCM-003`

### Screens
`SCR-HOME-001`, `SCR-HCM-001`.

### Main Flow
1. Hệ thống xác định ngày hiện tại theo timezone ứng dụng.
2. Tìm lời dạy được gắn với ngày/logic hiển thị tương ứng.
3. Hiển thị nội dung trên Home.
4. USER có thể mở chi tiết.

### Empty State
Nếu chưa có dữ liệu cho ngày hiện tại, hiển thị empty state phù hợp; không tạo nội dung giả.

## UC-HCM-002 — Xem chi tiết lời dạy

**Trace:** `HCM-002`

### Screen
`SCR-HCM-002`.

---

# 16. Mỗi tuần một câu hỏi

## UC-WEEK-001 — Admin quản lý câu hỏi tuần

**Trace:** `WEEK-001`, `WEEK-002`

### Screen
`SCR-ADM-012`.

### Required data
- Tuần áp dụng.
- Nội dung.
- Các lựa chọn.
- Đáp án đúng.
- Lời giải.
- Trạng thái công khai.

### Validation
- Mỗi tuần chỉ có một câu hỏi chính đang hoạt động.
- Phải có đáp án đúng.

## UC-WEEK-002 — USER trả lời câu hỏi tuần

**Trace:** `WEEK-002`, `WEEK-003`, `WEEK-005`

### Screen
`SCR-WEEK-001`.

### Main Flow
1. USER mở module.
2. Hệ thống lấy câu hỏi của tuần hiện tại.
3. USER chọn đáp án.
4. USER submit.
5. Backend chấm.
6. Lưu kết quả.
7. Ghi nhận dữ liệu nguồn cho thi đua theo rule scoring.

### Business Rule
Baseline chưa quy định thời hạn trả lời riêng ngoài logic tuần.

### Acceptance Criteria
- `AC-WEEK-002-01`: hệ thống tự chấm.
- `AC-WEEK-002-02`: kết quả chỉ tính theo câu hỏi tuần hiện tại.
- `AC-WEEK-002-03`: dữ liệu được chuẩn bị cho module thi đua.

## UC-WEEK-003 — Xem đáp án/lời giải

**Trace:** `WEEK-004`

### Screen
`SCR-WEEK-002`.

Thời điểm công khai chi tiết sẽ được xác định trong cấu hình hoặc Functional Change sau này.

---

# 17. Chấm điểm thi đua

> Module này phụ thuộc `OI-002 — Competition scoring formula`.

## UC-COMP-001 — Xem điểm cá nhân

**Trace:** `COMP-001`, `COMP-003`, `COMP-004`, `COMP-005`

### Screen
`SCR-COMP-001`.

### Display
- Tổng điểm.
- Chu kỳ.
- Các nguồn điểm nếu chính sách cho phép hiển thị.

### Supported periods
- WEEK.
- MONTH.
- YEAR.

## UC-COMP-002 — Xem bảng xếp hạng

**Trace:** `COMP-002`, `COMP-006`

### Screen
`SCR-COMP-002`.

### Ranking scopes
- Cá nhân.
- Tiểu đội.
- Trung đội.
- Đại đội.

### Filter
- Chu kỳ.
- Loại bảng xếp hạng.

## UC-COMP-003 — Tự động nhận nguồn điểm

**Trace:** `COMP-003`, `COMP-004`, `RULE-006`

### Potential Sources
- Quiz result.
- Weekly question result.
- Hoàn thành học tập nếu sau này bật tracking.
- Tham gia hoạt động.
- Điểm cộng.
- Điểm trừ.

### Status
**Partially specified.**

V0.2 xác định integration points nhưng chưa khóa công thức.

## UC-COMP-004 — Admin quản lý cấu hình thi đua

**Trace:** `ADM-003`, `COMP-007`

### Screen
`SCR-ADM-013`.

### Functions dự kiến
- Tiêu chí.
- Trọng số/điểm.
- Kỳ áp dụng.
- Bật/tắt nguồn điểm.

Không hoàn thiện implementation cho đến khi `OI-002` được chốt.

---

# 18. Admin Content Management

## UC-ADM-001 — Quản lý nội dung CRUD

**Trace:** `ADM-001`, `ADM-002`

Áp dụng cho:
- Cẩm nang.
- Nghị quyết.
- Tin tức.
- Âm nhạc.
- Giáo dục chính trị.
- Lời Bác Hồ dạy.

### Generic Flow
1. Admin mở màn hình danh sách.
2. Tìm/lọc nếu được hỗ trợ.
3. Chọn tạo mới hoặc chỉnh sửa.
4. Nhập dữ liệu.
5. Validate.
6. Lưu.
7. Nội dung được công khai theo trạng thái đơn giản của MVP.

### Delete Rule
V0.3/V0.4 sẽ quyết định soft delete hay hard delete theo từng entity. Mặc định ưu tiên soft delete cho dữ liệu nghiệp vụ quan trọng.

---

# 19. User Management

## UC-ADM-USER-001 — Quản lý người dùng

**Trace:** `ADM-001`, `USR-004`

### Screen
`SCR-ADM-002`.

### Functions
- Danh sách.
- Xem thông tin.
- Chỉnh sửa thông tin cơ bản.
- Thay đổi role nếu được phép.
- Tìm kiếm cơ bản.

### Open point
Khóa/mở tài khoản không phải yêu cầu bắt buộc từ khảo sát ban đầu; chỉ thêm nếu được phê duyệt ở version sau.

## UC-ADM-INV-001 — Quản lý mã giới thiệu

**Trace:** `USR-003`

### Screen
`SCR-ADM-003`.

### Functions
- Tạo mã.
- Xem danh sách.
- Vô hiệu hóa.
- Theo dõi trạng thái hiệu lực.

### Fields dự kiến
- Code.
- Active.
- CreatedAt.
- ExpiredAt (optional).
- Usage limit (optional — cần chốt khi V0.4).

---

# 20. System Configuration

## UC-ADM-CFG-001 — Quản lý cấu hình danh mục

**Trace:** `ADM-003`

### Screen
`SCR-ADM-015`.

### Configurable data
- Cơ cấu đơn vị.
- Chức vụ.
- Cấp bậc.
- Danh mục nội dung.
- Tiêu chí thi đua.
- Thang điểm.
- Năm học.
- Đợt học.
- Loại bài kiểm tra.

### Acceptance Criteria
- `AC-ADM-CFG-001-01`: Admin thay đổi dữ liệu cấu hình mà không sửa code.
- `AC-ADM-CFG-001-02`: thay đổi hợp lệ được phản ánh ở form/nghiệp vụ tương ứng.

---

# 21. Reporting

## UC-REP-001 — Xem Dashboard Admin

**Trace:** `REP-001`, `REP-002`, `REP-003`, `REP-004`

### Screen
`SCR-ADM-001`.

### Widgets tối thiểu
- Tổng quân số.
- Điểm thi đua.
- Xếp hạng.
- Nội dung phổ biến.

## UC-REP-002 — Xem báo cáo

**Trace:** `REP-005`

### Screen
`SCR-ADM-014`.

### Period filters
- Ngày.
- Tuần.
- Tháng.
- Năm.

## UC-REP-003 — Xuất Excel

**Trace:** `REP-006`

### Main Flow
1. Admin chọn báo cáo.
2. Chọn kỳ/filter.
3. Chọn “Xuất Excel”.
4. Backend tạo file.
5. Browser tải file về.

### Acceptance Criteria
- File mở được bằng phần mềm bảng tính phổ biến.
- Dữ liệu xuất phản ánh filter hiện tại.

---

# 22. File / Media

## UC-FILE-001 — Upload file/media

**Trace:** `FILE-001`, `FILE-005`

### Actor
ADMIN/SUPER_ADMIN.

### Supported usages
- Ảnh bài viết.
- Tài liệu.
- PowerPoint.
- Video/media nếu cấu hình cho phép.

### Validation
- MIME/type whitelist.
- File size limit: TBD (`OI-005`).
- Filename được sanitize.
- Storage path không lấy trực tiếp từ filename của user.

## UC-FILE-002 — Xem tài liệu

**Trace:** `FILE-002`

### Behavior
- PDF: ưu tiên viewer/browser.
- Word/PowerPoint: tùy phương án V0.3; có thể preview qua conversion/service nếu triển khai, nếu không thì fallback download.

> V0.1 yêu cầu “xem trên website”, nhưng phương án kỹ thuật cho Word/PowerPoint phải được xác nhận ở System Design.

## UC-FILE-003 — Tải tài liệu

**Trace:** `FILE-003`, `FILE-004`

USER được tải tài liệu công khai.

---

# 23. Error & Empty State Standard

## ERR-COMMON-001
Lỗi hệ thống không xác định.

UI:
- Thông báo ngắn gọn.
- Không hiển thị stack trace.
- Cho phép retry nếu phù hợp.

## ERR-COMMON-002
Không có quyền truy cập.

## ERR-COMMON-003
Không tìm thấy dữ liệu.

## ERR-COMMON-004
Dữ liệu đã thay đổi hoặc không còn khả dụng.

## Empty State
Mọi list screen phải có trạng thái không dữ liệu thay vì render bảng/card trống không giải thích.

---

# 24. Loading State

Frontend phải thể hiện loading state với:
- Page loading.
- Table/list loading.
- Submit loading.
- File upload progress nếu cần.

Không cho phép double-submit khi request đang xử lý.

---

# 25. Pagination

Các danh sách Admin và danh sách nội dung có quy mô tăng theo thời gian phải hỗ trợ pagination ở API/UI.

Default page size sẽ chốt ở UI/System Design.

---

# 26. Timezone & Date

Timezone baseline:
- `Asia/Ho_Chi_Minh`.

Backend lưu timestamp theo chuẩn thống nhất được quyết định ở V0.3; UI hiển thị theo timezone ứng dụng.

Điều này đặc biệt áp dụng cho:
- Lời Bác Hồ dạy hôm nay.
- Câu hỏi tuần.
- Kỳ kiểm tra.
- Báo cáo.
- Chu kỳ thi đua.

---

# 27. Security Functional Requirements

## SEC-001
Endpoint Admin chỉ ADMIN/SUPER_ADMIN truy cập.

## SEC-002
Endpoint USER yêu cầu authenticated session khi chứa dữ liệu cá nhân/kết quả.

## SEC-003
Password không lưu plaintext.

## SEC-004
Validation phải thực hiện cả frontend và backend; backend là nguồn quyết định cuối cùng.

## SEC-005
File upload phải kiểm tra type/size.

## SEC-006
Rich text/content phải được xử lý để hạn chế XSS.

## SEC-007
Không đưa credentials/secret vào frontend bundle hoặc Git repository.

---

# 28. UI Reporting Prototype Scope — 21/08/2026

Để phục vụ báo cáo trước khi backend hoàn thiện, UI Prototype phải ưu tiên các màn hình:

### P0 — bắt buộc
1. `SCR-AUTH-001` — Login.
2. `SCR-HOME-001` — Home 9 modules.
3. `SCR-HAN-002` — Content list representative.
4. `SCR-HAN-003` — Content detail representative.
5. `SCR-QUIZ-001` — Quiz list.
6. `SCR-QUIZ-003` — Quiz attempt.
7. `SCR-QUIZ-004` — Quiz result.
8. `SCR-COMP-002` — Ranking.
9. `SCR-ADM-001` — Admin Dashboard.
10. `SCR-ADM-008` — Question Bank Admin.
11. `SCR-ADM-004` — Generic Content Admin.

### P1 — nên có
12. `SCR-AUTH-002` — Register.
13. `SCR-NEWS-001` — News.
14. `SCR-MUS-001` — Music.
15. `SCR-EDU-001` — Political Education.
16. `SCR-HCM-001` — Daily teaching.
17. `SCR-WEEK-001` — Weekly Question.

UI prototype có thể sử dụng mock data nhưng:
- Field/name phải tuân thủ V0.2.
- Flow phải giống nghiệp vụ dự kiến.
- Không tạo business rule giả.

---

# 29. Critical E2E Flows — định nghĩa sớm

Chi tiết test nằm ở V0.6, nhưng các flow sau được đánh dấu critical ngay từ V0.2.

## E2E-AUTH-001
Register with valid invitation → Login → Home.

## E2E-AUTH-002
Invalid login → Remain on login + error.

## E2E-CONTENT-001
Admin creates Handbook article → USER sees article → USER opens detail.

## E2E-QUIZ-001
Admin creates question → Admin configures quiz → USER starts → answers → submits → sees pass/fail.

## E2E-QUIZ-002
Quiz timeout → auto submit → result generated.

## E2E-WEEK-001
Admin publishes weekly question → USER answers → result recorded.

## E2E-COMP-001
Eligible activity creates competition score source → ranking reflects result after scoring rule is applied.

## E2E-SEC-001
USER accesses Admin URL/API → access denied.

---

# 30. Open Functional Decisions

| ID | Decision | Blocking |
|---|---|---|
| FD-001 | Chi tiết lifecycle/usage limit của mã giới thiệu | Không chặn wireframe |
| FD-002 | Nguồn ngoài cho News | Chặn integration NEWS-003 |
| FD-003 | Công thức thi đua | Chặn hoàn thiện COMP |
| FD-004 | Cơ chế preview Word/PowerPoint | Không chặn UI |
| FD-005 | File size limits | Chặn validation production |
| FD-006 | Tie-breaker cho bảng xếp hạng Quiz/Thi đua | Chặn final scoring |
| FD-007 | Thời điểm công khai lời giải câu hỏi tuần | Không chặn basic UI |

---

# 31. Definition of Ready cho Wireframe

Một screen được phép đưa sang Wireframe khi:
- Có Screen ID.
- Có Actor.
- Có mục tiêu.
- Có các thành phần dữ liệu chính.
- Có main flow.
- Không có open decision làm thay đổi hoàn toàn layout.

Theo tiêu chí này, toàn bộ các màn hình P0 trong mục 28 đã đủ điều kiện để wireframe.

---

# 32. Definition of Done cho Functional Specification V0.2

V0.2 được coi là hoàn thành khi:
1. Tất cả 9 module có Use Case chính.
2. Authentication có flow đăng nhập/đăng ký.
3. Admin Portal có chức năng quản lý chính.
4. Quiz flow được mô tả từ question bank đến result.
5. Weekly Question có flow end-to-end.
6. Competition module xác định integration point và dependency công thức.
7. Screen ID được tạo.
8. Critical E2E flow được xác định.
9. Open functional decisions được ghi nhận.
10. Traceability Matrix được cập nhật.

---

# 33. Next Step

Sau V0.2:

```text
V0.1 Business Requirements
          ↓
V0.2 Functional Specification
          ↓
WIREFRAME
    ├── User Portal
    ├── Admin Portal
    └── Critical Flows
          ↓
V0.5 UI Guideline (song song vì deadline UI)
          ↓
V0.3 System Design
          ↓
V0.4 Database Design
```

Ưu tiên ngay sau tài liệu này là wireframe cho nhóm `P0` để phục vụ mốc UI 21/08/2026.
