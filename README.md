# Agent Skills

这四个 Skill 可以单独使用。把所需的完整目录复制到 Agent 的 skills 目录，保留其中的参考资料、脚本和许可文件。支持显式调用的环境可以直接使用下表中的名称。

| Skill | 适用任务 | 调用示例 |
| --- | --- | --- |
| [Notion 页面写作与设计](notion-page-design/SKILL.md) | 把论文、源码、访谈或笔记整理成可编辑的页面，也可局部更新和排版 | `$notion-page-design` 比较两种图片处理方案，用同一组输入解释差异 |
| [精简表述](concise-writing/SKILL.md) | 合并重复论述，保留作者立场、论据、限制和引用 | `$concise-writing` 精简这段介绍，保留实验条件 |
| [汇报改写](report-writing/SKILL.md) | 将项目进展、方案取舍和计划写成可供决策的汇报 | `$report-writing` 把测试结果整理成项目周报，列出待解决的问题 |
| [LightCraft 修图](lightcraft/SKILL.md) | 通过 LightCraft MCP 调整明暗、色彩与局部区域，比较预览并核对导出 | `$lightcraft` 保留窗外亮部细节，让室内主体更清楚 |

## 写作与文档

在对话中起草、精简和改写可以直接使用已有材料。实际读写在线页面或画板需要相应连接器与访问权限。请说明希望收到草稿，还是直接修改指定页面。

Notion 写作参考包含[研究解读](notion-page-design/references/research-writing.md)、[多来源比较](notion-page-design/references/synthesis-and-comparison.md)、[改写示例](notion-page-design/references/writing-examples.md)和[原生块示例](notion-page-design/references/native-blocks.md)。汇报文档可参考[表格与改写示例](report-writing/references/report-patterns.md)。

## LightCraft

实际修图需要运行 LightCraft 并配置 MCP 连接。接口说明以 0.13.0 为参考，使用时核对当前工具和控件。已打开的照片库使用现有桌面连接。跨系统连接见[操作说明](lightcraft/references/lightcraft-operations.md)。

[风格工作流](lightcraft/references/emulsion-workflow.md)提供六组调色候选和一个使用 Python 3 标准库的[参数脚本](lightcraft/scripts/prepare_style.py)。脚本从给定的设置生成局部调整参数，不连接应用。改编参数附有[上游 MIT 许可](lightcraft/references/emulsion-license.txt)。仓库不包含应用、模型、照片或完整预设包。
