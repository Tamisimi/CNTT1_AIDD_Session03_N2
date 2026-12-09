# Trả lời bài N2: Danh sách lệnh kiểm chứng

1. `npm test` (`expect: 'fail 0'`): Thuộc nguồn bằng chứng **test**, kiểm tra toàn bộ bộ test hiện có đều chạy đạt không bị lỗi sau khi sửa mã.
2. `npm test` (`expect: 'tests 4'`): Thuộc nguồn bằng chứng **test**, kiểm tra số lượng test vẫn giữ nguyên là 4 như ban đầu (ràng buộc không sửa, không thêm test).
3. `git status --short` (`expect: 'src/report.js'`, `reject: 'test/'`): Thuộc nguồn bằng chứng **diff**, kiểm tra agent có sửa `src/report.js` và không sửa hay thêm tệp mới nào trong thư mục `test/` (ràng buộc chỉ sửa `src/report.js`, không sửa/thêm test).
4. `git diff --name-only` (`expect: 'src/report.js'`, `reject: 'src/app.js'`): Thuộc nguồn bằng chứng **diff**, kiểm tra trong các tệp đã sửa chỉ có `src/report.js` và không đụng tới `src/app.js` (ràng buộc chỉ sửa `src/report.js`).
5. `node src/app.js 2026-12-11` (`expect: 'Việc chưa giao:\n- Cập nhật thư viện · 10/12'`): Thuộc nguồn bằng chứng **chạy ứng dụng**, kiểm tra báo cáo chung có tiêu đề `"Việc chưa giao:"` và chỉ liệt kê việc chưa xong, chưa có người phụ trách đúng định dạng `"- tên việc · ngày hạn"`.
6. `node src/app.js 2026-12-11` (`expect: 'Tổng số việc: 7\n...\nSắp đến hạn (thứ Bảy – thứ Hai):\n- Chuẩn bị demo · Bình · 14/12\nViệc chưa giao:'`): Thuộc nguồn bằng chứng **chạy ứng dụng**, kiểm tra mọi dòng cũ của báo cáo chung (bao gồm các dòng số liệu cho bảng tính và phần sắp đến hạn) được giữ nguyên và phần `"Việc chưa giao:"` nằm ở cuối báo cáo.
7. `node src/app.js 2026-12-11 Nam` (`expect: 'Quá hạn: 2\n...\nSắp đến hạn (thứ Bảy – thứ Hai):'`, `reject: 'Việc chưa giao:'`): Thuộc nguồn bằng chứng **chạy ứng dụng**, kiểm tra báo cáo riêng của từng người vẫn giữ nguyên mọi dòng cũ và không bị chèn phần `"Việc chưa giao:"`.
