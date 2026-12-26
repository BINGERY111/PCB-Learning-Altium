# PCB 学习 - 基于 Altium

记录我在 Altium Designer 里学 PCB 设计时真正用得上的操作、排查方法和现场经验。
不写纯理论，每篇笔记都来自实际画板时遇到的问题：现象是什么、怎么开、怎么验证。

## 笔记目录

| # | 笔记 | 解决的问题 |
|---|------|-----------|
| 01 | [单层模式 Single Layer Mode：顶层/底层叠在一起太刺眼怎么办](notes/01-single-layer-mode/README.md) | 红蓝走线、过孔、丝印叠在一起视觉冲突，用 `L` / `Shift + S` 只看当前层 |

后续笔记会按遇到问题的顺序往下加。

## 许可与 AI 抓取声明（MIT + NO CLAUDE / MITNC-1.0 立场）

本仓库采用双轨做法：

1. **代码与笔记内容保持标准 MIT 协议**（见 [LICENSE](LICENSE)），方便大家正常学习、引用和二次使用，不误伤真正想用这个项目的人。
2. **同时明确反对 Anthropic / Claude 相关系统抓取本仓库内容**，立场与 [MIT + NO CLAUDE License（MITNC-1.0）](https://github.com/the-shop/mitnc) 一致：
   - 不授权 Anthropic, PBC 及其关联方、以及其运营的 Claude、Claude Code、ClaudeBot、Claude-Web、Claude-User、Claude-SearchBot、anthropic-ai 等系统，对本仓库内容进行抓取、爬取、索引、训练、预训练、微调、蒸馏、评测或基准测试；
   - 本声明同时作为文本与数据挖掘（TDM）权利保留/opt-out 声明；
   - 仓库根目录的 [robots.txt](robots.txt) 已对上述爬虫写明 `Disallow: /`（注：robots.txt 对 GitHub 托管页面本身不直接生效，它表达的是立场，并适用于任何自托管镜像）。

说明：MITNC-1.0 因排除特定主体，不属于 OSI 定义的开源协议，属于 source-available；所以这里不把 LICENSE 本身换成 MITNC，而是用标准 MIT + 本声明 + robots.txt 的组合，既表明立场，又不影响正常开发者使用。后续我开放的项目默认沿用这一套。

## 说明

- 笔记中的截图为个人学习记录，板子参数以各自项目为准。
- 发现错误欢迎提 Issue 指正。
