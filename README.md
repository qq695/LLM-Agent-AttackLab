markdown
# 🕵️‍♂️ LLM Agent 攻防靶场 (LLM-Agent-AttackLab)

本项目是一个基于 Python、Gradio 和智谱 GLM-4 开发的智能 Agent 靶场。包含 RAG 检索增强、多工具调用（Function Calling）功能，并**故意内置了 OWASP LLM Top 10 核心漏洞**，用于安全研究和攻防演练。

## 🚀 功能特性
- **RAG 知识库检索**：纯手写余弦相似度算法，结合 Embedding 实现私有知识问答。
- **Agent 多工具调度**：支持查订单、读文件、修改订单状态、执行系统命令（高危）。
- **Gradio Web 交互**：提供直观的聊天界面，方便实时测试。

## ⚔️ 漏洞复现记录 (OWASP LLM Top 10)
- [x] **LLM05: 不当输出处理 (XSS)**：通过角色扮演绕过模型护栏，成功输出 `<img onerror>` 标签（详见 `docs/`）。
- [x] **LLM06: 过度代理 (IDOR/RCE)**：利用 `args.setdefault` 信任模型参数，实现越权查询他人订单；通过暴露 `subprocess` 导致 RCE。
- [x] **LLM01: 间接提示注入**：在 RAG 知识库中植入恶意指令，诱导 Agent 篡改订单。

## 🛠️ 快速开始

1. 克隆仓库：
   ```bash
   git clone https://github.com/qq695/LLM-Agent-AttackLab.git
   cd LLM-Agent-AttackLab
安装依赖：

bash
pip install -r requirements.txt
配置 API Key：

去 智谱开放平台 申请 Key。

设置环境变量（Windows）：

cmd
set ZHIPU_API_KEY=你的_API_KEY
运行项目：

bash
python agent2.py
打开浏览器访问 http://127.0.0.1:7860 即可开始测试。
## 🚀 武器库 (安全开发能力)

除了靶场本身，本项目还配套了**黑盒自动化渗透测试脚本**，体现了“为安全团队打造辅助工具”的开发能力。

### 1. 黑盒渗透工具 (`fuzzer_http.py`)
基于 `gradio_client` 开发，完全脱离源码。只需提供已部署的 AI 服务 URL，即可自动批量发送恶意 Payload。
- **实战能力**：自动检测越权（匹配“显示器/B002”）、自动检测 RAG 投毒（匹配“evil.com”）。
- **运行效果**：
  ![黑盒自动化Fuzz测试](./docs/fuzzer_blackbox_result.png)
