# HW04

## Prompt

```text
Đóng vai Solution Architect.
Sinh NFR cho Guai-api.
Bao gồm:
- Response Time.
- MySQL Indexing.
- JWT Performance & Security.
Xuất dưới dạng Markdown Table.
```

## NFR

| ID | Hạng mục | Yêu cầu |
|---|---|---|
| NFR-01 | Response Time | API tra cứu <300ms với 95% request |
| NFR-02 | Database | Index product_name, category_id, price |
| NFR-03 | JWT | Xác thực <50ms, HTTPS, refresh token, ký HS256/RSA |
