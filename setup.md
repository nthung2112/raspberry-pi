
# Hướng dẫn Cài đặt Raspberry Pi 5

## 1. Chuẩn bị

- Raspberry Pi 5
- Thẻ nhớ microSD (tối thiểu 32GB)
- Adapter nguồn USB-C (5V/5A)
- Máy tính với kết nối Internet
- Phần mềm: Raspberry Pi Imager

## 2. Cài đặt Hệ điều hành

1. Tải **Raspberry Pi Imager** từ https://www.raspberrypi.com/software/
2. Cắm thẻ nhớ vào máy tính
3. Mở Raspberry Pi Imager
4. Chọn:
    - **Thiết bị**: Raspberry Pi 5
    - **Hệ điều hành**: Raspberry Pi OS (Lite hoặc Desktop)
    - **Thẻ nhớ**: Chọn thẻ microSD của bạn
5. Nhấn **Tiếp theo** → Cấu hình SSH, WiFi nếu cần
6. Nhấn **Ghi** và chờ hoàn tất

## 3. Cấu hình IP Cố định

### Qua SSH (khuyến nghị)

1. Kết nối đến Pi: `ssh pi@raspberrypi.local`
2. Chỉnh sửa cấu hình mạng:
```bash
sudo nano /etc/dhcpcd.conf
```
3. Thêm vào cuối file:
```
interface eth0
static ip_address=192.168.1.100/24
static routers=192.168.1.1
static domain_name_servers=8.8.8.8
```
4. Nhấn `Ctrl+X` → `Y` → `Enter`
5. Khởi động lại: `sudo reboot`

### Qua Network Manager (Desktop)

1. Vào **Settings** → **Network**
2. Chọn kết nối → **IPv4** → **Manual**
3. Nhập IP, Gateway, DNS
4. Lưu và khởi động lại

## 4. Kiểm tra

```bash
hostname -I
```
