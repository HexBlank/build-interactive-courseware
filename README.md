# 交互式课件制作

`build-interactive-courseware` 是一个 AI Agent 技能，可以把主题、教案、PPT 或 PDF 做成可离线打开的独立 HTML 课件。它用 SVG 场景和可操作的模型讲解知识点，也能把一堂课组织成可翻页的教学活动和课末练习。

## 使用

将整个 `build-interactive-courseware` 目录放到支持 `SKILL.md` 的 Agent 技能目录中，保留相对文件结构。技能入口是 [SKILL.md](SKILL.md)。

> 用 `$build-interactive-courseware` 做一节关于光的折射的互动课。

也可以上传 PPT、PDF 或教案，让 Agent 根据材料设计课件。

## 示例

| 课件 | 可以体验什么 |
| --- | --- |
| [点亮一半](assets/equivalent-fractions.html) | 改变等分数，在 SVG 月盘上直接点亮扇区，比较等值分数。 |
| [光遇见水面](examples/light-refraction.html) | 从碗底硬币导入，操作折射光路和水下光源，最后完成三道有反馈的练习。 |

下载任一示例 HTML 文件，直接在浏览器中打开即可体验。
