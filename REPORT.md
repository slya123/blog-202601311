# 个人博客 Git 实践 · 自述

- 学号：202601311
- 姓名：liwei
- 专业班级：四川农业大学计科202601
- GitHub 用户名：slya123
- 仓库地址：https://github.com/slya123/blog-202601311
- 生成网页所用大模型：DeepSeek（deepseek-flash）
- 博客包含的板块：头像 / 自我介绍 / 课程学习板块 / 爱好 / 留言区
- 我做的几次修改（逐条对应各次提交）：
  1. `acf2dc5` Initial commit：用 GitHub Desktop 创建仓库时生成的初始提交（README.md、.gitattributes）。
  2. `d65f822` init: 初始化个人博客首页：加入 index.html 和 .gitignore，完成博客第一版。
  3. `16b3ea8` feat: 添加独立 CSS 样式表并美化页面：把内联样式拆到 css/style.css，并补充背景装饰、悬浮反馈和焦点高亮等样式。
  4. `78ff3f3` feat: 将头像替换为个人照片：把“LW”占位改为 images/avatar.jpg，并调整头像的裁剪显示样式。
  5. `32d8dbd` feat: 增加课程学习板块并展示学习进度：为课程卡片增加分类标签、课程总数和自评进度条。
- 本次作业用到的 Git 命令（逐条）：
  - `git init`（实际用 GitHub Desktop 创建本地仓库，效果等同于 `git init -b main`）
  - `git status`
  - `git add .`
  - `git commit -m "init: 初始化个人博客首页"`
  - `git remote add origin https://github.com/slya123/blog-202601311.git`
  - `git remote -v`
  - `git push -u origin main`
  - 之后每次迭代：`git add .` → `git commit -m "feat: ..."` → `git push`
  - `git log --oneline`
  - `git branch -vv`
- 遇到的问题与解决：
  1. 用 GitHub Desktop 创建仓库后，在 PowerShell 执行 Git 命令时出现过 `fatal: not a git repository (or any of the parent directories): .git`。原因是终端没有进入仓库目录；执行 `cd D:\github\GitHub_repository_management\blog-202601311` 后恢复正常。检查后发现提交其实已经成功。
  2. 第一次推送后没有建立好远程跟踪分支；重新执行 `git push -u origin main` 后推送成功，`git status -sb` 显示 `## main...origin/main`。
  3. 在 Windows 上新建无扩展名的 `.gitignore` 时容易误存为 `.gitignore.txt`；用终端创建后确认文件名正确，并用 `git check-ignore -v node_modules/x.js` 验证忽略规则生效。
- 一句话反思：Git 不是“最后再保存一次”，而是把每一次有意义的修改都存成一帧快照；写清楚 commit 说明，就是给未来的自己和老师留下一份看得懂的操作记录。
