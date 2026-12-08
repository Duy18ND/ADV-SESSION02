# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `9beddd0` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` ở `src/filters.js`, không sửa hàm cũ hay test; 3/3 test phần A và 4/4 test cũ qua; thử `node -e` với `done: 'false'`, `done: 1`, thiếu `done`, `' Done '`, `null`, số `123` đều trả mảng mới đúng quy tắc. |
| 2 | B | `cd89378` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ triển khai `countOverdueByAssignee` trong `src/report.js`, lấy ngày theo giờ máy (`getFullYear`/`getMonth`/`getDate`), kiểm tra `now` hợp lệ, lọc `done !== true` và `due` khác rỗng; 2/2 test phần B qua; thử `node -e` lúc 00:30 ngày 08/12, dữ liệu xấu (`done: 'false'`, `due: ''`, `assignee: '  Nam  '`, `assignee: '   '`), và `now` sai định dạng đều đạt. |
| 3 | C | `3652277` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thêm thân hàm `renameTask` ở `src/tasks.js`, không đụng `tasks` mẫu hay `markDone`; 3/3 test phần C qua; thử `node -e` với chuỗi 60 ký tự có khoảng trắng hai đầu (đạt), 61 ký tự, `null`, số, toàn khoảng trắng, và mã không tồn tại đều ném đúng thông báo và không sửa danh sách gốc. |
| - | D | `81fc657` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết `renderTabs` trong `src/tabs.js`; 14/14 test qua; thử `node -e` với `'ACTIVE'`, `'  Done  '`, `null`, số `42`, danh sách rỗng và dữ liệu bẩn (`done: 'false'`, `done: 1`, thiếu `done`) đều ra đúng chuỗi định dạng. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa đúng hàm `filterByStatus(tasks, status)` trong tệp `src/filters.js`, không sửa các hàm có sẵn và không sửa tệp khác. Yêu cầu: việc đã xong khi và chỉ khi `done === true` (mọi giá trị khác như `false`, `'false'`, `1`, thiếu `done` đều là chưa xong); chuẩn hóa `status` bằng bỏ khoảng trắng hai đầu và không phân biệt hoa thường (`'all'`, `'active'`, `'done'`), giá trị khác (kể cả `undefined`, `null`, số) thì lấy mọi việc và không báo lỗi; luôn trả mảng mới, giữ nguyên thứ tự và không làm thay đổi danh sách gốc.

### Lượt 2
Chỉ sửa đúng hàm `countOverdueByAssignee(tasks, now)` trong tệp `src/report.js`, không sửa tệp khác và không cài thư viện ngoài. Yêu cầu: kiểm tra `now` phải là đối tượng `Date` hợp lệ, nếu không thì ném `Error('Thời điểm không hợp lệ')`; lấy ngày hôm nay `YYYY-MM-DD` theo giờ máy để đúng ở mọi múi giờ; việc quá hạn là việc có `done !== true`, có `due` là chuỗi không rỗng và `due < today` (đúng ngày hôm nay chưa quá hạn, bỏ qua hạn `null`/rỗng/thiếu); tên người bỏ khoảng trắng hai đầu, nếu trống/thiếu/`null` thì gom vào `'Chưa giao'`; chỉ trả về người có ít nhất 1 việc quá hạn hoặc `{}` nếu không có ai; không sửa dữ liệu gốc.

### Lượt 3
Chỉ sửa đúng hàm `renameTask(list, id, newTitle)` trong tệp `src/tasks.js`, không sửa danh sách `tasks` có sẵn, không sửa `markDone` và không sửa tệp khác. Yêu cầu: kiểm tra `newTitle` phải là chuỗi và sau khi bỏ khoảng trắng hai đầu không rỗng (nếu sai ném `Error('Tiêu đề phải là chuỗi khác rỗng')`), sau khi trim không dài quá 60 ký tự (nếu sai ném `Error('Tiêu đề tối đa 60 ký tự')`), kiểm tra có việc mã `id` trong `list` (nếu không có ném `Error('Không có việc ' + id)`); khi hợp lệ trả danh sách mới với việc có mã `id` mang tiêu đề đã trim, giữ nguyên mọi trường khác và không làm thay đổi danh sách gốc.
