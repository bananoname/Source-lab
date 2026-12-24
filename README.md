# Source Lab

Tập hợp lab Docker về SQL Injection, Command Injection và một số lỗ hổng web khác.

## Danh sách lab

| Thư mục | Chủ đề | Cách chạy | Cổng |
|---|---|---|---|
| `sql-lab` | SQL Injection ở form đăng nhập ([hướng dẫn](sql-lab/README.md)) | compose | 8080, 3306 |
| `sql-injection-lab` | SQL Injection | compose | 8080, 3306 |
| `sql_injection_lab` | SQL Injection: bản đang chạy đã dùng prepared statement, bản lỗi ở `app/index.php.bk` | compose | 8080 |
| `blind-sql-lab` | Blind SQL Injection, danh sách nhân viên | compose | 8081 |
| `lab-blind-sql` | Blind SQL Injection, bảng lương ([giải thích mã nguồn](lab-blind-sql/README.md)) | compose | 80 |
| `php-security-lab` | Ứng dụng PHP nhiều chức năng: đăng nhập, bài viết, người dùng, upload | compose | 8080 |
| `host-checker/command-injection-lab` | Command injection qua công cụ ping | compose | 8080 |
| `command-injection-lab/basic-commaninjection-lab` | Command injection cơ bản | Dockerfile | tự chọn |
| `command-injection-lab/commandinjection-lab` | Vượt danh sách lệnh cho phép | Dockerfile | tự chọn |
| `command-injection-lab/demo-command` | Đọc file tuỳ ý qua lệnh `cat` | Dockerfile | tự chọn |
| `crackmapexec-lab` | Tạo 50 máy chủ SMB để luyện CrackMapExec ([hướng dẫn](crackmapexec-lab/README.md)) | script | – |

## Chạy

```bash
# Lab có docker-compose.yml
cd sql-lab && docker compose up -d --build

# Lab chỉ có Dockerfile
cd command-injection-lab/basic-commaninjection-lab
docker build -t cmdi-basic . && docker run --rm -p 8080:80 cmdi-basic
```

- Nhiều lab dùng chung cổng 8080, nên chạy từng lab một.
- Trước khi chạy `create_smb_containers.sh`, sửa đường dẫn `/path/to/shared/...` trong script.
- File `.bk` là các phiên bản cũ của mã nguồn.

> Các lab cố ý có lỗ hổng, và `php-security-lab/web/uploads/` có sẵn web shell mẫu. Chỉ chạy trong mạng lab.
