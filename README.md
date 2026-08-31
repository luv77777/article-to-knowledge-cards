# make-knowledge-cards

把一篇长文章变成 5~8 张知识卡片，每张卡片只讲一个核心知识点，配上通俗解释和自测题，适合碎片化学习和反复复习。

## 解决什么问题

读完一篇长文章后，能记住的往往只有几个要点。传统的全文摘要太长、不便复习；手动整理笔记又费时。这个 Skill 自动把文章拆成一组独立的知识卡片——每张卡片自包含、可单独翻阅，帮你用最少时间抓住真正重要的东西。

## 主要功能

- **智能提取**：从文章中识别真正有价值的知识点，过滤过渡句和套话
- **一卡一点**：每张卡片只讲一个知识点，不同卡片之间不重复
- **通俗解释**：用日常语言和类比重新表述，不照搬原文术语
- **自测巩固**：每张卡片附带具体的例子或有明确答案的自测题
- **适配多种文章类型**：技术教程、科普文章、历史人文、观点评论、实用指南各有侧重
- **忠于原文**：不编造原文没有的数据和论断，信息不足时不强行凑数

## 安装

将 `skills/make-knowledge-cards/` 目录复制到你的 AI Agent 平台的 Skill 目录下即可。

```bash
# 示例：复制到 Claude Code 的 skills 目录
cp -r skills/make-knowledge-cards ~/.claude/skills/

# 或复制到任意 Agent 的工作区
cp -r skills/make-knowledge-cards /path/to/your/agent/workspace/skills/
```

安装后，Agent 会自动识别 SKILL.md 中的触发词并加载技能。

## 使用方法

安装 Skill 后，用以下任一方式触发：

**方式一：直接粘贴文章**

```
请帮我把这篇文章做成知识卡片：

（粘贴文章正文）
```

**方式二：提供本地文件路径**

```
请把这个文件做成知识卡片：path/to/article.md
```

支持 `.md` 和 `.txt` 文件。暂不支持网页 URL、PDF、Anki 导出和图形界面。

以下关键词也会触发此技能："知识提炼"、"做成卡片"、"knowledge cards"、"提取要点"、"总结成卡片"、"学习笔记卡片"。

## 输入输出示例

### 输入

一篇关于 Python GIL 的技术文章（约 1000 字）：

```
# Python 的 GIL 到底是什么？为什么多线程有时候反而更慢？

如果你用 Python 写过并发程序，大概率遇到过这样的困惑：
明明开了多个线程，程序却没有变快，有时候甚至比单线程还慢。
罪魁祸首往往是 GIL——全局解释器锁（Global Interpreter Lock）。

## GIL 的本质

GIL 是 CPython 解释器中的一把互斥锁，它的作用是确保同一时刻
只有一个线程在执行 Python 字节码。无论你创建了多少个线程，
在任意一个时间点上，只有一个线程能真正运行 Python 代码。
...
```

### 输出

7 张知识卡片，每张包含四个字段：

```
## Python 的 GIL 与多线程 知识卡片

### 卡片 1：GIL 是什么

**核心知识**
GIL（全局解释器锁）是 CPython 解释器中的一把互斥锁，
保证同一时刻只有一个线程在执行 Python 字节码。

**简明解释**
你可以把 GIL 想象成一间只有一个钥匙的厨房——不管来了多少个
厨师（线程），同一时刻只能有一个人进去做菜。其他厨师要么在
门口排队等着，要么去做洗菜切菜这类不需要厨房的活（I/O 操作）。
所以就算你开了 10 个线程，跑 Python 代码的永远只有一个。

**例子 / 自测**
自测：如果你创建了一个 16 线程的 Python 程序来做大整数运算，
同一瞬间最多有几个线程在真正执行 Python 代码？答案：1 个。

---

### 卡片 2：GIL 对 CPU 密集型任务的影响
...
```

更多完整的输入输出示例见 `examples/` 目录，涵盖技术、科普、历史三种文章类型。

## 项目结构

```
first-skill/
├── .gitignore
├── LICENSE                            # MIT License
├── README.md
├── examples/                            # 测试用的输入输出示例
│   ├── test-tech-python-gil.md          # 技术类输入：Python GIL
│   ├── test-output-tech.md              # 技术类输出：7 张卡片
│   ├── test-science-sleep.md            # 科普类输入：睡眠与记忆
│   ├── test-output-science.md           # 科普类输出：6 张卡片
│   ├── test-history-constantinople.md   # 历史类输入：君士坦丁堡陷落
│   └── test-output-history.md           # 历史类输出：7 张卡片
└── skills/
    └── make-knowledge-cards/
        ├── SKILL.md                     # Skill 核心指令
        └── agents/
            └── openai.yaml              # Agent 平台配置
```

## 开发

使用 skill-creator 的验证脚本检查 Skill 格式：

```bash
pip install pyyaml
python path/to/skill-creator/scripts/quick_validate.py skills/make-knowledge-cards
```

## License

MIT
