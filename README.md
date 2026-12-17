# yingdao-rpa-notes

影刀 RPA 课程学习笔记库。逐章学习课程视频后沉淀的结构化笔记，供人和 AI agent 检索复用：做同类操作题时，先查本库的指令清单、元素捕获方法和分支逻辑，再动手搭建。

## 给 agent 的入口

1. 先读 [`AGENTS.md`](AGENTS.md)：本库的阅读顺序、约定和更新规则。
2. 再读 [`index.json`](index.json)：机器可读的笔记清单（id、标题、级别、标签、文件路径）。
3. 按标签/主题匹配到具体笔记后，读 `notes/` 下对应文件；每篇笔记头部有 YAML frontmatter（级别、章节、标签、前置条件、产出）。
4. 跨章节通用套路在 [`reference/general-experience.md`](reference/general-experience.md)；限时考试打法在 [`reference/exam-speed-playbook.md`](reference/exam-speed-playbook.md)。

## 笔记索引

| id | 级别 | 章节 | 主题 | 标签 | 文件 |
|---|---|---|---|---|---|
| 01 | 中级 | 企业级案例-第1章 | 课程介绍（PPT+思维导图） | 课程大纲、需求分析、稳定性 | [notes/01-course-intro-enterprise-case.md](notes/01-course-intro-enterprise-case.md) |
| 02 | 中级 | 企业级案例-第2章 | 订单信息审核【需求文档&流程图】 | 需求定版、分支定义、回写列 | [notes/02-demand-and-flowchart.md](notes/02-demand-and-flowchart.md) |
| 03 | 中级 | 企业级案例-第3章 | 订单信息审核【流程图】 | 流程图、判断顺序、循环结构 | [notes/03-flowchart-drawing.md](notes/03-flowchart-drawing.md) |
| 04 | 中级 | 企业级案例-第4章 | 订单信息审核【搭建】 | Excel循环、网页登录、元素泛化、条件分支、确认发货、数据回写 | [notes/04-order-information-audit.md](notes/04-order-information-audit.md) |
| 05 | 中级 | 企业级案例-第5章 | 订单信息审核【封装&调试】 | 封装、子流程、全局变量、调试 | [notes/05-encapsulation-and-debugging.md](notes/05-encapsulation-and-debugging.md) |
| 06 | 中级 | 企业级案例-第6章 | 订单信息审核【让机器人更稳定】 | 异常处理、TryCatch、重试 | [notes/06-make-robot-stable.md](notes/06-make-robot-stable.md) |
| 07 | 中级 | 企业级案例-第7章 | 订单信息审核【让机器人更高效】 | 断点续跑、退出循环、延迟优化 | [notes/07-make-robot-faster.md](notes/07-make-robot-faster.md) |
| 08 | 中级 | 稳定元素-PART01导入 | 我们需要稳定的元素 | 元素定位、稳定性 | [notes/08-stable-elements-intro.md](notes/08-stable-elements-intro.md) |
| 09 | 中级 | 稳定元素-PART01 | 元素是如何被定位的 | DOM、元素定位 | [notes/09-how-elements-found-on-web.md](notes/09-how-elements-found-on-web.md) |
| 10 | 中级 | 稳定元素-PART01 | 层级路径与属性 | 层级路径、属性 | [notes/10-element-path-and-attributes.md](notes/10-element-path-and-attributes.md) |
| 11 | 中级 | 稳定元素-PART01 | 路径+限制条件 | innerText、index | [notes/11-element-path-and-conditions.md](notes/11-element-path-and-conditions.md) |
| 12 | 中级 | 稳定元素-PART01 | 智能元素 | 通用路径、限制条件 | [notes/12-smart-element-path-constraints.md](notes/12-smart-element-path-constraints.md) |
| 13 | 中级 | 稳定元素 | 找不到元素-能校验到 | 元素定位、稳定性 | [notes/13-element-not-found-wrong-web-page.md](notes/13-element-not-found-wrong-web-page.md) |
| 14 | 中级 | 稳定元素 | 找不到元素-修复元素 | 元素定位、稳定性 | [notes/14-repair-element.md](notes/14-repair-element.md) |
| 15 | 中级 | 稳定元素 | 找不到元素-手动修复 | 元素定位、稳定性 | [notes/15-manual-repair-element.md](notes/15-manual-repair-element.md) |
| 16 | 中级 | 稳定元素 | index与index-of-type | 元素定位、稳定性 | [notes/16-index-vs-index-of-type.md](notes/16-index-vs-index-of-type.md) |
| 17 | 中级 | 稳定元素 | 神奇的位置-1 | 元素定位、稳定性 | [notes/17-negative-index-last-element.md](notes/17-negative-index-last-element.md) |
| 18 | 中级 | 稳定元素 | 锚点定位 | 元素定位、稳定性 | [notes/18-anchor-element-location.md](notes/18-anchor-element-location.md) |
| 19 | 中级 | 稳定元素 | 属性多种匹配方式 | 元素定位、稳定性 | [notes/19-attribute-match-modes.md](notes/19-attribute-match-modes.md) |
| 20 | 中级 | 稳定元素 | 层级不同-table | 元素定位、稳定性 | [notes/20-table-layer-target-level.md](notes/20-table-layer-target-level.md) |
| 21 | 中级 | 稳定元素 | 获取关联元素 | 元素定位、稳定性 | [notes/21-related-element-child-position.md](notes/21-related-element-child-position.md) |
| 22 | 中级 | 稳定元素 | 手动构建通用元素 | 元素定位、稳定性 | [notes/22-manually-build-generic-element.md](notes/22-manually-build-generic-element.md) |
| 23 | 中级 | 稳定元素 | 动态元素 | 元素定位、稳定性 | [notes/23-dynamic-element-variable.md](notes/23-dynamic-element-variable.md) |
| 24 | 中级 | 稳定元素 | 稳定元素总结 | 元素定位、稳定性 | [notes/24-stable-element-summary.md](notes/24-stable-element-summary.md) |
| 25 | 中级 | 稳定元素 | 找到很多元素怎么办 | 元素定位、多匹配 | [notes/25-too-many-elements-add-constraints.md](notes/25-too-many-elements-add-constraints.md) |
| 26 | 中级 | 稳定元素 | 修复后找到很多 | 元素定位、多匹配 | [notes/26-repair-found-many-section-index.md](notes/26-repair-found-many-section-index.md) |
| 27 | 中级 | 稳定元素 | 找到很多-隐藏元素 | 元素定位、多匹配 | [notes/27-hidden-elements-xbox-display.md](notes/27-hidden-elements-xbox-display.md) |
| 28 | 中级 | 稳定元素 | 有些元素不想要-1 | 相似元素 | [notes/28-similar-elements-exclude-unwanted.md](notes/28-similar-elements-exclude-unwanted.md) |
| 29 | 中级 | 稳定元素 | 复杂练习-日历相似元素 | 相似元素 | [notes/29-complex-exercise-calendar-similar-elements.md](notes/29-complex-exercise-calendar-similar-elements.md) |
| 30 | 中级 | 稳定元素 | 相似元素剔除不想要的行 | 相似元素 | [notes/30-similar-elements-exclude-unwanted-rows.md](notes/30-similar-elements-exclude-unwanted-rows.md) |

## 约定

- 搭建路线：手动拖影刀标准指令，**不用 AI 流程助手**（课程本身也是手动路线）。
- 笔记不记录任何账号密码；练习账号只在登录时从题面获取。
- 视频完整案例常比操作题范围大（钉钉通知、拆分 Sheet、邮件等），笔记中标注为「视频独有」的内容不要加进操作题流程。
- 每篇笔记包含：视频概况、完整指令清单（名称/参数/变量/元素捕获与泛化/时间戳）、分支逻辑、易错点、与操作题的范围差异、验证预期。

## 更新方式

每学一章新视频：新增一篇 `notes/序号-英文slug.md`（带 frontmatter），更新 `index.json` 和上表，把跨章节经验提炼进 `reference/general-experience.md`。
