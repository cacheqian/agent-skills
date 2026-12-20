# 原生块与 Mermaid 示例

这些是支持 Notion-flavored Markdown 的连接器示例。先确认当前连接器的格式；根据文章选择需要的块，不默认插入整套示例。下面展示的是要传给连接器的内容，外层代码围栏仅用于阅读。

## 摘要、分栏与折叠

下面是虚构的图片处理示例。块之间留空行。折叠块的标题写在开始标签的下一行，空一行再放子块。保留原有代码围栏时，外层围栏比内部最长的连续反引号更长。

```text
<callout icon="💡" color="blue_bg">
**整批图片要等最慢的一张。** 三张图并行处理，全部完成后一起显示。优化已经很快的小图，整批等待时间仍然不变。
</callout>

<columns>
<column ratio="50">
**首张可见**

逐张显示时，关注最先完成的图片。
</column>
<column ratio="50">
**整批可见**

整批显示时，关注最后完成的图片。
</column>
</columns>

<toggle>
展开查看计算条件

三张图同时开始，分别用时 2 秒、4 秒和 8 秒。忽略其他开销，整批等待时间取最大值，即 8 秒。
</toggle>
```

长页可以把 `<table-of-contents />` 单独放一行。用 `<toggle heading="h2">` 创建可折叠的二级标题。普通标题下的段落与标题是同级块。决定所需的限制放在折叠之外。

## 对照表

普通表格用管道语法。单元格内的竖线写成 `\|`，换行用 `<br />`。表格单元格只放行内内容。

```text
| 做法 | 小图耗时（秒） | 整批等待（秒） |
| --- | --- | --- |
| 原流程 | 2 | 8 |
| 加速小图 | 1 | 8 |
```

需要颜色或列宽时使用带样式的表格。同一张表只用一种语法。

```text
<table fit-page-width="true" header-row="true">
<tr color="blue_bg">
<th>做法</th>
<th>小图耗时（秒）</th>
<th>整批等待（秒）</th>
</tr>
<tr>
<td>原流程</td>
<td>2</td>
<td>8</td>
</tr>
<tr>
<td>加速小图</td>
<td>1</td>
<td>8</td>
</tr>
</table>
```

## 图片与可编辑图并存

从 fetch 结果核对原图的实际引用。仅追加图时保留原块，无需再次插入图片。在原图及其原有说明之后，以精确匹配方式追加以下内容。已有 Mermaid 时按用户意图更新它，避免重复添加。

````text
### 资料如何进入检索流程

资料先经过处理与索引，检索结果不足时可以按地址读取原文。

```mermaid
flowchart LR
  subgraph INPUTS["01 · 输入资料"]
    direction TB
    DOC["文档<br>规则与参考资料"]
    MEMORY["记忆<br>事实与历史经验"]
    PROCESS["内容加工<br>解析 · 摘要 · 索引"]
    DOC ~~~ MEMORY
    MEMORY ~~~ PROCESS
  end

  subgraph STORE["02 · 上下文存储"]
    direction TB
    ENTRY["统一访问入口<br>内容地址与权限"]
    CONTENT["内容存储<br>摘要 · 概览 · 正文"]
    INDEX["检索索引<br>语义定位与元数据"]
    ENTRY --> CONTENT
    CONTENT ~~~ INDEX
  end

  subgraph USE["03 · Agent 使用"]
    direction TB
    RETRIEVE["一次检索<br>召回 → 可选精排 → 上下文"]
    VERIFY["继续查证<br>查找位置 · 读取正文 · 核对依据"]
    RETRIEVE -->|"仍缺依据时"| VERIFY
  end

  INPUTS -->|"存入"| ENTRY
  STORE -->|"检索"| RETRIEVE
  VERIFY -.->|"按地址读取"| CONTENT

  classDef input fill:#eff6ff,stroke:#bfdbfe,color:#1d4ed8,stroke-width:2px;
  classDef gateway fill:#ecfdf5,stroke:#a7f3d0,color:#0f766e,stroke-width:2px;
  classDef storage fill:#ffffff,stroke:#cbd5e1,color:#0f172a,stroke-width:2px;
  classDef agent fill:#f5f3ff,stroke:#ddd6fe,color:#6d28d9,stroke-width:2px;
  class DOC,MEMORY input;
  class ENTRY gateway;
  class PROCESS,CONTENT,INDEX storage;
  class RETRIEVE,VERIFY agent;
  style INPUTS fill:#f8fafc,stroke:#e2e8f0,color:#0f172a,stroke-width:2px;
  style STORE fill:#f8fafc,stroke:#e2e8f0,color:#0f172a,stroke-width:2px;
  style USE fill:#f8fafc,stroke:#e2e8f0,color:#0f172a,stroke-width:2px;
```

图中实线表示处理与检索，虚线表示按需查阅原文。
````

这是架构表达示例，不意味着所有系统都有这些节点或链路。`~~~` 是仅参与布局的不可见连接，不代表业务流；`-->` 是实线关系，`-.->` 是虚线关系。业务连线与标签应按资料重新确认。

## Mermaid 编辑要点

- 使用原生代码块语言 `mermaid`，不要将代码上传成图片或外部嵌入。
- 节点用稳定的英文 ID，展示文字放在双引号中；中文、URI、括号和其他特殊字符放在引号内。
- 节点内换行用 `<br>`，不要用字面量 `\n`；代码块内容不进行 Markdown 反斜杠转义。
- 用 `subgraph` 分组，用 `classDef`/`class` 复用配色。简单的两到三类配色通常足够。
- 图复杂时减少单节点文字，把解释放在图外。保留理解流程所需的主链与关键回路。
- `direction TB` 与外部连线同时使用时，渲染器可能按整体布局重新排列。不能保证与原图相同尺寸、等宽三列或固定箭头位置。
- 不假设 Notion 内置最新 Mermaid 版本。优先基础 flowchart 语法；新语法或复杂初始化配置在客户端确认兼容后再用。
- 回读确认源码保存与语言正确；若没有客户端预览，不将回读当作视觉渲染验证。

## 官方入口

- [Notion 原生 Mermaid 与 Preview / Split](https://www.notion.com/releases/2021-12-23)
- [Notion 分栏、标题与分隔线](https://www.notion.com/help/columns-headings-and-dividers)
- [Notion 内容样式与 Callout](https://www.notion.com/help/customize-and-style-your-content)
- [Mermaid flowchart 语法](https://mermaid.js.org/syntax/flowchart.html)
