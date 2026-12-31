# 讲明白 · Explain Clearly

一套给 Codex、Claude Code 等助手使用的写作 Skill。适用于入门书、教程、科普和工作中的解释性文字。用读者已有的知识补齐推理，再把话写自然。默认沿用目标读者的语言。

## 看一个例子

原稿写“系统仅保留增量，首次同步需要完整快照”。

> 假设仓库给你发来两条记录。周一入库 5 箱，周二出库 2 箱。你能算出两天里多了 3 箱。可现在仓库里一共有几箱？
>
> 还得知道周一入库前有多少箱。假如那时有 20 箱，现在就有 23 箱。第一次同步时，程序也需要这样一份记录起点的完整清单，叫快照。此后每次只记变化的部分，叫增量。

如果读者已经懂同步，只想核实操作顺序，答案可以短到一句。“先载入完整快照，再按顺序应用快照之后的增量。”

## 安装与使用

[下载技能包](https://github.com/MIUNOo/explain-clearly/releases/latest/download/explain-clearly.zip)，解压后把整个 `explain-clearly` 文件夹放到下表中对应的位置。打开这个文件夹，应该能直接看到 `SKILL.md` 和 `references/`。技能本身无需额外的 API 密钥或程序。

|工具|个人技能目录|示例|
|---|---|---|
|[Codex](https://developers.openai.com/codex/skills/)|`~/.agents/skills/explain-clearly/`|`$explain-clearly 给刚接触摄影的人解释快门速度，说明为什么照片会糊。`|
|[Claude Code](https://code.claude.com/docs/en/skills)|`~/.claude/skills/explain-clearly/`|`/explain-clearly 改写这一节。读者已经会写循环，第一次学递归。`|

如果你已经装了 Git，也可以选下面一组命令安装，跳过下载和解压。

**Codex**

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/MIUNOo/explain-clearly.git ~/.agents/skills/explain-clearly
```

**Claude Code**

```sh
mkdir -p ~/.claude/skills
git clone https://github.com/MIUNOo/explain-clearly.git ~/.claude/skills/explain-clearly
```

如果使用其他助手，可以直接把 [SKILL.md](SKILL.md)、[改写示例](references/examples.md) 和 [长文编辑](references/long-form.md) 作为文本交给它。

读者背景按任务提供。有篇幅、证据或版式限制时一并说明。只想润色可以明确说“保留篇幅和顺序”。处理长文可以说“先读全书，只试改第二章，旧稿留作对照”。

## 怎么判断有没有用

请一位目标读者把刚才的例子换个条件再做一次。比如把起点改为 12 箱，对方能否算出 15 箱，并说清没有起点时能知道什么？更多试题见 [验收案例](tests/cases.md)。实际输出由所用模型和材料决定，文风改善无法替代事实核查。

## 设计来源

受 [humanizer-zh](https://github.com/ai-zixun/humanizer-zh) 的中文编辑、[human-writing](https://github.com/KKKKhazix/human-writing) 的叙述方式和 [Teach](https://github.com/grandiser/teach-skill) 的教学方法启发。本项目独立编写指令与示例，不依赖这三个项目。书稿和读者资料不属于技能包。
