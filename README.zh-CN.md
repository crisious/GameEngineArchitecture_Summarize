[한국어](README.md) · [English](README.en.md) · **中文** · [日本語](README.ja.md)

# 《游戏引擎架构》摘要笔记

**Game Engine Architecture (2nd Edition) · 韩英对照学习记录**

结合阅读杰森·格雷戈里（Jason Gregory）的英文原版《Game Engine Architecture》（第 2 版）与韩文译本，辅以图表整理商用游戏引擎分层架构与开发工具链的学习笔记。

[引擎分层架构](#引擎分层架构) · [笔记目录](#笔记目录) · [资料组成](#资料组成)

![运行时游戏引擎架构整体分层图](assets/arch.jpg)

## 引擎分层架构

重点梳理了在硬件、驱动程序与操作系统之上，平台无关层、核心系统、资源管理器、渲染/物理/动画/音频子系统、游戏玩法基础层以及特定游戏逻辑之间如何协同衔接。

## 笔记目录

| 分类 | 文档 | 主要内容 |
| --- | --- | --- |
| **完整索引** | [`SUMMARY.md`](SUMMARY.md) · [`contents.md`](contents.md) | 摘要笔记目录结构 |
| **Part 1 概览** | [`part1foundations.md`](part1foundations.md) | Part 1. Foundations（基础篇导言） |
| **Chapter 1** | [`chapter1-typicalgameteamstructure.md`](chapter1-typicalgameteamstructure.md) | 开发团队岗位结构（工程师、美术、策划）、数据驱动架构、各类型游戏引擎特征与运行时引擎分层分析 |
| **Chapter 2** | [`chapter2-toolsofthetrade.md`](chapter2-toolsofthetrade.md) | 版本控制、C/C++ 构建流水线、调试器及内存/性能分析器等实用开发工具整理 |

## 资料组成

- [`assets/`](assets/)：运行时引擎架构整体分层图（[`assets/arch.jpg`](assets/arch.jpg)）及第 1 章细部结构图表（`1_1.PNG` ~ `1_34.PNG`）
- [`_config.yml`](_config.yml)：静态文档渲染配置
