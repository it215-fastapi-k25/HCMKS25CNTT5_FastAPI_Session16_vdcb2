# Phần 1: Báo cáo lỗi

## Lỗi 1: Kiểm tra hồ sơ đã tồn tại bằng sai trường (`profile.id` thay vì `profile.user_id`)

**Dữ liệu test:**
```json
POST /users/1/profile
{"full_name": "Nguyễn Văn An 2", "phone": "0901000099", "address": "TP.HCM"}
```
(User `id=1` đã có hồ sơ `id=10`, `user_id=1` trong dữ liệu mẫu)

**Kết quả thực tế:** HTTP 201 — vẫn tạo thành công hồ sơ thứ 2 cho `user_id=1`, vì hệ thống không phát hiện user này đã có hồ sơ.

**Kết quả mong đợi:** HTTP 409, báo "Người dùng đã có hồ sơ".

**Nguyên nhân lỗi:** Đoạn kiểm tra so sánh nhầm `profile["id"]` (khóa chính của bảng `profiles`) với `user_id` (khóa chính của bảng `users`) truyền vào từ URL:
```python
existing_profile = next(
    (
        profile
        for profile in profiles
        if profile["id"] == user_id   # sai: so sánh id hồ sơ với id người dùng
    ),
    None
)
```
Vì `profile["id"] = 10` còn `user_id = 1`, hai giá trị này không bao giờ khớp (trừ trường hợp trùng số ngẫu nhiên), nên điều kiện gần như luôn `False` → không chặn được việc tạo hồ sơ trùng. Đúng ra phải so sánh với `profile["user_id"]`.

---

## Lỗi 2: Không kiểm tra người dùng có tồn tại hay không

**Dữ liệu test:**
```json
POST /users/999/profile
{"full_name": "Test C", "phone": "0901000100", "address": "Đà Nẵng"}
```
(`user_id = 999` không tồn tại trong `users`)

**Kết quả thực tế:** HTTP 201 — hồ sơ vẫn được tạo thành công với `user_id = 999`.

**Kết quả mong đợi:** HTTP 404, báo "Người dùng không tồn tại".

**Nguyên nhân lỗi:** Hàm `create_profile` không có bất kỳ bước nào tra cứu `users` để xác nhận `user_id` hợp lệ trước khi tạo hồ sơ. Toàn bộ logic chỉ thao tác trên `profiles`, bỏ qua hoàn toàn bảng `users`.

---

## Lỗi 3: Kiểm tra trùng số điện thoại chỉ trong phạm vi `user_id`, không phải toàn hệ thống

**Dữ liệu test:** Số điện thoại `0901000001` đã được dùng bởi hồ sơ `id=10` (`user_id=1`).
```json
POST /users/2/profile
{"full_name": "Trần Thị Bình", "phone": "0901000001", "address": "Hải Phòng"}
```

**Kết quả thực tế:** HTTP 201 — hồ sơ mới cho `user_id=2` vẫn được tạo dù trùng số điện thoại với hồ sơ của `user_id=1`.

**Kết quả mong đợi:** HTTP 409, báo "Số điện thoại đã được sử dụng" — vì yêu cầu nghiệp vụ là số điện thoại không trùng **trong toàn hệ thống**.

**Nguyên nhân lỗi:**
```python
duplicated_phone = next(
    (
        profile
        for profile in profiles
        if profile["phone"] == profile_data.phone
        and profile["user_id"] == user_id   # <-- sai, giới hạn chỉ trong 1 user_id
    ),
    None
)
```
Vì mỗi user chỉ có tối đa 1 hồ sơ, điều kiện `profile["user_id"] == user_id` kết hợp `and` khiến việc kiểm tra trùng số điện thoại gần như vô nghĩa (chỉ tự so với chính hồ sơ của user đó, nếu có), không hề chặn được số điện thoại trùng giữa các user khác nhau.