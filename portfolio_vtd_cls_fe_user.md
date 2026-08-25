# VitaDairy Customer Loyalty System (CLS) - User Web App

**Role:** Front-end Developer *(Bạn có thể điền vai trò cụ thể của mình vào đây)*  
**Timeline:** *(Thêm thời gian làm dự án)*  
**Project Type:** Web Application (Mobile-first)

---

## 📖 Overview
The **VitaDairy Customer Loyalty System** is a modern, mobile-first web application designed to boost customer engagement and retention. The platform provides an intuitive interface for users to browse VitaDairy products, scan product QR codes to earn loyalty coins, track their coin history, and seamlessly redeem accumulated coins for gifts.

---

## 🚀 Key Features & Responsibilities

- **Authentication & User Onboarding**: 
  - Implemented secure login, registration, and password recovery flows.
  - Developed a dynamic user profile dashboard to manage account information and display current loyalty tiers.

- **Real-time QR Code Scanning**: 
  - Integrated device cameras directly into the browser using `@zxing/library` and `react-webcam`.
  - Handled cross-browser and cross-device compatibility (iOS Safari, Android Chrome) for smooth barcode and QR code scanning.
  - Implemented error handling for camera permissions and low-light environments.

- **Loyalty & Rewards Program System**: 
  - **Coin Collection**: Real-time coin updates post-scan, leveraging optimistic UI updates.
  - **History Tracking**: Developed a detailed transaction history view (`history-collect`) with filtering and pagination.
  - **Gift Redemption**: Built the gift exchange flow (`my-gift-changed`) and order tracking dashboard (`order-detail`).

- **Product Catalog & Promotions**: 
  - Created a highly responsive product catalog with detailed product views.
  - Integrated `Swiper` to build touch-friendly carousels for promotional banners and featured products.

---

## 💻 Technical Stack & Architecture

### **Core Technologies**
- **Framework**: Next.js 14 (App Router) – utilized for efficient file-based routing, nested layouts (`layout.tsx`), and automatic code splitting.
- **Library**: React 18
- **Language**: TypeScript (Strict mode enabled for robust type safety)

### **State Management & Data Fetching**
- **Server State (API & Caching)**: **TanStack React Query**. Used for fetching, caching, synchronizing, and updating server state. Significantly reduced redundant API calls and improved loading speeds.
- **Client State (UI)**: **Redux Toolkit** and **Zustand**. Used interchangeably based on complexity (Zustand for lightweight UI toggles like modals/sidebars, Redux for complex global data).

### **UI & Styling**
- **Tailwind CSS**: Utility-first CSS framework for rapid, responsive UI development.
- **clsx & tailwind-merge**: Used for dynamic class name construction and resolving Tailwind class conflicts efficiently.

### **Form Handling**
- **React Hook Form**: Managed complex form states (login, register, profile update) with minimal re-renders.
- **Zod**: Integrated via `@hookform/resolvers` for strict schema-based form validation, ensuring data integrity before hitting the API.

---

## 🛠 Project Structure & Best Practices

- **Scalable Architecture**: The codebase is structured for scalability with clear separation of concerns:
  - `src/app`: Contains Next.js App Router pages and layouts (e.g., `(cls)`, `(logged-in)`).
  - `src/components`: Reusable UI components.
  - `src/service`: API handlers and Axios configurations.
  - `src/interface`: TypeScript interfaces and types.
- **Code Quality**: Enforced strict coding standards using **ESLint** and **Prettier** to maintain a clean and consistent codebase.

---

## 💡 Key Challenges Overcome *(Gợi ý để bạn điền thêm nếu phỏng vấn)*
1. **Camera Integration on Mobile Web**: Overcame challenges with iOS Safari camera permissions and focus issues by tweaking `react-webcam` and `zxing` configurations.
2. **Performance Optimization**: Minimized layout shifts (CLS) and improved First Contentful Paint (FCP) by leveraging Next.js caching and React Query's background fetching.
