# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `9beddd0` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` ở `src/filters.js`, không sửa hàm cũ hay test; 3/3 test phần A và 4/4 test cũ qua; thử `node -e` với `done: 'false'`, `done: 1`, thiếu `done`, `' Done '`, `null`, số `123` đều trả mảng mới đúng quy tắc. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa đúng hàm `filterByStatus(tasks, status)` trong tệp `src/filters.js`, không sửa các hàm có sẵn và không sửa tệp khác. Yêu cầu: việc đã xong khi và chỉ khi `done === true` (mọi giá trị khác như `false`, `'false'`, `1`, thiếu `done` đều là chưa xong); chuẩn hóa `status` bằng bỏ khoảng trắng hai đầu và không phân biệt hoa thường (`'all'`, `'active'`, `'done'`), giá trị khác (kể cả `undefined`, `null`, số) thì lấy mọi việc và không báo lỗi; luôn trả mảng mới, giữ nguyên thứ tự và không làm thay đổi danh sách gốc.
