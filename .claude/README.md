# Thư mục `.claude/`

Thư mục này dùng để lưu toàn bộ tùy biến theo repo cho Claude/OpenCode hoặc các assistant tương tự.

Mục tiêu là để khi clone dự án sang máy khác, team vẫn có thể:

- đọc và hiểu workflow cũ
- tái sử dụng command và skill nội bộ
- chia sẻ cùng một chuẩn làm việc giữa các thành viên

## Nên đặt gì trong đây

- `settings.json`: cấu hình theo project
- `commands/`: custom slash command của team
- `skills/`: custom skill của team
- `hooks.json`: hook tự động hóa
- `mcp.json`: cấu hình MCP server

## Quy ước đề xuất

- những gì mang tính workflow của team thì nên commit vào repo
- những gì là bí mật như API key, token, secret thì không commit
- nếu chưa có file thật, nên để `*.example.*` làm mẫu trước

## Tài liệu liên quan

- `README.md`
- `docs/ai-assistant-reference.md`
- `.claude/commands/README.md`
- `.claude/skills/README.md`
