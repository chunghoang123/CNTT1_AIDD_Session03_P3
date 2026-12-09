# Nhật ký kiểm chứng và sửa bài P3

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `package.json` dòng 3 | Loại bỏ | Agent tự ý sửa `"node --test"` thành `"node --test test/report.test.js"`, vi phạm ràng buộc chỉ sửa `src/report.js` và che giấu các test còn lại. | `git diff HEAD~1` cho thấy `package.json` bị sửa; `npm test` ban đầu chỉ chạy 3/3 test trong `report.test.js`, trong khi `node --test` chạy 7 test và rớt 2 test ở `giang_vien.test.js`. |
| `src/report.js` dòng 21-22 | Loại bỏ | Agent thêm chú thích thừa và đổi hàm `dm` sang định dạng `dd/mm/yyyy`, làm sai các dòng cũ của báo cáo chung (vi phạm ràng buộc giữ mọi dòng cũ). | So sánh `node src/app.js 2026-12-11` với `ban_luu.txt` thấy dòng `- Chuẩn bị demo · Bình · 14/12` bị đổi thành `14/12/2026`; `node --test` rớt test `báo cáo tuần: phần Việc chưa giao ở cuối` (ra `10/12/2026` thay vì `10/12`). |
| `src/report.js` dòng 27 | Sửa | Agent lọc `tasks.filter(t => !t.owner)` bị thiếu điều kiện `!t.done`, khiến việc đã hoàn thành vẫn lọt vào mục `Việc chưa giao:`. | `node --test` rớt test `Việc chưa giao: không ghi việc đã xong` tại `test/giang_vien.test.js:14` (thực tế in cả `- Viết tài liệu · 12/12/2026` dù `done: true`). Sau khi sửa thành `!t.done && !t.owner`, `npm test` đạt 7/7. |
| `src/report.js` dòng 37-38 | Giữ | Thêm tiêu đề `'Việc chưa giao:'` và `...free` ở cuối `weeklyReport` đúng theo yêu cầu (a) của đề bài. | `node src/app.js 2026-12-11` in đúng phần cuối `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`; các dòng cũ khớp `ban_luu.txt`. |
| `src/report.js` dòng 46-47 | Giữ | Khai báo `soon` và `none = ['- Không có việc nào']` trong `personalReport` gọn, rõ, đúng quy ước `const` và thụt lề 2 khoảng trắng. | `node src/app.js 2026-12-11 Nam` chạy đúng không lỗi; `npm test` qua cả 7/7 test. |
| `src/report.js` dòng 51-53 | Giữ | Hiển thị `- Không có việc nào` khi danh sách `g.late` hoặc `soon` rỗng, đáp ứng đúng yêu cầu (b) cho báo cáo riêng. | `node src/app.js 2026-12-11 Nam` in `- Không có việc nào` dưới mục `Sắp đến hạn (thứ Bảy – thứ Hai):`; `npm test` qua test `báo cáo riêng của Nam: phần Sắp đến hạn trống ghi Không có việc nào`. |

Số lượt gửi cho agent: 1 lượt (yêu cầu sửa `package.json`, khôi phục hàm `dm` và bổ sung `!t.done` ở `src/report.js`).
