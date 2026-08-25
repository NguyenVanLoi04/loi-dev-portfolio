# VitaDairy Zalo Mini App - Loyalty Program

## 📖 Giới thiệu dự án (Project Overview)
**Tên dự án:** VitaDairy Loyalty Zalo Mini App (`vtd-fe-zma-loyalty`)
**Nền tảng:** Zalo Mini App (ZMA)
**Mô tả:** Đây là ứng dụng Mini App trên nền tảng Zalo dành cho chương trình khách hàng thân thiết (Loyalty) của VitaDairy. Ứng dụng cung cấp các tính năng tiện ích như quét mã QR, quét hóa đơn (nhận diện ký tự OCR), tích điểm, đổi quà và tương tác trực tiếp với hệ sinh thái của VitaDairy ngay trên Zalo mà không cần tải thêm ứng dụng ngoài.

## 🛠 Công nghệ sử dụng (Tech Stack)
Dự án được xây dựng dựa trên các công nghệ và thư viện hiện đại nhất để đảm bảo hiệu năng, trải nghiệm người dùng và khả năng mở rộng:

- **Core & Framework:**
  - **React 18:** Thư viện UI cốt lõi.
  - **TypeScript:** Đảm bảo type-safety và giảm thiểu lỗi trong quá trình phát triển.
  - **Zalo Mini App SDK (`zmp-sdk`, `zmp-ui`):** Giao tiếp với các API native của Zalo.
  - **Vite:** Build tool siêu tốc độ.

- **Quản lý State & Routing (State Management & Routing):**
  - **TanStack Router:** Quản lý routing an toàn (type-safe routing).
  - **TanStack Query (React Query):** Quản lý server state, caching, và fetching dữ liệu hiệu quả.
  - **Zustand:** Quản lý client state gọn nhẹ.

- **Giao diện & Trải nghiệm (UI/UX):**
  - **Tailwind CSS v4:** Utility-first CSS framework cho việc styling linh hoạt và tối ưu hóa.
  - **Shadcn UI & Radix UI:** Hệ thống UI component không có style cứng, mang tính tái sử dụng cao và hỗ trợ Accessibility tốt.
  - **Embla Carousel:** Hỗ trợ tạo các slider/carousel mượt mà.
  - **React Lottie & tw-animate-css:** Tích hợp các animation sinh động, nâng cao trải nghiệm người dùng.
  - **Lucide React:** Bộ icon mã nguồn mở hiện đại.
  - **Font chữ:** Sử dụng Be Vietnam Pro và Montserrat.

- **Tính năng nâng cao (Advanced Features):**
  - **Quét mã QR (QR Scanning):** Tích hợp qua `@yudiel/react-qr-scanner`.
  - **Nhận diện hình ảnh (OCR):** Tích hợp `tesseract.js` để đọc văn bản từ hình ảnh (có thể ứng dụng để quét hóa đơn, mã dự thưởng).
  - **Firebase:** Dịch vụ Backend-as-a-Service cho xác thực hoặc real-time database.

- **Form & Validation:**
  - **TanStack React Form** kết hợp với **Zod** để xử lý form và xác thực dữ liệu chặt chẽ.

## 📂 Cấu trúc thư mục (Project Structure)
Dự án được tổ chức rõ ràng theo hướng Feature-Based / Modular để dễ dàng maintain và scale:

```text
src/
├── components/   # Các UI components dùng chung (Shared UI)
├── config/       # Các file cấu hình hệ thống
├── constants/    # Chứa các biến hằng số, định nghĩa biến dùng nhiều lần
├── css/          # Cấu hình styles toàn cục
├── features/     # Logic và giao diện theo từng tính năng cụ thể của app
├── hooks/        # Các custom hooks tái sử dụng
├── lib/          # Các utils library hoặc config thư viện bên thứ 3 (axios, firebase...)
├── public/       # Các file assets tĩnh không qua build
├── routes/       # Định nghĩa các trang dựa trên file-system routing (TanStack Router)
├── static/       # Hình ảnh, icons, assets dùng trong app
├── store/        # Quản lý Global State với Zustand
├── types/        # Định nghĩa các interface/type của TypeScript
├── utils/        # Các hàm tiện ích (helper functions)
├── app.ts        # Entry point cấu hình app
└── router.ts     # Khởi tạo và cấu hình TanStack Router
```

## 💡 Điểm nổi bật (Highlights)
- **Tích hợp Zalo Mini App nguyên bản:** Tối ưu hóa phễu khách hàng từ Zalo, tăng độ phủ và giảm ma sát cho người dùng khi tham gia Loyalty Program.
- **Tích hợp OCR & QR Code trực tiếp ở Frontend:** Ứng dụng những công nghệ hình ảnh tiên tiến để cải thiện trải nghiệm tích điểm của người dùng.
- **Kiến trúc hiện đại, Type-Safe:** Sử dụng hoàn toàn hệ sinh thái của TanStack (Query, Router, Form) kết hợp với TypeScript mang lại một codebase vững chắc, dễ bảo trì và hạn chế tối đa bug runtime.
- **Tối ưu UI/UX:** Giao diện được trau chuốt với Tailwind CSS và Shadcn, kèm theo các hiệu ứng mượt mà từ Lottie.
