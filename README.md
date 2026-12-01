# srs-ag06-business-model

**AG-06** · Agent Node · phiên bản **1.7.0** · giấy phép MIT

> Vietnamese-language Claude skill — one independent, reusable service of the SRS-SOP agent pipeline. Machine-readable contract: [`skill.json`](skill.json).

Agent Node AG-06 (Bước 9 SOP viết SRS): dựng mô hình nghiệp vụ sơ bộ gồm tác nhân, use case truy vết REQ và công việc JTBD (JOB) của khách, quy trình, ERD khái niệm, sơ đồ trạng thái Mermaid và quyết định mô hình cần hỏi khi demo; dự án đã có phần mềm dựng UC từ danh mục chức năng hiện có (B5a); mỗi cổng rẽ nhánh theo giá trị trên phần mềm phải được chạy thử từng nhánh bằng tài khoản vai trò thật; mọi chuyển giao giữa vai trò (trình, duyệt, trả lại, giao) phải được phân loại vào một quy trình hoặc loại kèm lý do; mọi thực thể, bước quy trình mục tiêu phải có căn cứ REQ hoặc giả định AS; áp delta nghiệp vụ từ vòng 2.

## Hợp đồng giao tiếp

Skill là một dịch vụ độc lập, ghép lỏng: nhận đầu vào và trả đầu ra dưới dạng tài liệu/JSON mô tả trong [`SKILL.md`](SKILL.md), không gọi trực tiếp skill khác và không gắn với dự án cụ thể. Dùng riêng lẻ, hoặc ghép qua bộ điều phối [`srs-sop-pipeline`](https://github.com/HaNguyen1409/srs-sop-pipeline).

| Bước SOP | Việc | Loại | Nhận từ | Chuyển tới |
|---|---|---|---|---|
| 9 | Mô hình nghiệp vụ + danh sách UC + nhận diện thực thể (không viết luồng, KHÔNG dựng data model đầy đủ) | Agent | B5, (B8); vòng ≥ 2: B17 | B9a, B10 |

**Skill phía trước (cấp đầu vào):** [`srs-ag05-feature-matrix`](https://github.com/HaNguyen1409/srs-ag05-feature-matrix) `^2.0.0` · [`srs-ag09-demo-feedback-triage`](https://github.com/HaNguyen1409/srs-ag09-demo-feedback-triage) `^1.0.0`

**Skill phía sau (dùng đầu ra):** [`srs-agbp-bpmn-process`](https://github.com/HaNguyen1409/srs-agbp-bpmn-process) `^1.3.0` · [`srs-ag10-functional-spec`](https://github.com/HaNguyen1409/srs-ag10-functional-spec) `^1.0.0`

## Cài đặt

**Claude Code** — clone đúng phiên bản vào thư mục skill:

```bash
git clone --branch v1.7.0 https://github.com/HaNguyen1409/srs-ag06-business-model.git ~/.claude/skills/srs-ag06-business-model
```

Nâng cấp: `git -C ~/.claude/skills/srs-ag06-business-model fetch --tags && git -C ~/.claude/skills/srs-ag06-business-model checkout v<phiên-bản-mới>`.

**claude.ai / Claude Desktop** — tải `srs-ag06-business-model-v1.7.0.zip` ở trang [Releases](https://github.com/HaNguyen1409/srs-ag06-business-model/releases) rồi tải lên ở phần Skills trong cài đặt.

**Cả bộ** — xem [`srs-sop-skills`](https://github.com/HaNguyen1409/srs-sop-skills) (cài toàn bộ skill theo phiên bản đã khoá).

## Quản lý phiên bản

Theo [SemVer](https://semver.org/lang/vi/), áp cho hợp đồng giao tiếp của skill:

| Tăng | Khi |
|---|---|
| MAJOR | Đổi hợp đồng làm vỡ skill phía sau: đổi/bỏ trường JSON, đổi hệ mã ID, đổi bố cục tài liệu đầu ra |
| MINOR | Thêm khả năng tương thích ngược: trường tuỳ chọn, mục mới, chế độ mới |
| PATCH | Sửa câu chữ, sửa lỗi, làm rõ luật mà không đổi đầu ra |

Phát hành: sửa `SKILL.md` → tăng `version` trong frontmatter, `VERSION`, `skill.json` → thêm mục vào [`CHANGELOG.md`](CHANGELOG.md) → `python tools/check_skill.py` → commit → `git tag -a vX.Y.Z -m "vX.Y.Z"` → `git push --follow-tags`. GitHub Actions kiểm lại, chạy test và đính kèm zip vào Release.

## Giấy phép

MIT — xem [`LICENSE`](LICENSE).
