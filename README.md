# github-repo-manager（Kimi Skill）

在**无法使用 `git push`** 的环境（沙箱/容器只有 `api.github.com` 可达）中，通过 GitHub REST API 完整管理仓库：

- 逐文件同步（create / update / delete，SHA 冲突处理）
- Actions：查运行、抓日志（302 签名 zip 的正确姿势）、rerun、手动触发
- Pages：开启、变量、SPA 回退、项目页资源前缀
- 多文件单提交 / squash 历史的 Git Data API 四步法（Recipe 7）
- 六个实战踩坑记录（部署锁 / tree-shake 假象 / CDN 延迟 / 空仓库 409 / 沙箱权限 / token 安全）

## 安装

将 `SKILL.md` 放入目标环境的技能目录，目录名与 frontmatter 的 `name` 一致：

```
<skills-root>/github-repo-manager/SKILL.md
```

Kimi 环境中为 `/app/.agents/skills/github-repo-manager/SKILL.md`。

## 使用

对 Kimi 说「更新我的 GitHub 仓库」「部署 Pages」「看看构建为什么失败」等，它会按 skill 内流程执行。

**安全要求**：运行时由用户提供 PAT（`repo` 权限），token 只存会话内存，不写入任何文件。
