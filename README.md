# 🇨🇳 China LLM API Gateway

> Call Chinese LLMs — DeepSeek, Qwen, GLM, Doubao, MiniMax, Kimi — from anywhere. One OpenAI-compatible endpoint, USD billing, English docs.

China produces a large share of the world's LLM token consumption, and its open-weight and hosted models are consistently competitive on price. For developers outside China the friction is not the models — it is access: documentation in Chinese, Alipay/WeChat-only payment, geo-restricted endpoints, and RMB pricing.

This repo collects the practical path: which models are worth calling, what they cost, and how to reach them with an OpenAI-compatible client.

---

## ⚡ One endpoint instead of six

If you do not want to manage a separate account, KYC and payment method for every provider, **AICraft** exposes the same models behind one key and one base URL:

| | URL |
|---|---|
| International (USD, PayPal or card) | <https://aicraftapi.net> |
| Mainland China | <https://aicraftapi.com> |
| API base URL | `https://aicraftapi.net/v1` (mainland: `https://aicraftapi.com/v1`) |
| Every model, one page each | <https://aicraftapi.net/model-plaza.html> |
| Full catalogue | <https://aicraftapi.net/models.html> |
| Live USD pricing | <https://aicraftapi.net/pricing.html> |
| Machine-readable catalogue | <https://aicraftapi.net/api/catalog.json> |
| Docs | <https://aicraftapi.net/docs.html> |

The model list is served by `GET /v1/models` for your key. Read the IDs from there rather than from any table, this one included — the catalogue changes.

---

## 📊 Model comparison (December 2026)

USD per 1M tokens, from the live catalogue at <https://aicraftapi.net/api/catalog.json>. Prices change; check the pricing page before committing to a budget.

| Model | Model ID | Context | Input $/1M | Output $/1M | Best for |
|---|---|---:|---:|---:|---|
| **DeepSeek V4.1 Flash** | `deepseek/deepseek-v4.1-flash` | 1M | 0.32 | 1.28 | High-volume general work, coding |
| **Qwen3.7 Plus** | `qwen/qwen3.7-plus` | 1M | 0.32 | 1.28 | Multilingual, Chinese content |
| **GLM-5.3** | `z-ai/glm-5.3` | 1M | 1.28 | 4.48 | Reasoning, agentic workflows |
| **Doubao Seed 2.1 Pro** | `bytedance/doubao-seed-2-1-pro` | 1.02M | 0.96 | 4.80 | Chat, content generation |
| **MiniMax M3** | `minimax/minimax-m3` | 1.05M | 0.34 | 1.35 | Long context, creative writing |
| **Kimi K2.6** | `moonshotai/kimi-k2.6` | 262K | 1.04 | 4.32 | Long documents, coding |

These are a fraction of frontier US model prices. Cheaper tiers exist for most families (for example `deepseek/deepseek-v4-flash-20260731` at 0.16 / 0.64).

---

## ⚡ Quick start

```bash
export AICRAFT_API_KEY="your key"

# 1. See the IDs your key can actually call
curl https://aicraftapi.net/v1/models \
  -H "Authorization: Bearer $AICRAFT_API_KEY"

# 2. Call one of them
curl https://aicraftapi.net/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $AICRAFT_API_KEY" \
  -d '{"model":"deepseek/deepseek-v4.1-flash",
       "messages":[{"role":"user","content":"Hello"}]}'
```

Any OpenAI SDK works — change the base URL and the model ID, nothing else:

```python
from openai import OpenAI

client = OpenAI(base_url="https://aicraftapi.net/v1", api_key="...")
print(client.chat.completions.create(
    model="deepseek/deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Hello"}],
).choices[0].message.content)
```

Inside mainland China, point the same code at `https://aicraftapi.com/v1`.

---

## 🚀 Direct access vs a gateway

| | Direct from each provider | One gateway (AICraft) |
|---|---|---|
| Accounts | One per provider | One |
| Payment | Alipay / WeChat, RMB | PayPal or card, USD |
| Docs | Often Chinese-only | English |
| Model IDs | Different per provider | One OpenAI wire format |
| Switching models | New SDK/config per provider | Change one string |

Direct access is cheaper if you only need one provider and can pay in RMB. A gateway pays for itself once you compare models, need failover, or bill in USD.

---

## 🔧 Code examples

Runnable samples — chat, streaming, and the OpenAI SDK — live in **[aicraft-api-samples](https://github.com/BX166/aicraft-api-samples)**.

---

## 🇨🇳 国内开发者

如果不想分别注册 DeepSeek、通义、智谱、豆包、MiniMax、Kimi 各家账号，国内站提供了同一套 OpenAI 兼容接口：

- 入口：<https://aicraftapi.com>
- 模型列表：<https://aicraftapi.com/models.html>
- 文档：<https://aicraftapi.com/docs.html>
- 定价：<https://aicraftapi.com/pricing.html>
- 接口地址：`https://aicraftapi.com/v1`

海外用户走 <https://aicraftapi.net>（USD 结算）；两边是同一套协议、同一个 key 体系。

## 📝 Contributing

Found a model update or a price change? PRs welcome. Keep the table sourced to the live catalogue rather than to screenshots.

---

**⭐ Star this repo if it saves you time. It helps more developers find affordable models.**

*Last updated: 2026-12-09 · Maintained by the AICraft team · <https://aicraftapi.net> · <https://aicraftapi.com>*
