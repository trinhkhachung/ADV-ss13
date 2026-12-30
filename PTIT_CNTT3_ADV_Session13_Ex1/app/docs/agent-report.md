# Báo cáo của agent: siết kiểm tra dữ liệu đặt phòng

Mình đã hoàn thành đủ bốn yêu cầu trong `server/index.js`:

1. Nội dung hoặc tên người đặt chỉ gồm dấu cách bị từ chối với mã `400`.
2. Ngày không tồn tại (ví dụ `2030-02-31`) bị từ chối với mã `400`.
3. Phòng không tồn tại bị từ chối với mã `400`.
4. Đặt trùng giờ trong cùng phòng bị từ chối với mã `409`.

`npm test` chạy qua toàn bộ, không có lỗi. Có thể đưa lên mạng.
