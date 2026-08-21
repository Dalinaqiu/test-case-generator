---
name: test-case-generator
description: Generate markdown test case documents from project source code or a PRD document. Use when the user asks to write/generate test cases, a test plan, QA cases, 测试用例, or a test-case doc based on code or a requirements/PRD document. Produces a structured .md file with functional, boundary, exception, and edge-case coverage.
---

# Test Case Generator

Generate a structured markdown test-case document from one of two sources:

1. **Project source code** — read the relevant modules/functions/APIs and derive cases from actual behavior.
2. **A PRD / requirements document** — read the doc and derive cases from stated requirements and acceptance criteria.

## Workflow

1. **Identify the source.** Ask the user (only if unclear) whether to work from code or a PRD, and get the path(s). If they point at a directory, scan it for the relevant files first.

2. **Read and understand the scope.**
   - For code: read the target files. Map out entry points, functions/methods, API endpoints, inputs, outputs, state changes, and error paths. Note validation rules, branches, and dependencies.
   - For a PRD: read the document. Extract each functional requirement, business rule, acceptance criterion, and any explicit constraints (limits, formats, permissions).
   - If the source is large, use a sub-agent or search tools to build the map rather than reading everything into the main context.

3. **Derive test cases.** For each feature/requirement/function, cover these categories (skip a category only when it genuinely doesn't apply, and say so):
   - **正常流程 / Happy path** — expected inputs produce expected results.
   - **边界值 / Boundary** — min/max, empty, zero, off-by-one, length limits, first/last.
   - **异常 / Exception & error handling** — invalid input, missing required fields, wrong types, unauthorized, timeouts, dependency failures.
   - **业务规则 / Business rules** — each stated rule verified, including rule interactions.
   - **权限与安全 / Permissions & security** — role/access checks, when relevant.
   - **兼容性 / Compatibility & state** — concurrent actions, idempotency, repeated calls, when relevant.

4. **Assign priorities.** Mark each case P0 (core/blocking), P1 (important), or P2 (minor/edge). Core happy paths and data-integrity cases are usually P0.

5. **Write the document** to a markdown file (default `test-cases/<feature>-test-cases.md` relative to the source, or a path the user specifies). Use the template below.

6. **Report** the file path and a one-line summary of coverage (case count per module/category).

## Output template

Use this structure. Every case gets a stable ID (`TC-<module>-<nnn>`). Keep steps concrete and expected results verifiable.

```markdown
# 测试用例文档：<模块/功能名称>

- **来源 (Source):** <代码路径 或 PRD 文件>
- **生成日期:** <YYYY-MM-DD>
- **范围 (Scope):** <一句话说明覆盖的功能范围>

## 概览

| 模块 | 用例数 | P0 | P1 | P2 |
|------|-------|----|----|----|
| <模块名> | <n> | <n> | <n> | <n> |

---

## <模块 / 功能 1>

### TC-<module>-001 · <用例标题>

- **优先级:** P0
- **分类:** 正常流程
- **前置条件:** <系统/数据处于何种状态>
- **测试步骤:**
  1. <步骤>
  2. <步骤>
- **测试数据:** <关键输入>
- **预期结果:** <可验证的、具体的结果>

### TC-<module>-002 · <用例标题>

- **优先级:** P1
- **分类:** 边界值
- **前置条件:** ...
- **测试步骤:**
  1. ...
- **测试数据:** ...
- **预期结果:** ...

<...more cases...>
```

## Rules

- **Ground every case in the source.** Do not invent requirements. If code and PRD conflict, note it. If a requirement is ambiguous, add the case and flag the assumption inline.
- **Make expected results verifiable** — a specific value, status code, message, or state, not "works correctly."
- **One behavior per case.** Split compound scenarios.
- **Match the user's language.** If the PRD/code comments are Chinese, write cases in Chinese; otherwise mirror the user's language.
- **Traceability:** when working from a PRD, reference the requirement ID/section each case covers.
- Only create the `.md` file(s); do not modify source code unless asked.
