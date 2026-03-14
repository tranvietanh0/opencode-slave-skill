# AI Assistant Reference

## Muc tieu

Tai lieu nay dong vai tro la "ban do he thong" cho bo tro ly coding dang duoc dung voi repo nay. Muc tieu la de khi sang may khac, chi can doc repo la hieu:

- tro ly co the lam gi
- dang co nhung `agent` nao
- dang co nhung `skill` nao
- workflow/command nao thuong dung
- can dat file tuy bien vao dau neu muon dong bo theo du an

## 1. Tong quan

Bo tro ly hien tai van hanh theo mo hinh:

- `Base assistant`: xu ly yeu cau chinh, doc/sua code, chay lenh, tom tat ket qua
- `Agents`: tac vu chuyen sau cho tung loai cong viec nhu research, test, review, design, git
- `Skills`: bo huong dan dong goi theo chu de, duoc nap khi phu hop
- `Commands/Workflows`: cach goi nhanh cac loai cong viec pho bien

## 2. Agents hien co

Danh sach subagent co san trong moi truong hien tai:

| Agent | Muc dich |
|---|---|
| `general` | Agent tong quat cho tac vu nhieu buoc |
| `explore` | Kham pha codebase nhanh, tim file, tim keyword |
| `ui-ux-developer` | Chuyen mockup/wireframe thanh UI code |
| `ui-ux-designer` | Phan tich va thiet ke UI/UX, design system |
| `tester` | Chay test, validate build, kiem tra chat luong |
| `system-architecture` | Phan tich kien truc he thong |
| `researcher` | Research cong nghe, best practices, tai lieu |
| `project-manager` | Dieu phoi cong viec tong quan |
| `planner` | Lap ke hoach implement feature/refactor |
| `planner-researcher` | Vua research vua lap ke hoach ky thuat |
| `git-manager` | Ho tro stage/commit/push theo quy trinh an toan |
| `docs-manager` | Cap nhat, doi chieu, bao tri tai lieu |
| `debugger` | Dieu tra loi phuc tap, pipeline, performance |
| `code-reviewer` | Review code, danh gia quality, security |

### Khi nao dung agent nao

- Neu can tim hieu codebase nhanh: dung `explore`
- Neu can lap ke hoach truoc khi code: dung `planner`
- Neu can research tai lieu/cong nghe: dung `researcher`
- Neu vua code xong mot khoi lon: dung `code-reviewer`
- Neu can debug he thong/test/build: dung `debugger` hoac `tester`
- Neu lien quan UI dep, screenshot, wireframe: dung `ui-ux-designer` hoac `ui-ux-developer`

## 3. Skills dang co trong moi truong

Day la danh sach skills ma moi truong hien tai dang ho tro. Co the xem chung nhu "thu vien ky nang" de tro ly kich hoat dung ngu canh.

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

### Backend / auth / data / infra

- `backend-development`
- `better-auth`
- `payment-integration`
- `databases`
- `devops`
- `security-check`

### Docs / repo / packaging / platform

- `claude-code`
- `docs-seeker`
- `github-pr-review`
- `repomix`
- `template-skill`
- `skill-creator`

### MCP / multimodal / media / documents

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

## 4. Command va workflow thuong dung

Trong he sinh thai Claude/OpenCode, co 2 cach lam viec pho bien:

- go prompt truc tiep, vi du: `claude "fix all TypeScript errors"`
- go qua slash command/workflow, vi du: `/plan`, `/fix`, `/test`, `/docs`, `/git`, `/design`

### Cac nhom command thuong gap

| Nhom | Vi du | Muc dich |
|---|---|---|
| Planning | `/plan implement feature X` | Lap ke hoach truoc khi code |
| Build feature | `/cook implement feature X` | Thuc thi feature end-to-end |
| Bug fixing | `/fix:fast`, `/fix:hard`, `/debug` | Sua loi nhanh hoac debug sau |
| Testing | `/test`, `/fix:test` | Chay test, sua test fail |
| Docs | `/docs:init`, `/docs:update` | Tao/cap nhat tai lieu |
| Git | `/git:cm`, `/git:cp`, `/git:pr` | Commit, push, tao PR |
| Design | `/design:fast`, `/design:good` | Thiet ke UI/UX |
| Bootstrap | `/bootstrap:auto` | Khoi tao project/co cau truc |
| Skills | `/skill:create`, `/skill:optimize` | Tao/cai tien skill |

### Vi du workflow de lam viec trong repo moi

```bash
/plan implement feature A
/cook implement feature A
/test
/docs:update
/git:cm
```

### Vi du workflow sua loi

```bash
/fix:fast login button not working
/test
/git:cm
```

### Vi du workflow research truoc khi code

```bash
/plan compare approach A vs B
claude "research best practice for feature X"
/cook implement selected approach
```

## 5. Cau truc portable nen luu trong repo

De sang may khac ma van de doc va tai su dung, nen luu cac file tuy bien theo cau truc sau:

```text
.claude/
  README.md
  settings.json
  commands/
  skills/
  hooks.json
  mcp.json
```

Y nghia:

- `settings.json`: setting theo project
- `commands/`: slash command tu dinh nghia cho team
- `skills/`: skill rieng cua du an/team
- `hooks.json`: tu dong hoa theo su kien
- `mcp.json`: ket noi cong cu ngoai (GitHub, Jira, DB, v.v.)

## 6. Gioi han cua tai lieu nay

Tai lieu nay giup "hieu he thong" va "tai tao cau truc lam viec", nhung khong thay the hoan toan moi truong runtime:

- khong chua model/binary noi bo
- khong chua API key hay credential
- mot so skill/agent la capability cua moi truong host, khong phai file local trong repo

Vi vay, tren may khac ban thuong can them:

1. cai dat cong cu tuong ung
2. dang nhap/cau hinh API key
3. copy `.claude/` tuy bien cua du an neu co
4. mo repo va doc tai lieu nay de hieu workflow

## 7. Goi y buoc tiep theo

Neu muon repo nay thuc su "xach sang may khac la dung duoc", nen bo sung them:

1. `.claude/settings.json` cua project
2. `.claude/commands/` chua command rieng cua team
3. `.claude/skills/` chua cac skill team tu viet
4. `mcp.json` mau neu team co dung GitHub/Jira/Database MCP
