# Portfolio: VTD Landing Page Channel

## 📝 Giới thiệu Dự án (Project Overview)
**VTD Landing Page Channel** là một dự án landing page hiện đại, tối ưu hiệu suất được xây dựng để phục vụ các chiến dịch tiếp thị và theo dõi (tracking) của VitaDairy. Mục tiêu của dự án là mang lại trải nghiệm người dùng mượt mà, tối ưu hóa công cụ tìm kiếm (SEO) mạnh mẽ và duy trì một mã nguồn có khả năng mở rộng cao.

## 💻 Công nghệ Sử dụng (Tech Stack)
Dự án được xây dựng dựa trên hệ sinh thái web tiên tiến nhất hiện nay:
- **Core Framework:** Next.js 16 (App Router) với TypeScript.
- **Giao diện & Styling:** Tailwind CSS (v4) kết hợp hệ thống UI Component linh hoạt từ Shadcn UI.
- **Quản lý dữ liệu & API:** TanStack Query (React Query v5) kết hợp Axios để fetching, caching và đồng bộ dữ liệu.
- **Form & Validation:** React Hook Form và Zod để xử lý, xác thực dữ liệu phía client chặt chẽ.
- **Khác:** Framer Motion (Animation), Lucide React (Icons).

## 🏗️ Kiến trúc dự án (Architecture)
Dự án áp dụng mô hình **Feature-based architecture** để đảm bảo khả năng mở rộng (scalability) và dễ dàng bảo trì:

- **`src/app/`**: Chứa các routing, layouts chính và cấu hình SEO động (Next.js App Router).
- **`src/features/`**: Đóng gói logic theo từng tính năng cụ thể (ví dụ: `home`). Mỗi feature sẽ có cấu trúc khép kín gồm `components/`, `hooks/`, `services/`, `interfaces/` riêng biệt.
- **`src/components/`**: Các thành phần UI có thể tái sử dụng trên toàn hệ thống (Shared UI).
- **`src/lib/` & `src/utils/`**: Các hàm tiện ích (như cấu hình Axios custom, hàm merge CSS class).
- **`src/providers/`**: Quản lý các global state provider như `QueryClientProvider`.

## ✨ Tính năng Nổi bật (Key Features)
- **Tối ưu hiệu suất & SEO:** Khai thác tối đa Server Components (RSC) của Next.js kết hợp với metadata động để tăng tốc độ tải trang và thứ hạng tìm kiếm.
- **Tương tác dữ liệu mượt mà:** Sử dụng TanStack Query giúp xử lý các trạng thái loading (kết hợp Skeleton UI), error handling và tự động cập nhật dữ liệu mà không cần reload trang.
- **Responsive & Theming:** Giao diện hiển thị hoàn hảo trên mọi kích thước màn hình và hỗ trợ Dark Mode thông qua CSS variables.
- **Cấu trúc mã nguồn sạch (Clean Code):** Phân chia rõ ràng giữa tầng UI, tầng xử lý logic (Hooks) và tầng gọi API (Services) kết hợp chặt chẽ với kiểm tra kiểu dữ liệu tĩnh từ TypeScript.

## 💡 Thành tựu & Kỹ năng (Key Takeaways)
- Nâng cao khả năng thiết kế kiến trúc frontend cho một dự án quy mô vừa và lớn (Feature-based modular pattern).
- Tối ưu hóa luồng dữ liệu (data flow) kết hợp mượt mà giữa Server-side Rendering và Client-side Interactivity.
- Xây dựng hệ thống UI Components có tính tái sử dụng và khả năng tuỳ biến cao (cva, tailwind-merge).
