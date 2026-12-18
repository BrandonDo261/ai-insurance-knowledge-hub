# AI Insurance Knowledge Hub

Trung tâm tri thức bảo hiểm của Team Siêu thị Bảo hiểm – Phương Linh Insurance (since 2015): tra cứu, so sánh, thư viện tài liệu và poster, trợ lý AI hỏi đáp có trích dẫn nguồn cho BHSK rời và BHNT.

## Cấu trúc

- `index.html` – toàn bộ ứng dụng (một trang HTML), chạy như một artifact trên claude.ai.

## Chạy ở đâu

Ứng dụng dùng các khả năng của artifact trên claude.ai:

- `db` – lưu sản phẩm, tài liệu, poster, nhật ký đồng bộ. Chỉ chủ sở hữu được ghi; người có link chỉ đọc.
- `assets` – lưu file PDF và ảnh gốc.
- `sample` – Trợ lý AI, trích xuất hồ sơ sản phẩm, OCR poster.
- `mcp` (Google Drive) – đồng bộ tài liệu từ các thư mục Drive nguồn.
- `user` – nhận biết chủ sở hữu.

Mở file trực tiếp trong trình duyệt sẽ chỉ thấy dữ liệu mẫu (tên hãng, sản phẩm hư cấu); các chức năng trên không chạy ngoài claude.ai.

## Nguồn dữ liệu

Claude Projects chưa có API cho ứng dụng ngoài, nên nguồn đồng bộ là Google Drive (cấu hình trong Data Sync Center, mỗi nghiệp vụ nhận nhiều thư mục). Đồng bộ chạy khi chủ sở hữu mở ứng dụng (theo chu kỳ) hoặc bấm "Đồng bộ ngay"; chỉ xử lý file mới hoặc đã sửa, giữ bản cũ để đối chiếu.
