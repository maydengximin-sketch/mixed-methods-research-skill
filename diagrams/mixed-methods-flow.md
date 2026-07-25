# 混合方法研究 · 设计与整合图（Mermaid）

> 说明：以下 Mermaid 图可在 GitHub 直接渲染，可截图用于论文/汇报。**替换成你自己的内容**。记号：大写=主导，小写=辅助，`+`=同时，`→`=先后。

---

## 1. 收敛设计（Convergent）

```mermaid
flowchart LR
    Q1[QUAN<br/>定量:收集+分析] --> M{合并 merge<br/>比较/对照}
    Q2[QUAL<br/>定性:收集+分析] --> M
    M --> JD[联合展示<br/>+ 元推论]
    style M fill:#ffd0d0
    style JD fill:#c8f0c8
```

## 2. 解释性序列设计（Explanatory Sequential）

```mermaid
flowchart LR
    A[QUAN<br/>定量:收集+分析] --> B{连接 connect<br/>由结果选样本/提纲}
    B --> C[qual<br/>定性:解释定量]
    C --> JD[联合展示<br/>定量分组 x 解释主题 + 元推论]
    style B fill:#ffd0d0
    style JD fill:#c8f0c8
```

## 3. 探索性序列设计（Exploratory Sequential）

```mermaid
flowchart LR
    A[QUAL<br/>定性:探索] --> B{建构 build<br/>由主题开发工具}
    B --> C[quan<br/>定量:量表/干预验证]
    C --> JD[联合展示<br/>定性主题 x 量表维度 + 元推论]
    style B fill:#ffd0d0
    style JD fill:#c8f0c8
```

## 4. 整合三层次（Fetters, Curry & Creswell 2013）

```mermaid
flowchart TD
    D[设计层整合<br/>选对核心设计] --> Mth[方法层整合<br/>连接/建构/合并/嵌入]
    Mth --> I[解释层整合<br/>联合展示 + 叙事]
    I --> MI([元推论 meta-inference<br/>单一方法给不出的结论])
    style MI fill:#a7c7ff
```

## 5. 记号法速查

```mermaid
flowchart LR
    subgraph 记号
    N1[大写 QUAN/QUAL = 主导]
    N2[小写 quan/qual = 辅助]
    N3[加号 + = 同时并行]
    N4[箭头 → = 先后序列]
    end
```

## 6. "两张皮" vs "真整合"对照

```mermaid
flowchart TB
    subgraph BAD[✗ 两张皮]
    b1[定量结果一节] -.无对话.-> b2[定性结果一节]
    end
    subgraph GOOD[✓ 真整合]
    g1[定量] --> gm{联合展示<br/>对齐+元推论}
    g2[定性] --> gm
    end
    style gm fill:#c8f0c8
```

---

> 提示：Mermaid 节点文字避免使用未转义的特殊字符。如渲染失败，简化括号内内容即可。
