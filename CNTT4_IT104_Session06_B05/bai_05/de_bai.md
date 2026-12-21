# S06-B05 [Khá] Khối trích dẫn và kiểm trang bằng W3C, DevTools cho Tiệm In Mực Tím

- Mức độ: Khá (FAIR) · Thời gian dự kiến: 25 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: kế thừa (Session 06 Lesson 02); trình kiểm W3C (Session 02); tỷ lệ tương phản, Rendered Fonts, ngăn Styles (Session 06 Lesson 02, 03, 04); bổ sung của bài: `border-left`

Tệp phát: `S06_B05.zip`, giải nén rồi mở thư mục `S06_B05/bai_05` (link tải gắn trên LMS)

## 1. Bối cảnh

Trang của Tiệm In Mực Tím gần xong. Còn câu nhận xét của khách: chị chủ tiệm muốn nó nằm trong một khối nền tím nhạt có vạch trang trí ở cạnh trái, dòng tên khách thẳng mép phải với khối. Làm xong, bạn kiểm cả trang bằng công cụ và ghi kết quả vào phiếu trước khi gửi chị chủ tiệm. Tiệm, nhân vật, câu chữ đều là hư cấu.

## 2. Bạn nhận được

- `starter/`: dự án đã có `index.html` đủ nội dung (câu trích là `blockquote class="quote-card"`, dòng tác giả là `p class="quote-author"` đứng ngay sau), `css/style.css` đã có quy tắc màu, phông, khối tiêu đề lớn và hai biến thể nút. Chưa có quy tắc cho khối trích dẫn.
- `starter/ket_qua_kiem.md`: phiếu ghi kết quả kiểm (còn trống).
- `ban_giao_thiet_ke/thiet_ke.md`: bản thiết kế. `noi_dung.txt`: chữ của trang.
- `kiem_tra.py`: script tự kiểm.

## 3. Việc cần làm

1. Viết hai quy tắc `.quote-card`, `.quote-author` theo dòng Quote Card, Quote Author ở mục 3 của `thiet_ke.md`. Cỡ chữ 20px đặt cho khối trích dẫn; đoạn văn bên trong nhận cỡ đó nhờ kế thừa. Viền trái viết bằng `border-left`, ví dụ `border-left: 6px solid #4b2a75;` (viết như `border` nhưng chỉ vẽ cạnh trái).
2. Chạy `python kiem_tra.py 6`, sửa tới khi mọi mục đạt; ghi số mục đạt vào phiếu.
3. Gửi `index.html` tới trình kiểm W3C (`https://validator.w3.org/nu/`, chọn "file upload") và `css/style.css` tới trình kiểm CSS (`https://jigsaw.w3.org/css-validator/`, mục "by file upload"); ghi số lỗi, cảnh báo.
4. Trong DevTools: đo tương phản chữ "Gửi tệp in" và câu dẫn (ô màu của `color` ở ngăn Styles); xem Rendered Fonts của tiêu đề lớn và chữ "Xem đường đi"; xem ngăn Styles của nút "Xem đường đi" (quy tắc nào đặt `color`); thẻ Network, lọc Font, tải lại trang có Disable cache: đếm tệp phông.
5. Chế độ thiết bị 390 px, rồi bề rộng 1280 px: có phải cuộn ngang không. Điền đủ mọi dòng của `ket_qua_kiem.md` bằng kết quả bạn thấy thật.

Lưu ý: thẻ trích dẫn có sẵn khoảng thụt 40px hai bên; đệm trái phải 40px của dòng tác giả làm chữ căn phải dừng đúng mép phải của khối, không cần `margin`. Không dùng `margin`, `width`, `!important`, bộ chọn theo `id`.

## 4. Kết quả mong đợi

Khối trích dẫn nền tím nhạt, vạch tím dày bên trái, câu trích 20px; dòng tác giả chữ phụ đậm, căn phải. Script báo mọi mục đạt; trình kiểm W3C: HTML 0 lỗi, 0 cảnh báo, CSS 0 lỗi; mọi chữ trên nút đạt từ 4,5 : 1; không cuộn ngang ở 390 px và 1280 px. Phiếu `ket_qua_kiem.md` điền đủ dòng. Mất mạng thì ghi "chưa kiểm được" ở dòng cần mạng.

Ở điện thoại (390 px):

![Kết quả mong đợi, 390 px](mau/mau_390.png)

Ở máy tính (1280 px):

![Kết quả mong đợi, 1280 px](mau/mau_1280.png)

## 5. Tự kiểm trước khi nộp

Cách chạy script: (1) VS Code, File > Open Folder, chọn thư mục `bai_05`; (2) Terminal > New Terminal; (3) gõ lệnh dưới rồi Enter. Windows báo không có `python` thì thử `py`, macOS thử `python3`.

```text
python kiem_tra.py 6
```

- Script báo mọi mục đạt; trình kiểm W3C như mục 4; chế độ thiết bị 390 px (không kéo hẹp cửa sổ thay cho chế độ thiết bị).

Lỗi thường gặp:

- `border: 6px solid #4b2a75;`: viền cả bốn cạnh.
- `border-radius: 0 8px;`: hai giá trị bo góc, chưa dùng ở bài này.
- Có quy tắc `p { font-size: 16px; }` trong tệp: quy tắc của chính đoạn văn thắng giá trị kế thừa, câu trích về 16px.
- Đọc Rendered Fonts của `section` thay vì của tiêu đề: chọn đúng phần tử chứa chữ.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S06_B05` (ví dụ `CNTT1_IT104_S06_B05`). Gốc kho là các tệp trong `starter`: `index.html`, `css/style.css`, `images/quay-in.png`, `ket_qua_kiem.md`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
