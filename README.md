# OpenCode / Claude Workspace Reference

Kho tài liệu này dùng để lưu lại cách làm việc với bộ trợ lý AI coding mà team đang dùng, để khi chuyển sang máy khác hoặc onboarding người mới thì chỉ cần mở repo là hiểu ngay:

- đang có những `agent` nào và nên dùng trong trường hợp nào
- đang có những `skill` nào trong môi trường hiện tại
- các `command` và workflow thường dùng để code, review, test, viết docs, làm git
- nên tổ chức thư mục `.claude/` ra sao để portable theo dự án

## Mục tiêu của repo

Repo này không nhằm lưu model hay runtime nội bộ. Thay vào đó, nó đóng vai trò như một bộ tài liệu chuẩn hóa để:

- ghi lại năng lực hiện có của assistant trong môi trường làm việc này
- mô tả workflow thực tế của team dưới dạng dễ đọc và dễ mở rộng
- tạo sẵn khung `.claude/` để sau này bỏ thêm custom command, custom skill, hook, MCP config
- giúp việc chuyển máy hoặc chia sẻ cách làm việc không bị phụ thuộc vào trí nhớ cá nhân

## Nội dung chính

### 1. Tài liệu tổng quan

- `docs/ai-assistant-reference.md`: tài liệu chính, liệt kê agent, skill, command, workflow và giới hạn của mô hình portable này

### 2. Cấu trúc `.claude/`

- `.claude/README.md`: giải thích vai trò của thư mục `.claude/` trong repo
- `.claude/commands/README.md`: quy ước lưu custom slash command của team
- `.claude/skills/README.md`: quy ước lưu custom skill của team
- `.claude/settings.example.json`: mẫu cấu hình theo project
- `.claude/mcp.example.json`: mẫu khai báo MCP server

## Cách dùng trên máy khác

### Trường hợp chỉ cần đọc để hiểu hệ thống

1. Clone repo này.
2. Đọc `README.md`.
3. Đọc tiếp `docs/ai-assistant-reference.md`.
4. Nếu dự án đã có custom command/skill trong `.claude/`, đọc tiếp các thư mục con tương ứng.

### Trường hợp muốn tái sử dụng workflow

1. Cài công cụ tương ứng (`Claude Code`, `OpenCode` hoặc công cụ team đang dùng).
2. Cấu hình tài khoản, API key hoặc quyền truy cập cần thiết.
3. Copy hoặc giữ nguyên thư mục `.claude/` trong repo.
4. Bổ sung command, skill, hook, MCP config riêng của team nếu cần.

## Repo này lưu được gì và không lưu được gì

### Lưu được

- danh mục năng lực của assistant ở thời điểm ghi nhận
- workflow và command thường dùng
- cấu trúc chuẩn để đồng bộ custom skill/command theo repo
- tài liệu onboarding cho máy mới hoặc thành viên mới

### Không lưu được hoàn toàn

- model/runtime nội bộ của nhà cung cấp
- API key, token, secret hoặc credential
- những capability chỉ tồn tại ở host environment mà không nằm trong repo

## Gợi ý mở rộng tiếp theo

Nếu muốn repo này thực sự trở thành “bộ nhớ ngoài” hoàn chỉnh cho cách làm việc của team, nên bổ sung tiếp:

1. các command thật trong `.claude/commands/`
2. các skill thật trong `.claude/skills/`
3. `settings.json` thật của project
4. `mcp.json` thật hoặc bản mẫu sát với hạ tầng team đang dùng
5. tài liệu workflow riêng cho từng nhóm việc như review code, release, localization, build, CI/CD

## Trạng thái hiện tại

Repo này đang được dùng như một “knowledge repo” cho assistant workflow. Các tài liệu đã được viết lại theo hướng:

- có dấu tiếng Việt
- dễ đọc hơn
- rõ ràng giữa khái niệm `agent`, `skill`, `command`, `workflow`
- sẵn sàng để tiếp tục mở rộng bằng file cấu hình và template thực tế
