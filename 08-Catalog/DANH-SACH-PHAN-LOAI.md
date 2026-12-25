# Danh sách phân loại file để tải lên TV SOURCE

Cập nhật: 25/12/2026. Đây là bản hướng dẫn phân loại dựa trên gói `TV-SOURCE-IMPORT-ALL-REVIEW-v2.zip`.

## Nguyên tắc bắt buộc
- Chỉ tải file mới vào các thư mục đã tạo; không sửa, ghi đè hoặc xóa file gốc.
- Giữ nguyên tên file và nội dung. Nếu tên file đã tồn tại, dừng lại để kiểm tra, không ghi đè.
- Mục "Đích tải lên" là vị trí đề xuất trong repo.
- Bản gốc được lưu riêng trong `07-Originals/TV-main/`; các bản dùng để thử nên là bản sao trong thư mục chức năng.

## A. Playlist chính

| File gốc | Đích tải lên | Phân loại / ghi chú |
|---|---|---|
| `tivi.m3u8` | `02-Truyen-Hinh/tivi.m3u8` | Playlist truyền hình; giữ nguyên toàn bộ |
| `tvip.m3u` | `02-Truyen-Hinh/tvip.m3u` | Playlist truyền hình; giữ nguyên toàn bộ |
| `tx.m3u8` | `04-Chua-Phan-Loai/tx.m3u8` | Playlist nội dung đặc thù; giữ riêng, không gộp vào TV phổ thông |
| `tz.m3u8` | `04-Chua-Phan-Loai/tz.m3u8` | Playlist nội dung đặc thù; giữ riêng, không gộp vào TV phổ thông |

## B. Plugin phim

| File gốc | Đích tải lên | Phân loại |
|---|---|---|
| `pl_film.json` | `06-Plugin-JSON/pl_film.json` | Danh sách/cấu hình plugin phim |
| `plugin_film/clbpx_plugin.js` | `05-Plugin-JS/clbpx_plugin.js` | Plugin phim |
| `plugin_film/demoo.js` | `05-Plugin-JS/demoo.js` | Plugin phim |
| `plugin_film/kkphim_vaapp.js` | `05-Plugin-JS/kkphim_vaapp.js` | Plugin phim |
| `plugin_film/nguonc_plugin.js` | `05-Plugin-JS/nguonc_plugin.js` | Plugin phim |
| `plugin_film/phimhdcss.js` | `05-Plugin-JS/phimhdcss.js` | Plugin phim |
| `plugin_film/tvhay.js` | `05-Plugin-JS/tvhay.js` | Plugin phim / TV VOD |
| `plugin_film/clbphimxua-logo.ico` | `09-Logo-Icons/clbphimxua-logo.ico` | Logo |
| `plugin_film/favicon.ico` | `09-Logo-Icons/favicon.ico` | Icon |
| `plugin_film/icon-phimmoichill.ico` | `09-Logo-Icons/icon-phimmoichill.ico` | Icon |
| `plugin_film/nguonc.ico` | `09-Logo-Icons/nguonc.ico` | Logo |

## C. Plugin trong thư mục dmo

| File gốc | Đích tải lên | Phân loại |
|---|---|---|
| `dmo/demo.js` | `05-Plugin-JS/demo.js` | Plugin JS; kiểm tra nội dung trước khi gắn nhãn thể loại |
| `dmo/demo1.js` | `05-Plugin-JS/demo1.js` | Plugin JS; kiểm tra nội dung trước khi gắn nhãn thể loại |
| `dmo/javdock.js` | `05-Plugin-JS/javdock.js` | Plugin nội dung đặc thù |
| `dmo/javhdporn.js` | `05-Plugin-JS/javhdporn.js` | Plugin nội dung đặc thù |
| `dmo/javhdz.js` | `05-Plugin-JS/javhdz.js` | Plugin nội dung đặc thù |
| `dmo/missav.js` | `05-Plugin-JS/missav.js` | Plugin nội dung đặc thù |
| `dmo/supjav.js` | `05-Plugin-JS/supjav.js` | Plugin nội dung đặc thù |
| `dmo/vlxx.js` | `05-Plugin-JS/vlxx.js` | Plugin nội dung đặc thù |
| `dmo/javhd.ico` | `09-Logo-Icons/javhd.ico` | Icon |
| `dmo/missav.ico` | `09-Logo-Icons/missav.ico` | Icon |
| `dmo/vlxx.ico` | `09-Logo-Icons/vlxx.ico` | Icon |

## D. JSON ở thư mục gốc

| File gốc | Đích tải lên | Phân loại |
|---|---|---|
| `demo_plugin.json` | `06-Plugin-JSON/demo_plugin.json` | Cấu hình plugin; giữ nguyên |

## E. Tệp gốc và tài liệu

| File gốc | Đích tải lên | Ghi chú |
|---|---|---|
| `README.md` | `07-Originals/TV-main/README.md` | Giữ riêng bản gốc; README chính repo không thay thế file này |

## F. Nguồn tham chiếu bên ngoài

Lưu danh mục/ghi chú URL tại `08-Catalog/`; không xem các URL này là đã được mirror vào repo. Các nguồn cần giữ lại gồm:
- `http://tinyurl.com/ttthethao6` — người dùng đã kiểm tra và xác nhận đang hoạt động.
- `http://tinyurl.com/vmt47` — giữ cả URL rút gọn và URL đích đã xác định.
- `https://github.com/thcoban/IPTV_Auto_Update` — repo tham chiếu; playlist `vn.m3u` có 151 mục trong snapshot đã kiểm tra, không mặc định mọi link bên trong còn hiệu lực.
- `https://github.com/hieu-TQS` và các URL playlist/repo liên quan.
- IPTV-ORG, Free-TV/IPTV, HaNoiIPTV — lưu dưới dạng tham chiếu nguồn.

## G. Trình tự tải lên dễ làm trên iPhone
1. Mở thư mục đích được ghi trong bảng.
2. Chọn **Add file → Upload files**.
3. Chọn đúng file trong ứng dụng Tệp (Files).
4. Kiểm tra tên file và thư mục trước khi bấm **Commit changes**.
5. Không dùng thao tác Edit để sửa file gốc. Nếu GitHub báo file trùng tên, dừng lại và hỏi trước.

## Kiểm kê
- 4 playlist M3U/M3U8.
- 1 JSON ở gốc và 1 JSON plugin phim.
- 13 file JavaScript.
- 6 icon ICO.
- 1 README gốc.
- Tổng cộng: 26 file nguồn/tài liệu trong gói gốc; không tính README hướng dẫn thư mục được tạo trên GitHub.

**Lưu ý bảo mật:** trước khi repo công khai, cần rà soát playlist và JSON/JS xem có token, khóa truy cập hoặc thông tin xác thực còn hiệu lực. Không tự ý xóa nội dung; nếu phát hiện dữ liệu nhạy cảm, tách riêng và hỏi người dùng trước khi công khai.
