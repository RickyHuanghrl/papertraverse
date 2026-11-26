# PaperTraverse

[English](README.md) | 简体中文

面向多轮文献研究的 Markdown 工作流和可独立使用的 agent skills，适用于阅读过程仍会分叉、推翻旧假设或重新定义问题的阶段。

## 仓库内容

| 路径 | 用途 |
| --- | --- |
| [AGENTS.md](AGENTS.md) | 文件型代理的统一入口；按任务选择对应 skill，并约定证据记录与修订规则 |
| [WORKFLOW.md](WORKFLOW.md) | 英文正式版完整工作流，涵盖目录约定、检索关系、阅读状态、证据规则、分支调整与交接 |
| [skills/research-paper-reading/](skills/research-paper-reading/SKILL.md) | 单篇阅读与补读 skill，附[速读模板](skills/research-paper-reading/assets/quick-note.md)、[精读模板](skills/research-paper-reading/assets/paper-note.md)和[按贡献类型阅读指南](skills/research-paper-reading/references/reading-by-contribution.md) |
| [skills/open-research-exploration/](skills/open-research-exploration/SKILL.md) | 开放探索、专题综合与构想 skill，附[专题综合模板](skills/open-research-exploration/assets/topic-synthesis.md)和[构想笔记模板](skills/open-research-exploration/assets/idea-note.md) |

执行流程、SKILL.md、模板和阅读指南维护英文正式版；研究产出的笔记、专题和报告可指定中文或其他语言。

## 大致使用流程

1. **从当前卡点开始或接续。** 可从新现象、起点论文，或已有项目里某句拿不准的判断切入，沿用原有目录名和文献编号。
2. **双向探索与筛选。** 一面向外从实际需求和其他领域术语搜寻新思路，一面向内沿已有假设和引文追查基础方法与反例。先在文献登记表中记录筛选结论，再决定是否读正文。
3. **按决策需要确定阅读深度。** 筛选（`Screened`）只记入文献登记表；开始读正文或核查图表、附录后，再为该论文建立一份主笔记，后续补读沿用同一份。按实际核查范围标注状态（`Screened`、`Skimmed`、`Partly read`、`Read in depth`），不按固定先后推进：背景论文可以停在 `Skimmed`，只核读了附录或关键图表可以直接标为 `Partly read`。记录实际阅读版本、逐实验比较条件和稳定主张编号（如 `R02 / C1 / Fig. 3b / v2`）。
4. **跨论文综合与方向比较。** 围绕共同问题在持续更新的专题里对齐证据，值得单独推敲的想法拆成独立构想笔记。比较候选方向时，把研究价值、证据与方法基础、实施条件和文稿成熟度分开看，避免因某份草稿写得更长而误判优劣。
5. **补读回溯与跨轮交接。** 新证据（例如补读附录或发现更相近的已有工作）改变了原有判断时，在主笔记原地修订（保留原主张编号），按编号查出受影响的专题和构想，只改依赖该条件的段落，并在结尾留下下一轮可直接执行的具体动作。

## 使用方式

- **交给文件型代理运行：** 在支持读写文件的代理中打开本仓库，提供你的研究目录位置，请代理先读 [AGENTS.md](AGENTS.md)。
- **安装为独立 skill：** 将 `skills/research-paper-reading/` 和 `skills/open-research-exploration/` 复制到代理的 skill 发现目录。每个 skill 文件夹自带所需模板和指南，可单独使用。
- **手工使用：** 从 `skills/*/assets/` 的任意模板中，复制分隔线 `---` 以下的正文到你的研究目录（分隔线以上为本仓库内的说明），按 [WORKFLOW.md](WORKFLOW.md) 维护笔记。

### 常用指令示例

开启探索：

> 请先读 AGENTS.md。围绕【问题或现象】开展调研，从【起点论文、已有笔记或领域】出发。结果保存在【我的研究目录】，用中文写作。使用 open-research-exploration，同时沿已有线索和相邻领域术语检索，记录覆盖范围，带回有原文依据的候选分支。

阅读或补读论文：

> 使用 research-paper-reading 处理【论文、DOI 或本地 PDF】，用于判断【待决定的问题】。用中文更新【已有主笔记或笔记目录】。用一个实例讲清方法步骤，记录【主张】对应的版本、原文位置和逐实验条件，区分作者报告与你的推断。

复核判断或附录：

> 复核【文件路径】中的判断：“【当前判断】”，我拿不准的是【具体条件或附录结果】。核对原文，若环境支持检索再查最相近的已有工作。说明哪些部分成立、哪些需要改，只更新主笔记、专题和构想中受影响的段落。

比较方向：

> 阅读【INDEX.md 或当前问题】、【专题文件】及关联笔记。作为规划伙伴，先独立给出解释，再与【候选构想】对照。分别列出每个方向的研究价值、证据基础、实施条件和文稿成熟度，指出哪项检查能改变取舍，把依据带回来由我决定。

## 实用建议

- **研究资料放在本仓库之外。** 只读一篇论文或处理一个小问题时，一份 Markdown 文件即可；随着资料增多，再按需建立 `INDEX.md`、`papers.md`、`notes/`、`searches.md`、`topics/`、`ideas/` 和 `reports/`（见 [WORKFLOW.md](WORKFLOW.md#workspace-layout-optional-default)）。
- **分清宿主提供的能力。** 处理你已提供的笔记和文本只需本地文件读写；联网检索、题录查询、PDF 解析和图表／公式的原页查看依赖宿主代理或 Zotero、ScholarAIO 等现有工具。笔记中保留文献库链接的同时记下实际阅读版本和页码／图号，换一份 PDF 也能定位原文。
- **按需要拆分角色。** 单人单对话即可跑通全程；也可以把检索阅读与独立质疑分开，而选题、投入资源和启动实验始终由研究者决定。多个对话共用同一目录时，为每个对话指定不同的写入文件。

## 许可证

[MIT](LICENSE) © 2026 Ziyu Huang
