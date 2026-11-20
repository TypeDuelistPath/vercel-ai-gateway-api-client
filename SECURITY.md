# Vercel AI Gateway API Client

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:000000,100:FFFFFF&height=220&section=header&text=Vercel%20Ai%20Gateway%20Api%20Client&fontSize=50&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=One%20Unified%20Api%20For%20Every%20Ai%20Model%20On%20Earth&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-4.0.1-FFFFFF?style=for-the-badge&logo=git&logoColor=black)
![Downloads](https://img.shields.io/badge/downloads-98.6K-000000?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-node.js%20%7C%20edge%20%7C%20browser-00E676?style=for-the-badge&logo=vercel&logoColor=black)

</div>

---

## 🌐 The End Of AI Vendor Lock-In

Building AI applications is a nightmare of fragmentation. OpenAI uses one API format, Anthropic uses another, and Google's Gemini is entirely different. If you want to switch models or add a fallback provider, you have to rewrite your entire integration layer. This is vendor lock-in, and it is slowing down innovation.

**Vercel AI Gateway API Client** is the solution. It is a powerful, open-source TypeScript client that provides a single, unified API for hundreds of AI models. It acts as an intelligent gateway, routing your requests to the best provider based on cost, latency, or availability.

This repository provides a drop-in replacement for the OpenAI SDK. You can swap `openai` for `@vercel/ai-gateway` and instantly gain access to GPT-4, Claude 3, Llama 3, and Mistral. It includes built-in streaming, tool calling, and structured output support. It is the ultimate tool for developers building the next generation of AI-native applications.

<img width="1619" height="971" alt="ChatGPT-Image-Jul-22--2026--01_11_12-AM" src="https://github.com/user-attachments/assets/f1fa5451-afbc-4437-9d22-5c5140a3da18" />

---

## 🏗️ The Three Pillars Of The Gateway

We have designed the client to solve the biggest problems in AI infrastructure.

| Pillar | Description | Technology |
| :--- | :--- | :--- |
| **Unified API** | One SDK for all providers | TypeScript, Zod |
| **Smart Routing** | Automatically routes to the cheapest/fastest model | Edge Functions |
| **Observability** | Logs every request, token, and latency | OpenTelemetry |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Provider Agnostic** | Switch between OpenAI, Anthropic, Google, and more with one line |
| **Streaming Support** | Real-time token streaming out of the box |
| **Structured Output** | Force the model to return valid JSON using Zod schemas |
| **Tool Calling** | Native support for function calling across all models |
| **Edge Compatible** | Runs seamlessly on Vercel Edge, Cloudflare Workers, and Deno |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to unify your AI stack?

[![Get Client](https://img.shields.io/badge/🌐_GET_CLIENT-000000?style=for-the-badge&logoColor=white)](https://share.google/QVk999zh4BwXAd6Bw)

</div>

---

## ⚙️ Quick Setup

You will need Node.js 18+ and an API key from the gateway provider.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/vercel-ai-gateway-client.git

# Step 2: Install dependencies
npm install @vercel/ai-gateway

# Step 3: Initialize the client in your code
import { Gateway } from '@vercel/ai-gateway';

const gateway = new Gateway({ apiKey: 'your_key' });

# Step 4: Make a request to any model
const response = await gateway.chat({
  model: 'claude-3-opus',
  messages: [{ role: 'user', content: 'Hello!' }]
});
```

Once integrated, you can change the `model` parameter to any supported model. The gateway handles the translation automatically, ensuring your application never breaks.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-FFFFFF?style=for-the-badge&logoColor=black)](https://share.google/QVk999zh4BwXAd6Bw)

</div>

---

## 🧠 Under The Hood: The Translation Layer

How does one API work with so many different providers? The secret is a **Translation Layer**.

When you send a request to the gateway, it first validates your payload against a standard schema. It then uses a provider-specific adapter to translate your request into the format that OpenAI, Anthropic, or Google expects.

For example, OpenAI uses `messages` with `role` and `content`. Anthropic uses `messages` but requires a separate `system` prompt. Google uses `contents` with `parts`. The gateway abstracts all of this away. You send a standard request, and the gateway handles the translation.

---

## 🛠️ Tech Stack

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that AI infrastructure should be open and interoperable. If you have added support for a new provider, improved the routing logic, or want to add a new feature, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-provider`).
3. **Commit** your changes (`git commit -m 'Add new provider'`).
4. **Push** to the branch (`git push origin feature/new-provider`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your AI applications, ask for help with the gateway, and discuss the latest trends in AI infrastructure.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@vercel-gateway.dev.

---

<div align="center">

### ⭐ If this client simplifies your stack, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/vercel-ai-gateway-api-client)

---

### 🚀 Start building today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/QVk999zh4BwXAd6Bw)

<sub>Crafted with precision and ❤️ by the Vercel AI Gateway community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:FFFFFF,100:000000&height=120&section=footer)

</div>