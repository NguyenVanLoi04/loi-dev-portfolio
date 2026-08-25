# 📱 DeviceCanvas — Responsive & Cross-Device Canvas Sandbox (Implementation Plan)

> **Tóm tắt sản phẩm**: Một ứng dụng Developer Tooling (FE-Only) giúp nhà phát triển và thiết kế web xem trước (preview) trang web của mình trên nhiều màn hình thiết bị cùng lúc (iPhone, iPad, Macbook) trên một mặt phẳng vô tận (Figma-style Canvas), tích hợp tính năng **Đồng bộ cuộn trang (Sync Scroll)** và xuất ảnh Mockup.

---

## 🧐 1. Giá Trị Thực Tế Mang Lại Cho Người Dùng (User Value)

### 👤 Đối tượng người dùng chính:
- **Frontend Developer**: Cần kiểm tra giao diện responsive nhanh chóng.
- **UI/UX Designer**: Muốn xem bản thiết kế khi lên trình duyệt thật sẽ hiển thị như thế nào trên nhiều màn hình.
- **Tester / QA / PM**: Cần kiểm tra lỗi vỡ khung hình và chụp ảnh báo cáo nghiệm thu.

### 💡 Lợi ích vượt trội:
1. **Tiết kiệm 80% thời gian Test Responsive**: Nhìn thấy tất cả các màn hình (Mobile, Tablet, Desktop) cùng một lúc thay vì phải bấm chọn chuyển từng thiết bị trong F12 DevTools.
2. **Thao tác 1 lần — Áp dụng cho tất cả (Sync Scroll)**: Chỉ cần cuộn trang ở màn hình iPhone, tất cả các màn hình iPad và Macbook bên cạnh tự động cuộn xuống đúng tỷ lệ % tương ứng.
3. **Tương tác vô tận (Figma-like Workspace)**: Phóng to/thu nhỏ (Zoom in/out) từ 20% đến 200%, kéo thả không gian làm việc (Pan) mượt mà.
4. **Xuất ảnh Mockup báo cáo 1-Click**: Tự động tạo ảnh chụp màn hình kèm khung vỏ viền thiết bị bo góc sang trọng để chèn vào slide thuyết trình.

---

## 💡 2. Cấu Trúc Tính Năng Chi Tiết (Feature Specs)

### 🟢 Tính năng 1: Infinite Canvas Environment (Figma-style)
- **Zoom In / Zoom Out**: Giữ `Ctrl` + Lăn chuột để phóng to/thu nhỏ không gian làm việc.
- **Pan Workspace**: Giữ phím `Space` hoặc cuộn chuột giữa để kéo di chuyển mặt phẳng Canvas.

### 🟢 Tính năng 2: Device Preset Manager
- **Điện thoại**: iPhone 16 Pro (393 x 852px), Galaxy S24 (412 x 915px).
- **Máy tính bảng**: iPad Pro 11" (834 x 1194px).
- **Laptop / Desktop**: Macbook Air 13" (1280 x 832px), Full HD (1920 x 1080px).
- **Nút xoay màn hình (Rotate)**: Đổi nhanh giữa Landscape (Xoay ngang) và Portrait (Xoay dọc).
- **Khung vỏ thiết bị (Device Mockup Bezel)**: Render viền bo góc chuẩn dáng điện thoại/máy tính.

### 🟢 Tính năng 3: Synchronized Interaction Engine (Sync Scroll)
- Lắng nghe vị trí cuộn ở thiết bị nguồn $\rightarrow$ Tính tỷ lệ $\% = \frac{\text{scrollTop}}{\text{scrollHeight} - \text{clientHeight}}$.
- Phát tín hiệu đồng bộ vị trí cuộn sang các khung iFrame còn lại.

### 🟢 Tính năng 4: Custom URL Control & Quick Actions
- Ô nhập URL linh hoạt (Hỗ trợ nhúng bất kỳ trang web công khai hoặc `localhost`).
- Nút Tải lại tất cả iFrames, Nút Reset góc nhìn về 100%.

---

## 🛠️ 3. Giải Pháp Kỹ Thuật (Frontend Architecture)

| Bộ phận | Cách hoạt động đằng sau | Kỹ thuật sử dụng |
|---|---|---|
| **Canvas Matrix** | Điều khiển vị trí X, Y và tỷ lệ Zoom Scale qua CSS Transform | React State (`x`, `y`, `zoom`) + Mouse Events (`wheel`, `mousemove`) |
| **iFrame Sandbox** | Nhúng trang web an toàn vào khung thiết bị | HTML5 `<iframe>` với thuộc tính `sandbox` |
| **Sync Scroll** | Tính % cuộn và truyền dữ liệu đồng bộ | Math Percentage Engine + PostMessage / DOM Scroll Event |
| **Responsive Presets** | Định nghĩa kích thước viewport chuẩn của thiết bị | TypeScript Type Interfaces & Constants |

---

## 📂 4. Cấu Trúc File Code Trong Thư Mục `app/device-canvas/`

```text
app/
└── device-canvas/
    ├── page.tsx                      # Trang giao diện chính của DeviceCanvas
    ├── components/
    │   ├── TopControlBar.tsx         # Thanh nhập URL, Zoom, Sync Scroll, Add Device
    │   ├── DeviceAddMenu.tsx         # Menu popup chọn thêm thiết bị
    │   ├── CanvasWorkspace.tsx       # Không gian Canvas 2D kéo thả & zoom
    │   └── DeviceCard.tsx            # Khung bọc từng thiết bị (iFrame + Mockup header)
    └── lib/
        ├── device-data.ts            # Dữ liệu Presets các loại màn hình thiết bị
        └── sync-scroll.ts            # Utility toán học tính % cuộn đồng bộ
```

---

## 📋 5. Kế Hoạch Kiểm Thử (Verification Plan)

1. **Canvas Zoom & Pan**: Thử nghiệm cuộn Ctrl + Wheel xem Zoom có mượt mà 60fps không.
2. **Device Presets**: Thêm/Bớt các thiết bị iPhone, iPad, Macbook và xoay ngang/dọc xem khung viền có thay đổi chuẩn không.
3. **URL Loader**: Thử nghiệm dán các liên kết khác nhau (ví dụ: `https://news.ycombinator.com`) xem iFrame có tải đúng nội dung không.
