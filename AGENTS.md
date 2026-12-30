# AGENTS.md · src/lambo-subtitle-edit（AI 必读）

- 本仓库角色：Linux 源头（main）
- 平台：`http://192.168.81.122`　Token：`~/.config/codegit/token`　工具：`codegit`
- 上传前自检：`uname -s`、`git remote -v`、`git branch --show-current`；Linux 只推 `src/main`，Windows 只推 `win/win-*`
- 默认私有；仅用户明确要求分享时才将 `dist` 仓库/Release 设公开
- 先写 `PLAN.md` → 生成代码 → 补 `README.md`；探测与数据库文档放 `DOCS/`
- 发版：`codegit release <org>/<repo> <tag> <文件...>`；禁止擅自推 GitHub / AUR
- **敏感信息（账号密码、token、密钥）一律存到私有库 `tsg/vault/<项目名>/`，禁止写入本仓库**（`codegit vault <项目名>` 建目录）
- 完整说明：<http://192.168.81.122/docs/ai-agent-guide>
