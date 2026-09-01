# test-case-generator

一个 [Claude Code](https://claude.com/claude-code) / Kiro 的 **Agent Skill**：根据「项目源代码」或「PRD / 需求文档」自动生成结构化的 Markdown 测试用例文档。

## 功能

- **三输入源**（可组合）
  - **源代码** — 读取模块/函数/接口，从实际行为推导用例（并能顺带发现代码缺陷）。
  - **PRD / 需求文档** — 从需求条目、业务规则、验收标准推导用例，并回溯到需求编号/章节。
  - **实时页面（浏览器）** — 打开真实运行的页面，枚举实际渲染出的元素与交互，从"页面上真实存在的东西"推导 UI 用例。能捕获纯静态读代码漏掉的部分：纯展示字段、运行时动态生成的 DOM、无 JS 绑定的链接/按钮、渲染后才可见的布局与状态。
- **渐进增强的浏览器驱动** — 优先用 Playwright MCP；没有则回退到 `npx playwright` 脚本驱动本地 Chrome；项目自带 Puppeteer/Cypress/Selenium 时复用其栈；都不可用则退回静态分析并在文档中标注哪些用例未经实测。
- **交叉校验** — 代码/PRD 给"期望行为"，实时页面给"真实渲染面"，两者分歧处往往就是 bug 或未实现的需求。
- **覆盖分类** — 正常流程、边界值、异常/错误处理、业务规则、权限安全、兼容性/状态、界面交互（浏览器模式）。
- **每条用例** 带稳定 ID（`TC-<module>-<nnn>`）、优先级（P0/P1/P2）、前置条件、步骤、测试数据、可验证的预期结果。
- **可追溯** — 基于 PRD 时引用需求 ID；用例语言跟随源文档/用户语言。
- 只生成 `.md` 文件，不改动源码。

## 安装

把 `test-case-generator` 目录放到你的 skills 目录下即可：

```
<项目>/.claude/skills/test-case-generator/SKILL.md
```

或放到用户级目录（对所有项目生效）：

```
~/.claude/skills/test-case-generator/SKILL.md
```

## 使用

在 Claude Code / Kiro 中：

- 直接说：「根据 `src/xxx.js` 生成测试用例」或「根据这份 PRD 生成测试用例文档」。
- 或让它**打开页面实测**：「打开 http://localhost:8080/xxx ，按页面元素补充测试用例」。
- 或显式调用：`/test-case-generator`。

技能会读取源（代码 / PRD / 实时页面，可组合），按分类推导用例，输出到 `test-cases/<feature>-test-cases.md`（或你指定的路径），并报告覆盖情况。浏览器模式默认只读——只用测试数据浏览与探测，不提交真实数据、不触发删除/支付等破坏性操作。

### 浏览器模式前置条件

- 有 Node 环境（首次会自动 `npx playwright install chromium`），或已连接 Playwright MCP。
- 页面能访问（本地/测试环境优先）；需要登录的页面请提供测试账号或已登录 session。

## 输出示例

```markdown
### TC-login-001 · 正确账号密码登录成功

- **优先级:** P0
- **分类:** 正常流程
- **前置条件:** 用户已注册且账号处于启用状态
- **测试步骤:**
  1. 打开登录页
  2. 输入正确的用户名和密码，点击登录
- **测试数据:** username="alice", password="Correct123"
- **预期结果:** 跳转到首页；返回 200；session 中写入 user_id
```

## License

MIT
