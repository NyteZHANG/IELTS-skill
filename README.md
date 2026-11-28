# 🎓 IELTS Writing Corrector — AI 雅思写作批改专家

[![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Claude%20%7C%20ChatGPT%20%7C%20Coze-green.svg)](#)
[![License](https://img.shields.io/badge/license-MIT-orange.svg)](#)

这是一个基于大语言模型（LLM）的高级 **Agent Skill / Workflow** 模板。旨在将大模型的能力约束在真实的“雅思考官”场景中，解决传统批改“反馈空洞、评分随意、缺乏提分路径”的痛点。

它不是冷冰冰的批改机器，而是一位**教了 15 年雅思写作的前考官**，坐在学生旁边逐句讲解。

---

## ✨ 核心特性 (Features)

*   **📥 多源输入自适应**：支持直接粘贴文本、抓取 URL 链接、读取本地文件（.md/.txt/.docx/.pdf），甚至支持**手写拍照 OCR 识别**。
*   **🎯 考官级精准评分**：严格遵循官方四项评分标准（TR/CC/LR/GRA），**四项整数打分**，总分按官方换算表取最近的 0.5 分，拒绝“假高分”。
*   **💬 沉浸式中文讲评**：采用“前考官”口吻，先展示原文，再像老师一样逐句分析“哪里好、为什么扣分、下次怎么改”。
*   **📊 结构化图文报告**：输出自带进度条图表、中英对比表、7.5 分改写范文，以及“先改这 3 处”的极简行动指南。
*   **📝 GT 书信专项校验**：内置 General Training 书信专项检查清单（语气一致性、称呼与落款匹配度、题设要点覆盖等）。

---

## 🚀 如何使用 (How to Use)

本 Skill 采用纯 Markdown 格式编写，适配目前市面上绝大多数支持自定义 Prompt 或 Agent 构建的平台。

### 方法一：作为 System Prompt 直接使用 (Claude / ChatGPT)
1. 复制本仓库中的 `ielts-writing-corrector.md` 全部内容。
2. 打开 Claude 或 ChatGPT，将其粘贴到 `Custom Instructions` (自定义指令) 或 `System Prompt` 中。
3. 直接发送你的雅思作文，或提供图片、链接即可开始批改。

### 方法二：搭建为独立 Agent 插件 (Coze / Dify / 扣子)
1. 在平台创建新的 Agent。
2. 将本 Skill 作为 Agent 的提示词配置。
3. （可选）结合平台的代码执行能力或文档读取插件，实现更强大的自动化文件处理。

---

## 📸 效果展示 (Demo)

(https://chat.deepseek.com/share/7i33bencol5f1kw1dn)


## 🧠 设计理念 (Why this Skill?)

> *“让 AI 更好地解决真实场景问题，而不是仅仅停留在‘聊过天’。”*

在开发此 Skill 时，我着重解决了大模型在批改场景下的几个通病：
1. **防虚高/防压分**：强制要求模型引用原文例证来支撑打分，杜绝“我觉得写得不错给 7 分”。
2. **防模板化废话**：通过设定“前考官”人设，规范输出话术，减少 AI 常说的“你的文章结构清晰，但可以更连贯”这类无效反馈。
3. **可执行性**：报告末尾强制输出“提分路线图”和“最该改的 3 个句子”，让学生看完立刻能动手修改。

---

## 🛠️ 后续 Roadmap

- [ ] 增加 **Speaking (口语)** 批改 Skill 模板
- [ ] 接入外部发音评测 API 的接口配置说明
- [ ] 优化图表类 (Task 1) 的视觉数据描述引导

---

## 🤝 贡献与交流
欢迎提出 Issue 或提交 Pull Request。如果你用这个 Skill 考到了理想的分数，欢迎在 Discussions 里分享你的喜悦！

*Author: [NyteZHANG]*
