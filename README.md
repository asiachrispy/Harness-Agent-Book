# AI Agent：如何构建企业级 Harness 智能体

> 以开源 agent harness [pi](https://github.com/asiachrispy/pi) 为参考实现，讲透从单个 Agent 的最小闭环，一路走到生产级多智能体系统的设计模式。

一本免费在线书。在线阅读：**https://www.gottao.com/Harness-Agent-Book/**

- **作者**：黄昭中
- **项目主页**：[pi-app](https://github.com/asiachrispy/pi-app) · [pi](https://github.com/asiachrispy/pi)
- **License**：[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## 这本书讲什么

本书讲述从单个 Agent 的最小闭环，一路走到生产级多智能体系统的设计模式。它以一个**你可以直接 clone、直接读、直接改**的开源 agent harness——pi——作为贯穿全书的参考实现，让每一个模式都能落到真实、可运行的代码上。

秉持「模式先于框架」的理念：讲的是可迁移的设计模式，pi 只是让这些模式看得见、摸得着的载体。每章遵循「先讲问题 → 再讲模式 → 用 pi 实现 → 与其他框架对比」。

## 内容结构

- **Part 1–9（主书，pi 视角）**：Agent 基础、工具与扩展、上下文与记忆、单 Agent 模式、多 Agent 编排、高级推理、生产架构、企业级特性、前沿实践。
- **Part 10（Agno 实战附册，Python/Agno 视角）**：把主书模式落到可运行的 Agno 应用上。
- **附录**：术语表、模式选择指南、FAQ、评测与测试、上线与运维。

## 目录结构

```
toc.json          章节树（书的数据源）
template.html     套壳 HTML 模板
build.mjs         零依赖构建脚本（Node）
content/*.md      每章 Markdown 源文
site/             构建产物（静态 HTML）
```

## 本地构建

需要 Node.js（无需安装任何依赖）：

```bash
node build.mjs
# 产物输出到 site/
```

## License

本书内容采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可：署名 — 非商业性使用 — 相同方式共享。
