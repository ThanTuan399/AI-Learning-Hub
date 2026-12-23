# TASK-002 — Character Creation v0.2.0
Kiến thức: input() trả str; int(input(...)) chuyển số nguyên; float(input(...)) chuyển số thực. Mẫu hoàn chỉnh:
```python
print('CREATE CHARACTER')
name = input('Name: ')
level = int(input('Level: '))
hp = int(input('HP: '))
mana = int(input('Mana: '))
damage = 20
speed = 3.5
alive = True
gold = 0
experience = 0
print('=' * 32)
print('CHARACTER INFORMATION')
print('Name:', name)
print('Level:', level)
print('HP:', hp)
print('Mana:', mana)
print('Damage:', damage)
print('Speed:', speed)
print('Alive:', alive)
print('Gold:', gold)
print('Experience:', experience)
print('=' * 32)
print('Character initialized!')
```
Chạy mẫu với Knight, 1, 150, 80; thử bộ giá trị khác; sau đó cho nhập damage và speed theo mẫu. Nhập sai kiểu có thể gây ValueError, xử lý ở bài sau. TASK-001 đã có output đầy đủ thuộc tính do người học cung cấp; type(), Git và mã nguồn chưa xác minh. TASK-002 chưa thực hành.
