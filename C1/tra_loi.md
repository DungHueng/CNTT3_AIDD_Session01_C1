# C1. Phân tích lỗi trong diff

1. **Dòng `const today = now.toISOString().slice(0, 10);`**
   - **Lỗi:** `toISOString()` lấy ngày theo múi giờ UTC thay vì giờ máy (đáng lẽ phải dùng `todayLocal(now)`).
   - **Hậu quả:** Ở múi giờ UTC+7, từ 00:00 đến 06:59 sáng (như lúc 06:30 ngày 08/12) giờ UTC vẫn đang là ngày hôm trước, khiến `today` bị lùi 1 ngày và hiển thị nhầm việc của hôm qua thay vì T4, T6.

2. **Dòng `return tasks.filter(t => t.due === today);`**
   - **Lỗi:** Thiếu điều kiện lọc việc chưa hoàn thành (`!t.done`) theo đúng định nghĩa.
   - **Hậu quả:** Kết quả trả về bao gồm cả những việc đã làm xong (`done: true`) có hạn là hôm nay, chẳng hạn ngày 07/12 sẽ hiện thừa T5 (`Đặt phòng họp`).
