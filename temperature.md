Để xem **nhiệt độ của Raspberry Pi 5**, bạn có nhiều cách khác nhau tùy mức độ chi tiết mà bạn muốn. Dưới đây là các cách phổ biến nhất.

---

# ✅ **1. Xem nhiệt độ qua Terminal (cách nhanh nhất)**

### **Lệnh xem nhiệt độ CPU:**

```bash
vcgencmd measure_temp
```

### **Xem toàn bộ cảm biến (Raspberry Pi 5 hỗ trợ nhiều cảm biến hơn Pi 4):**

```bash
sensors
```

> ⚠️ Nếu báo “command not found”, cài thêm gói:

```bash
sudo apt install lm-sensors
sudo sensors-detect
```

---

# ✅ **2. Xem thông tin hệ thống đầy đủ**

```bash
cat /sys/class/thermal/thermal_zone0/temp
```

Nhiệt độ trả về là **đơn vị milli°C** (ví dụ 45000 = 45°C).

Để format cho dễ đọc:

```bash
echo $(( $(cat /sys/class/thermal/thermal_zone0/temp) / 1000 ))°C
```

---

# ✅ **3. Xem bằng `htop` hoặc `btop` (giao diện đẹp)**

### **Cài btop:**

```bash
sudo apt install btop
```

Chạy:

```bash
btop
```

→ Hiển thị CPU load, temp, RAM rất rõ ràng.

---

# ✅ **4. Hiển thị nhiệt độ lên taskbar trên Raspberry Pi OS**

Nếu dùng giao diện Desktop:

### **Add Temperature Plugin:**

1. Chuột phải vào thanh taskbar → **Add/Remove Panel Items**
2. Chọn **Add**
3. Thêm **Temperature Monitor**

Raspberry Pi 5 sẽ hiển thị nhiệt độ CPU ngay trên góc phải.

---

# ✅ **5. Dùng Conky để hiển thị đẹp trên desktop**

Nếu bạn dùng Conky (như bạn đã hỏi lúc trước) thì thêm dòng này vào config:

```
${acpitemp}°C
```

Hoặc:

```
${exec vcgencmd measure_temp | cut -d"=" -f2}
```

---

# 🔥 **Nhiệt độ an toàn cho Raspberry Pi 5**

| Mức nhiệt | Trạng thái                          |
| --------- | ----------------------------------- |
| 40–60°C   | Bình thường                         |
| 60–80°C   | Cao nhưng an toàn                   |
| >80°C     | Bắt đầu throttling (giảm hiệu năng) |
| >90°C     | Không an toàn                       |

---
