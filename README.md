# Bài tập 1: Khởi tạo và kết nối VPS

## 1. Thông tin chung
- **Môi trường:** Local VM (sử dụng Multipass)
- **Tên máy ảo:** `staging-vps`
- **Hệ điều hành:** Ubuntu 22.04 LTS
- **Cấu hình:** 1 vCPU, 1 GB RAM, 5 GB Disk

## 2. Các bước thực hiện
1. Cài đặt Multipass trên máy cá nhân.
2. Khởi tạo máy chủ ảo Ubuntu 22.04 LTS:
   ```bash
   multipass launch 22.04 --name staging-vps --cpus 1 --memory 1G --disk 5G