# Agent Skills：Qoder CLI 1.1.99 引入四档 `skillOverrides`（与 Claude Code 同名同形），官方 Skills 页与设置参考同日同步；五家 Skill 禁用粒度据此重新对齐

日期：2026-11-28
能力字段：`extension-skills`（扩展系统 · Agent Skills）

## 本次改动

每日研究在核对五个产品 2026-11-26 之后的官方更新日志与文档时，发现 Qoder CLI 1.1.99（November 26, 2026）更新日志逐字写 "Added skill enablement management, allowing each skill to be set to Enabled, Show Name Only, Manual Invocation, or Disabled"，且官方 Skills 页与设置参考在 2026-11-28 核对时已同步该机制。本单元只处理这一条：把 Qoder CLI 的 Skill 禁用粒度从「现行文档没有任何 Skill 软禁用键」改写为四档 `skillOverrides`，并据此更新跨产品事实第 10 条「禁用粒度不对齐」。字段总数维持 119。

## 1. Qoder CLI：1.1.99 四档 `skillOverrides` 与 `/skills` State 管理

### 证据坐标

| 材料 | 2026-11-28 | 本仓库此前记录 |
| --- | --- | --- |
| Skills 页 `.md` | 16,215 字节，新增 `## Manage skill availability` 一节 | 13,506 字节（2026-11-26 坐标），无该节 |
| 设置参考 `.md` | 34,119 字节，新增 `skillOverrides` 键与 `## Skill overrides` 一节 | 34,119 字节（2026-11-26 坐标），无任何 `skills.*` 行 |
| 更新日志 `.md` | 152,616 字节，最新 `CLI 1.1.100`／November 27, 2026 | HTML 850,601 字节（2026-11-26 坐标），最新 `CLI 1.1.98`／November 25, 2026 |

### 更新日志逐字条目

`CLI 1.1.99`（November 26, 2026，小节 "Skill Management and BYOK Improvements"）：

> Added skill enablement management, allowing each skill to be set to Enabled, Show Name Only, Manual Invocation, or Disabled

更新日志用自然语言描述四档（Enabled／Show Name Only／Manual Invocation／Disabled），官方文档用配置值 `on`/`name-only`/`user-invocable-only`/`off`，两者一一对应。

### Skills 页 `## Manage skill availability` 一节（2026-11-28 核对，16,215 字节）

适用范围逐字为：

> Ordinary Skills include built-in, user-level, and project-level Skills, but not plugin or enterprise-managed Skills. Their four states control what appears in the model's Skill list and who can invoke them. The table assumes the Skill itself allows the corresponding invocation.

四档状态表：

| State | What the model's Skill list shows | You can run it as a slash command | The model can invoke it automatically |
| --- | --- | --- | --- |
| `on` (default) | Name and description, within the prompt budget | Yes | Yes |
| `name-only` | Name only | Yes | Yes |
| `user-invocable-only` | Hidden | Yes | No |
| `off` | Hidden | No | No |

表后逐字为：

> An `off` Skill is removed from slash command suggestions but remains in `/skills`; its files are not deleted. Author restrictions and permissions still apply: `disable-model-invocation: true` limits every non-`off` state to manual invocation, so **State** offers only `user-invocable-only` and `off`. A Skill with `user-invocable: false` has no user slash command, regardless of its state. Plugin and enterprise-managed Skills have their own controls.

`/skills` 操作三步逐字为：

> 1. Run `/skills`. Press **Tab** to switch sources and use the up and down arrows to select a Skill. Press **Enter** to open its details.
> 2. On **State**, use **←** or **→** to switch between the available states. Each change is saved immediately to the project's local settings (`.qoder/settings.local.json` by default) and applied to the current session. If **Save locally** appears, press **Enter** to keep the current state as a local override.
> 3. To remove the local override, select **Restore Inheritance** and press **Enter**. This removes only that Skill's local override, leaving user and project settings unchanged. The Skill uses the remaining settings or the default state; it is not forcibly set to `on`.

锁定状态逐字为：

> If the details show **State locked by policy** or **State locked by flag**, managed policy or `--settings` controls the state. You cannot change it or restore inheritance in `/skills`.

末尾指向设置参考：

> To set a state for all your projects or share it with your team, use the `skillOverrides` setting（`https://docs.qoder.com/cli/settings-reference#skill-overrides`）.

### 设置参考 `## Skill overrides` 一节（2026-11-28 核对，34,119 字节）

Top-Level Configurations 表 `skillOverrides` 行：object／`{}`／No restart／"Availability state by ordinary Skill invocation name."

正文逐字为：

> Add `skillOverrides` at the top level of a settings file. Use the full, case-sensitive Skill invocation name as the key and omit the leading `/`. For example, use `api-doc-generator` for `/api-doc-generator`. Values must be the strings `on`, `name-only`, `user-invocable-only`, or `off`, not `true`/`false`.

JSON 示例：

```json
{
  "skillOverrides": {
    "review": "on",
    "api-doc-generator": "name-only",
    "maintenance": "user-invocable-only",
    "retired-task": "off"
  }
}
```

优先级与旧键逐字为：

> Overrides merge per full invocation name. Precedence from lowest to highest is user settings, project settings, local settings, `--settings`, then managed policy. Use user settings for personal defaults across projects, project settings for team-shared defaults, and local settings for personal overrides in the current project. Project and local settings require a trusted directory. Without a configured value, the default is `on`, subject to author invocation restrictions. A legacy `skills.disabled` entry counts as `off` if the same settings layer has no `skillOverrides` entry for the Skill.

重载口径逐字为：

> After editing a settings file, run `/skills reload` to apply the change in the current session.

### 与 Claude Code `skillOverrides` 的对照

两家键名、四个取值与语义完全相同：

| 维度 | Claude Code | Qoder CLI |
| --- | --- | --- |
| 键名 | `skillOverrides` | `skillOverrides` |
| 取值 | `on`/`name-only`/`user-invocable-only`/`off` | 同 |
| `/skills` 操作 | Space 循环、Esc 保存到 `.claude/settings.local.json` | ← → 切换、即时保存到 `.qoder/settings.local.json` |
| Plugin Skill | "Plugin skills are not affected by `skillOverrides`." | "Plugin and enterprise-managed Skills have their own controls." |
| 别名处理 | managed settings 或 `--settings` 里按别名写的条目应用到别名背后的 Skill（只能收紧） | 官方没有等价说明 |
| `off` 的额外效果 | 同时从 Remote Control 与 Agent SDK 的命令列表隐藏 | 官方只写从 slash command suggestions 移除、仍在 `/skills` 可见 |
| 旧键兼容 | 无 | `skills.disabled` 在同层无 `skillOverrides` 条目时视为 `off` |
| 锁定状态 | 无等价表述 | "State locked by policy" 或 "State locked by flag" |
| Restore Inheritance | 无等价表述 | 移除本地覆盖、取剩余设置或默认值 |

### 未确认项

- `skillOverrides` 是否影响 MCP Skill：Qoder CLI 没有 MCP Skill 来源，该问题不适用。
- 企业托管 Skill 的「独立控制」具体是什么：官方只写 "Plugin and enterprise-managed Skills have their own controls."，没有给出键名或入口。
- `user-invocable: false` frontmatter 键在主 Skills 页没有同步，只在 SDK Skills 页有 `disable-model-invocation` 的官方文字。

## 2. 五家 Skill 禁用粒度重新对齐

本单元把跨产品事实第 10 条「禁用粒度不对齐」改写如下：

| 产品 | 逐个 Skill 禁用 | 整层禁用 | 旧键兼容 |
| --- | --- | --- | --- |
| Claude Code | `skillOverrides` 四档（`on`/`name-only`/`user-invocable-only`/`off`）+ `/permissions` 的 `Skill(name)` deny 规则 + SKILL.md `disable-model-invocation`/`user-invocable`/`paths` | `disableBundledSkills` 关内置层；MCP 来源走 `Skill(mcp__<server>__*)` 权限规则 | 无 |
| Codex | `[[skills.config]]` 按 `path` 或 `name` 设 `enabled = false`（后写条目胜出）+ SKILL.md `allow_implicit_invocation: false` | `[skills.bundled] enabled = false` 关内置层（限当前项目已信任 `.codex/config.toml`） | 无 |
| Qwen Code | `skills.disabled` 按名称列表 + `skills.defaultDisabled` + SKILL.md `disable-model-invocation` | `skills.disabledLevels` 按层级（`project`/`user`/`extension`/`bundled`） | 无 |
| Kimi Code | SKILL.md `disableModelInvocation: true` 逐个关闭模型自动调用 | `builtin_product_skills` 关介绍自身的内置 Skill | 无 |
| Qoder CLI | **1.1.99 起** `skillOverrides` 四档（与 Claude Code 同名同形）+ SKILL.md `disable-model-invocation`/`user-invocable` | Plugin 与企业托管 Skill 有独立控制（键名未确认） | `skills.disabled` 在同层无 `skillOverrides` 条目时视为 `off` |

据此，「Qoder CLI 现行文档没有任何 Skill 软禁用键」的旧结论作废。五家里现在有三家（Claude、Qwen、Qoder）提供逐个 Skill 的配置键禁用，其中 Claude 与 Qoder 的四档取值完全相同；Codex 只有二值 `enabled = false`；Kimi 仍只靠 frontmatter。

## 3. 其余四家本次无新变化

- **Claude Code**：v2.1.332（2026-11-25）的 `PreSkillShellCommand` Hook 事件属 `extension-hooks` 字段，2026-11-26 那轮已标注「本次未处理」，本单元不处理。Skills 页（121,182 字节）与设置参考在核对日期没有 `skillOverrides` 的新变化。
- **Codex**：最新稳定 Release `rust-v0.172.0`（2026-11-24）与 Skill 相关的唯一条目是 bundled `openai-docs` skill 覆盖 GPT-6.2 迁移；`rust-v0.174.0-alpha.1`–`alpha.9` 的发布说明正文各只有 25 字节，没有任何条目。Build skills 页（11,396 字节）与配置参考在核对日期没有新变化。
- **Qwen Code**：v0.29.0（2026-11-28）与 Skill 相关的两条都是 managed-agent 或 autofix-pr 内部改动（PR #18099 外部 Workspace 创建时接受调用方 Skill 目录、PR #18546 加固 in-place skill 规则），不属 CLI TUI Surface 的 Skill 禁用粒度。设置参考（452,500 字节）的 `skills.*` 五行在核对日期没有新变化。
- **Kimi Code**：最新稳定 2.8.1（2026-11-26）只有三条修复（取消 Gemini/Vertex AI 请求时立即关闭连接、取消时保留 token 用量、修复 `unloaded_tool` 错误），没有任何 Skill 条目。`docs/zh/customization/skills.md`（8,131 字节）在核对日期没有新变化。

## 同步范围

- `site/data.js`：`extension-skills` 行 Qoder 单元格追加 `skillOverrides` 四档与 `/skills` State 管理；新增 3 个来源 `qoder-skills-page-20261128`、`qoder-settings-skill-overrides-20261128`、`qoder-changelog-1199-skills`，既有来源零删改，来源总数由 1,412 增至 1,415；`updatedAt` 维持 2026-11-28。
- `site/extension-details.js`：`extension-skills` 的跨产品事实第 10 条「禁用粒度不对齐」改写 Qoder CLI 部分；Qoder 产品记录 `conditions` 补入四档状态表、`/skills` 操作三步、`skillOverrides` 键、优先级、旧键兼容、锁定状态与 Restore Inheritance；`sources` 数组加入 3 个新来源。`value` 与 `status` 由 `createDetail` 从主表派生，自动跟随。
- `docs/05-扩展系统矩阵.md`、`docs/capabilities/extensions/extension-skills.md`、`docs/capabilities/extensions/README.md` 及其余七类能力文档的核对日期由 `npm run generate` 重新生成。
- `docs/09-版本与证据.md`：Qoder CLI 行主要材料补入 Skill 启用管理的复核结论。
- `README.md`：核对日期维持 2026-11-28。
- 能力字段总数维持 119，未新增字段。

## 本次未处理

同批一手材料里还有以下条目属其他能力字段，留待后续研究单元：

- Claude Code v2.1.332 的 `PreSkillShellCommand` Hook 事件，属 `extension-hooks`，2026-11-26 那轮已标注「本次未处理」。
- Claude Code v2.1.332 的 "Added "Always deliver" to the prompt for held messages from other sessions"，属 `session-messaging`。
- Qwen Code v0.28.7 的 "The interactive CLI saves reasoning effort and context window per model and restores them on model switch or relaunch"（PR #18316），属 `model-effort`。
- Qwen Code v0.28.7 的 "Mods written for Claude Code 2.1.332 now load in Qwen Code"（PR #18435），属 `extension-hooks`。
- Qwen Code v0.28.7 的 "Worktree snapshots are retained per workspace by a configurable count and restored on reopen; worktree.maxRetained set to zero disables sweeping"（PR #18009），属 `execution-worktree`。
- Qoder CLI 1.1.99 的 `QODER_FEATURE_WORKFLOWS_DISABLE` 环境变量，属 Workflows 开关。
- Qoder CLI 1.1.100 的 "Improved the prompt for automatically denied permissions in Headless mode"，属 `security-noninteractive`。
