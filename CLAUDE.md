# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
pnpm dev       # Run with hot-reload (tsx watch)
pnpm start     # Run once
```

No build step is needed for development — `tsx` executes TypeScript directly.

## Environment

Copy `.env` and set `DASHSCOPE_API_KEY` to use the real Qwen model. Without it, the app falls back to `createMockModel()` automatically.

## Architecture

This is a CLI chatbot with streaming output, built on the [Vercel AI SDK](https://sdk.vercel.ai/) (`ai` v6 + `@ai-sdk/openai`).

**`src/index.ts`** — entry point. Creates an OpenAI-compatible client pointing at Aliyun DashScope (`qwen-plus-latest`), maintains a `ModelMessage[]` conversation history, and drives a recursive readline loop that calls `streamText` and pipes `result.textStream` to stdout.

**`src/mock-model.ts`** — a hand-rolled AI SDK v2 provider (`specificationVersion: 'v2'`). Implements both `doGenerate` and `doStream` to match the real provider contract. The stream is simulated with a `ReadableStream` that emits `text-start` / `text-delta` / `text-end` / `finish` events with 30 ms character-level delays. Used as a drop-in replacement when no API key is present.

## Key conventions

- ESM-only (`"type": "module"` in package.json). Use `.js` extensions in imports if adding new files compiled with `tsc`.
- TypeScript strict mode is on.
- The mock model must keep its `specificationVersion: 'v2'` and chunk shape in sync with whatever version of the `ai` package is installed, or streaming will silently break.
