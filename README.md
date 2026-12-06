# LearnByAgent Skills

一套以「**防假懂问答教学 + 记忆友好型笔记与错题闭环**」为核心的自用 Agent Skills，适用于 Claude Code、Antigravity、Codex、Cursor、WorkBuddy 等支持 `SKILL.md` 规范的 AI 编程助手。

在线收录与说明：[码外 · Skill 馆](https://knnydu.ccwu.cc/skills/)

---

## 包含的两个核心 Skill

| Skill | 定位 | 核心机制 | 文档 |
|---|---|---|---|
| **teacher-student-learning** | 老师-学生问答式教学（防假懂 · 自动记账版） | 开场清旧账 → 模式 A（概念先行）/ 模式 B（先写后教 + 代码认领）→ 因果裁判四原则（零容忍术语堆砌）→ 连续 3 次卡壳熔断 → 闭卷复述与自动记账 | [skills/teacher-student-learning/SKILL.md](./skills/teacher-student-learning/SKILL.md) |
| **note-distiller** | 学习笔记整理与错题闭环（记忆友好化） | 遵循「分层，不压缩」原则：概念骨架前置（3–7 条命题）+ 薄弱点单抽 + 一次性环境安装折叠；联动维护 `<科目>-错题队列.md`（1→3→7 天调度，连对 3 次出队） | [skills/note-distiller/SKILL.md](./skills/note-distiller/SKILL.md) |

---

## 学习闭环如何配合工作

```text
开场：teacher-student-learning 读取 note-distiller 的 <科目>-错题队列.md，抽测到期题目
  ↓
学中：概念先行 / 学生先写代码；只认大白话因果箭头，拒收术语堆砌；3 次卡壳即熔断记入错题队列
  ↓
收尾：学生闭卷口述因果链 → note-distiller 自动把薄弱点、重排后的概念骨架与总览进度写入笔记库
```

---

## 安装方法

### 方式一：使用 Vercel Skills CLI 一键安装

```bash
npx skills add knnybb/learnbyagent
```

### 方式二：克隆后按目录链接 / 复制到全局 Skill 目录

```bash
git clone https://github.com/knnybb/learnbyagent.git
mkdir -p ~/.agents/skills
ln -sfn "$(pwd)/learnbyagent/skills/teacher-student-learning" ~/.agents/skills/teacher-student-learning
ln -sfn "$(pwd)/learnbyagent/skills/note-distiller" ~/.agents/skills/note-distiller
```

> **提示**：如果你使用自己的 Obsidian Vault 路径，可在 `skills/note-distiller/SKILL.md` 第 15–18 行替换为你的本地笔记目录，或在对话开场直接指定目标仓库路径（优先级最高），也可在当前工作区下直接使用 `./vault`。
