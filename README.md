<div align="center">

<img src="assets/avatar.png" width="110" style="border-radius: 50%;" alt="上司同事在天堂"/>

# Resume DeepDive 简历深挖

### 「面试官还没开口，问题全部暴露」

[![License](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blue.svg)](#安装)
[![LLM](https://img.shields.io/badge/LLM-Agnostic-purple.svg)](#安装)
[![Open Source](https://img.shields.io/badge/Open%20Source-Non--Commercial-green.svg)](LICENSE)
[![Made for](https://img.shields.io/badge/Made%20for-Chinese%20Industry%20Job%20Seekers-red.svg)](#)

<br>

把高频题和标准答案背得滚瓜烂熟，面试官三个追问就让你说不出话？<br>
简历上的"主导""提升 25%"，自己心里其实也不知道经不经得起问？<br>
AI 面试工具用了一堆，全是发答案让你背的，背出来的腔调面试官一听一个准？

<br>

**针对中国 industry 求职市场的 AI 模拟面试拷打**

**4 套企业拷打手册 · 4 类追问靶子 · 4 个轮次（含 HR 面）· 中英双语**

[English](README_EN.md) · [安装](#安装) · [快速开始](#快速开始) · [Roadmap](#roadmap)

</div>

---

## 它和别的 AI 面试工具有什么不一样

市面上的 AI 面试工具是**包装机**：生成高频题 + 标准答案给你背。

这个是**拷打机**：扮演一个真实、挑剔的面试官，抓住你简历里的一句话往下追问，一次只问一个问题，看你的回答决定下一刀往哪切，直到你卡壳。把会在真实面试里露馅的地方，提前在安全的地方暴露出来。

- 🔪 **拷打时绝不给答案**。先暴露问题，再解决问题
- 📋 **拷完出面试官视角复盘**：哪句话让面试官起疑、哪段听着像背的、你在第几层卡住的
- ✅ **复盘里给完整参考回答**，但只用你亲口说过的真实经历组装，缺的事实标【需核实】，绝不替你编数字

## 四套企业，四种问法

| 企业性质 | 拷打重点 |
|---------|---------|
| 大厂 | 数据口径、归因剥离、方法论边界 |
| 创业公司 | 离开平台还剩什么、动手能力、嫌不嫌活杂 |
| 国企央企 | 稳定性、集体意识、说话的分寸感 |
| 外企 | 英文 behavioral，拆你嘴里的 "we"，failure 必考 |

轮次可选：一面 / 二面 / 终面 / HR 面，校招社招分开拷。

## 快速开始

1. 准备好简历（文字 / markdown / 图片 / PDF 都行）
2. 有 JD 就贴 JD，没有就说目标岗位和企业性质
3. 对 AI 说：

```
帮我模拟面试拷打。
简历：（贴简历）
JD：（贴JD，或写"目标：某大厂产品经理"）
企业性质：大厂，二面，社招
```

4. 开始被拷。随时可以说"换一题"或"结束"
5. 结束后拿复盘报告

## 安装

**Claude Code 用户**：下载本仓库，把 `resume-deepdive` 文件夹放进你的 skills 目录即可。

**其他 LLM 用户**（ChatGPT / DeepSeek / Kimi 等）：把 `SKILL.md` 和 `references/` 里对应企业性质的手册一起发给 AI，让它按文件里的流程执行。

## Roadmap

- **v0.1（当前）**：四套企业手册 + 漏斗式追问 + 复盘报告
- **v0.2**：根据真实使用反馈迭代刀法和复盘质量

## 欢迎贡献

被拷出过好问题、或者你经历过的真实面试官刀法比手册里的更狠？欢迎 fork 后提 PR，由作者审核合并进正本。

## License

本项目采用 **[CC BY-NC-ND 4.0](LICENSE)**（知识共享 署名-非商业性使用-禁止演绎）许可：

- ✅ **可以**：免费学习、使用、原样转载、分享给别人
- ✏️ **转载请署名**：注明作者「上司同事在天堂」（小红书：8328242226）+ 附本仓库链接
- 🚫 **禁止商用**：不得用于售卖、付费课程、商业变现等盈利场景
- 🚫 **禁止发布修改版**：不得把改动后的版本公开发布 / 二次分发（欢迎 fork 后提 PR，由作者合并进正本）

著作权归作者所有。觉得有用请给个 ⭐。

---

<div align="center">

配套工具：[industry-resume-toolkit](https://github.com/shangsitongshizaitiantang/industry-resume-toolkit) 简历版 · 先改好简历，再来挨拷

</div>
