# WIREFRAME SPECIFICATION — P0

**Project:** Hệ thống Giáo dục Chính trị  
**Date:** 2026-08-14  
**Purpose:** Wireframe low-fidelity phục vụ báo cáo UI và làm đầu vào cho V0.5 UI/UX.

## 1. Nguyên tắc

- Wireframe chỉ mô tả cấu trúc, hierarchy và flow.
- Không khóa màu sắc/visual style cuối cùng.
- Ảnh UI mẫu tại `docs/00-input/ui-reference/ui-reference-01.png` chỉ là visual reference.
- Mọi screen phải dùng Screen ID từ V0.2.
- P0 ưu tiên cho mốc UI report 21/08/2026.

## 2. P0 Screens

1. SCR-AUTH-001 — Login
2. SCR-HOME-001 — Home 9 modules
3. SCR-HAN-002 — Handbook list
4. SCR-HAN-003 — Handbook detail
5. SCR-QUIZ-001 — Quiz list
6. SCR-QUIZ-003 — Quiz attempt
7. SCR-QUIZ-004 — Quiz result
8. SCR-COMP-002 — Competition ranking
9. SCR-ADM-001 — Admin dashboard
10. SCR-ADM-008 — Question bank
11. SCR-ADM-004 — Handbook admin

## 3. Layout rules

### User Portal
- Header cố định khu vực nhận diện + profile.
- Nội dung chính rộng, ưu tiên card.
- Home có 9 module card làm navigation chính.
- Mobile chuyển xuống 1–2 cột.

### Admin Portal
- Sidebar trái.
- Header/topbar gọn.
- Main content dùng table/form/dashboard.
- Không dùng visual card lớn như User Portal cho mọi chức năng.

## 4. Reusable wireframe components

- `WF-HEADER-USER`
- `WF-HEADER-ADMIN`
- `WF-SIDEBAR-ADMIN`
- `WF-BANNER`
- `WF-MODULE-CARD`
- `WF-CONTENT-CARD`
- `WF-DATA-TABLE`
- `WF-FILTER-BAR`
- `WF-PAGINATION`
- `WF-QUIZ-NAV`
- `WF-RANKING-TABLE`
- `WF-EMPTY-STATE`
- `WF-LOADING-STATE`

## 5. Interaction assumptions

- Prototype có thể dùng mock data.
- Không mô phỏng backend thật.
- Các nút quan trọng cần có navigation/interaction đủ để demo flow.
