# TV SOURCE – IMPORT ALL (REVIEW)

**Repository đích:** `cuongtran4387nd-alt/TV`  
**Chế độ:** REVIEW – không ghi GitHub.

## Mục tiêu

Bảo toàn tất cả nguồn đã được cung cấp, không tự ý bỏ URL vì chưa kiểm tra được hoặc vì trùng lặp. Các playlist đầu vào được giữ nguyên trong `originals/TV-main/`; các playlist phân loại chỉ là bản sao mới.

## Ba playlist chính

- `the-thao.m3u` – 13 mục thể thao.
- `truyen-hinh.m3u` – 331 mục truyền hình.
- `phim.m3u` – 30 mục phim.
- `unclassified-no-direct-url.m3u` – 4 mục không có URL phát trực tiếp để phân loại.

Tổng cộng 378 mục đọc từ `tivi.m3u8` và `tvip.m3u`; không mục nào bị xóa, không loại trùng.

## Bảo toàn nguồn gốc

`originals/TV-main/` giữ nguyên tất cả 31 file trong `TV-main.zip`, gồm `tivi.m3u8`, `tvip.m3u`, `tx.m3u8`, `tz.m3u8`, JSON, JS, icon và plugin. `tx.m3u8` và `tz.m3u8` vẫn được lưu nguyên trạng riêng, không trộn vào ba danh mục chính.

`legacy-generated/` và `previous-review/` chỉ là bản lưu lịch sử để đối chiếu, không dùng thay danh sách chính.

## Nguồn thể thao đã bổ sung

- `http://tinyurl.com/ttthethao6`: người dùng vừa xác nhận tự kiểm tra và vẫn phát tốt ngày 25/12/2026. Giữ nguyên URL gốc.
- `https://thtt.pages.dev/tttt.m3u`: được khai báo trong mã nguồn `m3uSourceManager.ts` như nguồn THTT Live Sports; chưa được kiểm thử phát độc lập trong lần đóng gói này.
- `vmt47`: vẫn giữ cả TinyURL gốc và raw URL đã xác định.
- Mã nguồn tham chiếu THTT và Xôi Lạc Z được ghi trong `reference-code/README.md`; không chỉnh sửa repo nguồn.

## Repo THCoban vừa bổ sung

Repo [thcoban/IPTV_Auto_Update](https://github.com/thcoban/IPTV_Auto_Update) được xác minh công khai, có file [vn.m3u](https://raw.githubusercontent.com/thcoban/IPTV_Auto_Update/main/vn.m3u) gồm 151 mục EXTINF ở snapshot đọc được. Commit mới nhất quan sát được là 10/10/2026. Một số URL TV360 trong file có JWT hết hạn ngày 11/10/2026, nên link repo được giữ làm tham chiếu nhưng snapshot này không được đánh dấu đang phát tốt và không nhập token cũ vào playlist chính.

Toàn bộ URL bên ngoài đã được ghi trong `external-source-catalog.json`. Những nguồn chưa mirror nội dung vẫn được giữ ở dạng liên kết tham chiếu, không giả vờ đã tải về.

## Giới hạn kỹ thuật

- Chưa có thao tác ghi lên GitHub; đây là gói review tải lên thủ công.
- Các repo bên ngoài được giữ link tham chiếu; không mirror toàn bộ repository.
- File gốc có thể chứa token, DRM hoặc thông tin truy cập. Cần kiểm tra trước khi public; không nên phát tán khóa/credential riêng.
- M3U không tự biến thành Stremio Add-on; Stremio cần manifest và stream handlers riêng.
- Không thêm dịch vụ trả phí, server, Worker hoặc GitHub Actions. GitHub Raw chỉ phân phối file tĩnh; không bảo đảm host stream bên thứ ba luôn hoạt động.

## Cấu trúc

```text
TV-SOURCE-IMPORT-ALL/
├── the-thao.m3u
├── truyen-hinh.m3u
├── phim.m3u
├── unclassified-no-direct-url.m3u
├── external-source-catalog.json
├── reference-code/
├── originals/TV-main/        # 31 file gốc, không sửa
├── legacy-generated/
└── previous-review/
```
