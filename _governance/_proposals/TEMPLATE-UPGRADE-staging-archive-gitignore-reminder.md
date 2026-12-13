# TEMPLATE-UPGRADE: staging 归档目录的 .gitignore 启用仓自维护提醒

> 来源：agent-system-template（emily8421/agent-system-template）派生项目回流
> 观察出处：2026-12-13 同步收尾 pitfall 实翻车，本仓 SUMMARY rollup #2 §5 立案
> 母仓 issue：emily8421/ai-project-template#687（2026-12-13 提交，label proposal + from:agent-system-template）
> 状态：**草案 · 待维护者确认**（含建议与待确认项，非既成事实）
> 目标模板版本：ai-project-template v1.86.10+（实施基线；版本判定以维护者 triage 为准）
> Release impact：none（仅新增提案文件，不改 VERSION）
> Release strategy：单独发布（若与路由标注案同轮 triage，可按维护者判断聚合）
> 仓库角色：B 组 · 待上行跨领域（回流母模板）

## 1. 背景

v1.85.2（#636）为 hotspot/pitfall 引入「达阈值自动 staging」口径：已提炼单条归档至 `.ai/token-hotspots-archive/` / `.ai/pitfalls-archive/`（gitignored）。但派生仓的 `.gitignore` **不随模板下行**（各项目自行维护），既有规则文本中「启用仓自行补 .gitignore」的提醒只覆盖主目录：

- `ai/session-rules.md` §4.1：「派生项目启用此机制时，需自行在 `.gitignore` 补 `.ai/token-hotspots/`（`.gitignore` 不纳入下行同步，各项目自行维护）」——主目录有提醒。
- §4.2 / §4.3 staging 归档句只写「（gitignored，……归档而非删除）」，**未提醒启用仓补归档目录条目**。

实例（agent-system-template，2026-12-13）：该仓按 §4.1 提醒补过主目录条目，但 v1.86.10 下行同步带来 staging 新规后**首次执行归档**，`.ai/token-hotspots-archive/` 不在本地 `.gitignore`，`git status` 立即出现 4 份未跟踪残留（`?? .ai/`），需收尾补提交修复。

### 1.1 与既有规则的关系（去重）

- **v1.86.1（#651）global-rules §5 白名单补 archive 目录**：对象不同——白名单管「`.ai/` 准入审计」，本提案管「启用仓本地 `.gitignore` 维护提醒」，互补。
- **v1.85.2（#636）staging 机制本体**：机制为同一族，本提案不改机制，只补其「启用仓本地配置前置」的一句话提醒。
- **§4.1 既有主目录提醒**：层级 / 对象同族但覆盖面不同——本提案是把同款提醒延伸到 v1.85.2 新增的归档目录，消除「主目录有提醒、归档目录无提醒」的不对称（该不对称是实例翻车的直接根因）。
- 收尾说明：本提案不重复以上三者，补的空白是「staging 归档目录的启用仓 `.gitignore` 前置提醒」。

## 2. 拟改（old→new 建议内嵌，不另立 patch 文件）

落点二选一（AI 倾向落点 ①，一句覆盖两处机制；落点 ② 更贴翻车现场）：

**落点 ①（集中式）**：`ai/session-rules.md` §4.1 末尾既有提醒句延伸——

> 「派生项目启用此机制时，需自行在 `.gitignore` 补 `.ai/token-hotspots/`（`.gitignore` 不纳入下行同步，各项目自行维护）。」
> → 同句追加：「启用 staging / rollup 机制的仓还须补 `.ai/token-hotspots-archive/`、`.ai/pitfalls-archive/` 等归档目录条目（同属各项目自维护）。」

**落点 ②（现场式）**：§4.2 与 §4.3 staging 条目 ① 的归档句内各补一短句——

> 「并归档至 `.ai/token-hotspots-archive/`（gitignored，类比 §4.3 `.ai/pitfalls-archive/` 既有口径，归档而非删除）」
> → 「……（gitignored，**启用仓须在本地 `.gitignore` 自补该归档条目**，类比 §4.3 `.ai/pitfalls-archive/` 既有口径，归档而非删除）」

两处均不改机制行为、不新增断言或 CI 门禁（反过度治理口径一致）。

## 3. 影响面

- 所有已启用或即将启用 staging 机制的派生仓（含存量仓在下次大版本同步后启用 staging 的场景）。
- 纯文字提醒，无行为 / 清单 / 断言变化。

## 4. 版本影响

- 提案本身：`Release impact = none`。
- 若采纳实施：预估 `patch`（文案澄清类规范补强，对齐 v1.86.x 同族判据）。

## 5. 验证方式

- 新启用仓按提醒补 `.gitignore` 后执行首次 staging 归档：`git status` 无未跟踪残留。
- triage 引用核实建议：实查 §4.1 / §4.2 / §4.3 当前文本确认提醒缺口仍在（v1.86.10+ 行文）。

## 6. 待确认项

| 事项 | AI 建议 | 备选 |
|---|---|---|
| 落点 ①（集中 §4.1） / 落点 ②（§4.2+§4.3 现场各补） | ①（单点维护，防三处漂移） | ②（翻车现场可见性更高） |
