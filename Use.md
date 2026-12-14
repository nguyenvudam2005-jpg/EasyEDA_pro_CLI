# HƯỚNG DẪN SỬ DỤNG AI VỚI EASYEDA PRO

> Windows 11 · EasyEDA Pro 4.1.128 Full Offline · Codex CLI 0.177.4 · MCP STDIO
>
> Điều kiện: đã hoàn thành `file_setup.md`. Kết nối MCP đã được xác nhận trên máy; khả năng thiết kế hoàn chỉnh vẫn cần kiểm thử.

## PHẦN 1 — BẬT VÀ SỬ DỤNG HẰNG NGÀY

### Bước 1. Mở EasyEDA Pro

Mở ứng dụng như bình thường hoặc chạy trong PowerShell:

```powershell
Start-Process 'D:\App_rrrrr\AI\easyeda-pro\easyeda-pro.exe'
```

Chờ giao diện mở hoàn toàn. Giữ Full Offline. Nếu sửa dự án cũ, lưu và tạo bản sao trước. Nếu tạo dự án mới, có thể để cửa sổ trống.

### Bước 2. Mở PowerShell và vào thư mục dự án

Ví dụ tạo thư mục làm việc riêng (đổi tên theo dự án):

```powershell
New-Item -ItemType Directory -Force 'D:\Job\EasyEDA_AI\LED_TEST'
Set-Location 'D:\Job\EasyEDA_AI\LED_TEST'
```

Thư mục này dùng lưu yêu cầu, datasheet, báo cáo và file dự án nếu định dạng lưu hỗ trợ. Nó không tự trở thành project EasyEDA.

### Bước 3. Kiểm tra EasyEDA

Chạy từng lệnh, chờ kết quả rồi chạy lệnh tiếp theo:

```powershell
easyeda-pro doctor
```

Cần thấy `ok: true`, `connected: true`, `versionMatch: true`, `resultChannel: true`.

```powershell
easyeda-pro mode query
```

Cần thấy `mode: OFFLINE` nếu muốn giữ Full Offline.

```powershell
easyeda-pro session list
```

Kiểm tra `status: alive`, tên cửa sổ và đường dẫn dự án. `path: null` không phải lỗi, nhưng chưa xác định được đường dẫn dự án. Nếu có nhiều session, yêu cầu AI chọn đúng session trước khi sửa.

### Bước 4. Bật Codex

```powershell
codex
```

Nếu muốn đổi mức suy luận, dùng `/model` trong Codex và chọn mức phù hợp. Không cần đăng ký MCP lại mỗi lần mở máy.

### Bước 5. Kiểm tra MCP trong Codex

Nhập trong giao diện chat Codex (không phải PowerShell):

```text
/mcp
```

Kết quả đã thấy trên máy:

```text
easyeda: connected (3 tools)
```

Xem chi tiết công cụ nếu cần:

```text
/mcp verbose
```

Codex tự khởi chạy MCP STDIO theo cấu hình. Không cần mở thêm server HTTP, chạy `easyeda-pro --mcp stdio` thủ công hay bật Node.js riêng.

### Bước 6. Kiểm tra AI thực sự gọi được MCP

Dán prompt sau vào chat Codex:

```text
Sử dụng trực tiếp MCP easyeda để kiểm tra kết nối, phiên bản, chế độ
hoạt động, session và truy vấn API createBoard. Liệt kê công cụ đã gọi
và kết quả thực tế. Chỉ đọc, không tạo hoặc sửa dự án. Nếu MCP lỗi,
báo lỗi cụ thể, không âm thầm chuyển sang PowerShell.
```

Chỉ tiếp tục khi AI gọi công cụ thành công. Trạng thái connected mới xác nhận kết nối, không chứng minh mọi API thiết kế đều hoạt động.

### Bước 7. Gửi yêu cầu thiết kế

Dùng prompt tổng ở phần 3 hoặc bài thử phần 4. Quan sát EasyEDA và kết quả công cụ. Nếu Codex yêu cầu quyền, đọc nội dung trước khi cấp. Không cấp quyền thao tác phá hủy một cách tự động.

### Bước 8. Lưu và kết thúc

Yêu cầu AI báo tên project, session, đường dẫn lưu, những việc đã làm và chưa làm. Kiểm tra trực tiếp trong EasyEDA, lưu dự án bằng giao diện nếu cần. Thoát Codex bằng Ctrl+C khi đã hoàn thành, sau đó đóng EasyEDA. Lần sau thực hiện lại từ bước 1, không cần cài lại MCP.

## PHẦN 2 — CHUẨN BỊ MỘT DỰ ÁN THỰC TẾ

Cấu trúc đề xuất (không bắt buộc):

```text
Ten_Du_An/
├── AGENTS.md           # Quy tắc làm việc của Codex
├── REQUIREMENTS.md     # Yêu cầu phần cứng, pinout, nguồn
├── Datasheets/         # Datasheet và sơ đồ tham khảo
├── EasyEDA/            # File thiết kế nếu lưu được tại đây
├── Reports/            # Báo cáo netlist, DRC, lỗi
└── Export/             # Gerber, BOM, file lắp ráp
```

Trong REQUIREMENTS.md, ghi rõ mục tiêu, linh kiện, điện áp/dòng, bảng chân, giao thức, kích thước cơ khí, số lớp, yêu cầu đầu nối và các thông số chưa quyết định. Đính kèm datasheet hoặc đường dẫn đáng tin cậy. Không yêu cầu AI tự suy đoán pinout.

Mẫu AGENTS.md (copy vào file ở thư mục gốc dự án):

```markdown
# Quy tắc thiết kế EasyEDA
- Dùng MCP easyeda trực tiếp, tra API trước khi gọi.
- Giữ Full Offline; không tự đổi chế độ.
- Xác định đúng session và dự án; không ghi đè bản gốc.
- Xác minh datasheet, pinout, symbol, footprint và netlist.
- Không đoán UUID, API, đơn vị, thông số nguồn hay chân linh kiện.
- Chờ duyệt schematic trước PCB; chờ duyệt PCB trước xuất sản xuất.
- Kiểm tra lại dữ liệu sau thao tác; báo lỗi và giới hạn thực tế.
- Không tự đặt hàng, xóa dự án hoặc bỏ qua lỗi DRC.
```

## PHẦN 3 — CÁCH VIẾT PROMPT CHO DỰ ÁN

Một prompt tốt cần có: mục tiêu → thông số → kết nối → yêu cầu PCB → quy trình → giới hạn → tiêu chí nghiệm thu. Thông số chưa biết ghi CHƯA XÁC ĐỊNH, không để AI tự quyết định các vấn đề quan trọng.

### 3.1. Prompt tổng (copy và thay nội dung trong ngoặc vuông)

```text
# VAI TRÒ
Bạn là kỹ sư thiết kế mạch điện tử. Sử dụng MCP EasyEDA để thao tác
trực tiếp trên EasyEDA Pro, không chỉ đưa hướng dẫn bằng văn bản.

# DỰ ÁN
Tên: [tên dự án]
Mục tiêu: [chức năng của board]
Loại công việc: [tạo mới / sửa bản sao dự án hiện có]
Session mục tiêu: [tên hoặc ID nếu biết]
Tài liệu đầu vào: [REQUIREMENTS.md, datasheet, sơ đồ, bảng chân]

# PHẦN CỨNG
Vi điều khiển: [model chính xác]
Nguồn đầu vào: [điện áp, dòng, loại nguồn]
Nguồn đầu ra: [điện áp, dòng tải từng rail]
Linh kiện: [model, số lượng, package nếu biết]
Giao tiếp: [UART, CAN, I2C, SPI...]
Bảng kết nối: [chân nguồn, tín hiệu, GND, net]
Bảo vệ: [đảo cực, quá dòng, ESD... nếu cần]

# PCB
Kích thước: [mm]
Số lớp: [2/4/...]
Vị trí đầu nối, lỗ bắt vít: [yêu cầu cơ khí]
Độ rộng trace và clearance: [theo dòng tải và quy tắc sản xuất]
Yêu cầu bố trí: [nguồn, tín hiệu, công suất, vùng nhiễu]

# QUY TRÌNH
1. Kiểm tra MCP, session, thư viện và tài liệu API.
2. Phân tích yêu cầu; lập bảng linh kiện, nguồn, chân và net.
3. Báo các điểm chưa rõ, đề xuất phương án và chờ tôi duyệt.
4. Tạo schematic, đọc lại kết nối và kiểm tra cực tính.
5. Báo netlist, lỗi và chờ duyệt schematic.
6. Tạo PCB, xác minh footprint, outline và bố trí linh kiện.
7. Đi dây, kiểm tra đường chưa nối, DRC và các yêu cầu cơ khí.
8. Báo cáo kết quả, lưu dự án, chờ duyệt trước khi xuất file sản xuất.

# GIỚI HẠN
Giữ Full Offline. Không đoán API, pinout, footprint hoặc UUID.
Không ghi đè dự án gốc. Nếu thiếu linh kiện hoặc API, dừng và báo rõ.
Không tự đặt hàng PCB. Không coi DRC=0 là mạch chắc chắn hoạt động.

# ĐẦU RA
Báo cáo công cụ đã gọi, thay đổi thực tế, bảng net, lỗi còn lại,
đường dẫn file đã xác minh và các quyết định cần tôi duyệt.
Bắt đầu từ bước 1, chưa tạo mạch cho tới khi yêu cầu được duyệt.
```

### 3.2. Prompt theo từng giai đoạn (gửi lần lượt)

**A — Phân tích:**

```text
Đọc REQUIREMENTS.md và datasheet. Lập bảng BOM, nguồn, pinout,
netlist dự kiến và các điểm còn thiếu. Chưa thay đổi EasyEDA.
```

**B — Tạo schematic:**

```text
Tôi duyệt phương án [ghi rõ]. Dùng MCP tạo schematic trong dự án mới
hoặc bản sao đã xác định. Tra API, kiểm tra symbol và footprint,
nối đúng net đã duyệt. Đọc lại kết nối và báo lỗi. Chưa tạo PCB.
```

**C — Tạo PCB và bố trí:**

```text
Tôi duyệt schematic. Tạo PCB từ netlist đã kiểm tra. Xác minh footprint,
outline, số lớp, lỗ bắt vít và vị trí đầu nối. Bố trí linh kiện theo
phân vùng nguồn/tín hiệu. Báo bố trí và chờ duyệt trước khi đi dây.
```

**D — Đi dây:**

```text
Tôi duyệt bố trí. Đi dây theo netlist và quy tắc đã duyệt. Tính hoặc
xác minh độ rộng trace theo dòng tải. Kiểm tra đường chưa nối, clearance,
DRC. Không tự thay đổi pinout, kích thước hay linh kiện để né lỗi.
```

**E — Kiểm tra:**

```text
Chỉ đọc và kiểm tra schematic/PCB. Đối chiếu datasheet, pin mapping,
nguồn, cực tính, footprint, netlist, kích thước, DRC và đường chưa nối.
Liệt kê lỗi theo mức nghiêm trọng, đề xuất sửa; chưa tự sửa.
```

**F — Sửa và xuất:**

```text
Chỉ sửa các lỗi tôi đã duyệt: [danh sách]. Kiểm tra lại sau sửa.
Sau khi tôi xác nhận PCB đạt yêu cầu, tra API xuất Gerber, BOM và
Pick and Place nếu phù hợp. Xác minh file tồn tại, báo đường dẫn.
Không đặt hàng sản xuất.
```

## PHẦN 4 — BÀI THỬ ĐẦU TIÊN: MẠCH LED 5V

Dán prompt này sau khi MCP đã được kiểm tra:

```text
Dùng MCP EasyEDA tạo dự án thử nghiệm AI_TEST_LED_V1, không sửa dự án cũ.
J1: header 2 chân 2.54 mm, nguồn 5V/GND.
R1: 330 ohm; LED1: LED đỏ 5 mm.
Net: J1.5V -> R1 -> anode LED1; cathode LED1 -> J1.GND.
Xác minh symbol, footprint, cực tính và thư viện Offline.
Tạo schematic, đọc lại netlist và chờ tôi duyệt.
Sau khi duyệt, tạo PCB 2 lớp 30 x 20 mm, trace 0.5 mm,
bố trí linh kiện, đi dây và kiểm tra DRC. Lưu bản thử nghiệm.
Tra API trước khi gọi, không đoán UUID. Nếu thiếu API hoặc linh kiện,
báo rõ. Không chuyển Online, không đặt hàng sản xuất.
```

Dòng LED ước tính (5 - 2)/330 ≈ 9 mA nếu Vf = 2 V; kiểm tra datasheet. Các thông số PCB trên chỉ là đề bài thử, không phải kết quả thực tế.

## PHẦN 5 — VÍ DỤ DỰ ÁN ROBOT: STM32 BLUE PILL UART HUB

```text
Thiết kế board socket STM32F103C8T6 Blue Pill 40 chân cho robot AGV.
UART1 TX/RX, UART3 TX/RX, UART2 chỉ TX; CAN nhận dữ liệu.
Nguồn và đầu nối: xác minh sơ đồ cấp nguồn, dòng tải, mức logic 3.3V.
CAN: đề xuất transceiver phù hợp, xác minh termination theo topology;
không nối CANH/CANL trực tiếp vào MCU.
Xác minh pinout theo CubeMX và datasheet tôi cung cấp, không tự remap.
Xác minh kích thước socket, hướng cắm, khoảng cách hàng chân thực tế.
PCB 2 lớp; kích thước, lỗ bắt vít, độ rộng trace chưa xác định:
đề xuất và chờ tôi duyệt. Đầu tiên lập bảng chân và sơ đồ khối.
Dùng MCP EasyEDA, giữ Offline, tạo schematic sau khi được duyệt.
Chờ duyệt schematic rồi mới PCB; kiểm tra DRC và netlist trước xuất.
```

DMA và FreeRTOS là cấu hình firmware, không được tự thiết lập chỉ bằng PCB. CAN nhận dữ liệu không mặc nhiên đồng nghĩa chế độ listen-only; xác nhận yêu cầu giao thức riêng.

## PHẦN 6 — LỆNH TRA CỨU VÀ XỬ LÝ LỖI

| Lệnh PowerShell | Công dụng |
|---|---|
| `easyeda-pro doctor` | Kiểm tra Bridge |
| `easyeda-pro mode query` | Kiểm tra chế độ |
| `easyeda-pro session list` | Xem session |
| `easyeda-pro --help` | Danh sách lệnh |
| `easyeda-pro open --help` | Tra cách mở project |
| `easyeda-pro doc api --search createBoard` | Tìm API |
| `easyeda-pro doc api --class-name DMT_Board` | Xem nhóm API |
| `easyeda-pro doc api --class-name DMT_Board --method-name createBoard` | Chi tiết hàm |
| `easyeda-pro doc external --help` | API extension |
| `easyeda-pro doc format --help` | Định dạng thiết kế |
| `easyeda-pro format validate --help` | Kiểm tra định dạng file |
| `easyeda-pro invoke --help` | Tra cách gọi hàm |
| `codex mcp list` | Kiểm tra cấu hình MCP |

- Không connected: mở EasyEDA, chạy doctor, mở lại Codex rồi kiểm tra /mcp.
- Không thấy easyeda trong danh sách: kiểm tra `file_setup.md` và đăng ký lại nếu thực sự thiếu.
- PowerShell hiện help hoặc kết quả chậm: chạy từng lệnh; nếu cần thu stdout dùng `| Out-String` theo help của phiên bản này.
- Thiếu thư viện Offline: yêu cầu AI báo linh kiện thiếu và đề xuất nhập thư viện đã kiểm chứng; không tự đổi Online.
- Nhiều session: xác định đúng ID trước khi sửa. Không dùng session abort khi có dữ liệu chưa lưu.
- `invoke` trả `ok:true`: chỉ xác nhận code đã chạy, phải đọc lại trạng thái thiết kế để xác minh thao tác thành công.
- EasyEDA Full Offline không có nghĩa Codex cũng chạy không cần Internet.

## PHẦN 7 — CHECKLIST NGHIỆM THU

- [ ] Đúng dự án, đúng session, có bản sao lưu.
- [ ] Symbol, footprint, pinout, cực tính đúng datasheet.
- [ ] Nguồn, dòng tải, mức logic, bảo vệ phù hợp.
- [ ] Netlist đúng, không còn kết nối thiếu ngoài chủ ý.
- [ ] Outline, lỗ khoan, vị trí đầu nối và kích thước đúng.
- [ ] DRC đạt theo quy tắc sản xuất; kiểm tra điện/nhiệt riêng.
- [ ] Gerber, BOM và file lắp ráp đã được kiểm tra nếu xuất.
- [ ] Duyệt thủ công trước sản xuất.

## TÀI LIỆU THAM KHẢO

- GitHub chính thức: https://github.com/easyeda/easyeda-client-cli
- Tài liệu AI: https://github.com/easyeda/easyeda-client-cli/blob/main/cli-for-ai.md
- EasyEDA Pro: https://prodocs.easyeda.com/
- Cài đặt và đăng ký MCP: `file_setup.md`.

Các prompt là mẫu thực hành, không cam kết mọi thao tác đều có API trong phiên bản Offline. Ưu tiên help tại runtime và kết quả thực tế. Tài liệu này không yêu cầu cài thêm phần mềm.
