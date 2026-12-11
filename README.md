# IOE-MEDIA

Dữ liệu công khai của [app IOE](https://github.com/nvlongforwork/IOE), tách khỏi bản triển khai Vercel của ứng dụng.

- `media/json/lop3` đến `media/json/lop9`: 140 bộ câu hỏi theo lớp, vòng và chuyên đề.
- `media/images/`: 1.023 ảnh minh họa.
- `media/audio/`: 3.158 tệp MP3 và `sources.json` ghi nguồn audio.

App tải trực tiếp các tệp ở nhánh `main` qua `https://raw.githubusercontent.com/nvlongforwork/IOE-MEDIA/main/`. Giữ nguyên cấu trúc đường dẫn `media/...` trong JSON khi thay đổi dữ liệu. Trước khi cập nhật nội dung, chạy hai bộ kiểm trong repo IOE với biến `IOE_MEDIA_ROOT` trỏ tới thư mục `media/` của repo này.
