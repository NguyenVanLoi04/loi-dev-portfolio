# 🚀 Cẩm nang Toàn tập về Framer Motion

Framer Motion là một thư viện animation mạnh mẽ và phổ biến nhất dành cho React, giúp tạo ra các hiệu ứng chuyển động mượt mà, phức tạp nhưng với cú pháp vô cùng đơn giản.

---

## 1. Cài đặt và Import Cơ bản

**Cài đặt:**
```bash
npm install framer-motion
```

**Import:**
Thành phần quan trọng nhất của thư viện là component `motion`. Thay vì dùng thẻ `div`, `span`, `p` bình thường, bạn thêm tiền tố `motion.` vào trước.
```tsx
import { motion } from "framer-motion";

export default function MyComponent() {
  return <motion.div>Nội dung</motion.div>;
}
```
*(Lưu ý: Nếu dùng Next.js App Router, file nào dùng Framer Motion bắt buộc phải có `"use client";` ở trên cùng).*

---

## 2. Animation Cơ bản (`initial`, `animate`, `transition`)

Đây là 3 thuộc tính cốt lõi để tạo ra một chuyển động:
- `initial`: Trạng thái ban đầu (ví dụ: vô hình, nằm ở dưới).
- `animate`: Trạng thái lúc sau (ví dụ: hiện lên, trượt lên đúng vị trí).
- `transition`: Thời gian và cách thức chuyển động (nhanh chậm, hiệu ứng lò xo, v.v).

**Ví dụ: Trượt lên và hiện ra dần dần (Fade In Up)**
```tsx
<motion.div
  initial={{ opacity: 0, y: 50 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.8, type: "spring", bounce: 0.4 }}
>
  Xin chào!
</motion.div>
```

---

## 3. Hoạt ảnh Tương tác (Gestures: Hover, Tap, Drag)

Thay vì dùng CSS `:hover`, Framer Motion cung cấp sẵn các thuộc tính để tương tác cực kỳ dễ dàng.

**Ví dụ: Phóng to khi hover và thu nhỏ khi nhấn click (tap)**
```tsx
<motion.button
  whileHover={{ scale: 1.1, backgroundColor: "#a855f7" }}
  whileTap={{ scale: 0.95 }}
>
  Click Me
</motion.button>
```

---

## 4. Scroll Animations (Hiệu ứng khi cuộn chuột tới)

Đây là tính năng cực hữu ích để làm Landing Page hoặc Portfolio (như các project của bạn). Khi cuộn chuột tới phần tử nào thì phần tử đó mới bay ra.

- `whileInView`: Kích hoạt khi phần tử lọt vào màn hình.
- `viewport={{ once: true }}`: Chỉ chạy 1 lần duy nhất, cuộn lên xuống không bị chạy lại.

**Ví dụ:**
```tsx
<motion.div
  initial={{ opacity: 0, x: -50 }}
  whileInView={{ opacity: 1, x: 0 }}
  viewport={{ once: true, margin: "-100px" }} // margin: cách mép màn hình 100px mới chạy
  transition={{ duration: 0.5 }}
>
  Tôi sẽ trượt từ trái sang khi bạn cuộn tới!
</motion.div>
```

---

## 5. Variants (Quản lý Animation phức tạp)

Khi bạn có 1 danh sách (ví dụ danh sách thẻ kỹ năng) và muốn chúng hiện ra lần lượt từng cái một (Stagger effect), Variants là sự lựa chọn hoàn hảo. Nó giúp thẻ cha điều khiển các thẻ con.

**Ví dụ:**
```tsx
const container = {
  hidden: { opacity: 0 },
  show: {
    opacity: 1,
    transition: { staggerChildren: 0.2 } // Mỗi thẻ con hiện ra cách nhau 0.2s
  }
};

const item = {
  hidden: { opacity: 0, y: 20 },
  show: { opacity: 1, y: 0 }
};

return (
  <motion.ul variants={container} initial="hidden" animate="show">
    {['A', 'B', 'C'].map(text => (
      <motion.li key={text} variants={item}>
        {text}
      </motion.li>
    ))}
  </motion.ul>
);
```

---

## 6. AnimatePresence (Hiệu ứng khi xóa phần tử)

Trong React bình thường, khi một phần tử bị xóa (ví dụ ẩn modal), nó biến mất ngay lập tức. Cần bọc `AnimatePresence` bên ngoài để React chờ Framer Motion chạy xong hiệu ứng `exit` rồi mới xóa.

**Ví dụ: Ẩn hiện một cái Modal**
```tsx
import { motion, AnimatePresence } from "framer-motion";

{/* ... */}
<AnimatePresence>
  {isOpen && (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }} // Sẽ mờ dần trước khi biến mất hoàn toàn
    >
      Đây là Modal
    </motion.div>
  )}
</AnimatePresence>
```

---

## 7. Layout Animations (`layout` và `layoutId`)

Đây là tính năng "ma thuật" làm nên tên tuổi của Framer Motion. Nó tự động tính toán và tạo hiệu ứng khi phần tử thay đổi kích thước (ví dụ đóng/mở nội dung accordion) hoặc dịch chuyển từ chỗ này sang chỗ khác.

**Ví dụ: Shared Layout Animation (Như cái menu hover lúc nãy)**
Nếu bạn có 2 thẻ div ở 2 nơi khác nhau nhưng cùng dùng chung một `layoutId`, Framer Motion sẽ tự tạo hiệu ứng bay chuyển tiếp từ nơi này sang nơi kia.

```tsx
<motion.div layoutId="underline" className="bg-white w-full h-1" />
```

---
## 💡 Các Loại Transition Thường Dùng:
- `type: "tween"`: Chuyển động mượt bình thường (dùng kèm `ease: "easeInOut"`, `ease: "linear"`...).
- `type: "spring"`: Hiệu ứng lò xo, nảy lên nảy xuống cực kỳ tự nhiên. Rất hợp cho các UI hiện đại. Các thông số hay dùng: `stiffness` (độ cứng), `damping` (độ hãm), `bounce` (độ nảy).

**Chúc bạn áp dụng Framer Motion để làm website thật "ảo diệu" nhé! 🎨**
