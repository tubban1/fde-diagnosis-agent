<div align="center">

```text
 ██████╗ ██╗ █████╗  ██████╗ ███╗   ██╗██████╗ ███████╗████████╗
 ██╔══██╗██║██╔══██╗██╔════╝ ████╗  ██║██╔══██╗██╔════╝╚══██╔══╝
 ██║  ██║██║███████║██║  ███╗██╔██╗ ██║██║  ██║███████╗   ██║   
 ██║  ██║██║██╔══██║██║   ██║██║╚██╗██║██║  ██║╚════██║   ██║   
 ██████╔╝██║██║  ██║╚██████╔╝██║ ╚████║██████╔╝███████╗   ██║   
 ╚═════╝ ╚═╝╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═══╝╚═════╝ ╚══════╝   ╚═╝   
```

# FDE Diagnosis Agent — 企业级 AI 商业诊断与战略推演 Agent

**基于 Astro 5 + Node.js + TailwindCSS + LLM 的企业健康度智能诊断与战略决策系统**

[ 🇺🇸 **English** ](./README.md) • [ 🇨🇳 **中文文档** ](./README_CN.md)

---

[![License: MIT](https://img.shields.io/badge/开源协议-MIT-yellow.svg?style=for-the-badge&logo=mit)](https://opensource.org/licenses/MIT)
[![Astro Version](https://img.shields.io/badge/Astro-5.16%2B-FF5D01?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build)
[![Node.js](https://img.shields.io/badge/Node.js-24.x-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Docker Ready](https://img.shields.io/badge/Docker-支持-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com)
[![Build Status](https://img.shields.io/badge/构建状态-Passing-brightgreen?style=for-the-badge&logo=github-actions)](https://github.com/tubban1/fde-diagnosis-agent)

</div>

---

## 💡 什么是 FDE Diagnosis Agent？

**FDE Diagnosis Agent** 是一套专为中小企业与创业团队设计的商业健康度 AI 诊断 Agent 引擎。系统结合了领域驱动的财务与运营分析模型，能够根据输入的商户数据、现金流指标与市场定位，自动推演并生成专业级、可落地的多维度商业诊断报告。

---

## ⚡ 核心架构特色

<table width="100%">
<tr>
<td width="50%" valign="top">

### 📈 1. 多维商业健康度诊断模型
* **4 大核心诊断维度**：涵盖现金流健康度、供应链运营效率、市场竞争壁垒与合规风控。
* **结构化指标推演**：自动计算烧钱率 (Burn Rate)、 runway 预警与客户获取成本 (CAC) 匹配度。

</td>
<td width="50%" valign="top">

### 🤖 2. 流式 LLM 战略报告合成
* **交互式诊断导引**：通过对话式提问引导用户补全关键经营数据。
* **高质感 Markdown / PDF 报告导出**：生成带有可视化图表与改进路线图的诊断报告。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛡️ 3. 企业级 Agent 安全防护机制
* **Prompt 注入防御**：内置防越狱与防注入过滤层 (`test-agent-demo-security.mjs`)。
* **敏感数据脱敏**：确保企业核心财务数据隐私安全。

</td>
<td width="50%" valign="top">

### 🚀 4. Docker & Vercel 自动化部署闭环
* **轻量化容器**：内置针对 Node 24 优化生产级 Dockerfile。
* **Vercel 边缘部署**：配合 `@astrojs/vercel` 实现零运维弹性伸缩。

</td>
</tr>
</table>

---

## 🛠️ 架构与 Workflow 流程图

```mermaid
graph TD
    A[🏢 企业经营数据 / 问答输入] -->|输入过滤与脱敏| B(🛡️ Agent 安全 Guardrails)
    B -->|结构化诊断提示词| C(🤖 LLM 商业推演引擎)
    C -->|生成多维诊断数据| D(📊 4-Dimension 评估矩阵)
    D -->|SSR / 动态 UI 渲染| E(🚀 Astro 5 美观报告交互界面)
    E -->|导出| F[📄 交互式诊断报告 / PDF / 落地行动清单]
```

---

## 🛠️ 固化标准化生产工具链 (CLI Tools)

| 工具脚本 | 命令 | 功能描述 |
| :--- | :--- | :--- |
| **开发服务启动** | `npm run dev` | 启动 Astro 本地热更新开发环境 |
| **生产包构建** | `npm run build` | 构建并校验 Astro 静态/SSR 生产部署文件 |
| **安全策略验证** | `npm run diagnosis:test-agent-demo` | 运行 Agent 安全防御与 Demo 验证测试 |
| **诊断目标评估** | `npm run diagnosis:test-goals` | 测试诊断目标匹配率与报告合成完整度 |

---

## 📁 目录结构

```
fde-diagnosis-agent/
├── src/
│   ├── components/      # 诊断报告图表与交互组件
│   ├── pages/           # Astro 诊断交互页面
│   └── styles/          # TailwindCSS 样式主题
├── diagnosis/           # 诊断引擎核心逻辑与 Prompt 模版
├── scripts/             # 安全校验与自动化测试脚本
├── docs/                # 诊断架构设计与部署指南
├── Dockerfile           # 生产环境 Docker 构建文件
└── package.json         # 项目依赖与配置
```

---

## ⚡ 快速开始

### 1. 安装依赖并启动

```bash
# 1. 安装依赖
npm install

# 2. 配置环境变量 (.env)
cp .env.example .env

# 3. 启动开发服务
npm run dev
```

系统访问地址：`http://localhost:4321/diagnosis`

---

## 🤝 开源协议 (License)

本项目基于 **MIT License** 开源。

<div align="center">
  <sub>FDE Diagnosis Team 精心打造。基于 Astro 5, Node.js 与 OpenAI 构建。</sub>
</div>
