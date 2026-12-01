# Quy ước làm việc chung

- Ngày: 01/12/2026
- Các bên:
  - **Bên yêu cầu** — bên tổng hợp yêu cầu, quản lý version release trên
    môi trường production.
  - **Bên phát triển** — bên giữ môi trường dev và thực hiện các bản cập nhật.

## 1. Mục đích

Sau thời gian hai bên làm việc cùng nhau, tài liệu này chốt lại cách phối
hợp để hai bên dễ theo dõi và làm việc: yêu cầu gửi đi đâu, theo mẫu nào,
version release quản lý ra sao, và mỗi ngày đẩy release theo quy trình nào.

## 2. Gửi yêu cầu cập nhật, phát sinh

1. Các phần yêu cầu cập nhật, phát sinh từ bên yêu cầu sẽ được viết thành
   **file** gửi lại bên phát triển, theo template thống nhất.
   Template: `templates/02-template-yeu-cau-cap-nhat.md`.
2. Trong file ghi rõ **độ ưu tiên** của từng yêu cầu để bên phát triển dễ theo
   dõi và sắp xếp làm việc.
3. Sau giai đoạn tạm thời (xem mục 2.1 dưới đây), không gửi yêu cầu rời
   rạc qua chat. Chat / nhóm chỉ dùng để báo đã gửi file hoặc đã gửi
   mail, để hai bên cùng nắm được thông tin.

### 2.1. Giai đoạn tạm thời

- Tạm thời, toàn bộ yêu cầu được tổng hợp lại vào **01 file đề xuất**
  chung, theo cấu trúc của template 02.
- Khi nào bên yêu cầu tổng hợp đủ yêu cầu sẽ gửi lại lên nhóm **dạng văn
  bản** — trong giai đoạn này, tin nhắn nhóm chính là cách gửi file đề
  xuất đó, không áp dụng điểm 3 ở trên.
- Giai đoạn tạm thời kết thúc khi hai bên bắt đầu dùng
  file yêu cầu cho đợt release tiếp theo. Từ lúc đó, điểm 3 ở trên có
  hiệu lực đầy đủ.

## 3. Môi trường và quản lý version

1. Tách hẳn môi trường dev bên phát triển và môi trường production hiện tại.
2. Coi hệ thống hiện tại là **môi trường production độc lập**.
3. Bên yêu cầu sẽ **quản lý version release** trên môi trường production.
4. Mỗi lần có release phiên bản mới thì bên phát triển viết **01 file**
   ghi rõ phiên bản đó:
   - Cập nhật những gì.
   - Cập nhật như thế nào.
   - Các dịch vụ nào sẽ bị ảnh hưởng.
   Template: `templates/03-template-release-notes.md`.
5. Hai bên cùng test, cùng hỗ trợ kiểm soát phiên bản.

## 4. Quy trình release version mới

1. Khi có bản cập nhật, bên phát triển báo bên yêu cầu vào **test trước**.
2. Nếu test ổn thì hai bên release version mới tương ứng lên môi trường production.
3. Mỗi lần có phiên bản mới, bên phát triển cho bên yêu cầu xin thông tin bản
   cập nhật mới, gồm:
   - Những thay đổi nào.
   - Các phần nào sẽ bị ảnh hưởng.
   để hai bên tiện theo dõi.
4. Khi release version mới lên môi trường production, hai bên **ưu tiên release vào buổi
   tối** để tránh ảnh hưởng đến người dùng.

## 5. Quy trình hằng ngày — yêu cầu đẩy release

Hằng ngày, vào khoảng **16:00–17:00**, bên yêu cầu sẽ gửi yêu cầu đẩy
release cho ngày hôm đó (nếu có), bằng mail. Trong mail bao gồm:

1. Cập nhật ở dịch vụ nào.
2. Thời gian bản release cần có mặt trên prod (thường là **22:00–24:00
   đêm cùng ngày**).
3. Danh sách các yêu cầu cập nhật.
4. Có thể kèm theo quy ước này (để tránh hai bên quên).

Template mail: `templates/04-template-mail-day-release.md`.

Bên yêu cầu cũng sẽ nhắn lên nhóm để anh em cùng nắm được thông tin và
check mail.

## 6. Xác nhận từ bên phát triển

Sau khi nhận mail yêu cầu đẩy release, bên phát triển mail xác nhận lại giúp
bên yêu cầu:

1. Các đầu mục nào **có thể deploy ngay trong hôm đó**.
2. Các đầu mục nào **không thể** deploy + **lý do**.
3. Kèm theo phần mô tả release tương ứng như đã quy ước, gồm:
   - Danh sách các cập nhật.
   - Các phần bị / có ảnh hưởng.
   - Thông tin test trước khi release lên môi trường production (link bản test, thời
     gian test đề xuất — nếu có; xem chi tiết ở file release
     notes).

Template mail: `templates/05-template-mail-xac-nhan-release.md`.

## 7. Liên lạc

1. Bên phát triển cho bên yêu cầu xin lại **mail của tất cả các thành viên**,
   và add giúp các thành viên bên phát triển vào group chung này.
2. Mail là kênh chính cho yêu cầu đẩy release hằng ngày và mail xác nhận.
   Riêng yêu cầu đẩy release hằng ngày, bên yêu cầu nhắn thêm lên nhóm
   để anh em cùng nắm được thông tin và check mail. Các thông báo khác
   (báo test, báo release) gửi qua kênh đã nêu ở từng mục tương ứng.

## 8. Hiệu lực

Quy ước này áp dụng từ 01/12/2026. Phần nào chưa rõ hoặc cần đổi,
hai bên trao đổi và cập nhật vào chính tài liệu này, không chốt bằng tin
nhắn rời rạc.
