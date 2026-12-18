# Package authoring notes

- Keep this skill focused on Web/H5 component motion, user intent, state changes, and accessible interaction.
- Write new guidance and examples independently. Do not add third-party motion catalogs, code, branding, photos, or fonts.
- Prefer the host project's existing motion utilities. The package also includes an optional browser-native runtime; document its contract without requiring projects to adopt it. There are no third-party runtime dependencies.
- Keep the entrypoint concise; put conditional details in one relevant reference or recipe and link to it.
- When changing package paths or metadata, update `scripts/validate.mjs` and its behavior tests. Run `node --test tests/*.test.mjs` and `node scripts/validate.mjs` with Node 22.
- Do not add a distribution license unless the owner supplies that choice.

# Agent 协作协议（Codex × Muse）

完整协议见主页仓库：https://github.com/AIGC-Xavier/AIGC-Xavier/blob/main/AGENTS.md

要点：GitHub `main` 是唯一源头；技能内容由 Codex 在设计使用中迭代，Muse 只做仓库维护（描述/topics/LICENSE/README 格式/主页同步），不改技能内容；推送前先 pull；提交信息带 `[codex]` 或 `[muse]` 标记；删仓库/改名/归档/force-push 先经用户同意；任务交接在主页仓库开 issue 打 `for-codex` / `for-muse` 标签。
