# staging-to-prod

Skill cho Claude Code: đưa một web app vibe code (mức demo, coi như staging) lên production, từng bước một, có điểm dừng để bạn duyệt.

Skill này điều phối: nó quyết định thứ tự các bước, ghi tiến độ vào `PRODUCTION_READINESS.md` trong repo của app và đặt điều kiện để qua mỗi bước. Phần chuyên môn của từng bước giao cho các skill kỹ thuật khác (xem mục Yêu cầu).

## Các bước

0. Tìm hiểu app: stack, nơi deploy, database, auth, các luồng chính
1. Audit chỉ đọc: chấm điểm 0–3 từng mảng, xếp lỗi theo mức P0/P1/P2
2. Đặt chuẩn chất lượng (`CONSTRAINTS.md`)
3. Viết test cho các luồng chính trước khi sửa code
4. Bảo mật
5. Dữ liệu và cấu hình (tách môi trường, migration, backup)
6. Xử lý lỗi
7. Giám sát (log, theo dõi lỗi, cảnh báo)
8. CI/CD
9. Hiệu năng
10. Dọn code
11. Launch

Kết luận cuối: READY / READY WITH ACCEPTED RISKS / NOT READY. Còn lỗi P0 là chưa sẵn sàng.

## Cài đặt

```bash
git clone https://github.com/xmeitran/staging-to-prod.git ~/.claude/skills/staging-to-prod
```

Cập nhật bản mới:

```bash
git -C ~/.claude/skills/staging-to-prod pull
```

## Yêu cầu

Skill gọi các skill sau, phần lớn nằm trong bộ [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills):

`constraint-driven-development`, `test-driven-development`, `security-and-hardening`, `deprecation-and-migration`, `debugging-and-error-recovery`, `observability-and-instrumentation`, `ci-cd-and-automation`, `git-workflow-and-versioning`, `performance-optimization`, `code-simplification`, `shipping-and-launch`, `frontend-ui-engineering`

Tùy chọn: `playwright-e2e` hoặc `claude-code-qa` (test end-to-end), plugin Sentry, Security Audit Loop, db-migration-guard. Lệnh `/security-review` và `/code-review` có sẵn trong Claude Code.

Thiếu skill nào thì skill vẫn chạy: bước đó làm theo hướng dẫn trong `SKILL.md` và ghi chú lại vào file tiến độ.

## Cách dùng

Mở Claude Code trong folder app rồi gõ:

```
/staging-to-prod
```

hoặc nói "đưa app này lên production". Sau mỗi bước Claude sẽ dừng lại báo cáo và hỏi bạn trước khi làm tiếp. Claude làm trên branch riêng và không tự push, deploy hay chạy migration trên database thật.
