# V2ROUTER IDE — Official Releases

Kho này chỉ lưu trữ **bộ cài đặt chính thức (Releases)** và tệp manifest **`latest.json`** phục vụ tự động cập nhật (**Auto-Update**) cho ứng dụng **V2ROUTER IDE**.

## Tải phiên bản mới nhất

Truy cập trang [**Latest Release**](https://github.com/kienlovc/v2router-ide-releases/releases/latest):

| Hệ điều hành | Tệp cài đặt | Tự động cập nhật (Auto-Update) |
| --- | --- | --- |
| **Windows (x64)** | `V2ROUTER-IDE_*_x64-setup.exe` (NSIS · Khuyên dùng) hoặc `*.msi` | Có (cập nhật ngầm không cần UAC với bản NSIS) |
| **macOS (Apple Silicon / Intel)** | `*.dmg` | Có (`.app.tar.gz` + chữ ký Minisign) |
| **Linux (x64)** | `*.AppImage` hoặc `*.deb` | Có với `AppImage` |

## Bảo mật & Xác thực chữ ký số

- Mọi bản cập nhật tự động tải về đều được kiểm tra chữ ký mật mã **Minisign Ed25519** (`.sig`) trước khi chạy trình cài đặt.
- Kiểm tra mã băm toàn vẹn bằng `SHA256SUMS.txt` đi kèm trong mỗi bản phát hành:
  ```powershell
  Get-FileHash .\V2ROUTER-IDE_*_x64-setup.exe -Algorithm SHA256
  ```
- Endpoint cập nhật tự động trong ứng dụng:
  `https://github.com/kienlovc/v2router-ide-releases/releases/latest/download/latest.json`
