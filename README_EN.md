<div align="center">

<img src="assets/avatar.png" width="110" alt="上司同事在天堂"/>

# Resume DeepDive

### "Everyone else polishes your resume. I expose it — before the real interviewer does."

[![License](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blue.svg)](#install)
[![LLM](https://img.shields.io/badge/LLM-Agnostic-purple.svg)](#install)
[![Open Source](https://img.shields.io/badge/Open%20Source-Non--Commercial-green.svg)](LICENSE)

An AI mock-interview skill built for the Chinese industry job market.

[中文](README.md) · [Install](#install) · [Quick Start](#quick-start)

</div>

---

## What makes it different

Most AI interview tools are **packaging machines**: they generate question banks and model answers for you to memorize. Real interviewers can hear a memorized answer in three sentences.

This is a **grilling machine**. It plays a real, skeptical interviewer: it grabs one claim from your resume and drills down, one question at a time, adapting each follow-up to your answer, until you get stuck. The places where you would fall apart in a real interview get exposed here first, where it's safe.

- 🔪 **No answers during the grilling.** Expose the problem first, fix it after
- 📋 **Interviewer's-view debrief afterwards**: which sentence raised suspicion, which answer sounded rehearsed, at which layer you cracked
- ✅ **Complete reference answers in the debrief**, assembled strictly from facts you actually said. Missing facts are marked "to verify" — it never invents numbers for you

## Four company types, four playbooks

| Company type | What gets grilled |
|---------|---------|
| Big tech (大厂) | Metric definitions, attribution, the limits of your "methodology" |
| Startups | What's left without the big-platform resources, hands-on ability |
| SOEs (国企) | Stability, collective mindset, knowing how to phrase things |
| Foreign companies in China | English behavioral; breaking down every "we"; the failure question |

Rounds: first / second / final / HR. Campus and experienced hires are grilled differently.

## Quick start

Give the AI your resume plus either a JD or a target role and company type, e.g.:

```
Grill me for an interview.
Resume: (paste)
JD: (paste, or "target: PM at a big tech company")
Company type: big tech, second round, experienced hire
```

Say "next" to switch topics or "end" to get your debrief report.

## Install

**Claude Code**: download this repo and drop the `resume-deepdive` folder into your skills directory.

**Any other LLM** (ChatGPT / DeepSeek / Kimi, etc.): send `SKILL.md` plus the relevant playbook from `references/` to the AI and ask it to follow the workflow.

## License

**[CC BY-NC-ND 4.0](LICENSE)** (Creative Commons Attribution-NonCommercial-NoDerivatives 4.0):

- ✅ **Allowed**: free to study, use, share the original, and redistribute
- ✏️ **Attribution required**: credit the author 「上司同事在天堂」 (Xiaohongshu: 8328242226) + link to this repo
- 🚫 **No commercial use**: no sale, paid courses, or any commercial monetization
- 🚫 **No derivative redistribution**: do not publicly publish modified versions (forking to submit a PR is welcome — the author merges into the mainline)

Copyright held by the author.

---

<div align="center">

Companion tool: [industry-resume-toolkit](https://github.com/shangsitongshizaitiantang/industry-resume-toolkit) — fix the resume first, then come get grilled

</div>
