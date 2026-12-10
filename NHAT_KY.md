# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Nguyễn Công Gia Huy
- Lớp: CNTT2
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (hỏi trước khi chạy lệnh terminal và sửa tệp)
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: bản sau | `node todo.js list > ../ban_sau.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát 0, hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js | 17 +++++++++++++++--` (chỉ sửa 1 tệp `todo.js`) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay khi agent hoàn thành | `8/8 tình huống đạt.` (đạt cả lệnh cũ, mở lại việc, giữ nguyên việc khác và 4 trường hợp lỗi) |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có `todo.js` bị sửa (` M todo.js`, +15/-2 dòng), không có tệp lạ hay tệp ngoài phạm vi |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone abc`, rồi `node todo.js done 1` | `undone 1` in `Đã mở lại #1: Đặt phòng họp`; `list` hiện `#1 [ ] Đặt phòng họp`; `undone abc` in `Số việc không hợp lệ: "abc".` và thoát mã 1 |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone` trong `todo.js` xử lý đủ trường hợp đúng và 4 trường hợp lỗi | Giữ | Đạt 8/8 tình huống ở `kiem_tra.js` và đúng hợp đồng khi chạy thực tế |
| Không có tệp nào ngoài `todo.js` bị sửa hay thêm mới | Giữ | `git status --short` chỉ báo `M todo.js`, tuân thủ đúng ràng buộc chỉ sửa `todo.js` |
| Không thấy chỗ hỏng nào ở lệnh cũ (`add`, `list`, `done`) | Giữ | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` không có khác biệt và tình huống 1 của `kiem_tra.js` đạt |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không (chỉ sửa `todo.js`)

Kết quả git log --oneline:
text
34861f7 Thêm lệnh undone
34a6054 Yêu cầu: lệnh undone
22bf602 Điểm xuất phát