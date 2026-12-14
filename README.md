<<<<<<< HEAD
=======
# EasyEDA_pro_CLI
>>>>>>> 9344bc73b4b3c4ca9a90dc5429454b82847a69c1
# EasyEDA Pro AI — Codex & MCP

![Platform](https://img.shields.io/badge/Platform-Windows%2011-blue)
![EasyEDA](https://img.shields.io/badge/EasyEDA%20Pro-4.1.128-green)
![MCP](https://img.shields.io/badge/MCP-STDIO-orange)

## Giới thiệu

Bộ tài liệu hướng dẫn tích hợp AI (Codex CLI) với EasyEDA Pro Desktop thông qua Model Context Protocol (MCP), hỗ trợ quy trình thiết kế mạch điện tử từ phân tích yêu cầu, tra cứu API, xây dựng sơ đồ nguyên lý (Schematic), bố trí PCB đến kiểm tra thiết kế.

Repository này là tài liệu hướng dẫn thực hành, không phải mã nguồn chính thức của EasyEDA hoặc OpenAI.

## Kiến trúc kết nối

```mermaid
flowchart TD
    A[Codex CLI] <-->|MCP STDIO| B[EasyEDA Client CLI]
    B <-->|Local Bridge| C[EasyEDA Pro Desktop]
    C --> D[Schematic]
    C --> E[PCB Layout]
    C --> F[DRC và xuất file]
```

## Cấu trúc repository

```text
EasyEDA_AI/
├── README.md       # Giới thiệu và hướng dẫn nhanh
├── file_setup.md   # Cài đặt và cấu hình kết nối
└── Use.md          # Quy trình sử dụng và prompt mẫu
```

| Tài liệu | Nội dung |
|---|---|
| [file_setup.md](./file_setup.md) | Link tải, cài đặt, kiểm tra CLI, Bridge, API, MCP và xử lý lỗi. |
| [Use.md](./Use.md) | Khởi động hằng ngày, tổ chức dự án, AGENTS.md, prompt thiết kế và checklist kiểm tra. |

## Môi trường đã kiểm tra

| Thành phần | Phiên bản / trạng thái |
|---|---|
| Hệ điều hành | Windows 11 Pro 64-bit |
| EasyEDA Pro Desktop | 4.1.128 Full Offline |
| CLI / Bridge | 4.1.128.eafc08c8 |
| Codex CLI | 0.177.4 |
| Node.js / npm | 24.19.0 / 11.17.0 |
| MCP | STDIO — connected (3 tools) |

Đây là cấu hình đã kiểm tra, không phải danh sách phiên bản bắt buộc cho mọi máy.

## Cài đặt và kết nối lần đầu

1. Tải [EasyEDA Pro Desktop](https://easyeda.com/page/download) và cài đặt.
2. Cài [Codex CLI](https://developers.openai.com/codex/cli/) nếu chưa có.
3. Mở EasyEDA Pro, sau đó mở PowerShell và kiểm tra:

```powershell
easyeda-pro doctor
easyeda-pro mode query
easyeda-pro session list
```

4. Đăng ký MCP vào Codex (chỉ cần một lần):

```powershell
codex mcp add easyeda -- "D:\App_rrrrr\AI\easyeda-pro\easyeda-pro.exe" --mcp stdio
codex mcp list
```

**Lưu ý:** Thay đường dẫn executable bằng vị trí cài EasyEDA thực tế trên máy của bạn. Nếu MCP đã được đăng ký thì không cần thêm lại.

## Sử dụng hằng ngày

1. Mở EasyEDA Pro và giữ ứng dụng chạy.
2. Mở PowerShell tại thư mục dự án.
3. Chạy `easyeda-pro doctor` và xác nhận `connected: true`, `versionMatch: true`.
4. Chạy `codex` để mở phiên AI mới.
5. Nhập `/mcp` trong giao diện Codex.
6. Kiểm tra kết quả `easyeda: connected (3 tools)` (số công cụ có thể thay đổi theo phiên bản).
7. Gửi prompt dự án và duyệt từng giai đoạn thiết kế.

Không cần khởi chạy HTTP server khi sử dụng STDIO. Không cần chuyển sang Online nếu các chức năng cần thiết khả dụng trong Full Offline.

## Prompt mẫu

```text
Hãy sử dụng MCP EasyEDA để thiết kế dự án LED_TEST_V1.
Nguồn DC 5V, điện trở 330Ω, LED đỏ, đầu nối nguồn 2 chân.
PCB 2 lớp, kích thước 30 × 20 mm.

Trước tiên kiểm tra kết nối, session và tra cứu API.
Tạo dự án mới, không ghi đè dự án cũ.
Thiết kế Schematic và kiểm tra kết nối, cực tính LED.
Dừng để tôi duyệt trước khi chuyển sang PCB.
Sau khi được duyệt, bố trí linh kiện, đi dây và kiểm tra DRC.
Không tự đoán API, không tự chuyển Online, không đặt sản xuất.
Báo cáo các lỗi và thao tác chưa thực hiện được.
```

Xem [Use.md](./Use.md) để biết cách xây dựng prompt tổng và prompt theo từng giai đoạn cho các dự án phức tạp hơn.

## Quy trình thiết kế đề xuất

```mermaid
flowchart TD
    A[Phân tích yêu cầu và datasheet] --> B[Thiết kế Schematic]
    B --> C{Duyệt sơ đồ}
    C -->|Cần sửa| B
    C -->|Đạt| D[Bố trí PCB]
    D --> E[Đi dây và kiểm tra DRC]
    E --> F{Kiểm tra kỹ thuật}
    F -->|Cần sửa| D
    F -->|Đạt| G[Lưu và xuất file sản xuất]
```

## Trạng thái kiểm chứng

- [x] CLI và Local Bridge hoạt động.
- [x] Chế độ Full Offline và Session được nhận diện.
- [x] Truy vấn tài liệu API thành công.
- [x] Đăng ký MCP và kết nối Codex thành công.
- [ ] Kiểm chứng toàn bộ quy trình AI tạo Schematic và PCB hoàn chỉnh.
- [ ] Kiểm chứng sản phẩm PCB ngoài thực tế.

## Lưu ý kỹ thuật

- Sao lưu dự án trước khi AI chỉnh sửa; xác nhận đúng session và đường dẫn.
- Kiểm tra datasheet, pinout, footprint, cực tính, nguồn và netlist.
- DRC không có lỗi không đồng nghĩa mạch hoạt động đúng.
- Không đưa API key, token, thông tin đăng nhập hoặc cấu hình chứa bí mật lên GitHub.
- Các khả năng thiết kế và xuất file phụ thuộc phiên bản API và thư viện hiện có.

## Tài liệu tham khảo

- [EasyEDA Client CLI — GitHub chính thức](https://github.com/easyeda/easyeda-client-cli)
- [Hướng dẫn CLI dành cho AI](https://github.com/easyeda/easyeda-client-cli/blob/main/cli-for-ai.md)
- [EasyEDA Pro Documentation](https://prodocs.easyeda.com/)
- [Codex CLI Documentation](https://developers.openai.com/codex/cli/)
