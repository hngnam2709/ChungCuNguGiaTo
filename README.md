# Chung Cư Ngư Gia Tộ

Web game điều tra SQL bằng tiếng Việt. Vụ án 01 là **Hai Ban Công**. Bản nháp hiện tại chơi được từ menu đến lúc ký kết luận, có hai kết cục và điểm lưu trước khi ký.

## Mở bản chơi thử bằng PowerShell

```powershell
npm ci
npm run dev
```

Mở địa chỉ `Local` mà Vite in trong terminal, thường là `http://127.0.0.1:5173`. Để dùng lại lượt chơi, mở đúng địa chỉ và cổng cũ rồi chọn **Tiếp tục**. Bản lưu IndexedDB thuộc trình duyệt đang dùng.

**Bắt đầu** mở cảnh dẫn chuyện trước khi giao hai đầu mối. Nếu đã có bản lưu, chọn **Xem lời mở đầu** ở menu để xem lại cảnh mà vẫn giữ tiến độ điều tra.

Theo **Việc cần làm** để tiếp tục đầu mối hiện tại. Bạn có thể bắt đầu ở xưởng in hoặc hợp tác xã. Laptop liệt kê các nguồn đã được cấp. Sổ vật chứng có thẻ **Bản ghi và đoạn phim** để mở lại những gì đã ghim.

## Kiểm tra và build

```powershell
npm run typecheck
npm test
npm run build
$env:PLAYWRIGHT_BROWSERS_PATH = Join-Path (Get-Location) '.toolchain-cache/playwright'
# Nếu chưa có Chromium trong cache trên, chạy npm exec -- playwright install chromium.
npm run test:e2e
npm run preview
```

`dist/` là thư mục tĩnh để phục vụ qua HTTP. Worker và SQLite WASM được đóng gói cùng bản build. Khi thử bản build, cổng preview có vùng lưu riêng với cổng dev.

- [Tiến độ](docs/PROGRESS.md)
- [Thiết kế và hợp đồng dữ liệu](docs/DESIGN.md)
- [Kiểm thử và thay ảnh](docs/QA.md)
- [Công cụ cục bộ](docs/TOOLCHAIN.md)
