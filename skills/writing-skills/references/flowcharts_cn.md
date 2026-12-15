# 技能中的流程图

隶属于 superpowers:writing-skills。

## 流程图用法

```dot
digraph when_flowchart {
    "Need to show information?" [shape=diamond];
    "Decision where I might go wrong?" [shape=diamond];
    "Use markdown" [shape=box];
    "Small inline flowchart" [shape=box];

    "Need to show information?" -> "Decision where I might go wrong?" [label="yes"];
    "Decision where I might go wrong?" -> "Small inline flowchart" [label="yes"];
    "Decision where I might go wrong?" -> "Use markdown" [label="no"];
}
```

**流程图仅用于：**
- 不显而易见的决策点
- 可能过早中止的流程循环
- "何时用 A、何时用 B" 的决策

**绝不要把流程图用于：**
- 参考资料 → 表格、列表
- 代码示例 → Markdown 代码块
- 线性步骤 → 编号列表
- 无语义含义的标签（step1、helper2）

graphviz 风格规则见本目录下的 `graphviz-conventions.dot`。

**为你的人类伙伴生成可视化：** 使用 writing-skills 目录下的 `render-graphs.js` 将技能的流程图渲染为 SVG，在该目录下运行：
```bash
node ./render-graphs.js ../some-skill           # 每张图单独输出
node ./render-graphs.js ../some-skill --combine # 所有图合并到一个 SVG
```
