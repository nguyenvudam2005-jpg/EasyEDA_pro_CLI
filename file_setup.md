# SETUP — EasyEDA Pro + Codex MCP trên Windows

## 1. Nguồn chính thức
- GitHub (đã bỏ chuyển hướng Facebook): https://github.com/easyeda/easyeda-client-cli
- Tải EasyEDA: https://easyeda.com/page/download
- Hướng dẫn AI: https://github.com/easyeda/easyeda-client-cli/blob/main/cli-for-ai.md
- CLI: https://github.com/easyeda/easyeda-client-cli/blob/main/easyeda-cli.md
- API: https://prodocs.easyeda.com/

README chính thức yêu cầu EasyEDA Pro Desktop từ V4.1.70. CLI được tích hợp trong ứng dụng, không cần clone repo hay npm install CLI riêng. Bản trình duyệt không hỗ trợ bridge/session này.

## 2. Cấu hình đã kiểm tra trên máy

| Thành phần | Kết quả |
|---|---|
| Windows | 11 Pro 64-bit |
| EasyEDA Pro | 4.1.128 Full Offline |
| CLI/Bridge | 4.1.128.eafc08c8 |
| Node / npm | 24.19.0 / 11.17.0 (đã có, không phải yêu cầu riêng của EasyEDA CLI) |
| Codex CLI | 0.177.4 |
| MCP | stdio, connected (3 tools) |

Đường dẫn máy hiện tại: `D:\App_rrrrr\AI\easyeda-pro\easyeda-pro.exe`.

## 3. Cài đặt trên máy mới
1. Tải và cài EasyEDA Pro Desktop từ trang trên; chọn bản phù hợp Windows.
2. Mở ứng dụng, kiểm tra phiên bản trên giao diện. Có thể giữ Full Offline.
3. Nếu chưa có Codex CLI, xem hướng dẫn https://developers.openai.com/codex/cli/ ; nếu dùng npm và đã có Node.js, chạy `npm install -g @openai/codex`, sau đó `codex login`.
4. Không cài lại các thành phần đã hoạt động.

## 4. Kiểm tra trước khi tích hợp
Mở EasyEDA và PowerShell. Chạy từng lệnh, đợi kết quả rồi mới chạy tiếp.

```powershell
where.exe easyeda-pro
codex --version
node --version
npm --version
```

Nếu PATH chưa nhận, dùng đường dẫn thực tế. Ví dụ trên máy hiện tại:

```powershell
$exe = 'D:\App_rrrrr\AI\easyeda-pro\easyeda-pro.exe'
(Get-Item $exe).VersionInfo | Format-List ProductName,ProductVersion,FileVersion
& $exe --help
```

Các lệnh sau đã được kiểm tra trên phiên bản hiện tại:

```powershell
easyeda-pro doctor
easyeda-pro mode query
easyeda-pro session list
easyeda-pro doc api --help
easyeda-pro doc api --search createBoard
easyeda-pro --mcp --help
```

| Lệnh | Kết quả cần kiểm tra |
|---|---|
| doctor | ok, connected, versionMatch, resultChannel đều true |
| mode query | OFFLINE nếu giữ Full Offline |
| session list | status alive; path null có thể là cửa sổ chưa có dự án |
| doc api --search createBoard | DMT_Board, matchedMethods chứa createBoard |
| --mcp --help | hỗ trợ stdio và http |

## 5. Đăng ký MCP vào Codex
Thoát phiên chat Codex CLI cũ nếu đang chạy; giữ EasyEDA mở. Không cần tắt máy.

```powershell
codex mcp list
codex mcp add easyeda -- "D:\App_rrrrr\AI\easyeda-pro\easyeda-pro.exe" --mcp stdio
codex mcp list
```

Nếu đã có easyeda đúng cấu hình thì bỏ qua lệnh add. Trên máy khác thay đường dẫn executable. Status enabled nghĩa là đã đăng ký, chưa chứng minh kết nối runtime. Auth Unsupported không phải lỗi đối với stdio.

Mở phiên Codex mới bằng `codex`, nhập `/mcp` rồi `/mcp verbose` trong giao diện chat. Kết quả thực tế trên máy: `easyeda: connected (3 tools)`.

STDIO được chọn vì hai ứng dụng cùng máy; không cần chạy HTTP server riêng. Không cần mở port 3030.

## 6. Xử lý lỗi
- Không tìm thấy CLI: kiểm tra phiên bản Desktop và đường dẫn exe; dùng đường dẫn tuyệt đối, không vội cài lại.
- Doctor disconnected: mở EasyEDA, chạy lại doctor. Nếu versionMatch false, kiểm tra có nhiều bản cài hay không.
- PowerShell trả kết quả muộn hoặc sau dấu nhắc: đợi kết quả, chạy từng lệnh. Help của phiên bản hiện tại cảnh báo việc capture stdout; thử `easyeda-pro doctor | Out-String` hoặc Start-Process với RedirectStandardOutput nếu cần ghi file.
- Session rỗng: mở cửa sổ thiết kế hoặc dự án thử nghiệm, kiểm tra lại.
- MCP enabled nhưng không connected: mở phiên Codex mới, kiểm tra executable, args, doctor và thông báo khởi tạo MCP. Dùng `codex mcp --help` để tra cú pháp quản lý.
- Nếu cần gỡ riêng cấu hình EasyEDA: `codex mcp remove easyeda` (không gỡ ứng dụng hay dự án). Chỉ thực hiện khi cần.
- Full Offline: nếu thiếu linh kiện hoặc dịch vụ, báo thiếu; không tự đổi chế độ.

## 7. Checklist
- [x] Phiên bản, CLI, Bridge, Offline, Session và truy vấn tài liệu API đã xác nhận.
- [x] Codex nhận diện MCP EasyEDA với 3 tools.
- [ ] Xác minh AI gọi MCP thực tế và nhận kết quả.
- [ ] Thử tạo schematic, PCB, DRC và xuất file trên dự án riêng.

Phạm vi: các kết quả trên lấy từ terminal người dùng đã cung cấp; chưa xác minh thiết kế PCB hoàn chỉnh. Các lệnh EasyEDA có thể thay đổi theo phiên bản; ưu tiên help tại máy hơn ví dụ cũ trong README.
