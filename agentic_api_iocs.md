# Agentic AI & LLM API Indicators of Compromise (IOCs) for Threat Hunting

This document provides a list of Indicators of Compromise (IOCs) related to Agentic AI and Large Language Model (LLM) API usage, designed to assist threat hunters in identifying unauthorized or risky AI activity within their environments.

## How to Use This for Threat Hunting

*   **Shadow AI Discovery:** Filter your proxy/firewall logs for any successful connections (HTTP 200) to the URLs listed below. If your team hasn't approved OpenRouter or Venice AI, these are indicators of unauthorized AI usage.
*   **Exfiltration Detection:** Watch for unusually large outbound POST requests to `api.openai.com` or `api.anthropic.com`. High data volume here often indicates "context stuffing" with sensitive internal documents.
*   **Local Leakage:** If you see internal workstations hitting `localhost:11434` or `localhost:8000`, it confirms local LLM software is running. If these ports are exposed to the WAN, it's a major security hole.
*   **User-Agent Analysis:** Set up alerts for strings like `Anthropic-SDK-JS`, `Ollama`, or `Vercel-AI-SDK` in HTTP headers to find unmanaged developer tools.

## AI/LLM API Indicators of Compromise

| Provider / Tool | Category | Primary API / Endpoint URL | Hunting Signals & Ports |
| :-------------- | :------- | :------------------------- | :---------------------- |
| OpenAI (API/Codex) | Hosted AI | api.openai.com | Monitor for gpt-5.2-codex and gpt-4 model slugs in paths. |
| Anthropic (Claude) | Hosted AI | api.anthropic.com | Used by Claude Code CLI and official SDKs. |
| Claude Code CLI | Agent/Tool | api.anthropic.com/v1/messages | User-Agent often contains claude-code. |
| Amazon Bedrock | Cloud AI | bedrock-runtime.[region].amazonaws.com | High-volume traffic to AWS data plane endpoints. |
| Hugging Face | Model Hub | api-inference.huggingface.co | Inference calls; also watch huggingface.co for weight downloads. |
| OpenRouter | Aggregator | openrouter.ai/api/v1 | Unified access to 100+ models. High risk for shadow AI. |
| LiteLLM Gateway | Gateway | [Internal/Custom Domain] | Look for default port 4000 or Proxy logs with litellm. |
| Vercel AI Gateway | Gateway | *.vercel.app/api/ai | Used by frontend devs; may use custom /api/chat paths. |
| Cloudflare AI Gateway | Gateway | gateway.ai.cloudflare.com/v1 | URL structure: /v1/{account_id}/{gateway_id}/{provider}. |
| Together AI | Cloud AI | api.together.xyz/v1 | Popular for high-throughput open-source models. |
| Qwen (Alibaba) | Regional | dashscope.aliyuncs.com/api/v1 | Look for dashscope-intl.aliyuncs.com for international traffic. |
| Moonshot AI (Kimi) | Regional | api.moonshot.ai/v1 | Primarily used for Kimi and Kimi Coding models. |
| Z.AI / Zhipu AI | Regional | api.z.ai/api/paas/v4 | (Intl) open.bigmodel.cn/api/paas/v4 (China). |
| GLM (Zhipu) | Regional | api.z.ai/api/paas/v4 | ChatGLM series; often uses the Z.AI backend. |
| MiniMax | Regional | api.minimax.io/v1 | (Intl) api.minimaxi.com/v1 (China). |
| Baidu Qianfan | Regional | aip.baiduce.com/rpc/2.0/... | Part of Baidu’s Wenxin (ERNIE) ecosystem. |
| Xiaomi (MiMo) | Regional | api.xiaomimimo.com | Xiaomi’s internal and developer AI API. |
| Venice AI | Privacy AI | api.venice.ai/api/v1 | "Crypto-supported, privacy-focused uncensored AI." |
| OpenCode Zen | Coding AI | opencode.ai/zen/v1 | Community-driven coding intelligence gateway. |
| Ollama | Local AI | localhost:11434 | Critical: Monitor for external traffic routed to 11434. |
| vLLM | Local AI | localhost:8000 | Common for self-hosted OpenAI-compatible local servers. |
