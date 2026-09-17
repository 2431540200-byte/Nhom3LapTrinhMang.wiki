mô hình:
┌──────────────────────┐
│   PHÒNG MÁY          │
│                      │
│  PC 1  🌡️ CPU/RAM    │
│  PC 2  🌡️ CPU/RAM    │
│  PC 3  🌡️ CPU/RAM    │
│  ...                 │
└──────────┬───────────┘
           │ LAN / Wi-Fi
           ▼
┌──────────────────────┐
│      SERVER          │
│                      │
│  TCP/Socket Server   │
│  Nhận dữ liệu        │
│  Quản lý máy         │
│  Cảnh báo             │
└──────────┬───────────┘
           │
           │ TCP/HTTP/WebSocket
           ▼
┌──────────────────────┐
│ CLIENT / DASHBOARD   │
│                      │
│ 🟢 PC01  Online      │
│ 🟢 PC02  Online      │
│ 🔴 PC03  Offline     │
│                      │
│ CPU: 65%             │
│ RAM: 72%             │
└──────────────────────┘


Chức năng 
🖥️ Quản lý máy | Mã máy, IP, tên máy, trạng thái
🟢/🔴 Online | Server biết máy nào đang kết nối
📊 Giám sát CPU | Phần trăm sử dụng CPU
💾 Giám sát RAM | Phần trăm RAM đang sử dụng
💽 Ổ đĩa | Dung lượng đã sử dụng
🌡️ Nhiệt độ | Nếu máy hỗ trợ đọc được cảm biến
⚠️ Cảnh báo | CPU/RAM vượt ngưỡng
🔄 Real-time | Dashboard tự cập nhật dữ liệu
🕐 Lịch sử | Lưu lại thông tin giám sát
🔐 Đăng nhập | Admin đăng nhập hệ thống

