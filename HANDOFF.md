# BÀN GIAO AI — 2027-01-01
Phạm vi: học lập trình và Project-RPG. Đọc bản mới nhất, không mặc định mọi việc đã hoàn tất.
## Mục tiêu và phương pháp
Python căn bản → cấu trúc dữ liệu/hàm/OOP → C# → Unity 2D → Unity 3D; hướng tới sản phẩm và khóa luận, chưa xác định hạn. Học qua dự án, 2 giờ/ngày dự kiến. Dạy theo mẫu chạy được → giải thích từng dòng và logic → sửa đổi nhỏ → thực hành độc lập → review. Không giao đề yêu cầu tự viết khi chưa có mẫu kiến thức tương ứng. Đọc LEARNING_GOALS.md, AI_MASTER_PROMPT.md, SYNC_PROTOCOL.md.
## Điểm dừng
- TASK-001/002 đã có output khởi tạo/nhập và hiển thị nhân vật; chưa xác nhận mọi kỹ năng. TASK-003 có bằng chứng tích hợp phép trừ sát thương ở ca 100/100; chưa đủ bộ kiểm thử.
- TASK-004: if/else, bool, phép trừ và clamp HP. Mẫu ở lessons/004-life-and-death.md. Code mới nhất người học đã bỏ else thừa ở khối HP, vẫn in thêm biến bool ở khối cuối. Output xác nhận HP 0, trạng thái "đã chết False". Lỗi hiển thị, không phải lỗi thuật toán ở ca này.
- Bản sửa tối thiểu:
```python
if Live_enemy == True:
    print("Còn sống")
else:
    print("Đã chết")
```
Giữ Live_enemy là bool, không chuyển sang chuỗi; print quyết định nội dung hiển thị, if quyết định nhánh chạy. Chưa nhận output sau sửa. Không ghi nhận đã hoàn thành.
- Bước kế tiếp: kiểm thử HP ban đầu 100, damage 25/100/150; kết quả 75/Còn sống, 0/Đã chết, 0/Đã chết. Nhận code/output và review, sau đó TASK-005 while (mỗi lượt đánh, kiểm tra dừng, sau khi học mới thêm phản công). Không khởi động lại giáo trình.
- Repo mã nguồn Project-RPG riêng chưa xác nhận. Learning Hub lưu bài học và trạng thái, không phải bản sao đầy đủ file chạy trên máy người học. Không suy đoán đã có mã nguồn đồng bộ.
## Quy trình chuyển AI
AI đọc START_HERE.md, AI_MASTER_PROMPT.md, CURRENT_STATE.md, LEARNING_GOALS.md, ROADMAP.md, SYNC_PROTOCOL.md và bài liên quan; báo SHA/nguồn thực tế, nhiệm vụ tiếp theo. Nếu thiếu quyền đọc/ghi, xin bản sao hoặc cung cấp patch thủ công. Sau mỗi lượt tiến triển quan trọng, cập nhật bài, trạng thái và nhật ký; không ghi thông tin cá nhân hoặc nội dung riêng tư vào repo public. Không yêu cầu token trong chat. Quyền truy cập của AI mới chưa xác nhận.
