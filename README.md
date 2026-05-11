# 中文文本隐写与水印工具包

`chinese-text-watermark-kit` 是一个信息隐藏与网络空间安全方向的可运行开源项目，包含核心算法代码、命令行入口、实验配置、示例脚本和 smoke tests。

## Overview

本项目针对中文文本场景提供文本隐写与版权水印工具，包含文本规范化、候选词替换、语义保持检测、水印嵌入、扰动攻击和水印提取等模块。系统关注新闻、报告、问答文本和大模型输出文本的可读性保持，通过困惑度、语义相似度和提取准确率评估水印质量。项目可用于中文文本版权保护、AI 生成内容溯源和信息隐藏教学实验，支持后续接入不同中文语言模型进行扩展，并保留人工审核接口与样例。

## Features

- 统一的数据加载、实验配置和结果保存流程
- 面向信息隐藏/数字水印/隐写分析任务的模块化设计
- 支持实验指标输出、样例结果归档和后续算法扩展
- 适合课程实验、毕业设计、论文复现实验和课题组日常开发

## Quick Start

```bash
python examples/demo.py
python -m unittest discover -s tests
open docs/visual_report.html
python -m chinese_text_watermark_kit.cli --message "demo payload" --report docs/cli_report.md
```

## Keywords

Chinese NLP · text watermark · LLM output · provenance

## Authors

- 负责人：林裕斌
- 参与人：曾科、田承金
- 指导教师：吕善翔
- 单位：暨南大学网络空间安全学院

## License

本项目采用 MIT License 开源。Copyright (c) 2026 Lin Yubin, Zeng Ke, Tian Chengjin, Shanxiang Lv, Jinan University.
