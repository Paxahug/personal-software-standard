# PSES (Personal Software Engineering Standard) — Tài liệu Tham chiếu Kiến trúc & Đánh giá Kỹ thuật

> **Mục đích tài liệu:** Tổng hợp toàn bộ phân tích chuyên môn, đánh giá rủi ro kỹ thuật, nguyên tắc thiết kế tối ưu cho AI coding agents, cấu trúc chuẩn hóa (`AGENTS.md` + Adapters), kịch bản khởi tạo và bộ prompt kiểm toán để dùng làm tài liệu tham chiếu (reference) trực tiếp cho **Codex** hoặc các AI agent khác khi xây dựng và tinh chỉnh **PSES Core V1.0**.

> **Trạng thái:** Tài liệu tham khảo lịch sử. Các kiến trúc, đường dẫn và lệnh bên dưới là đề xuất cho một cây thư mục khác. Dùng [README hiện hành](README.md), [checklist áp dụng](ONBOARDING-CHECKLIST.md) và [hướng dẫn Windows](06-tooling/windows-setup.md) khi làm việc với repository này. Đoạn PowerShell ở mục 5.2 ghi đè được tệp hiện có và chỉ minh họa việc tạo một bộ khung riêng trong thư mục trống. Hạn mức dịch vụ trong mục 3.3 cần được kiểm tra lại trước khi áp dụng.

---

## 1. Bối cảnh & Ràng buộc Cốt lõi của PSES

Mọi quyết định kiến trúc và đề xuất cải tiến trong tài liệu này đều tuân thủ nghiêm ngặt cấu hình đã chốt của dự án:

- **AI Strategy:** Trung lập (Vendor-neutral), không phụ thuộc OpenAI, Anthropic, Google hay định dạng độc quyền của bất kỳ công cụ nào. Phải vận hành mượt với Codex, Claude Code, Gemini CLI và các công cụ tương lai.
- **Repository:** GitHub (Private Repository) làm nguồn lưu trữ chính thức.
- **Automation Mode:** Balanced (Human-in-the-loop) — AI tự thực hiện tác vụ thường ngày (đọc code, viết nháp tài liệu, chạy kiểm tra an toàn, sửa code trong phạm vi nhánh làm việc); con người duyệt các thay đổi quan trọng và mọi lần phát hành production.
- **Chi phí & Hạ tầng:** 0 đồng, không cần trả phí API riêng, không dùng Docker, không dùng Ollama.
- **Môi trường vận hành:** Windows, ưu tiên giao diện đồ họa (GitHub Desktop, Codex App), tối giản thao tác dòng lệnh (terminal) để thân thiện với người không chuyên (non-developer).
- **Hệ sinh thái dự án mục tiêu:**
  - `PSES Core Repository` (Tiêu chuẩn trung tâm)
  - `Lam House POS` (PSES + Google Apps Script / GAS profile)
  - `Lam House Website` (PSES + Web profile)
  - `AI Automation` (PSES + Automation profile)
  - `Future Projects` (PSES + profile tương ứng)

---

## 2. Đánh giá Kiến trúc PSES Core V1.0

### 2.1. Các điểm mạnh đáng giá
1. **Markdown-first & Vendor-neutral:** Dùng Markdown và định dạng văn bản thuần (~32 KB) giúp tài sản tri thức và quy trình kỹ thuật tồn tại độc lập với tốc độ thay đổi của các hãng AI.
2. **Phân quyền tự động hóa hợp lý (Balanced Automation):** Xác lập ranh giới an toàn rõ ràng giữa quyền tự chủ của AI và quyền phê duyệt của con người, đặc biệt chặn rủi ro đẩy nhầm code lên production.
3. **Giảm ma sát triển khai (Low-friction Adoption):** Loại bỏ Docker và các cài đặt nặng nề giúp người dùng Windows có thể bắt đầu ngay với GitHub Desktop và Codex App.
4. **Tư duy Audit ở chế độ READ-ONLY:** Tách biệt rõ bước kiểm toán (đọc và báo cáo) với bước chỉnh sửa thực tế giúp ngăn AI tự ý phá vỡ cấu trúc gốc trước khi con người thống nhất phương án.

### 2.2. Các rủi ro kỹ thuật & điểm nghẽn cần xử lý sớm

| STT | Rủi ro kỹ thuật | Mô tả chi tiết vấn đề | Hệ quả nếu không xử lý |
|---|---|---|---|
| 1 | **Over-engineering & Context Bloat (Phình ngữ cảnh)** | Bản V1.0 khởi đầu có tới **47 file** (8 nhóm governance, 7 docs templates, 7 AI workflows, 4 quality gates...). | Gây hiện tượng **Instruction Drift** (trôi ngữ cảnh): AI đọc quá nhiều quy tắc lý thuyết sẽ quên hoặc bỏ qua các luật quan trọng nằm ở giữa tài liệu khi phiên làm việc kéo dài. |
| 2 | **Phụ thuộc hoàn toàn vào "Soft Guardrails" (Rào chắn mềm)** | Mọi quy tắc bảo mật, Git, chống lộ secret ở Phase 1 đều chỉ nằm trên văn bản (Markdown). | AI có thể tuân thủ tốt ở 5 lượt hội thoại đầu nhưng đến lượt thứ 20 vẫn có thể commit nhầm API key hoặc sửa nhầm file nhạy cảm nếu không có rào chắn kỹ thuật cứng (Hard Guardrails). |
| 3 | **Bất tương thích cơ chế tự động nạp của các AI Agent** | Mỗi AI coding agent mặc định tự động đọc một tên file hướng dẫn khác nhau (Codex đọc `AGENTS.md`, Claude Code đọc `CLAUDE.md`, Gemini CLI đọc `GEMINI.md`, Cursor đọc `.cursor/rules`). | Dễ dẫn đến việc phải copy-paste thủ công nội dung quy tắc ra nhiều file và gây lệch phiên bản giữa các công cụ. |
| 4 | **Config Drift (Lệch phiên bản) giữa Core và dự án con** | Các dự án con (`Lam House POS`, `Website`, `Automation`) sao chép template độc lập từ `PSES Core`. | Đến dự án thứ 3–4, khi cập nhật một quy tắc bảo mật ở `PSES Core`, các dự án cũ sẽ bị lạc hậu nếu không có chiến lược đồng bộ gọn nhẹ. |

---

## 3. Nguyên tắc Thiết kế & Giải pháp Tối ưu cho PSES

### 3.1. Nguyên tắc "Progressive Disclosure" (Nạp ngữ cảnh theo tầng)
- File đầu vào `AGENTS.md` phải thật gọn nhẹ (**lý tưởng dưới 120–150 dòng**), viết bằng tiếng Anh để tiết kiệm token và tăng độ chính xác tuân thủ của LLM (trong khi vẫn yêu cầu AI báo cáo lại cho người dùng bằng tiếng Việt).
- `AGENTS.md` chỉ chứa: (1) Các ranh giới cứng không bao giờ được vi phạm, (2) Ranh giới phê duyệt Human-in-the-loop, (3) Bảng định tuyến (Routing Table) chỉ đường sang các file chi tiết, và (4) Quy trình làm việc chuẩn.
- AI **không được nạp toàn bộ 47 file cùng lúc**, mà chỉ đọc file policy/profile chi tiết khi tác vụ hiện tại thực sự liên quan.

### 3.2. Mô hình Single Source of Truth + 2-Line Adapter Pattern
- Toàn bộ quy tắc lõi chỉ duy trì tại duy nhất 1 file: `AGENTS.md`.
- Đặt các file adapter dài 2 dòng (`CLAUDE.md`, `GEMINI.md`) ngay tại thư mục gốc để trỏ mọi công cụ AI về `AGENTS.md`. Không bao giờ viết trùng lặp nội dung quy tắc ở nhiều file.

### 3.3. Tận dụng hạ tầng 0 đồng của GitHub cho Phase 2 & Phase 3
- **Phase 2 (Nhân bản dự án không cần viết tool):** Biến các bộ profile/template thành **GitHub Template Repository**. Khi khởi tạo dự án mới, chỉ cần bấm nút **"Use this template"** trên giao diện web GitHub.
- **Phase 3 (Thiết lập Hard Guardrails miễn phí):** Tận dụng hạn mức miễn phí **2.000 phút/tháng của GitHub Actions** cho Private Repository để chạy tự động các bộ quét bảo mật (ví dụ: `gitleaks` phát hiện API key/mật khẩu bị lộ) mỗi khi push code — hoàn toàn 0 đồng và không cần cài đặt công cụ nặng lên máy Windows.

### 3.4. Triết lý "Thực chiến sớm" (Avoid Theoretical Polishing)
- Không cố gắng hoàn thiện lý thuyết cho cả 47 file ở Phase 1.
- Mục tiêu Phase 1 nên tinh gọn về **Minimal Viable PSES (khoảng 8–15 file cốt lõi)**.
- Sau khi hoàn tất vòng Audit đầu tiên, chọn ngay **1 dự án thực tế** (ưu tiên `Lam House POS` với `GAS profile`) để vận hành thử với AI trong 1–2 tuần. Dùng chính các lỗi phát sinh thực tế làm dữ liệu tinh chỉnh PSES Core.

---

## 4. Cấu trúc Chuẩn hóa cho `AGENTS.md` và File Adapter

### 4.1. Mẫu `AGENTS.md` chuẩn (Single Source of Truth)

````markdown
# AGENTS.md — PSES Core Entry Point (v1.0)

> Single Source of Truth for all AI coding agents (Codex, Claude Code, Gemini CLI, etc.).
> Read this file first in every session. Load linked docs ONLY when the task requires them.

## 1. Hard Boundaries (NEVER Violate)
- **Secrets & Data:** NEVER hardcode, print, or commit API keys, tokens, `.env` values, or customer data.
- **Destructive Actions:** NEVER delete files, force-push Git (`--force`), drop/alter schemas, or deploy to production without explicit human approval.
- **Cost & Dependencies:** Default to $0/open-source solutions. NEVER introduce paid APIs, Docker, or new dependencies unless explicitly approved.
- **Scope Lock:** Only modify files directly required by the current task. Do not refactor unrelated code.

## 2. Automation & Approval Mode (Balanced)
- **AI Autonomous (No approval needed):** Reading files, running read-only checks/tests, drafting docs, editing scoped code on a feature/working branch.
- **Human Approval Required (STOP and ask first):**
  1. Modifying governance policies or security rules.
  2. Installing packages or changing build/deploy configs.
  3. Merging to `main` or releasing to production.

## 3. Progressive Disclosure Routing Table
Do NOT preload the entire repository. Read the specific file ONLY when your task matches the trigger:

| If the task involves... | Read this file first |
|---|---|
| Git commits, branching, PRs | `governance/git-policy.md` |
| Secrets, auth, data handling | `governance/security-policy.md` |
| Release & rollback checks | `quality-gates/release-checklist.md` |
| Google Apps Script / POS | `profiles/gas-profile.md` |
| Static / Marketing Website | `profiles/web-profile.md` |
| Local Scripts / AI Automation | `profiles/automation-profile.md` |
| Creating docs or handovers | `templates/docs/README.md` |

## 4. Standard Execution Workflow
1. **Plan:** State goal, affected files, and risks in 3-5 bullets before editing.
2. **Execute:** Apply minimal, clean edits within the approved scope.
3. **Verify:** Run the relevant check/test and report concrete evidence (what passed, what was not tested).
4. **Handover:** If stopping mid-task, update the project's `HANDOVER_STATE.md` with current status and next steps.

## 5. Communication & Evidence Rules
- Report to the user in **Vietnamese** (keep code, filenames, and commit messages in English).
- Never claim a task is done without listing exact modified files and verification results.
- If a rule is ambiguous or conflicts with another file, STOP and ask the user rather than guessing.
````

### 4.2. Mẫu File Adapter 2 dòng (`CLAUDE.md` và `GEMINI.md`)

Đặt cùng cấp với `AGENTS.md` ở thư mục gốc của repository:

````markdown
# Agent Instructions
Read and strictly follow all rules in `AGENTS.md` before taking any action.
````

---

## 5. Quy trình Khởi tạo & Kiểm toán Độc lập trên Windows

### 5.1. Nguyên tắc Kiểm toán Độc lập
- **Không gửi prompt kiểm toán lại cho chính phiên AI đã tạo ra bộ file gốc** để tránh thiên kiến xác nhận ("tự chấm bài").
- Luôn chạy kiểm toán bằng một phiên AI độc lập đọc trực tiếp thư mục dự án trên ổ đĩa (ưu tiên **Codex App** mở thư mục `D:\AI-Projects\PSES-Core-V1.0\`).
- Luôn commit bản gốc lên **GitHub Private** bằng GitHub Desktop trước khi cho bất kỳ AI agent nào tương tác với thư mục dự án để có điểm khôi phục an toàn.

### 5.2. Kịch bản PowerShell khởi tạo bộ khung lõi

Dùng lệnh sau trên PowerShell (Windows) để tạo thư mục gốc, các thư mục con và 3 file điều phối lõi chuẩn UTF-8:

```powershell
# 1. Thiết lập đường dẫn gốc và tạo cấu trúc thư mục
$root = "D:\AI-Projects\PSES-Core-V1.0"
$folders = @(
    "$root\governance",
    "$root\quality-gates",
    "$root\profiles",
    "$root\templates\docs"
)

foreach ($folder in $folders) {
    New-Item -ItemType Directory -Force -Path $folder | Out-Null
}

# 2. Tạo file AGENTS.md (Single Source of Truth)
$agentsContent = @'
# AGENTS.md — PSES Core Entry Point (v1.0)

> Single Source of Truth for all AI coding agents (Codex, Claude Code, Gemini CLI, etc.).
> Read this file first in every session. Load linked docs ONLY when the task requires them.

## 1. Hard Boundaries (NEVER Violate)
- **Secrets & Data:** NEVER hardcode, print, or commit API keys, tokens, `.env` values, or customer data.
- **Destructive Actions:** NEVER delete files, force-push Git (`--force`), drop/alter schemas, or deploy to production without explicit human approval.
- **Cost & Dependencies:** Default to $0/open-source solutions. NEVER introduce paid APIs, Docker, or new dependencies unless explicitly approved.
- **Scope Lock:** Only modify files directly required by the current task. Do not refactor unrelated code.

## 2. Automation & Approval Mode (Balanced)
- **AI Autonomous (No approval needed):** Reading files, running read-only checks/tests, drafting docs, editing scoped code on a feature/working branch.
- **Human Approval Required (STOP and ask first):**
  1. Modifying governance policies or security rules.
  2. Installing packages or changing build/deploy configs.
  3. Merging to `main` or releasing to production.

## 3. Progressive Disclosure Routing Table
Do NOT preload the entire repository. Read the specific file ONLY when your task matches the trigger:

| If the task involves... | Read this file first |
|---|---|
| Git commits, branching, PRs | `governance/git-policy.md` |
| Secrets, auth, data handling | `governance/security-policy.md` |
| Release & rollback checks | `quality-gates/release-checklist.md` |
| Google Apps Script / POS | `profiles/gas-profile.md` |
| Static / Marketing Website | `profiles/web-profile.md` |
| Local Scripts / AI Automation | `profiles/automation-profile.md` |
| Creating docs or handovers | `templates/docs/README.md` |

## 4. Standard Execution Workflow
1. **Plan:** State goal, affected files, and risks in 3-5 bullets before editing.
2. **Execute:** Apply minimal, clean edits within the approved scope.
3. **Verify:** Run the relevant check/test and report concrete evidence (what passed, what was not tested).
4. **Handover:** If stopping mid-task, update the project's `HANDOVER_STATE.md` with current status and next steps.

## 5. Communication & Evidence Rules
- Report to the user in **Vietnamese** (keep code, filenames, and commit messages in English).
- Never claim a task is done without listing exact modified files and verification results.
- If a rule is ambiguous or conflicts with another file, STOP and ask the user rather than guessing.
'@

Set-Content -Path "$root\AGENTS.md" -Value $agentsContent -Encoding UTF8

# 3. Tạo 2 file Adapter cho Claude Code và Gemini CLI
$adapterContent = @'
# Agent Instructions
Read and strictly follow all rules in `AGENTS.md` before taking any action.
'@

Set-Content -Path "$root\CLAUDE.md" -Value $adapterContent -Encoding UTF8
Set-Content -Path "$root\GEMINI.md" -Value $adapterContent -Encoding UTF8

# 4. Kiểm tra kết quả
Write-Host "`nKhoi tao thanh cong tai: $root" -ForegroundColor Green
tree /F $root
```

---

## 6. Bộ Prompt Chuẩn Dành cho Codex

### 6.1. Prompt A — Kiểm toán Toàn diện Bộ 47 File (Full Repository Audit)
*Dùng khi đã giải nén toàn bộ gói ZIP 47 file vào thư mục dự án và muốn Codex soi lỗi phình ngữ cảnh, mâu thuẫn và tính thực chiến.*

```text
# Goal
Perform a strict, read-only technical audit of the `PSES-Core-V1.0` repository to evaluate its structural integrity, AI context efficiency, vendor neutrality, and real-world practicality on Windows before moving to Phase 2.

# Constraints & Approval Boundaries (MANDATORY)
- STRICT READ-ONLY MODE: NEVER modify, create, rename, or delete any file.
- NEVER execute shell/terminal commands, install dependencies, run deployment scripts, or connect to external services.
- NEVER recommend paid tools, Docker, or vendor-locked features.
- Base every finding strictly on actual repository files. Cite exact file paths and section headings as evidence. If a file is missing or unreadable, flag it explicitly rather than assuming its content.

# Context
- Repository: `PSES-Core-V1.0` (~47 Markdown/text files, ~32 KB).
- Architecture: $0 cost, no Docker, Markdown-first, vendor-neutral (must work with Codex, Claude Code, Gemini CLI, etc.).
- Target user & environment: Non-developer operating on Windows (GUI-first via GitHub Desktop and Codex app).

# Scope & Audit Criteria
Read the complete repository—starting with `AGENTS.md`, governance policies, AI workflows, quality gates, project profiles, and Windows guides—and evaluate these 5 dimensions:

1. **AI Context Efficiency & Compliance (High Priority):**
   - Identify files or rules that are overly verbose, theoretical, or likely to cause context bloat / instruction drift in long coding sessions.
   - Check whether `AGENTS.md` is concise enough to act as a clean entry point using progressive disclosure (loading detailed profiles/policies only when relevant).
   - Flag redundant or overlapping files that should be merged, trimmed, or removed.

2. **Consistency & Completeness:**
   - Identify contradictory, ambiguous, duplicated, or missing rules across policies, templates, and workflows.

3. **True Vendor Neutrality:**
   - Verify whether the standard works across different AI coding agents without lock-in.
   - Check if there is a clean single-source-of-truth mechanism for agents that auto-load different instruction files (e.g., `AGENTS.md` vs. `CLAUDE.md` / `GEMINI.md`).

4. **Security & Hard-Guardrail Gaps:**
   - Identify gaps in secrets protection, Git safety, data protection, and production deployment approvals—especially where rules rely solely on AI memory ("soft guardrails") without verification gates.

5. **Real-World Practicality (Windows & Non-Developer):**
   - Evaluate whether the Windows onboarding guide is actionable without terminal friction.
   - Verify whether each project profile (e.g., GAS, Web, Automation) can be reused independently without breaking references.

# Output Format (Done)
Write the entire audit report in **Vietnamese**, structured into exactly these 5 sections:
1. **Tóm tắt điều hành (Executive Summary):** Clear Phase 1 readiness verdict (`Sẵn sàng` / `Cần chỉnh sửa` / `Chưa đạt`) with concise rationale.
2. **Lỗi nghiêm trọng (Critical Issues):** Security, Git, or blocking contradictions (with exact file paths).
3. **Đánh giá Ngữ cảnh & Tính thực chiến (Context & Practicality Audit):** Specific list of bloated, theoretical, or overlapping files that hurt AI compliance, plus concrete trim/merge recommendations.
4. **Cải tiến khuyến nghị (Recommended Improvements):** Prioritized as `P0` (fix before Phase 2), `P1` (should fix), and `P2` (nice to have).
5. **Danh sách file cần chỉnh sửa (Exact Files to Revise):** Table with columns: `File Path` | `Vấn đề` | `Hành động đề xuất (Sửa / Cắt gọn / Gộp / Xóa)`.
```

### 6.2. Prompt B — Chốt Cấu trúc Tinh gọn (Minimal Viable PSES Review)
*Dùng khi mới tạo bộ khung rỗng (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md` + 4 thư mục con) và muốn Codex đánh giá, đề xuất cây thư mục tinh gọn nhất (8–15 file).*

```text
# Goal
Review the current `PSES-Core-V1.0` skeleton (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, and empty subdirectories) and propose the leanest, most practical repository structure for a Personal Software Engineering Standard (PSES) before we populate any additional files.

# Constraints (MANDATORY)
- STRICT READ-ONLY MODE: NEVER create, modify, rename, or delete any files.
- NEVER run terminal commands, install dependencies, or connect to external services.
- Keep the architecture 100% vendor-neutral, Markdown-first, $0 cost, and Docker-free.
- Optimize for a non-developer working on Windows (GitHub Desktop + Codex/Claude Code/Gemini CLI).

# Context
- We want to manage multiple small personal/business projects under one standard: Google Apps Script (POS), static/marketing websites, and local AI automation scripts.
- We intentionally avoid over-engineering (e.g., bloated 40+ file frameworks) to prevent AI context bloat and instruction drift.
- `AGENTS.md` is designed as a Single Source of Truth using Progressive Disclosure.

# Tasks
1. **Critique `AGENTS.md`:** Check if any rule in `AGENTS.md` is ambiguous, redundant, missing critical safety guards, or too heavy for everyday AI coding sessions.
2. **Design the Optimal Directory Structure:** Propose the minimum viable set of files (ideally 8–15 files total for Phase 1) that covers governance, security, project profiles, and handover templates without unnecessary bloat.
3. **Define Sync & Reuse Strategy:** Recommend the simplest $0 way to reuse these profiles across separate GitHub repositories (e.g., Lam House POS, Lam House Website, AI Automation) without complex tooling.
4. **Identify Gaps:** Highlight any blind spots for Windows workflows or switching between different AI agents mid-project.

# Output Format
Respond in **Vietnamese** with exactly 4 sections:
1. **Đánh giá `AGENTS.md` hiện tại:** Điểm mạnh + những dòng cần sửa/bổ sung.
2. **Cấu trúc thư mục đề xuất (Minimal Viable PSES):** Vẽ cây thư mục hoàn chỉnh kèm 1 dòng mô tả vai trò của từng file.
3. **Chiến lược nhân bản sang các dự án con:** Cách áp dụng 0 đồng, dễ làm nhất trên GitHub.
4. **Thứ tự ưu tiên viết nội dung (Phase 1):** Chia thành nhóm `Làm ngay` và `Để sau (Phase 2+)`.
```

---

## 7. Lộ trình Triển khai Đề xuất (Summary Roadmap)

- **Phase 1 — Foundation & Lean Core:**
  - Chốt `AGENTS.md` (Progressive Disclosure) + 2 file Adapter (`CLAUDE.md`, `GEMINI.md`).
  - Hoàn thiện bộ quy tắc tối thiểu thiết yếu (`git-policy.md`, `security-policy.md`, `release-checklist.md`, `HANDOVER_STATE.md`).
  - Chạy Read-Only Audit bằng Codex để cắt bỏ nội dung dư thừa.
- **Phase 2 — Pilot & GitHub Templates:**
  - Áp dụng thực chiến PSES trên 1 dự án thật đầu tiên (`Lam House POS` với `gas-profile.md`) trong 1–2 tuần.
  - Đóng gói các profile đã qua kiểm chứng thành **GitHub Template Repositories** để nhân bản nhanh bằng 1 click.
- **Phase 3 — Free Hard Guardrails:**
  - Bổ sung **GitHub Actions** miễn phí (quét secret bằng `gitleaks`, kiểm tra định dạng cơ bản) vào các Template Repository để bảo vệ tự động thay vì chỉ dựa vào trí nhớ của AI.