# AI Assistant Reference

## Mục đích

Tài liệu này là bản mô tả đầy đủ về hệ sinh thái assistant đang được dùng cùng repo hiện tại. Mục tiêu là giúp bạn hoặc thành viên khác:

- đọc repo là hiểu assistant có thể làm gì
- phân biệt rõ `agent`, `skill`, `command`, `workflow`
- biết khi nào nên gọi loại năng lực nào
- biết cần lưu gì trong repo để mang sang máy khác vẫn tái sử dụng được

## 1. Khái niệm cốt lõi

### Assistant chính

Đây là lớp điều phối trung tâm: đọc yêu cầu, khám phá codebase, chỉnh sửa file, chạy lệnh, tổng hợp kết quả và quyết định khi nào cần gọi agent hoặc skill chuyên biệt.

### Agent

`Agent` là các chuyên gia con được gọi ra để xử lý từng kiểu công việc chuyên sâu. Ví dụ: research, test, review, debug, design, planning.

### Skill

`Skill` là bộ hướng dẫn đóng gói theo chủ đề. Có thể hiểu skill như “ngữ cảnh chuyên môn” được nạp động khi phù hợp với bài toán.

### Command / Workflow

`Command` là cách gọi nhanh một kiểu công việc thường dùng. `Workflow` là chuỗi command hoặc thao tác được lặp lại nhiều lần cho một mục tiêu cụ thể như làm feature, sửa bug, cập nhật docs hoặc tạo PR.

## 2. Danh sách agent hiện có

Các subagent hiện có trong môi trường này:

| Agent | Vai trò chính | Khi nên dùng |
|---|---|---|
| `general` | Xử lý tác vụ tổng quát nhiều bước | Khi cần một agent làm việc độc lập nhưng không quá chuyên biệt |
| `explore` | Khám phá codebase nhanh | Khi cần tìm file, class, keyword, luồng xử lý |
| `ui-ux-developer` | Chuyển thiết kế thành mã UI | Khi đã có wireframe, mockup, screenshot |
| `ui-ux-designer` | Đánh giá và đề xuất UI/UX | Khi muốn audit giao diện hoặc lên hướng thiết kế |
| `tester` | Chạy test và xác minh chất lượng | Khi cần kiểm thử sau thay đổi |
| `system-architecture` | Phân tích kiến trúc | Khi cần thiết kế hoặc đánh giá kiến trúc kỹ thuật |
| `researcher` | Nghiên cứu công nghệ và tài liệu | Khi cần tổng hợp best practices hoặc lựa chọn giải pháp |
| `project-manager` | Điều phối ở mức cao | Khi cần chia việc hoặc theo dõi đầu việc phức tạp |
| `planner` | Lập kế hoạch triển khai | Khi chưa muốn code ngay mà cần phương án rõ ràng |
| `planner-researcher` | Vừa nghiên cứu vừa lập kế hoạch | Khi bài toán cần cả khảo sát lẫn thiết kế giải pháp |
| `git-manager` | Hỗ trợ workflow git | Khi cần stage, commit, push theo quy trình an toàn |
| `docs-manager` | Quản lý và cập nhật tài liệu | Khi code thay đổi kéo theo docs cần đồng bộ |
| `debugger` | Điều tra lỗi phức tạp | Khi lỗi khó tái hiện, liên quan CI/CD hoặc performance |
| `code-reviewer` | Review code | Khi cần một vòng phản biện kỹ thuật trước khi chốt |

### Cách chọn agent nhanh

- Muốn hiểu repo nhanh: dùng `explore`
- Muốn lên kế hoạch trước: dùng `planner`
- Muốn research công nghệ: dùng `researcher`
- Muốn review thay đổi: dùng `code-reviewer`
- Muốn kiểm thử: dùng `tester`
- Muốn điều tra lỗi khó: dùng `debugger`
- Muốn làm giao diện: dùng `ui-ux-designer` hoặc `ui-ux-developer`

## 3. Danh sách skill đang được hỗ trợ

Đây là các skill đang có trong môi trường hiện tại. Chúng không nhất thiết đều nằm trong repo này, nhưng là inventory quan trọng để hiểu assistant đang có “vốn nghề” gì.

### Core workflow

- `code-review`
- `vietnamese-coder`
- `quick-debug`
- `doc-gen`
- `security-check`
- `planning`
- `research`
- `Debugging`
- `Problem-Solving Techniques`

### Frontend / UI / design

- `web-frameworks`
- `ui-ux-pro-max`
- `ui-styling`
- `frontend-dev-guidelines`
- `frontend-design`
- `frontend-design-pro`
- `aesthetic`
- `threejs`

### TheOne / mobile / game stack

- `theone-unity-standards`
- `theone-react-native-standards`
- `theone-cocos-standards`
- `mobile-development`

### Backend / auth / database / infra

- `backend-development`
- `better-auth`
- `payment-integration`
- `databases`
- `devops`

### Documentation / platform / repo tooling

- `claude-code`
- `docs-seeker`
- `github-pr-review`
- `repomix`
- `template-skill`
- `skill-creator`

### MCP / multimodal / media / office documents

- `mcp-management`
- `mcp-builder`
- `chrome-devtools`
- `ai-multimodal`
- `media-processing`
- `xlsx`
- `pdf`
- `pptx`
- `docx`

### Commerce / external platform

- `shopify`

## 4. Các nhóm command và workflow thường dùng

Trong quá trình làm việc, assistant thường được gọi theo hai kiểu:

- gọi trực tiếp bằng prompt, ví dụ: `claude "giải thích cấu trúc project này"`
- gọi qua slash command/workflow, ví dụ: `/plan`, `/fix`, `/test`, `/docs`, `/git`, `/design`

### Nhóm command phổ biến

| Nhóm | Ví dụ | Mục tiêu |
|---|---|---|
| Planning | `/plan implement feature X` | Lập kế hoạch trước khi code |
| Build feature | `/cook implement feature X` | Triển khai feature end-to-end |
| Bug fixing | `/fix:fast`, `/fix:hard`, `/debug` | Sửa lỗi nhanh hoặc debug sâu |
| Testing | `/test`, `/fix:test` | Chạy test và sửa test fail |
| Docs | `/docs:init`, `/docs:update` | Khởi tạo hoặc cập nhật tài liệu |
| Git | `/git:cm`, `/git:cp`, `/git:pr` | Commit, push, tạo pull request |
| Design | `/design:fast`, `/design:good` | Thiết kế hoặc cải thiện UI/UX |
| Bootstrap | `/bootstrap:auto` | Khởi tạo dự án hoặc scaffold |
| Skill management | `/skill:create`, `/skill:optimize` | Tạo hoặc tối ưu skill |

### Workflow mẫu cho một feature

```bash
/plan implement feature A
/cook implement feature A
/test
/docs:update
/git:cm
```

### Workflow mẫu cho sửa lỗi

```bash
/fix:fast login button not working
/test
/git:cm
```

### Workflow mẫu cho nghiên cứu trước khi làm

```bash
/plan compare approach A vs B
claude "research best practice for feature X"
/cook implement selected approach
```

## 5. Cấu trúc portable nên có trong repo

Nếu muốn khi sang máy khác vẫn giữ được cách làm việc cũ, nên đưa các tùy biến theo dự án vào repo theo cấu trúc sau:

```text
.claude/
  README.md
  settings.json
  commands/
  skills/
  hooks.json
  mcp.json
```

### Ý nghĩa từng phần

- `settings.json`: cấu hình theo project
- `commands/`: nơi đặt custom slash command của team
- `skills/`: nơi đặt custom skill của team
- `hooks.json`: nơi tự động hóa theo sự kiện
- `mcp.json`: nơi định nghĩa kết nối tới công cụ bên ngoài như GitHub, Jira, database

## 6. Những gì repo này giúp được khi đổi máy

### Giúp được

- hiểu nhanh cách assistant đang được dùng
- hiểu inventory agent và skill hiện có
- hiểu command nào thường dùng cho từng nhóm việc
- có sẵn khung `.claude/` để team mở rộng tiếp

### Không thể thay thế hoàn toàn

- cài đặt công cụ runtime thực tế
- đăng nhập tài khoản, API key, token và credential
- các capability chỉ tồn tại trong host environment mà không được commit vào repo

## 7. Checklist khi chuyển sang máy mới

1. Clone repo này.
2. Đọc `README.md`.
3. Đọc `docs/ai-assistant-reference.md`.
4. Cài công cụ AI coding mà team đang dùng.
5. Thiết lập API key hoặc đăng nhập.
6. Kiểm tra thư mục `.claude/` và bổ sung file thật nếu team đã chuẩn hóa.
7. Test lại một workflow đơn giản như đọc repo, chạy lệnh khám phá hoặc cập nhật docs.

## 8. Hướng mở rộng đề xuất

Để repo này không chỉ “để đọc” mà còn “dùng được ngay”, nên bổ sung tiếp:

1. `settings.json` thật cho project
2. ít nhất một custom command thật trong `.claude/commands/`
3. ít nhất một custom skill thật trong `.claude/skills/`
4. file `hooks.json` nếu team có automation cố định
5. file `mcp.json` hoặc `mcp.example.json` sát với hạ tầng đang dùng
