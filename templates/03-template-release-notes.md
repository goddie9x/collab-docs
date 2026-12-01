# Template — File ghi chú bản cập nhật (Release notes)

> Dùng cho mục 3 và 4 của Quy ước làm việc chung. Mỗi version là 01 file.
> Đặt tên file theo mẫu: `release-notes-vX.Y.Z.md`
> (ví dụ: `release-notes-vX.Y.Z.md` — X.Y.Z là số version thật khi release).

- Version:
- Ngày release (dev):
- Ngày dự kiến release lên môi trường production:
- Người viết (Bên phát triển):

## 1. Danh sách các cập nhật

| # | Cập nhật | Yêu cầu tương ứng (file / dòng) |
|---|---|---|
| 1 | | |
| 2 | | |

## 2. Cập nhật như thế nào

Mô tả ngắn cách thực hiện mỗi thay đổi lớn: đổi ở đâu, hành vi cũ →
hành vi mới, có cần cấu hình lại không.

## 3. Các dịch vụ / phần bị ảnh hưởng

| Dịch vụ / phần | Ảnh hưởng gì | Cần bên yêu cầu test lại không |
|---|---|---|
| | | Có / Không |

Ghi rõ cả những phần **không đổi nhưng liên quan**, để bên yêu cầu biết
phạm vi cần test.

## 4. Hướng dẫn test trước khi release lên môi trường production

- Môi trường test (nếu có):
- Tài khoản test (nếu cần):
- Các bước test chính:
  1.
  2.
- Kết quả test bên phát triển đã chạy (nếu có):

## 5. Lưu ý khi release buổi tối

- Thời gian release đề xuất:
- Có cần downtime không: Có / Không — nếu có, khoảng bao lâu.
- Cách rollback nếu lỗi (nếu có):
