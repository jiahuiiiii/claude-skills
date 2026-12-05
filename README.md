# claude-skills

My Claude skills. 我自己做的 Claude skills。

## 🎮 golden-finger-system 金手指系统

把学习变成短剧「系统流」：Claude 化身绑定在你身上的系统，用境界、XP、每日任务、Boss 战带你学任何东西——自学一个主题、读完一本书、刷完一门网课、考一张证书，或者做完一个项目。

Turns learning into a Chinese short-drama "system" story: Claude becomes the System bound to you and levels you up with realms, XP, daily quests and boss fights — for any topic, book, online course, certificate or project.

**特点**

- 经验只奖励产出：读完不算，要通过系统验收（回忆题、费曼讲解、交作品）
- 支持三种功法：自创功法、外部秘籍（书/网课/证书，照搬原目录）、修炼项目
- 定时催更：每天两次推送，偷懒会扣 XP、境界不稳，但惩罚封顶、可以用 5 分钟赎罪任务赎回
- 说「停止提醒」立刻停

**开始**：对 Claude 说「系统，我想学 XXX」或「系统，我要读完《XXX》」。

### 安装

**Claude Code**

```bash
git clone https://github.com/jiahuiiiii/claude-skills.git
cp -r claude-skills/golden-finger-system ~/.claude/skills/
```

**Claude app（网页 / 桌面）**

把 `golden-finger-system` 文件夹压缩成 zip，在 Claude 的技能设置里上传。

```bash
zip -r golden-finger-system.zip golden-finger-system
```

### 注意

- 催更功能需要 Claude 支持定时任务和记忆；没有的话，系统会改成每次上线时结算缺勤。
- 系统会搜索真实的学习资源，但链接和课程大纲仍建议自己核实。
