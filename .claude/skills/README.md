# Custom Skills

Thư mục này dùng để lưu skill riêng của dự án hoặc của team.

## Khi nào nên tạo custom skill

- khi có workflow lặp lại nhiều lần
- khi dự án có framework, kiến trúc hoặc coding standard riêng
- khi muốn assistant hiểu domain nội bộ nhanh hơn

## Cấu trúc tối thiểu

```text
.claude/skills/
  ten-skill/
    SKILL.md
```

## Cấu trúc mở rộng

```text
.claude/skills/
  ten-skill/
    SKILL.md
    references/
    scripts/
    assets/
```

## Gợi ý thực hành tốt

- mô tả rõ khi nào skill cần được kích hoạt
- giữ phạm vi skill đủ hẹp để dễ tái sử dụng
- nếu có script hoặc template thì commit cùng skill
- ưu tiên skill phục vụ đúng workflow thật của team
