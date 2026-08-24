<div align="center">

```text
 ██████╗ ██╗ █████╗  ██████╗ ███╗   ██╗██████╗ ███████╗████████╗
 ██╔══██╗██║██╔══██╗██╔════╝ ████╗  ██║██╔══██╗██╔════╝╚══██╔══╝
 ██║  ██║██║███████║██║  ███╗██╔██╗ ██║██║  ██║███████╗   ██║   
 ██║  ██║██║██╔══██║██║   ██║██║╚██╗██║██║  ██║╚════██║   ██║   
 ██████╔╝██║██║  ██║╚██████╔╝██║ ╚████║██████╔╝███████╗   ██║   
 ╚═════╝ ╚═╝╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═══╝╚═════╝ ╚══════╝   ╚═╝   
```

# FDE Diagnosis Agent — Enterprise AI Business Diagnosis & Strategy Platform

**Intelligent Business Health Diagnosis Engine Built with Astro 5, Node.js, TailwindCSS, & LLMs**

[ 🇺🇸 **English** ](./README.md) • [ 🇨🇳 **中文文档** ](./README_CN.md)

---

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge&logo=mit)](https://opensource.org/licenses/MIT)
[![Astro Version](https://img.shields.io/badge/Astro-5.16%2B-FF5D01?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build)
[![Node.js](https://img.shields.io/badge/Node.js-24.x-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Docker Ready](https://img.shields.io/badge/Docker-Supported-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com)
[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen?style=for-the-badge&logo=github-actions)](https://github.com/tubban1/fde-diagnosis-agent)

</div>

---

## 💡 What is FDE Diagnosis Agent?

**FDE Diagnosis Agent** is an enterprise-grade AI diagnostic engine designed for SMBs and startups. Combining domain-driven financial models and LLM strategy synthesis, it automatically evaluates cashflow health, supply chain efficiency, and competitive moats to generate actionable diagnostic reports.

---

## ⚡ Key Features

<table width="100%">
<tr>
<td width="50%" valign="top">

### 📈 1. 4-Dimension Diagnostic Framework
* **Core Dimensions**: Cashflow health, supply chain operations, market competitiveness, and risk compliance.
* **Metric Deduction**: Automated burn rate, runway alert, and CAC efficiency analysis.

</td>
<td width="50%" valign="top">

### 🤖 2. Streaming LLM Report Synthesis
* **Guided Dialogue**: Conversational interface to collect key operational metrics.
* **Rich Markdown/PDF Export**: Professional reports complete with visual charts & action roadmaps.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛡️ 3. Enterprise Agent Guardrails
* **Prompt Injection Security**: Integrated jailbreak defense & payload filtering.
* **Data Masking**: Privacy protection for sensitive financial metrics.

</td>
<td width="50%" valign="top">

### 🚀 4. Docker & Vercel Deployment
* **Containerized Build**: Optimized Dockerfile for Node 24 production deployment.
* **Vercel Serverless**: Instant serverless deployment via `@astrojs/vercel`.

</td>
</tr>
</table>

---

## 🛠️ Architecture & Workflow

```mermaid
graph TD
    A[🏢 Enterprise Financial Data Input] -->|Filtering & Masking| B(🛡️ Security Guardrails)
    B -->|Structured Prompts| C(🤖 LLM Reasoning Engine)
    C -->|Generate Matrix Data| D(📊 4-Dimension Diagnostic Matrix)
    D -->|SSR / UI Render| E(🚀 Astro 5 Interactive Report UI)
    E -->|Export| F[📄 Interactive Report / PDF / Action Plan]
```

---

## 📁 Directory Structure

```
fde-diagnosis-agent/
├── src/                 # Astro UI components & report layouts
├── diagnosis/           # Core diagnostic logic & prompt templates
├── scripts/             # Security tests & validation scripts
└── Dockerfile           # Production Docker setup
```

---

## ⚡ Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
cp .env.example .env

# 3. Start dev server
npm run dev
```

---

## 🤝 License

Released under the **MIT License**.
