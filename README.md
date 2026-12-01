# Tài liệu phối hợp làm việc chung

Repo lưu các tài liệu phối hợp giữa hai bên trong quá trình vận hành và
phát triển hệ thống.

## Cấu trúc

| Thư mục / file | Dùng để làm gì |
|---|---|
| `docs/01-quy-uoc-lam-viec-chung.md` | **DOC chính gửi đối tác.** Quy ước làm việc chung: cách gửi yêu cầu, quản lý version, quy trình release hằng ngày. |
| `templates/02-template-yeu-cau-cap-nhat.md` | Template file yêu cầu cập nhật / phát sinh (có độ ưu tiên). |
| `templates/03-template-release-notes.md` | Template file ghi chú bản cập nhật (release notes) cho mỗi version. |
| `templates/04-template-mail-day-release.md` | Template mail yêu cầu đẩy release hằng ngày (gửi khoảng 16:00–17:00). |
| `templates/05-template-mail-xac-nhan-release.md` | Template mail xác nhận release của bên phát triển. |

## Quy tắc dùng repo

1. DOC chính (`docs/`) là bản duy nhất gửi đối tác. Sửa DOC thì sửa ở đây,
   không sửa trên bản copy gửi qua chat/mail.
2. Mọi yêu cầu cập nhật / phát sinh đều viết thành file theo template 02,
   không gửi rời rạc qua chat — trừ giai đoạn tạm thời ở mục 2.1 của DOC
   chính (file đề xuất chung gửi lên nhóm dạng văn bản).
3. Mỗi version release đều có 1 file release notes theo template 03.


