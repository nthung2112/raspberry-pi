Để **Raspberry Pi 5** xuất hình **Full HD (1920×1080)**, bạn có thể cấu hình theo các bước sau. Raspberry Pi 5 dùng firmware mới nên không còn dùng `config.txt` giống cách cũ cho mọi thứ — nhưng vẫn có thể thiết lập độ phân giải bằng giao diện hoặc file cấu hình.

---

# ✅ **1. Thiết lập độ phân giải qua Raspberry Pi OS (giao diện GUI)**

Nếu bạn đang dùng Raspberry Pi OS Desktop:

1. Mở menu **Start** → **Settings** → **Raspberry Pi Configuration**
2. Chọn tab **Display**
3. Ở mục **Resolution**, chọn:

   * **1920×1080 (Full HD)**
4. Nhấn **OK** và **reboot**.

---

# ✅ **2. Thiết lập độ phân giải bằng `raspi-config` (đối với bản Lite hoặc thích dùng terminal)**

Chạy lệnh:

```bash
sudo raspi-config
```

Sau đó:

* Chọn **Advanced Options**
* Chọn **Resolution**
* Chọn **1920x1080**
* Reboot

---

# ✅ **3. Cấu hình bằng `/boot/firmware/config.txt` (nếu các cách trên chưa được)**

Trên Raspberry Pi 5, file cấu hình nằm trong:

```
/boot/firmware/config.txt
```

Mở file:

```bash
sudo nano /boot/firmware/config.txt
```

Thêm hoặc chỉnh các dòng sau:

```txt
hdmi_enable_4kp60=0
hdmi_group=1
hdmi_mode=16
```

Giải thích:

* `hdmi_group=1` → chế độ CEA (TV)
* `hdmi_mode=16` → 1080p @ 60Hz

Lưu lại (CTRL+O → Enter → CTRL+X) rồi reboot:

```bash
sudo reboot
```

---

# ⚠️ **4. Nếu dùng màn hình không tự nhận phân giải**

Bạn có thể ép Raspberry Pi đọc EDID mới:

```bash
sudo tvservice -s
```

Hoặc ép chế độ:

```bash
xrandr --output HDMI-1 --mode 1920x1080
```

(áp dụng trên môi trường desktop)

