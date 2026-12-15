# my-rules

我的 AI 工作规则 skill：四道闸「提问确认 → 出计划 → 复核转写 → 分段汇报执行」，外加沟通、省 token、刹车等细则。

## 文件

- `SKILL.md` — 技能正文（给 AI 读）
- `安装说明.txt` — 快速安装说明

## 安装

把仓库放进 AI 的 skills 目录即可（目录名要是 `my-rules`）。

DeepSeek Harness：

```powershell
git clone https://github.com/islandddd/my-rules.git "$env:USERPROFILE\.agents\skills\my-rules"
```

OpenCode：

```powershell
git clone https://github.com/islandddd/my-rules.git "$env:USERPROFILE\.config\opencode\skills\my-rules"
```

不想用 git 的话：在仓库页面点 Code → Download ZIP，解压后把 `my-rules` 文件夹放到上面的 skills 目录。

装好后新开会话，输入 `/my-rules` 加载。

## 更新

```powershell
cd "$env:USERPROFILE\.agents\skills\my-rules"
git pull
```
