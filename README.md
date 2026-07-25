# 混合方法研究专项助手 · Mixed Methods Research Skill

**🌐 [English](./README.en.md) | 简体中文**

> 一个面向 **Claude Code / Claude Agent** 的 **混合方法研究（Mixed Methods Research · Creswell / Teddlie & Tashakkori / Fetters）专项**方法学技能包。不是"顺手做点访谈补充问卷"，而是专攻一件事：**如何在同一项研究里有目的地整合定量与定性，并从整合中得出单靠任一方法都给不出的元推论。**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
![Lang](https://img.shields.io/badge/lang-中文%20|%20English-blue)
![Type](https://img.shields.io/badge/Claude-Skill-8A2BE2)
![Scope](https://img.shields.io/badge/覆盖-要不要用混合方法→整合成文-success)
![Refs](https://img.shields.io/badge/文献-50+篇注释书目-orange)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

> 给正在做混合方法、却总卡在"这算不算真混合""我该用哪种设计""整合到底怎么做""审稿人说我是两张皮""联合展示怎么画""元推论怎么写"上的你。

> 核心立场（贯穿全包）：**混合方法的价值不在"既做了定量又做了定性"，而在"整合"——1+1>2 的增值，只发生在你把两股证据真正对话、碰撞、联合起来的地方。**

---

## ✨ 这是什么 / 解决什么痛点

混合方法是社科顶刊近二十年增长最快的取向之一，也是最容易"做成两张皮"的取向。很多论文挂了"混合方法"的名，却在这些地方翻车：

- 明明只是**定量一节、定性一节各说各话**，没有整合，答辩被问"你为什么不各写一篇"；
- **设计名号乱贴**：先定量后定性，却叫"收敛设计"；
- 序列设计**断链**：定性阶段的抽样/提纲跟定量结果毫无关系；
- 遇到定量定性**矛盾就藏起来**，只报一致的——审稿人一眼识破；
- 通篇"二者相互印证"，却拿不出一张**联合展示（joint display）**，也没有**元推论**；
- 哲学立场**不写**，回避"两种范式为什么能混"的质疑。

这个 skill 把"一项经得起国际审稿的混合方法研究该怎么做"沉淀成 Claude 能直接调用的技能包——**每个环节都带判定标准、正反例、追问清单和可套用模板，并附 50+ 篇中外经典与前沿文献注释书目。**

## 🆚 它和 triangulation（三角互证）skill 的区别

- **三角互证**是混合方法的**目的之一**（多来源交叉验证一个结论），也可在单一范式内做。
- **混合方法**是更大的**设计与整合框架**：核心设计 + 整合 + 联合展示 + 元推论。
- 只想"多来源验证一个结论" → 用 `triangulation`；要"两股设计 + 整合成文" → 用本 skill。

## 📂 内容结构

```
mixed-methods-research/
├── SKILL.md                                # 技能主入口（Claude 自动读取）
├── references/                             # 11 份方法学子文档 + 书目（用时先读）
│   ├── 00-should-you-use-mmr.md           # 真混合 vs 拼装 vs multimethod·五大增值理由
│   ├── 01-pragmatism-and-stance.md        # 实用主义·范式之争·不可通约批评的回应
│   ├── 02-core-designs.md                 # 三大核心设计：收敛/解释性序列/探索性序列
│   ├── 03-complex-designs.md              # 嵌入-干预/多阶段/变革/+个案扎根评估
│   ├── 04-research-questions.md           # 三类研究问题（含混合方法问题）
│   ├── 05-sampling-and-data.md            # 抽样配比·两股样本关系·连接点
│   ├── 06-integration.md                  # ★整合：三层次·三方式·避免两张皮
│   ├── 07-joint-displays.md               # ★联合展示·元推论
│   ├── 08-quality-and-legitimation.md     # legitimation·inference quality·GRAMMS
│   ├── 09-writing-and-diagrams.md         # 程序图·方法章·结果章
│   ├── 10-case-library.md                 # 四类研究骨架 + 近年方法学锚点
│   └── bibliography.md                    # ★ 50+ 篇中外经典与前沿注释书目
├── diagrams/mixed-methods-flow.md          # 三设计程序图/整合三层次/记号法/两张皮对照(Mermaid 6图)
├── templates/                              # 程序图·联合展示·整合矩阵·三问题表·方法章
├── README.md / README.en.md / LICENSE
```

## 🚀 安装与使用

**macOS / Linux**
```bash
git clone https://github.com/maydengximin-sketch/mixed-methods-research-skill.git \
  ~/.claude/skills/mixed-methods-research
```

**Windows（PowerShell）**
```powershell
git clone https://github.com/maydengximin-sketch/mixed-methods-research-skill.git "$env:USERPROFILE\.claude\skills\mixed-methods-research"
```

装好后直接对 Claude 说需求即可触发，例如：

- "我做了问卷又做了访谈，这算混合方法吗"
- "我该用收敛、解释性序列还是探索性序列设计"
- "整合到底怎么做 / 审稿人说我是两张皮"
- "帮我做一张联合展示 / 元推论怎么写"
- "混合方法的哲学立场/质量怎么写"
- "帮我写混合方法的方法章 / 画程序图"

## 🎯 七条核心原则

1. **先判断要不要混合**——没有整合诉求就别混。
2. **整合是灵魂**——先想清在哪整合、怎么整合，再收数据。
3. **先声明核心设计**——收敛/序列决定时序与优先级，别名号乱贴。
4. **实用主义是通行立场**——用"问题决定方法"回应范式之争。
5. **联合展示 + 元推论 = 硬成果**——胜过十句"相互印证"。
6. **抽样要交代两股怎么连**——相同/嵌套/平行决定整合层面。
7. **质量用混合方法自己的语言**——legitimation / inference quality / GRAMMS。

## 📚 方法学渊源

完整 50+ 篇见 [`references/bibliography.md`](./references/bibliography.md)。核心：

- Creswell, J. W., & Plano Clark, V. L. (2018). *Designing and Conducting Mixed Methods Research* (3rd ed.). Sage.
- Teddlie, C., & Tashakkori, A. (2009). *Foundations of Mixed Methods Research.* Sage.
- Greene, J. C., Caracelli, V. J., & Graham, W. F. (1989). *EEPA, 11*(3).
- Morgan, D. L. (2007). Paradigms lost and pragmatism regained. *JMMR, 1*(1).
- Fetters, M. D., Curry, L. A., & Creswell, J. W. (2013). Achieving integration in mixed methods designs. *Health Services Research, 48*(6pt2).
- Guetterman, T. C., Fetters, M. D., & Creswell, J. W. (2015). Joint displays. *Annals of Family Medicine, 13*(6).
- Fetters, M. D., & Tajima, C. (2022). Joint displays of integrated data collection. *JMMR.*
- Onwuegbuzie, A. J., & Johnson, R. B. (2006). The validity issue in mixed research. *Research in the Schools, 13*(1).
- O'Cathain, A., et al. (2008). GRAMMS. *JHSRP, 13*(2).

## ⚠️ 免责声明

本 skill 是**方法学辅助工具**，不替代你的学术判断、导师指导与目标期刊规范。所有设计、整合点、联合展示、元推论都必须**从你自己的研究与数据中生成**——案例骨架仅为体例示范。书目页码/版次以原文为准，近年应用请以数据库核对并优先替换成你自己领域的近作。请遵守研究伦理与数据合规。

## 🤝 贡献

欢迎 Issue / PR：补充设计细节、修订判定标准、增补文献与案例、改进翻译。

## 📄 许可

[MIT](./LICENSE)。

---

## ☕ 赞赏支持

如果这个项目帮你把混合方法的"两张皮"变成了"真整合"，欢迎请主包喝杯咖啡 ☕（完全自愿，点个 ⭐ Star 就很开心啦）

| 支付宝 | 微信支付 |
| :---: | :---: |
| <img src="assets/alipay.jpg" width="240" alt="支付宝收款码"> | <img src="assets/wechat.jpg" width="240" alt="微信收款码"> |
| 秘境瑰宝 Mystery Realm | May |

> 也欢迎 Star ⭐ / Fork 🍴 / 分享给同样在做混合方法的同学 🙏
