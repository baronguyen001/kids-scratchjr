# Xưởng Tí Hon

Nguồn: https://github.com/cryphus/ScratchJr-Web
Commit: 9315e454117ef80c97674ff4e784636c5b0c0e0c

Dựa trên mã nguồn mở ScratchJr (BSD-3), không phải sản phẩm của MIT. Xem LICENSE và TRADEMARKS.
Bản vá thêm đường về bài học, ô lưu và thanh hướng dẫn theo bài, giới hạn bộ nhớ,
cập nhật cache; sửa hai handler rê chuột của menu và vị trí ô nhập chữ.
Lời hướng dẫn lấy từ lap-trinh.json khi dựng. Vị trí đọc dùng khoá scratchjr.guide.v1.N,
nằm trong trần bộ nhớ dưới đây; không dùng khoá kd*. Nút ↺ chỉ đặt lại vị trí đọc.
Dữ liệu chỉ lưu trong trình duyệt; xoá dữ liệu trang sẽ mất bài. Save tải bản sao .sjrweb.
Không có tên hay thông tin của trẻ trong bản phân phối này.

Giới hạn mọi khoá scratchjr.* cộng lại: 3145728 byte (3 MiB), tính UTF-16 cả tên khoá.
Với giả định Safari cho khoảng 5 MiB, dành khoảng 2 MiB cho kids-daily và dữ liệu khác.
Đo 8 bài mẫu với thanh hướng dẫn bằng WebKit iPad landscape ngày 01/01/2027: 21.766 byte UTF-16
(khoảng 21,26 KiB; 0,69% trần), gồm vị trí đọc cả 8 bài.
Dùng ảnh thư viện; ảnh tự vẽ/ghi âm sẽ tăng số này.
Quota thực tế vẫn do trình duyệt quyết định; thất bại ghi sẽ báo tiếng Việt và chặn nút về.
Ảnh/vẽ tự tạo và danh mục ảnh tách theo bài; cài đặt tắt tiếng dùng chung.
Khoá Cookie/appUsage của ứng dụng chỉ là tuỳ chọn dùng chung, không chứa dự án.
Dựng lại: python -B -X utf8 build_scratchjr.py --out <thu-muc-dich>
