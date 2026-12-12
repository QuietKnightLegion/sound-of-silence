# 寂静之声：给 agent 的项目规则

网站记录因内容被中国大陆平台删除的中文播客，用 VitePress 构建，源文件在 `docs/`。仓库是公开的。

## 沟通

- 所有 agent 都用中文和用户沟通，包括回复、提问、汇报和委派给子 agent 的任务说明。代码、命令、文件名和提交信息照常用英文。

## Git

- 只用仓库本地配置的 Quiet Knight 身份提交。提交前确认 `git config user.name` 是 Quiet Knight，不传 `--author`，不加共同作者或其他署名行。
- 提交信息、文件内容和任何发往 GitHub 的东西里，不出现维护者的真实姓名、个人邮箱或个人用户名。
- 不在这个仓库上使用 `gh`：本机 `gh` 登录的不是本项目的账号。
- `origin` 走专用的 SSH 别名，不要改成 HTTPS 地址。
- 改完文件就提交，用 Conventional Commits。只在用户要求时推送，推送前用 `ssh -T github-qkl` 确认对方回应的是 QuietKnightLegion。

## 内容

- `docs/podcasts/` 的新增和修改要等用户确认。新增节目时在 `docs/.vitepress/config.mts` 的侧边栏加一行，首页列表会自动跟随。
- `docs/pending.md`（待核实）和 `docs/rejected.md`（已排除）是公开页面，线索有了结论就从待核实删除，不累积历史。写法：
  - 只写打开原文核对过的内容，搜索摘要不能直接写上去。
  - 每条写清是谁的说法、还不清楚什么，不把猜测写成事实。
  - 不写普通网友的用户名，不链接普通听众的个人帖子，不放网盘或音频直链。主播的公开说明和媒体报道可以链接。
  - 不写没有出处的、关于具体个人的负面说法。
- `.scan/` 存放扫描报告和原始记录，已被 git 忽略，绝不提交。
- 页面里的 audio.com 播放器会拦截自动访问，脚本检查时返回 403 不代表链接失效，要请用户在浏览器里确认。

## 扫描

用 `scan` skill（`.agents/skills/scan` 或 `.claude/skills/scan`，两者是同一份）。监控清单在 `scan/watchlist.json`。

## 可选的后续任务

用户提出过，还没开始做。做完就从这里删掉。

- 找一个比 audio.com 更稳定、在大陆网络下也更容易打开的音频托管，用来替换现有的 audio.com 播放器。audio.com 对网络和 IP 的限制比较明显，网速慢时可能加载不出来。
