# Trạng thái hiện tại
Cập nhật: 2026-12-22
Giai đoạn: Python căn bản. Nội dung đã giới thiệu: thuật toán, thực thi tuần tự, print(), biến, phép gán, int/float/str/bool, type(). Chưa xác nhận mức thành thạo.
Nhiệm vụ tiếp theo: TASK-001 — khởi tạo nhân vật RPG, sau đó review mã nguồn. Repo Project-RPG chưa xác nhận.
Hệ thống lưu trữ: AI-Learning-Hub đã khởi tạo. Cần thử chuyển ngữ cảnh sang AI khác.

## Cập nhật phương pháp 2026-12-23 (ưu tiên hơn quy tắc gợi ý trước lời giải cũ)
Dạy theo mẫu hoàn chỉnh có thể chạy ngay: hiểu yêu cầu → xem code mẫu → phân tích từng dòng và luồng thực thi → sao chép/tự gõ và chạy → sửa đổi nhỏ → tự triển khai dần. Không yêu cầu tự viết từ đề bài khi chưa có mẫu cú pháp và thuật toán tương ứng. Học kiến thức ngay trong Project-RPG, không quay lại giáo trình rời rạc từ đầu. Đánh giá độc lập sau khi đã thực hành đủ. Khi khôi phục chat, đọc cả LEARNING_GOALS.md.
TASK-001: đã cung cấp mẫu hoàn chỉnh, bước tiếp theo chạy mẫu và sửa đổi nhỏ; chưa xác nhận kết quả.

## 2026-12-23 — Tiến độ mới nhất
TASK-001: chức năng hiển thị đã có kết quả chạy; kiểm tra type(), Git và review mã nguồn còn mở. TASK-002: đã giới thiệu input(), int(), float() và cung cấp mẫu tại lessons/002-character-creation.md. Tiếp theo chạy mẫu và biến đổi damage, speed. Chưa đánh giá thành thạo.

## Tiến độ mới nhất — TASK-003
TASK-002 đã chạy chức năng nhập và hiển thị; quiz 4/4; nhập damage/speed và Git chưa xác nhận. TASK-003 bắt đầu: đọc lessons/003-damage-calculator.md, nối mẫu tấn công vào chương trình hiện tại, chạy và sửa đổi. Chưa xác nhận kết quả TASK-003.

## 2026-12-29 — Tiếp tục Python qua Project-RPG
TASK-003 vẫn chưa có bằng chứng chạy. Đã giới thiệu TASK-004 Life & Death (if/else), ôn phép trừ sát thương, điều kiện <= 0, cập nhật trạng thái Boolean và giới hạn HP về 0. Mẫu độc lập và hướng tích hợp tại lessons/004-life-and-death.md. Bước tiếp theo: chạy ba ca kiểm thử và review kết quả; không đánh dấu thành thạo hoặc hoàn thành trước khi có bằng chứng. Sau review mới chuyển vòng lặp chiến đấu.

## 2026-12-29 — Review TASK-003/004
Đã nhận code và output một ca HP=100, damage=100: HP cuối=0, biến Boolean trạng thái=False. Logic trừ máu, if/else và cập nhật trạng thái đúng trong ca này. Đã giải thích phân biệt bool và chuỗi hiển thị, dùng if/else để chuyển trạng thái thành nhãn. Còn cần xác minh ca sống và sát thương vượt HP, chạy lại nhãn; chưa xác nhận hoàn thành toàn bộ.

- TASK-004 review tiếp: người học đã tự thêm if/else để hiển thị nhãn; output ca HP=100, damage=100 là `đã chết False`. Logic đúng; cần bỏ đối số bool khỏi print, bỏ else dư chỉ in tên địch. Cần chạy lại nhãn và kiểm thử ca sống, sát thương vượt HP trước khi xác nhận hoàn thành.

## 2027-01-01 — Checkpoint chuyển AI
Đã kiểm tra repository và lập [HANDOFF.md](HANDOFF.md). Bản code cuối đã bỏ else dư nhưng vẫn in `đã chết False` vì đối số Live_enemy trong print; chưa có output mới sau sửa. Bước tiếp theo kiểm thử 25/100/150 rồi TASK-005. Không đánh dấu hoàn thành hoặc thành thạo. Quyền AI mới chưa xác nhận.
