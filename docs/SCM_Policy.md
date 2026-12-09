# Chính sách Quản lý cấu hình phần mềm (SCM) - BenTre Cinema

- Không push trực tiếp lên nhánh `main` và `develop`.
- Mọi thay đổi bắt buộc tạo nhánh `feature/*` từ `develop` và mở Pull Request có tối thiểu 01 Reviewer (BE/TL).
- Chuẩn thông điệp Commit: `feat:`, `fix:`, `docs:`, `test:`, `chore:`.
- Chuẩn đánh phiên bản phát hành: Semantic Versioning (`v0.1.0`, `v0.5.0-beta`, `v1.0.0-rc1`, `v1.0.0`).
- Cap nhat CR-01: bo sung cau hinh khoa dong thoi 02 ghe doi Sweetbox tren Redis (TTL 10 phut) va kiem tra chu ky VNPay IPN.
