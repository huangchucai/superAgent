# Super Agent

Super Agent 是一个基于 TypeScript 的命令行 AI 聊天 Demo。它使用 Vercel AI SDK 的流式输出能力，默认接入阿里云 DashScope 的 OpenAI 兼容接口，并在没有配置 API Key 时自动切换到本地模拟模型，方便离线开发和调试。

## 功能特性

- 命令行交互式聊天
- 支持流式输出回复
- 自动维护当前会话上下文
- 支持 DashScope Qwen 模型
- 未配置密钥时使用本地 mock 模型

## 技术栈

- Node.js
- TypeScript
- pnpm
- Vercel AI SDK
- `@ai-sdk/openai`
- `dotenv`

## 快速开始

安装依赖：

```bash
pnpm install
```

启动项目：

```bash
pnpm start
```

开发模式启动，支持文件变更后自动重启：

```bash
pnpm dev
```

启动后在终端输入消息即可开始对话：

```text
Super Agent v0.1 (type "exit" to quit)

You: 你好
Assistant: 你好！虽然是模拟的，但流式输出的效果和真实 API 一致 :)
```

输入 `exit` 或空内容可以退出程序。

## 环境变量

项目通过 `.env` 读取 DashScope API Key：

```bash
DASHSCOPE_API_KEY=your_dashscope_api_key
```

如果配置了 `DASHSCOPE_API_KEY`，程序会调用真实的 Qwen 模型：

```ts
qwen.chat('qwen-plus-latest')
```

如果没有配置，程序会自动使用 `src/mock-model.ts` 中的本地模拟模型，不会发起网络请求。

## 项目结构

```text
.
├── src
│   ├── index.ts       # CLI 入口，负责读取用户输入、调用模型并流式输出
│   └── mock-model.ts  # 本地模拟模型，实现 AI SDK v2 provider 接口
├── package.json
├── pnpm-lock.yaml
├── tsconfig.json
└── CLAUDE.md
```

## 核心流程

1. `src/index.ts` 读取 `.env` 中的 `DASHSCOPE_API_KEY`。
2. 如果存在 API Key，则创建 DashScope OpenAI 兼容客户端。
3. 如果不存在 API Key，则创建本地 mock 模型。
4. 使用 Node.js `readline` 接收用户输入。
5. 将用户消息追加到 `messages` 会话历史。
6. 通过 `streamText` 调用模型。
7. 将 `result.textStream` 实时写入终端。
8. 将助手回复追加到会话历史，继续下一轮对话。

## Mock 模型说明

`src/mock-model.ts` 实现了一个简单的 AI SDK v2 provider，支持：

- `doGenerate`
- `doStream`
- 字符级延迟输出
- 简单关键词匹配回复

它主要用于本地验证 CLI 交互和流式输出逻辑。配置真实 API Key 后会自动切换到 Qwen。

## 注意事项

- 当前项目是 ESM 模块，`package.json` 中配置了 `"type": "module"`。
- TypeScript 开启了 `strict` 模式。
- `.env` 不应提交到 Git，仓库已通过 `.gitignore` 排除。
- `node_modules/` 不应提交到 Git，仓库已通过 `.gitignore` 排除。
