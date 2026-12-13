# D-Office Trợ lý: bản phát hành

Repo này chứa các bản phát hành của **D-Office Trợ lý**, một tiện ích Chrome giúp đọc danh sách công việc
D-Office trên một trang, xem văn bản và tệp đính kèm ngay tại chỗ, tóm tắt bằng AI, báo khi có công văn
đăng ký công tác mới và gửi văn bản sang app KHCT-ĐHCS.

Mã nguồn tiện ích không nằm ở đây; repo chỉ giữ file zip của từng bản và tệp `version.json`.

## Tải bản mới nhất

| Bản | Tải về |
|---|---|
| **0.18.0** | https://update-dhcs.paroda.net/apps/doffice/D-Office-Tro-ly-0.18.0.zip |
| 0.18.0 (bản sao trên GitHub) | [Releases › v0.18.0](https://github.com/thongkvq/doffice-tro-ly-updates/releases/tag/v0.18.0) |

Mạng nội bộ công ty chặn GitHub, nên máy ở cơ quan tải từ link `update-dhcs.paroda.net` ở dòng đầu.

## Cài lần đầu

1. Tải file zip, giải nén vào một thư mục cố định (ví dụ `D:\D-Office-Tro-ly`). Không xoá thư mục này sau khi cài.
2. Mở Chrome, vào `chrome://extensions`, bật **Chế độ dành cho nhà phát triển** (góc trên bên phải).
3. Bấm **Tải tiện ích đã giải nén**, chọn thư mục `D-Office-Tro-ly` vừa giải nén.
4. Ghim biểu tượng D-Office Trợ lý lên thanh công cụ Chrome.
5. Đăng nhập D-Office bằng tài khoản của mình, mở Cài đặt của tiện ích (nút bánh răng) và nhập API key 9router.

File `HUONG-DAN.txt` trong zip có hướng dẫn đầy đủ.

## Cập nhật

Tiện ích cài kiểu "Tải tiện ích đã giải nén" nên Chrome không tự cập nhật. Tiện ích tự kiểm tra bản mới
khi mở Chrome và mỗi 6 giờ (hoặc bấm **Kiểm tra cập nhật** trong Cài đặt). Khi có bản mới:

1. Bấm **Tải về** trên thanh báo.
2. Giải nén và **chép đè vào đúng thư mục đang cài** (thư mục có `manifest.json`). Chép sang thư mục
   khác thì Chrome coi là tiện ích mới và mất cài đặt cùng các tóm tắt đã lưu.
3. Bấm **Đã chép xong — tải lại** trên thanh báo, hoặc nút tải lại ở `chrome://extensions`.

### Nơi tiện ích kiểm tra bản mới

| Bản đang cài | Kiểm tra ở | Tải zip từ |
|---|---|---|
| 0.18.0 trở lên | `https://update-dhcs.paroda.net/apps/doffice/version.json` | `https://update-dhcs.paroda.net/apps/doffice/` |
| 0.14 – 0.17.1 | `version.json` của repo này | GitHub Releases của repo này |

Bản 0.17.1 trở về trước vẫn hỏi GitHub. Máy vào được GitHub sẽ tự báo có bản 0.18.0; cài xong là chuyển
hẳn sang `update-dhcs.paroda.net`. Máy không vào được GitHub (mạng cơ quan) thì cài tay 0.18.0 một lần
từ link ở trên.

## Tệp `version.json`

Mô tả bản mới nhất cho các bản cũ (≤ 0.17.1):

```json
{
  "version": "0.18.0",
  "url": "https://github.com/thongkvq/doffice-tro-ly-updates/releases/download/v0.18.0/D-Office-Tro-ly-0.18.0.zip",
  "notes": ["..."],
  "date": "2026-12-13",
  "sha256": "<sha256 của file zip>",
  "size": 690964
}
```

Tiện ích chỉ chấp nhận `url` trỏ về đúng nơi phát hành của nó, nên sửa tệp này cũng không đổi được nơi tải.

## Các bản

| Bản | Ngày | Thay đổi chính |
|---|---|---|
| 0.18.0 | 13/12/2026 | Cập nhật tự động chuyển sang `update-dhcs.paroda.net` (mạng cơ quan chặn GitHub). |
| 0.17.1 | 12/12/2026 | Mở văn bản chưa đọc trong tiện ích thì D-Office cũng ghi đã đọc; chạy ổn định nhiều ngày, tự dọn dữ liệu cũ. |
| 0.17.0 | 12/12/2026 | Cầu nối với app KHCT-ĐHCS: văn bản đã có trong kho thì không gọi AI, không báo, không gửi trùng. |
| 0.16.1 | 12/12/2026 | Chỉ gửi file PDF sang KHCT-ĐHCS; Word, Excel bỏ qua. |
| 0.16.0 | 12/12/2026 | Gửi công văn đăng ký công tác sang app KHCT-ĐHCS; nút Gửi sang KHCT. |
| 0.15.0 | 12/12/2026 | Thông báo Windows khi có công văn đăng ký công tác mới; giữ phiên D-Office; tự kiểm tra bản mới. |

Chi tiết từng bản ở mục [Releases](https://github.com/thongkvq/doffice-tro-ly-updates/releases).
