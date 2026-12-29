# TASK-004 — Life & Death (if/else)
Trạng thái: đã giới thiệu bài, chưa có kết quả thực hành. TASK-003 chưa xác nhận; ôn tích hợp tính trừ HP. Không đánh dấu hoàn thành hai nhiệm vụ.
## Mẫu chạy độc lập (Python)
```python
name = "Samurai"
damage = 25
enemy_name = "Goblin"
enemy_hp = 100
enemy_alive = True

print("=" * 32)
print("BATTLE")
print("Enemy:", enemy_name)
print("HP before attack:", enemy_hp)
print(name, "attacks", enemy_name)

enemy_hp -= damage

if enemy_hp <= 0:
    enemy_hp = 0
    enemy_alive = False
    print(enemy_name, "has been defeated!")
else:
    print(enemy_name, "is still alive!")

print("Damage:", damage)
print("HP after attack:", enemy_hp)
print("Enemy alive:", enemy_alive)
print("=" * 32)
```
Mẫu độc lập có thể chạy trong battle_test.py. Sau đó sao chép main_01.py sang main_02.py và nối từ enemy_name trở xuống để dùng name, damage đã nhập/khởi tạo. Giữ tất cả phần tạo nhân vật; biến người chơi alive khác enemy_alive.
## Kiến thức
- enemy_hp -= damage tương đương enemy_hp = enemy_hp - damage.
- if kiểm tra điều kiện Boolean; <= là nhỏ hơn hoặc bằng; nhánh if chạy khi True, else chạy khi False. Dấu : và thụt lề 4 dấu cách tạo khối. Không cần ; hay ngoặc nhọn. = gán, == so sánh bằng.
- Máu âm được giới hạn về 0; cập nhật enemy_alive thành False.
- Chưa dùng vòng lặp; mỗi lần chạy chỉ đánh một lượt. Không chấp nhận kết quả thành thạo nếu chưa có bài nộp.
## Kiểm thử
| HP trước | Damage | HP sau | enemy_alive |
|---:|---:|---:|---|
|100|25|75|True|
|25|25|0|False|
|10|25|0|False|
Thực hành: chạy ba trường hợp, gửi code hoặc output và giải thích vì sao dùng <= 0 thay vì == 0. Sau đó review rồi mới mở rộng phản công/vòng lặp chiến đấu.

## Review: trạng thái Boolean và văn bản hiển thị
Khi print trực tiếp biến bool, Python in True/False. Giữ biến bool cho logic; chuyển thành nhãn ở lúc hiển thị:
```python
if Live_enemy:
    print("Tình trạng kẻ địch: Còn sống")
else:
    print("Tình trạng kẻ địch: Đã chết")
```
Hoặc biểu thức điều kiện (kiến thức bổ sung): `status = "Còn sống" if Live_enemy else "Đã chết"`. Không đổi Live_enemy thành chuỗi. Đã xác nhận một ca 100 HP/100 damage qua output người học; kiểm thử thêm 100/25 và 100/150.

### Review tiếp — print nhiều đối số, if không bắt buộc else
`print("đã chết", Live_enemy)` in cả văn bản và bool. Dùng `print("Tình trạng kẻ địch: Đã chết")` nếu chỉ muốn nhãn. `if Live_enemy == True:` đúng, có thể rút gọn `if Live_enemy:`. Khối đầu kiểm tra HP không cần else nếu chỉ in tên địch thừa; xét mẫu một lượt với trạng thái ban đầu True. Vẫn kiểm thử 100/25, 100/100, 100/150.
