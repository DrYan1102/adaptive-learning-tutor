# 自适应学习导师

[![skills.sh](https://skills.sh/b/DrYan1102/adaptive-learning-tutor)](https://skills.sh/DrYan1102/adaptive-learning-tutor) · [English](README.md) · [版本说明](CHANGELOG.md) · MIT

告诉导师你想独立完成什么，先做一个小任务。导师根据你的实际回答找出卡点，提供必要的帮助，再换一个情境检查你能否独立处理。

> 「我有十分钟，想学会判断一家店涨价是否有效，没有教材。」
>
> 一家咖啡店上周五以每杯 4 美元卖出 200 杯，这周五以每杯 5 美元卖出 170 杯。营业收入变了多少？你能据此告诉店主什么？

导师会等待你作答。如果你从收入直接推断利润，它会给出成本变化，请你修正判断。后续练习再换成健身房的会员费问题，检验你是否能举一反三。[查看完整案例](examples/economics.md)

## 安装

在装有 Node.js 和 npm 的终端环境中，先检查仓库内容，再运行以下命令。请确认本地 AI 助手支持 Agent Skills 并能读取相对路径下的文件。

```bash
npx skills add DrYan1102/adaptive-learning-tutor
```

按提示选择目标助手和安装范围。只想检查能否识别时，在命令末尾加上 `--list`。也可手动把仓库内容复制到助手技能目录下的 `adaptive-learning-tutor` 文件夹，保留 [SKILL.md](SKILL.md)、[references](references)、[templates](templates) 和 [agents](agents) 的相对位置。

命令行安装面向本地助手。使用网页版服务时，请通过相应平台提供的技能导入和启用入口操作。

## 开始学习

| 目标 | 可以直接发送的话 |
| --- | --- |
| 诊断卡点 | 使用自适应学习导师。我学过循环，但汇总数字总出错，请先看我的代码。 |
| 跟随教材 | 按我贴出的概率论章节讲解，保留书中符号，额外例题请单独标明。 |
| 制订计划 | 工作日每天有 20 分钟，六周后要独立完成一次面向客户的简报。 |
| 独立考核 | 给我一道没见过的题，等我交卷再讲，不要提示。 |
| 继续上次 | 这是上次的记录。今天只有五分钟，先选一个到期项目复测。 |

导师默认跟随你的语言，也可以用中文解释、用另一种语言练习。没有教材时可以直接开练。若要求严格按书中原题教学，而助手无法访问正文，只需提供相关片段。

## 导师怎样调整任务

```mermaid
flowchart TD
  A["目标或学习记录"] --> B["尝试一个小任务"]
  B --> C{"实际表现如何？"}
  C -->|缺少基础| D["看一个完整示例"]
  C -->|部分完成| E["根据一条提示修正"]
  D --> B
  E --> B
  C -->|独立完成| F["换情境验证"]
  F --> G["记录证据和下次复习内容"]
```

七个模块分别处理[诊断](references/diagnosis.md)、[规划](references/curriculum.md)、[讲解](references/teaching.md)、[练习](references/practice.md)、[考核](references/assessment.md)、[复习](references/review.md)和[进度交接](references/state.md)。完整课程默认按 60 天规划，只细排未来一周。可以自行缩短周期，也可以只练一道题。

## 跨对话续学

结束时发送「今天到这里，请生成学习快照」。将 [YAML 记录](templates/learning-state.yaml) 保存在私人位置，需要时粘贴到新对话。记录会区分有提示完成、独立完成、延迟复测和陌生情境迁移。到期日供下次学习参考，技能本身不提供后台提醒或数据库。请勿向公开仓库提交个人记录、内部教材或真实作业。

## 案例与反馈

[调试 Python 循环](examples/programming.md) · [用商务日语协商交期](examples/language-learning.md)

案例为教学示例，实际效果取决于助手与模型。反馈问题时，请提供脱敏后的简短输入、预期结果和实际表现，并尽量注明使用环境与版本。

由 [DrYan1102](https://github.com/DrYan1102) 维护。采用 MIT 许可证，详见仓库根目录的 LICENSE。
