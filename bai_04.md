**Phần A. Phân tích hai phương án**

**A.1. Bản phác Bố cục 1: bảng đầy đủ lên trước, tóm tắt ở cuối**

| Vùng | Cột lưới | Nội dung |
|---|---|---|
| Hàng 1 | Cột 1-8 | Tiêu đề "Tồn kho" |
| Hàng 1 | Cột 9-12 | Bộ lọc ngày |
| Hàng 2 | Cột 1-12 | **Bảng đầy đủ**, xếp A-Z: 1. Bắp rang, 2. Nước ngọt, 3. Phôi vé in nhiệt, 4. Postcard T18, 5. Sốt phô mai |
| Hàng 3 | Cột 1-4 | Tóm tắt nhỏ: Chạm ngưỡng 2, Cận date 1 |

**A.2. Bản phác Bố cục 2: việc cần xử lý lên trước, bảng ở dưới**

| Vùng | Cột lưới | Nội dung |
|---|---|---|
| Hàng 1 | Cột 1-8 | Tiêu đề "Tồn kho" |
| Hàng 1 | Cột 9-12 | Bộ lọc ngày |
| Hàng 2 | Cột 1-8 | **Khối "Cần xử lý (2)"**: ▲ Phôi vé in nhiệt [Lập phiếu]; ▲ ◷ Sốt phô mai [Lập phiếu] |
| Hàng 2 | Cột 9-12 | Khối tóm tắt: Chạm ngưỡng 2, Cận date 1 |
| Hàng 3 | Cột 1-12 | **Bảng đầy đủ**, xếp theo mức ưu tiên, 5 dòng |

Hai bố cục khác nhau ở thứ tự khối (bảng đứng đầu hay khối "Cần xử lý" đứng đầu), kích thước khối tóm tắt (nhỏ ở cuối so với ngang hàng ở trên) và cách sắp dòng (A-Z so với theo ưu tiên).

**A.3. Bảng so sánh theo ba tiêu chí**

| Tiêu chí | Câu hỏi | Bố cục 1 | Bố cục 2 |
|---|---|---|---|
| Quét mắt (F-Pattern) | Mặt hàng cần xử lý nằm trên đường quét F-Pattern chưa? | **Chưa.** Phôi vé ở dòng 3, Sốt phô mai ở dòng 5, phải đọc từng dòng mới biết dòng nào cần xử lý. | **Rồi.** Khối "Cần xử lý" ở thanh ngang đầu tiên, mắt trượt xuống mép trái là gặp ngay hai mặt hàng cần xử lý. |
| Số bước xử lý | Từ mở màn hình đến lập phiếu cần mấy bước? | **4 bước:** mở màn hình, tìm dòng chạm ngưỡng, mở chi tiết, bấm Lập phiếu. | **2 bước:** mở màn hình, bấm "Lập phiếu" ngay trên dòng. |
| Heuristic #1 | Hiển thị trạng thái hệ thống | Kém: trạng thái lẫn trong bảng, tóm tắt nằm tận cuối trang. | Tốt: số lượng và nhãn chữ kèm ký hiệu thấy ngay khi mở. |
| Heuristic #5 | Ngăn ngừa lỗi | Yếu: không có chốt chặn, lỗi thiếu hàng chỉ lộ ở bước cuối. | Tốt: phiếu thiếu hàng khóa nút Xác nhận, hộp kiểm T18 chặn xuất quà sai đối tượng. |
| Heuristic #9 | Nhận biết, chẩn đoán, khắc phục lỗi | Yếu: báo lỗi muộn, chưa chắc nêu số lượng và lối ra. | Tốt: báo tồn 42, cần 120, thiếu 78 kèm gợi ý điều chuyển từ kho phụ. |

**A.4. Kết luận**

**Chọn Bố cục 2**, với hai lý do:

1. Mặt hàng cần xử lý (Phôi vé in nhiệt, Sốt phô mai) nằm ngay đầu đường quét F-Pattern, thủ kho thấy việc gấp ngay khi mở màn hình mà không phải tìm trong bảng.
2. Số bước lập phiếu giảm từ 4 xuống 2, và Bố cục 2 đáp ứng tốt cả Heuristic #1, #5, #9, trong khi Bố cục 1 chỉ lộ vấn đề ở bước cuối.

Phần B + Phần C: 

**Link Figma:** https://www.figma.com/design/QypRHeZn5NIGRIMw2nBjYm/Untitled?node-id=0-1&t=w7FCcHtbxLdyoB2y-1 

**Phần D. Microcopy bằng AI.**
```
# Context: 
- Cụm rạp chiếu phim, màn quản lý kho. Suất 19:30 phòng 05 phim T18 cần 120 phôi vé in nhiệt, kho chính còn 42, tồn an toàn là 50.

# Role: 
- Bạn là chuyên gia UX writing tiếng Việt cho phần mềm quản lý kho.

# Action: 
- Viết 3 phương án cho mỗi nội dung: (1) cảnh báo tồn thấp, (2) cảnh báo quà tặng T18, (3) thông báo thiếu 78 phôi có gợi ý điều chuyển từ kho phụ.

# Format: 
-  Liệt kê theo mục và ghi số ký tự. Giới hạn: (1) tối đa 80, (2) tối đa 100, (3) tối đa 120 ký tự. Không dùng mã lỗi.

# Tone: 
- Dành cho nhân viên kho và quản lý rạp. Giọng rõ ràng, bình tĩnh, không đổ lỗi.
```