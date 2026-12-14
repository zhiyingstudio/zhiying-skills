# 贡献指南

感谢你关注 **Zhiying Skills**。本仓库收集可复用的 Agent 技能（`skills/`）和专家包（`experts/`），所有内容以 MIT License 开源。

## 维护者

- 主要维护者：Gong Shuai（GitHub: [@zhiyingstudio](https://github.com/zhiyingstudio)）
- 维护职责：审核技能元数据、整理文档与示例、处理 Issue、维护版本记录和仓库兼容性说明。

## 目录约定

### 技能目录 `skills/<skill-name>/`

每个技能建议包含：

- `SKILL.md`：Agent Skills 元数据与执行指令；frontmatter 中的 `name` 必须与目录名一致。
- `README.md`：用途、适用场景、安装方式、输入输出和注意事项。
- `preview.jpg`：技能效果预览图。
- `scripts/`、`examples/`、`references/` 等：脚本、示例或参考资料（按需提供）。

### 专家包目录 `experts/<expert-name>/`

每个专家包建议包含：

- `README.md`：角色定位、团队分工、使用方式和示例。
- `.codebuddy-plugin/plugin.json`：专家包元数据。
- 团队型专家包可按需提供 `settings.json`。

## 提交 Issue

### Bug 报告

请写明：技能或专家包名称、使用的 Agent 工具、期望行为、实际行为、复现步骤，以及截图或日志。不要提交账号、密钥、付费链接等敏感信息。

### 功能建议

请说明使用场景、希望解决的问题、建议方案，以及是否已有替代做法。技能类建议应优先保证通用性和可复用性。

## 提交 Pull Request

PR 请先关联对应 Issue，或在描述中说明背景。提交前请完成以下检查：

- [ ] `SKILL.md` 的 `name` 与目录名一致，`description` 非空。
- [ ] 新增或修改的 Markdown 链接可正常访问。
- [ ] 新增 `package.json` 可以正常解析。
- [ ] Python 脚本通过语法检查；JavaScript / MJS 文件通过 `node --check`。
- [ ] 不写入密码、API Key、私钥或未经授权的业务数据。
- [ ] 保留 MIT License 署名；贡献内容默认按 MIT License 发布。

## 本地自检参考

```bash
# Python 语法检查
python3 -m compileall -q skills

# JavaScript / MJS 语法检查
find skills experts -type f \( -name '*.js' -o -name '*.mjs' \) -print0 | xargs -0 -n1 node --check
```

## 兼容性原则

技能采用 Agent Skills 的 Markdown + YAML frontmatter 结构，应尽量保持工具中立：通用指令放在 `SKILL.md`，工具特有安装位置写在 README 说明中；不要把某个私有运行时的专属格式作为唯一入口。
