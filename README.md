<p align="center"><img src="assets/logo.svg" width="120" alt="WinRustVN"></p>
<h1 align="center">WinRustVN</h1>
<p align="center"><b>Thanh tác vụ, trình quản lý tệp, công cụ tìm kiếm và trình quản lý tác vụ cho Windows, viết bằng Rust.</b></p>
<p align="center">
<a href="https://github.com/thuyetabd/WinRustVN/releases"><b>Bản phát hành</b></a> ·
<a href="https://github.com/thuyetabd/WinRustVN/issues">Báo lỗi và góp ý</a> ·
<a href="https://github.com/thuyetabd/WinRustVN/stargazers">Người yêu thích dự án</a> ·
<a href="https://github.com/HuhDept/WinRust">WinRust gốc</a>
</p>

**WinRustVN** là bản Việt hóa của [WinRust](https://github.com/HuhDept/WinRust) do [thuyetabd](https://github.com/thuyetabd) duy trì. Bạn có thể cài riêng từng tiện ích hoặc thay cả thanh tác vụ và màn hình nền. Tên chương trình, lệnh và thư mục cấu hình vẫn dùng tên WinRust để bạn dễ đối chiếu khi thao tác.

[Chọn cách cài](#cai) · [Các thành phần](#plugin) · [Giao diện](#theme) · [Gỡ cài đặt](#go) · [Hiệu năng](#bench) · [Biên dịch](#build) · [Hỗ trợ](#help)

<a id="cai"></a>
## Bắt đầu trên Windows 10 hoặc 11 x64

1. Mở [Releases của WinRustVN](https://github.com/thuyetabd/WinRustVN/releases). Nếu bản phát hành có đính kèm bộ cài, tải tệp thực thi trong mục **Assets**. Nếu mới có mã nguồn, xem [hướng dẫn biên dịch](#build).
2. Chạy bộ cài bằng quyền quản trị. Mở danh sách ngôn ngữ ở góc cửa sổ và chọn **Tiếng Việt** nếu có. Các nhãn tiếng Anh bên dưới giúp bạn đối chiếu khi giao diện chưa được dịch hết.
3. Chọn cách dùng phù hợp trong bảng dưới đây. Nếu cài lâu dài, kiểm tra lại danh sách rồi nhấn **Cài đặt (Install)**.

| Bạn muốn làm gì? | Nên chọn |
|---|---|
| Xem thử thanh tác vụ, menu Start và bảng cài đặt nhanh | Khi chưa cài thành phần nào, chọn **Try for 15 minutes without installing**. Các tiện ích chạy từ thư mục tạm và tự đóng sau 15 phút. |
| Giữ giao diện Windows, thêm vài tiện ích | **Recommended** cài công cụ phân tích ổ đĩa, trình xem ảnh và ứng dụng Cài đặt. |
| Dùng trình quản lý tệp có thẻ cùng thanh tác vụ Windows | Vào **Choose yourself**, chọn riêng `rust-explorer-app`. |
| Thay cả thanh tác vụ và màn hình nền | Vào **Choose yourself**, chọn `topbar` và `rust-explorer`. Đọc trước [cách khôi phục Explorer](#go). |

> [!WARNING]
> `purge` xóa ứng dụng tích hợp cho mọi tài khoản và cả trong ảnh hệ thống. **Gỡ WinRust không thể hoàn tác thao tác này.** Hãy sao lưu trước khi sử dụng.

### Cập nhật và kiểm tra bộ cài

- Để cập nhật thủ công, tải bộ cài mới từ WinRustVN, chạy bằng quyền quản trị rồi chọn **Update…** nếu nút này xuất hiện.
- WinRust gốc có tác vụ `WinRust-update` chạy lúc khởi động và hằng ngày bằng tài khoản SYSTEM. Trước khi dùng tính năng này trên bản Việt hóa, hãy kiểm tra nguồn cập nhật để tránh cài nhầm bản gốc.
- Trên Windows tùy biến đã lược bỏ dịch vụ Windows Search, bộ cài gốc sẽ cảnh báo và bỏ qua bước liên quan.
- Nếu UAC yêu cầu mật khẩu của quản trị viên khác, các thiết lập cá nhân vẫn áp dụng cho người đang đăng nhập.

Bộ cài tự giải nén và một số thành phần thay đổi cách Windows khởi chạy ứng dụng. Phần mềm bảo mật có thể cảnh báo về các hành vi này. Nếu bản phát hành cung cấp mã SHA-256, hãy đối chiếu với kết quả lệnh sau trong PowerShell. Thay tên tệp nếu cần.

```powershell
Get-FileHash .\WinRust.exe -Algorithm SHA256
```

Nếu mã không khớp hoặc chưa xác minh được nguồn tệp, hãy dừng cài đặt. Khi báo lỗi, gửi kèm tên phần mềm bảo mật và nội dung cảnh báo.

<a id="plugin"></a>
## Các thành phần và thay đổi trên Windows

| Thành phần | Chức năng và ảnh hưởng |
|---|---|
| `topbar` | Thanh tác vụ có menu Start, đồng hồ, âm lượng, thông báo và tiện ích CPU/RAM. Có thể căn giữa biểu tượng, ẩn ô tìm kiếm và chỉ hiện cửa sổ thuộc từng màn hình. |
| `rust-explorer` | Quản lý tệp theo thẻ và hiển thị màn hình nền. Hỗ trợ Thùng rác, WSL, OneDrive, thư mục mạng, điện thoại và mở thư mục trong Terminal hoặc VS Code. Cần `topbar`. |
| `rust-explorer-app` | Thêm **WinRust Explorer** vào Start. Chạy độc lập cùng Explorer của Windows. |
| `rust-search` | Tìm tệp trên các ổ NTFS. Khi thay thế Windows Search, tiện ích tắt dịch vụ này, chặn `SearchHost.exe` và ẩn ô tìm kiếm hệ thống. |
| `rtaskmgr-win32` | Chuyển hướng `taskmgr.exe` sang trình quản lý tác vụ WinRust và cài thêm `rs-du`. Có thể xem ứng dụng làm chậm khởi động, kiểm tra cửa sổ bị treo và chọn cấu hình chơi game hoặc làm việc. |
| `wiztree` | Mở **WinRust Disk** từ Start để xem thư mục nào chiếm nhiều dung lượng. |
| `photoview` | Thêm trình xem ảnh vào **Mở bằng**, giữ nguyên ứng dụng mặc định. |
| `wintools` | Chuyển hướng qua IFEO để mở các công cụ WinRust thay cho Notepad, Máy tính, Registry Editor, Event Viewer, Device Manager, Disk Management và Windows Media Player. |
| `rust-settings` | Chỉnh màn hình, âm thanh, nguồn điện, dung lượng ổ đĩa và hình nền. Khi dùng thanh tác vụ WinRust, **Win + I** mở cửa sổ này. |
| `rust-shortcuts` | Tùy chỉnh phím tắt trong **WinRust Shortcuts**. Cấu hình nằm ở `%APPDATA%\WinRust\shortcuts.txt`. |
| `debloat` | Tắt một số dịch vụ chẩn đoán, thu thập dữ liệu, Copilot, Recall, quảng cáo Start và Edge chạy nền. Lưu giá trị cũ để khôi phục khi gỡ. Chỉ dùng qua dòng lệnh. |
| `purge` | Loại bỏ các ứng dụng như Clipchamp, Tin tức, Thời tiết, Teams và Widgets. Chạy riêng `purge.exe` để xem trước danh sách. **Thao tác xóa không thể hoàn tác.** |

### Phím tắt thường dùng

| Phím | Thao tác |
|---|---|
| **Alt + Space** | Mở tìm kiếm. Nhập phép tính như `2+2*2` rồi nhấn Enter để sao chép kết quả. |
| **Win + S** hoặc **Win + Q** | Mở tìm kiếm khi đã bật tích hợp với thanh tác vụ. |
| **Win + R** | Mở hộp chạy lệnh của WinRust khi dùng `topbar` và `rust-search`. Nhấn Tab để hoàn thành đường dẫn hoặc Ctrl + Shift + Enter để chạy với quyền quản trị. |
| **Ctrl + Shift + Esc** | Mở trình quản lý tác vụ đã cài. |
| **Win + Alt + T** | Xếp các cửa sổ cạnh nhau. |
| **F11** hoặc **Ctrl + Y** | Trong Rust Explorer, lần lượt bật toàn màn hình hoặc làm lại thao tác vừa hoàn tác. |

<a id="theme"></a>
## Giao diện

Chọn biểu tượng bánh răng trên thanh tác vụ, mở **Bar settings → Theme**. Giao diện mới áp dụng ngay cho thanh tác vụ, trình quản lý tệp và cửa sổ tìm kiếm.

| Chủ đề | Đặc điểm |
|---|---|
| Normal | Tông xanh Windows 11, thanh tác vụ ở dưới. |
| Terminal | Chữ xanh lá trên nền đen, phông Consolas, góc vuông. |
| Floating dock | Thanh nổi bo tròn ở giữa, tự ẩn khi phóng to cửa sổ. Đưa chuột xuống cạnh dưới để hiện lại. |
| Tiling | Thanh mảnh ở trên, điểm nhấn màu hổ phách, hỗ trợ xếp cửa sổ. |
| White road | Nền trắng ngà với họa tiết tam giác viền vàng. |
| Ruby | Nền đỏ sẫm chuyển sắc, điểm nhấn đỏ ruby. |
| Windows 98 · thử nghiệm | Tông xám và xanh đậm, phông Tahoma, viền nổi cổ điển. |
| Windows 7 · thử nghiệm | Hiệu ứng kính xanh kiểu Aero, chữ trắng. |
| Oxid · thử nghiệm | Thanh nổi và bảng điều khiển có hiệu ứng kính dùng GPU, có thể tắt. Tác giả [@bloodyhill](https://github.com/bloodyhill). |

Trong **Bar settings**, bạn có thể đổi vị trí thanh tác vụ, cỡ biểu tượng và chế độ tự ẩn. Khi đặt thanh ở cạnh trái hoặc phải, thanh chỉ hiện biểu tượng.

- **Tự đổi sáng/tối** — Vào **Saved looks → Follow Windows**, chọn một giao diện cho **Light** và một cho **Dark**. WinRust theo chế độ màu của ứng dụng Windows. Chọn **Use the fixed look** để quay về thiết lập thủ công.
- **Thêm Mist Teal** — Chép hai dòng trong [mẫu Mist Teal](assets/themes/mist-teal.txt) vào cuối `%ProgramData%\WinRust\themes.txt`, lưu dưới dạng UTF-8 rồi chọn **Mist Teal Light** hoặc **Mist Teal Dark** trong **Saved looks**.
- **Làm trong viền xem trước** — Bật **Transparent preview background** để làm trong phần viền khi nhấn Alt + Tab hoặc xem trước cửa sổ. Tùy chọn này độc lập với độ mờ thanh tác vụ.
- **Đồng bộ menu biểu tượng** — Nhấp phải vào vùng trống trên màn hình nền WinRust rồi bật **Use WinRust theme for icon menus**.

Thư mục `%ProgramData%\WinRust` chứa `style.txt` và tệp tùy chọn `windows-looks.txt`. Tệp thứ hai dùng hai dòng `light=<tên giao diện>` và `dark=<tên giao diện>`. Nếu thiếu một dòng hoặc giao diện đã bị xóa, WinRust giữ kiểu cố định.

<details>
<summary><b>Xem ảnh minh họa từ WinRust gốc</b></summary>

![Trình quản lý tệp có thẻ và thanh truy cập nhanh](docs/screenshots/explorer.webp)

![Biểu đồ CPU, RAM, ổ đĩa, mạng và GPU](docs/screenshots/task-manager.webp)

![Cửa sổ cài đặt màn hình, âm thanh, nguồn và mạng](docs/screenshots/settings.webp)

![Trình soạn thảo văn bản có thẻ](docs/screenshots/notepad.webp)

</details>

<a id="go"></a>
## Gỡ cài đặt và khôi phục Explorer

**Nếu mất thanh tác vụ hoặc màn hình nền**, nhấn **Ctrl + Alt + Del → Task Manager → Run new task**, nhập `explorer.exe` rồi nhấn Enter. Mở lại bộ cài và chọn **Remove WinRust**.

Khi Windows vẫn hoạt động bình thường, bạn có thể gỡ theo một trong ba cách sau.

- Mở bộ cài và chọn **Remove WinRust** ngay ở trang đầu.
- Vào **Cài đặt → Ứng dụng → Ứng dụng đã cài đặt → WinRust → Gỡ cài đặt**.
- Để gỡ riêng một thành phần, chạy `plugin-launcher uninstall <plugin>` với quyền quản trị.

Khi gỡ, `rust-explorer` khôi phục cấu hình khởi động dịch vụ và ngưỡng nhóm tiến trình `svchost` đã lưu. Những ứng dụng bị xóa bằng `purge` cần được cài lại riêng.

<a id="bench"></a>
## Hiệu năng tham khảo

Dự án WinRust gốc đo trên một máy chạy Windows 11 IoT Enterprise 10.0.26300, RTX 4060 Laptop và ổ NTFS. Bảng này chưa được đo lại trên WinRustVN.

| Phép đo | Windows | WinRust |
|---|---:|---:|
| Tìm tệp bằng `dir /s` so với chỉ mục có sẵn | 8.340 ms | 45 ms |
| Tìm bằng `Get-ChildItem -Recurse` so với chỉ mục có sẵn | 16.200–28.600 ms | 45 ms |
| Mở thư mục, trung vị 5 lần | 420 ms | 60 ms |
| RAM của giao diện desktop | 366 MB | 46 MB |
| RAM khi tính cả chỉ mục tìm kiếm | 366 MB | 99 MB |
| Kích thước trình quản lý tệp | 3.280 KB | 1.284 KB |
| Kích thước trình quản lý tác vụ | 5.791 KB | 1.186 KB |
| CPU thanh tác vụ khi rảnh, tính trên một nhân | 0,00–0,10% | 0,05–0,10% |
| Sao chép 5.000 tệp nhỏ, khoảng 160 MB | 16,3 giây | 2,3 giây |
| Sao chép một tệp 1 GB | 0,58 giây | 0,60 giây |
| Nén 5.000 tệp thành ZIP | 48,4 giây | 0,75 giây |

Công cụ tìm kiếm dùng chỉ mục MFT đã tạo sẵn, chiếm khoảng 53 MB RAM. Trong khi đó, các lệnh Windows phải quét lại thư mục. Vì vậy, chênh lệch thời gian tìm kiếm chưa tính chi phí tạo chỉ mục. Explorer vẫn chạy trong lúc đo nên mức RAM thực tế tiết kiệm được còn tùy cấu hình.

<details>
<summary><b>Tải nền trước và sau khi tối ưu ở phiên bản 0.5.7</b></summary>

Đo trong 60 giây khi máy rảnh. Mỗi cột ghi giá trị trước → sau. Thời gian CPU tính bằng mili giây mỗi giây.

| Tiến trình | CPU (ms/s) | RAM riêng (MB) | Số handle đang mở |
|---|---:|---:|---:|
| topbar | 6,3 → 0,5 | 9,2 → 7,7 | 459 → 426 |
| rs-launcher khi ẩn | 6,3 → 0 | 12,7 → 1,4 | 800 → 110 |
| rs-shell | 2,1 → 0 | 1,2 → 1,3 | 95 → 102 |
| rs | 0 → 0,26 | 59,6 → 56,7 | 70 → 70 |

Thanh tác vụ theo dõi sự kiện cửa sổ và tái sử dụng nền đã vẽ. Trình khởi chạy ngừng quét toàn bộ tiến trình mỗi hai giây. Phép đo CPU ở bảng trên dùng phương pháp khác.

</details>

<a id="build"></a>
## Dành cho lập trình viên

### Biên dịch và kiểm thử

Cần Windows x64 và Rust stable 1.88 trở lên với bộ công cụ MSVC. Đóng bộ cài đang chạy rồi mở PowerShell tại thư mục gốc của mã nguồn.

```powershell
powershell -ExecutionPolicy Bypass -File scripts\build-all.ps1
cargo test --workspace
cargo test --manifest-path plugins\rust-search\Cargo.toml
```

Bộ cài sau khi biên dịch nằm tại `target\release\plugin-launcher.exe`. Riêng `rust-search` được biên dịch riêng vì cần `panic = "unwind"`.

| Tệp trong `scripts\` | Công dụng |
|---|---|
| `build-all.ps1` | Biên dịch plugin, đưa vào `payload\` rồi tạo bộ cài. |
| `build-plugins.ps1` | Chỉ biên dịch các plugin. |
| `update-plugin.ps1 <plugin>` | Biên dịch và cài lại một plugin, có yêu cầu UAC. |
| `user-mode.ps1`, `dev-update.ps1` | Chạy thử các thành phần từ `%LOCALAPPDATA%` cùng Explorer mà không cần quyền quản trị. |
| `check.ps1` | Chạy Clippy và kiểm thử. Xem thêm [AGENTS.md](AGENTS.md). |
| `bench.ps1` | Đo hiệu năng tìm kiếm và trình quản lý tác vụ. |
| `publish.ps1`, `release.ps1` | Tạo commit, đẩy thay đổi và phát hành. Kiểm tra kho đích trước khi chạy. |

### Dòng lệnh

Mở terminal có quyền quản trị tại thư mục chứa bộ cài vừa biên dịch. Xem danh sách thành phần và kiểm tra trước kế hoạch cài đặt bằng hai lệnh sau.

```powershell
.\plugin-launcher.exe list
.\plugin-launcher.exe install rust-explorer topbar --dry-run --json
```

Kết quả JSON chứa mảng `components`. Mỗi mục có thứ tự `order` bắt đầu từ 1, tên `name` và cảnh báo `warning`. Trình cài đặt xử lý `topbar` trước `rust-explorer` dù bạn nhập theo thứ tự ngược lại.

| Tham số sau `.\plugin-launcher.exe` | Tác dụng |
|---|---|
| `try 15` | Dùng thử trong 15 phút. |
| `install <plugin> --yes` | Cài một hoặc nhiều thành phần cách nhau bằng dấu cách. Bỏ `--yes` để chỉ xem cảnh báo. |
| `install all rust-explorer --yes` | Cài nhóm mặc định và thêm trình quản lý tệp thay thế. |
| `update <plugin>` hoặc `update all` | Cài lại từ `payload\` của bản biên dịch cục bộ. |
| `uninstall <plugin>` | Gỡ một thành phần. |
| `rollback --yes` | Gỡ toàn bộ thành phần có thể hoàn tác. |
| `autoupdate` | Kiểm tra cập nhật ngay. |

Thay `<plugin>` bằng tên trong bảng thành phần. Khi một plugin gặp lỗi, bộ cài tiếp tục xử lý các mục còn lại. Mã thoát `0` nghĩa là thành công, `1` là có lỗi và `2` là sai tham số hoặc thiếu `--yes`. Nhật ký nằm ở `%ProgramData%\plugin-launcher\install.log`.

### Cấu trúc mã nguồn

```mermaid
flowchart TD
  installer["Bộ cài WinRust"]

  subgraph shell["Giao diện Windows"]
    topbar["topbar"]
    reshell["ReShell"]
    explorer["rust-explorer"]
    rsshell["rs-shell"]
    search["rust-search"]
    launcher["rs-launcher"]
  end

  subgraph tools["Ứng dụng và công cụ"]
    taskmgr["rtaskmgr-win32"]
    rsdu["rs-du"]
    wintools["wintools"]
    settings["rust-settings"]
    shortcuts["rust-shortcuts"]
  end

  installer --> topbar
  installer --> explorer
  installer --> search
  installer --> taskmgr
  installer --> wintools
  installer --> settings
  installer --> shortcuts

  topbar --> reshell
  topbar --> rsdu
  explorer --> rsshell
  search --> launcher
  taskmgr --> rsdu
```

- `src/main.rs` khai báo danh sách `PLUGINS`. Giao diện trong `src/ui.rs` và dòng lệnh trong `src/cli.rs` dùng chung các hàm cài và gỡ ở `src/install/`.
- `common/` chứa mã dùng chung cho ngôn ngữ, bảng màu, đọc kết quả `reg.exe` và chỉ mục MFT trên NTFS.
- `plugins/` chứa mã nguồn từng plugin. `ReShell/` xử lý phím tắt desktop và hỗ trợ khôi phục khi thanh tác vụ gặp sự cố.
- `payload.txt` liệt kê tệp thực thi cần đóng gói. Thư mục `payload/` chứa kết quả biên dịch và không được đưa vào Git.

### Đóng góp bản dịch và plugin

Khi sửa bản dịch, tìm chuỗi trong các macro `t!` và `tf!`. Giữ nguyên biến định dạng, phím tắt và tên lệnh. Kiểm tra dấu tiếng Việt và độ dài nhãn trên cửa sổ thực tế.

Để thêm plugin, tạo crate trong `plugins/<tên>`, đăng ký ở `members` trong `Cargo.toml` và thêm tệp thực thi vào `payload.txt`. Viết hàm cài và gỡ trong `src/install/<tên>.rs`, khai báo mô-đun ở `src/install/mod.rs` rồi đăng ký trong `PLUGINS`. Lưu cấu hình ban đầu trước mỗi thay đổi để có thể khôi phục khi gỡ.

### Tương thích với màn hình nền Windows

Nếu ứng dụng hình nền hoặc sắp xếp biểu tượng cần desktop của Explorer, hãy xem [chế độ màn hình nền gốc](docs/native-desktop.md). Windows tiếp tục quản lý biểu tượng và menu, còn thanh tác vụ cùng các tiện ích WinRust vẫn hoạt động.

### WinRust Store

Mỗi dự án tự lưu `winrust.toml`, ảnh minh họa và tệp tải xuống. WinRust quản lý danh mục đã duyệt và mã băm tệp. Ứng dụng từ Store chạy với quyền người dùng thông thường. Xem [đặc tả Store](docs/store.md) và [tệp cấu hình mẫu](docs/examples/winrust.toml).

<a id="help"></a>
## Hỗ trợ WinRustVN

Khi [báo lỗi hoặc góp ý cho WinRustVN](https://github.com/thuyetabd/WinRustVN/issues), hãy ghi phiên bản Windows, phiên bản WinRustVN, plugin đang bật và các bước tái hiện. Với lỗi dịch, hãy gửi ảnh chụp vị trí hiển thị, câu hiện tại và cách diễn đạt bạn đề xuất. Nhớ che thông tin cá nhân trong ảnh và nhật ký.

Bạn cũng có thể [gửi thay đổi](https://github.com/thuyetabd/WinRustVN/pulls) hoặc nhấn **Star** trên [trang WinRustVN](https://github.com/thuyetabd/WinRustVN) để ủng hộ dự án.

Cảm ơn [HuhDept và những người đóng góp cho WinRust](https://github.com/HuhDept/WinRust/graphs/contributors) cùng [cộng đồng WinRustVN](https://github.com/thuyetabd/WinRustVN/graphs/contributors).

## Giấy phép

Bạn có thể sử dụng dự án theo một trong hai giấy phép [MIT](LICENSE-MIT) hoặc [Apache 2.0](LICENSE-APACHE).
