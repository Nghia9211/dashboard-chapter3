# Dashboard Chapter 3, chạy trên máy

Mở **Mo-Dashboard.cmd** để khởi động và mở trình duyệt. Nếu không có Python, mở trực tiếp `dist/index.html`. Không cần cài thư viện hoặc kết nối Internet; không sử dụng CDN.

## Có thể làm gì?

- Chọn diễn giả theo mã, lọc số phản hồi tối thiểu.
- Xem jitter plot hoặc box plot, điểm, trung vị và Q1–Q3 của bốn tiêu chí.
- Rê chuột, dùng Tab/Enter hoặc nhấn chấm để xem và đổi lựa chọn.
- Thay kích thước theo số phản hồi; đổi giữa toàn thang 1–5 và phạm vi 2–5.
- Đọc thứ hạng, percentile, chênh lệch với trung vị trên nhóm sau lọc.
- Xem phân bố điểm 1–5 và độ lệch chuẩn mẫu của riêng diễn giả.
- Xem phân bố số phản hồi trước lọc và bảng đối chiếu, tìm kiếm, xuất bảng CSV.
- Nhập CSV phản hồi thật từ máy, hoặc tải toàn bộ dữ liệu minh họa làm mẫu.

## Dữ liệu minh họa

114 diễn giả giả lập, tạo cố định bằng seed. Mã 317 là lựa chọn mặc định. **Điểm, thứ hạng và percentile được tính từ dữ liệu mô phỏng, không phải dữ liệu gốc trong PDF.** Đây là bản triển khai độc lập dựa trên ý tưởng Chapter 3 của *The Big Book of Dashboards*, không phải bản sao mã nguồn gốc.

## CSV đầu vào

Mỗi dòng = một phiếu phản hồi với bốn điểm nguyên 1–5:

```csv
speaker_id,speaker_name,overall,content,presentation,relevance
A01,Diễn giả A,4,4,5,4
A01,Diễn giả A,5,4,5,5
B02,Diễn giả B,3,4,3,3
```

`speaker_name` có thể bỏ cột; nếu dùng phải nhất quán cho cùng ID. Hỗ trợ CSV UTF-8, dấu phẩy hoặc chấm phẩy, dấu ngoặc kép. Thiếu/sai dòng sẽ từ chối toàn bộ tệp và giữ dữ liệu hiện tại. Chưa có xử lý thiếu từng tiêu chí, trọng số, nhiều phiên cho một diễn giả hoặc phát hiện phiếu lặp. Giới hạn 12 MB, 50.000 phiếu. Bảng tổng hợp xuất ra không phải CSV phản hồi đầu vào.

CSV chỉ được xử lý trong bộ nhớ trình duyệt, không gửi ra ngoài và không lưu lại qua lần tải trang. Cần nhập lại khi tải lại trang.

## Quy ước thống kê

- Nhóm tính chỉ số gồm diễn giả có số phiếu ≥ ngưỡng, bao gồm người được chọn nếu đủ điều kiện. Sau lọc, tính lại toàn bộ mốc và vị trí.
- Giữ người được chọn khi bị loại, thông báo rõ và không hiển thị thứ hạng của họ.
- Điểm trung bình tính trên phiếu trước làm tròn. Mỗi diễn giả là một đối tượng trong phân bố; không cho diễn giả nhiều phiếu trọng số lớn hơn khi tính phân vị nhóm.
- Phân vị dùng nội suy tuyến tính ở vị trí `(N-1)*p`.
- Hạng = 1 + số người cao điểm hơn, đồng hạng kiểu 1,2,2,4.
- Percentile rank = `100 * (số người thấp điểm hơn + 0.5 * số người đồng điểm) / N`; sai số so sánh `1e-10`. Đây là quy ước công bố cho bản này, không xác nhận quy tắc của dashboard gốc. Khi N=1 thì percentile=50%.
- Râu box plot kết thúc ở quan sát ngoài cùng trong hàng rào Q1−1.5IQR và Q3+1.5IQR.
- Độ lệch chuẩn phản hồi là độ lệch chuẩn mẫu n−1, không xác định với một phiếu. Không phải khoảng tin cậy.
- Nhóm >1.000 diễn giả tự chuyển sang box plot; bảng hiển thị 200 dòng đầu sau tìm kiếm, xuất CSV vẫn gồm toàn bộ nhóm sau lọc.
- Nếu có điểm trung bình dưới 2, tự dùng toàn thang để không che mất dữ liệu.

## Chạy bằng dòng lệnh

```powershell
python serve.py
```

Chỉ lắng nghe `127.0.0.1`, chọn cổng 8763–8773. Mở lại sẽ dùng lại server đang chạy của ứng dụng. Có thể bỏ qua server và mở HTML trực tiếp khi muốn chạy hoàn toàn dưới dạng tệp.

## Tệp nguồn

- `dist/index.html`, `style.css`, `app.js`: giao diện và tương tác.
- `dist/stats.js`: dữ liệu minh họa, thống kê và bộ đọc CSV.
- `serve.py`: server thư viện chuẩn Python.

Không thay đổi PDF, PowerPoint hoặc dữ liệu thương mại điện tử trong kho hiện có.

## Kiểm tra dành cho người phát triển

Kiểm tra phép tính và bộ đọc CSV bằng Node.js, không cần thư viện bổ sung:

```powershell
node tests/stats.test.cjs
```

Kiểm tra trình duyệt ở `tests/browser.test.cjs` cần Playwright và trình duyệt tương ứng có sẵn. Khởi động server trước; mặc định kiểm tra `http://127.0.0.1:8763`. Có thể đặt `DASHBOARD_TEST_URL` để đổi địa chỉ, `DASHBOARD_BROWSER_CHANNEL=msedge` để dùng Edge, hoặc `PLAYWRIGHT_MODULE` để chỉ vị trí một bản Playwright đã cài. Các công cụ này chỉ phục vụ kiểm tra, không cần để sử dụng dashboard.
