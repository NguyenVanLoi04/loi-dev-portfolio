# 🚀 Portfolio: VitaDairy Admin Portal v2

**Vai trò:** Frontend Engineer / Web Developer  
**Loại dự án:** Enterprise Management Dashboard (Web App)  
**Tình trạng:** Production  

## 🛠 Tech Stack
- **Core:** React 18, TypeScript, Vite.
- **UI Framework:** Material UI (MUI v5).
- **State Management & Data Fetching:** Redux Toolkit, React Query.
- **Form & Validation:** React Hook Form, Yup.
- **Infrastructure & CI/CD:** Docker, Nginx, GitHub Actions.

## 🌟 Giới thiệu dự án
**VitaDairy Admin Portal v2** là hệ thống quản trị nội bộ (Back-office) quy mô lớn dành cho thương hiệu VitaDairy. Hệ thống cung cấp công cụ toàn diện để quản lý các chiến dịch Affiliate, người dùng, phần thưởng, và xét duyệt bằng chứng (Evidence Approval) từ các nền tảng mạng xã hội (Facebook, TikTok) với lượng dữ liệu và tương tác lớn.

## 🏆 Đóng góp và Thành tựu nổi bật (Key Responsibilities & Achievements)

### 1. Kiến trúc & Tối ưu hóa Hiệu suất (Architecture & Optimization)
- Xây dựng kiến trúc dự án với **Vite** và **React 18**, giúp giảm đáng kể thời gian build và cải thiện Hot Module Replacement (HMR) trong quá trình phát triển.
- Refactor và audit thành công các module khổng lồ (những Pull Request lên tới hơn 150 files), chuẩn hóa lại cấu trúc code và loại bỏ technical debt.
- Xử lý triệt để các vấn đề **Race Condition** và **Duplicate API Requests** trong các thao tác bất đồng bộ (chặn spam click, thêm Loading state chuẩn UX/UI).

### 2. Quản trị Phân quyền (Zero-Trust Security & RBAC)
- Tham gia cải tiến hệ thống Phân quyền (Role-Based Access Control).
- Xóa bỏ các lỗ hổng bảo mật Frontend (như thao túng quyền qua LocalStorage), chuyển dịch sang mô hình **Zero-Trust Security** bằng cách quản lý state và permission đồng bộ qua Redux kết hợp với JWT validation.
- Xử lý chi tiết các luồng UX/UI cho tài khoản Read-Only (vô hiệu hóa Form, chặn route Edit, chuyển hướng an toàn để không gây crash/flicker màn hình).

### 3. Phát triển Module Cốt lõi (Core Feature Development)
- **Hệ thống Affiliate (Affiliate Management):** 
  - Xây dựng luồng tạo mới và cấu hình Nhiệm vụ (Missions), Bước nhiệm vụ (Mission Steps), quản lý Hạng thành viên (Tiers).
  - Tích hợp sâu UI cấu hình bài đăng mạng xã hội (Facebook/TikTok Post Linking).
- **Hệ thống Xét duyệt (Evidence Approval):**
  - Xây dựng giao diện duyệt/từ chối bằng chứng nhiệm vụ của user với trải nghiệm mượt mà, tối ưu hóa thao tác hàng loạt cho Admin.
  - Quản lý form phức tạp với tính năng Validation động bằng **React Hook Form** và **Yup**.

### 4. Triển khai & DevOps (Deployment)
- Chủ động viết `Dockerfile` đóng gói ứng dụng (Multi-stage build) sử dụng `node-alpine` để build và `nginx-alpine` để serve file tĩnh.
- Tối ưu giới hạn bộ nhớ (`--max_old_space_size=4096`) giúp container tránh lỗi Out of Memory (OOM) khi chạy CI/CD trên **GitHub Actions**, đảm bảo sự đồng nhất tuyệt đối giữa môi trường Local, Staging và Production.

---

> *Dự án thể hiện khả năng xây dựng các hệ thống Enterprise Dashboard phức tạp, quản lý state khối lượng lớn, tuân thủ nghiêm ngặt tính bảo mật và kỹ năng giải quyết triệt để các bài toán khó về UX/UI cũng như Performance.*
