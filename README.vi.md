# Bộ Nguyên Tắc Lập Trình Phong Cách Karpathy cho Gemini & Antigravity

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Antigravity Skill](https://img.shields.io/badge/Antigravity-Skill_Ready-10b981.svg)](./skills/karpathy-gemini/SKILL.md)
[![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-GEMINI.md-4285f4.svg)](./GEMINI.md)

Bộ quy tắc `GEMINI.md` và **Antigravity Agent Skill** được biên soạn riêng cho **Gemini CLI**, **Antigravity IDE** và các API review code (Claude / Gemini), chuyển thể từ [nhận định của Andrej Karpathy](https://x.com/karpathy/status/2015883857489522876) và repo gốc [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills).

[English](./README.md) | **Tiếng Việt**

---

## Vì sao cần bản riêng cho Gemini & Antigravity?

Repo gốc mới có cấu hình cho Claude Code (`CLAUDE.md`) và Cursor (`.cursor/rules/`). Khi làm việc với Gemini CLI và Antigravity IDE, ngoài 4 lỗi kinh điển của LLM (ngầm suy đoán, viết thừa phức tạp, sửa lan ngoài phạm vi, báo xong khi chưa test), còn có thêm 2 điểm cần kỷ luật riêng: đọc file thật bằng tool trước khi suy luận và giữ ngữ cảnh (context window) gọn nhẹ trong các phiên dài.

| # | Nguyên tắc | Khắc phục lỗi gì |
|---|---|---|
| **1** | **Grounded Reasoning Before Coding** | Suy đoán nội dung file chưa đọc, giấu điểm mơ hồ |
| **2** | **Simplicity First** | Viết trừu tượng cồng kềnh, thêm cờ/tính năng không được hỏi |
| **3** | **Surgical Changes** | Sửa lan sang mã xung quanh, tự ý xóa code cũ ngoài phạm vi |
| **4** | **Evidence-First Goal-Driven Execution** | Báo "đã sửa" khi chưa tái hiện lỗi và chạy kiểm chứng thật |
| **5** | **Context & Tool Hygiene** | Đổ nguyên file lớn vào context, trộn lẫn số đo cục bộ và thực tế |

Xem ví dụ Trước / Sau chi tiết tại **[EXAMPLES.md](./EXAMPLES.md)**.

---

## Cài đặt nhanh

### Cách 1: Cài toàn cục làm Antigravity Skill (Khuyên dùng)

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills\karpathy-gemini" | Out-Null
Invoke-WebRequest "https://raw.githubusercontent.com/bupznguyen/karpathy-gemini-skills/main/skills/karpathy-gemini/SKILL.md" `
  -OutFile "$env:USERPROFILE\.gemini\config\skills\karpathy-gemini\SKILL.md"
```

**macOS / Linux:**
```bash
mkdir -p ~/.gemini/config/skills/karpathy-gemini
curl -fsSL https://raw.githubusercontent.com/bupznguyen/karpathy-gemini-skills/main/skills/karpathy-gemini/SKILL.md \
  -o ~/.gemini/config/skills/karpathy-gemini/SKILL.md
```

### Cách 2: Dùng `GEMINI.md` theo từng dự án (Gemini CLI & Antigravity)

```bash
curl -fsSL https://raw.githubusercontent.com/bupznguyen/karpathy-gemini-skills/main/GEMINI.md -o GEMINI.md
```

### Cách 3: Nhúng nhanh (~160 token) vào API Claude / Gemini cho chế độ Review Code

Copy đoạn rút gọn ở mục **Option C** trong [README.md](./README.md) và nối vào `system` prompt khi gọi API review code/kiến trúc (không cần bật khi chấm ảnh Vision để tiết kiệm token).

---

## Ghi công & Giấy phép

- Lấy cảm hứng từ [Andrej Karpathy](https://x.com/karpathy/status/2015883857489522876) và chuyển thể từ [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) theo giấy phép **MIT**.
- Bảo trì tại [bupznguyen/karpathy-gemini-skills](https://github.com/bupznguyen/karpathy-gemini-skills).
