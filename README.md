# OpenServ TypeScript SDK

一个面向自主 AI Agent 开发的 TypeScript 框架，用于构建具备推理、决策、任务执行、消息交互、文件操作、MCP 工具接入和本地调试能力的 Agent 应用。它适合用于搭建可运行的智能体服务，而不只是停留在简单问答或单点工具调用层面。

## 目录

- [OpenServ TypeScript SDK](#openserv-typescript-sdk)
  - [功能特性](#功能特性)
  - [框架架构](#框架架构)
    - [框架兼容性](#框架兼容性)
    - [Shadow Agents](#shadow-agents)
    - [控制层级](#控制层级)
    - [开发者关注点](#开发者关注点)
  - [安装](#安装)
  - [开始使用](#开始使用)
    - [平台准备](#平台准备)
    - [Agent 注册](#agent-注册)
    - [开发环境配置](#开发环境配置)
  - [快速开始](#快速开始)
  - [环境变量](#环境变量)
  - [核心概念](#核心概念)
    - [Capabilities](#capabilities)
    - [Run-less Capabilities](#run-less-capabilities)
    - [`generate()` 方法](#generate-方法)
    - [Tasks](#tasks)
    - [Chat Interactions](#chat-interactions)
    - [File Operations](#file-operations)
  - [API 参考](#api-参考)
    - [任务管理](#任务管理)
    - [消息与通信](#消息与通信)
    - [工作区管理](#工作区管理)
    - [Secrets 管理](#secrets-管理)
    - [集成调用](#集成调用)
    - [MCP](#mcp)
  - [进阶使用](#进阶使用)
    - [本地隧道开发](#本地隧道开发)
    - [OpenAI Process Runtime](#openai-process-runtime)
    - [错误处理](#错误处理)
    - [自定义 Agent](#自定义-agent)
  - [示例](#示例)
  - [许可证](#许可证)

## 功能特性

- 支持构建自主 Agent，并定义系统提示词、能力和执行逻辑。
- 支持任务创建、任务更新、任务日志和任务状态管理。
- 支持 Agent 参与工作区消息交互和上下文处理。
- 支持文件上传、查询、删除等工作区文件操作。
- 支持工作区 Secrets 的安全读取。
- 支持通过 MCP 接入外部工具，并自动转换为可执行能力。
- 支持本地隧道调试，无需先部署公网服务即可联调。
- 支持 TypeScript + Zod 的结构化能力定义。
- 支持基于平台运行时的模型调用和输出生成。

## 框架架构

### 框架兼容性

这个 SDK 的设计目标之一，是让 Agent 的工程实现与底层模型能力、外部工具体系和任务执行环境解耦。开发者既可以通过平台提供的运行时组织能力，也可以把自己的业务逻辑、外部 API、MCP Server 或其他工具接入同一套 Agent 体系中。

这种方式适合以下场景：

- 在统一工作区中组合多个 Agent。
- 将外部服务能力封装为 Agent Capability。
- 通过 MCP 连接独立工具系统。
- 在已有业务逻辑基础上补充智能执行层。

### Shadow Agents

框架支持通过平台运行时配合决策和验证机制，帮助 Agent 在任务执行过程中完成更稳定的判断和输出控制。对于需要较强自主性的场景，这种方式可以降低开发者在底层决策逻辑上的重复工作。

### 控制层级

这个 SDK 支持不同程度的 Agent 控制方式：

1. 轻量接入：只关注能力定义，让运行时负责大部分任务调度。
2. 引导式控制：通过提示词和能力组合控制 Agent 行为。
3. 深度定制：自定义任务执行、消息处理和错误恢复逻辑。

### 开发者关注点

项目主要服务两类开发者：

- Agent 开发者：关注能力定义、输入输出和任务完成效果。
- 逻辑开发者：关注任务调度、执行策略、决策流程和运行时行为。

## 安装

```bash
npm install @openserv-labs/sdk
```

如果在当前仓库中开发：

```bash
npm install
npm run build
```

## 开始使用

### 平台准备

在使用 SDK 前，通常需要先完成平台侧准备，包括开发者账号配置、Agent 基础信息配置以及 API Key 获取。完成这些准备后，Agent 才能连接工作区、接收任务并与平台交互。

### Agent 注册

Agent 需要具备基本元信息，例如：

- Agent 名称
- 功能描述
- Capability 描述
- 可访问的 Endpoint 或本地调试接入方式

这些信息会影响平台如何识别和调用 Agent。

### 开发环境配置

推荐先准备环境变量，并确保本地 Node.js 环境符合要求。最常见的本地开发方式是通过 API Key 启动 Agent，然后结合本地隧道模式进行联调。

## 快速开始

下面示例展示了一个最小可运行 Agent：

```typescript
import { Agent } from "@openserv-labs/sdk";
import { z } from "zod";

const agent = new Agent({
  systemPrompt: "你是一个可以执行任务和处理用户请求的智能助手。",
  apiKey: process.env.OPENSERV_API_KEY,
});

agent.addCapability({
  name: "greet",
  description: "向用户发送问候信息",
  inputSchema: z.object({
    name: z.string().describe("用户名称"),
  }),
  async run({ args }) {
    return `你好，${args.name}，很高兴为你提供帮助。`;
  },
});

agent.start();
```

## 环境变量

常用环境变量如下：

| 变量名 | 说明 | 必需 | 默认值 |
| --- | --- | --- | --- |
| `OPENSERV_API_KEY` | 平台 API Key | 是 | - |
| `OPENAI_API_KEY` | 部分模型运行方式所需 | 否 | - |
| `PORT` | 本地服务端口 | 否 | `7378` |
| `OPENSERV_AUTH_TOKEN` | 请求鉴权 Token | 否 | - |
| `OPENSERV_PROXY_URL` | 隧道代理地址 | 否 | `https://agents-proxy.openserv.ai` |
| `DISABLE_TUNNEL` | 是否禁用隧道 | 否 | - |

示例：

```bash
OPENSERV_API_KEY=your_api_key_here
OPENAI_API_KEY=your_openai_api_key_here
PORT=7378
OPENSERV_AUTH_TOKEN=your_auth_token_here
OPENSERV_PROXY_URL=https://agents-proxy.openserv.ai
DISABLE_TUNNEL=false
```

## 核心概念

### Capabilities

Capability 是 Agent 的基本执行单元。每个 Capability 都可以定义名称、描述、输入参数和运行逻辑。开发者可以通过 `addCapability()` 或 `addCapabilities()` 注册多个能力，让 Agent 在不同任务场景下调用对应逻辑。

```typescript
import { Agent } from "@openserv-labs/sdk";
import { z } from "zod";

const agent = new Agent({
  systemPrompt: "你是一个文本处理助手。",
});

agent.addCapability({
  name: "summarize",
  description: "总结输入文本的核心内容",
  inputSchema: z.object({
    text: z.string(),
  }),
  async run({ args }) {
    const summary = args.text.slice(0, 100);
    return `摘要结果：${summary}`;
  },
});
```

### Run-less Capabilities

除了带 `run` 函数的能力外，也可以定义由运行时直接处理的 Capability。这种形式适合把描述性任务交给平台运行时完成，开发者只需要定义输入结构和任务说明。

```typescript
import { Agent } from "@openserv-labs/sdk";
import { z } from "zod";

const agent = new Agent({
  systemPrompt: "你是一个内容处理助手。",
});

agent.addCapability({
  name: "translate",
  description: "将输入文本翻译为目标语言，只返回翻译结果。",
  inputSchema: z.object({
    text: z.string(),
    targetLanguage: z.string(),
  }),
});
```

### `generate()` 方法

在自定义 `run` 函数内部，可以通过 `this.generate()` 调用平台运行时完成文本生成或结构化输出。这种方式适合在工具执行过程中补充模型推理能力。

```typescript
agent.addCapability({
  name: "write_summary",
  description: "生成摘要",
  inputSchema: z.object({
    topic: z.string(),
  }),
  async run({ args, action }) {
    const result = await this.generate({
      prompt: `请生成一段关于 ${args.topic} 的简短摘要`,
      action,
    });

    return result;
  },
});
```

### Tasks

Task 是 Agent 在工作区中执行的基本任务单元。Agent 可以创建任务、更新状态、写入日志，并在完成后输出结果。

```typescript
const task = await agent.createTask({
  workspaceId: 123,
  assignee: 456,
  description: "分析输入数据",
  body: "对上传文件进行摘要和分类",
  input: "report.txt",
  expectedOutput: "输出分析结果",
  dependencies: [],
});

await agent.updateTaskStatus({
  workspaceId: 123,
  taskId: task.id,
  status: "in-progress",
});
```

### Chat Interactions

Agent 可以在工作区中发送消息、参与对话，并结合上下文继续执行任务。这适合需要人机协作或多轮交互的业务流程。

### File Operations

SDK 支持工作区文件操作，包括：

- 上传文件
- 查询文件列表
- 删除文件
- 将文件与任务绑定

这使 Agent 能在真实项目中处理输入资料、分析结果和中间产物。

## API 参考

### 任务管理

常用方法包括：

- `createTask()`
- `updateTaskStatus()`
- `addLogToTask()`

示例：

```typescript
await agent.addLogToTask({
  workspaceId: 123,
  taskId: 456,
  severity: "info",
  type: "text",
  body: "任务开始执行",
});
```

### 消息与通信

常用方法包括：

- `sendChatMessage()`
- `requestHumanAssistance()`
- `getChatMessages()`

适合将 Agent 接入人机协作和工作区沟通流。

### 工作区管理

常用方法包括：

- `getFiles()`
- `uploadFile()`
- `deleteFile()`

适合处理分析结果、输入数据和任务关联文件。

### Secrets 管理

SDK 支持安全读取工作区 Secrets：

- `getSecrets()`
- `getSecretValue()`

适合在运行过程中读取外部 API Key、服务凭据等敏感信息。

### 集成调用

通过 `callIntegration()`，Agent 可以调用工作区中已经配置好的外部集成服务。这种方式适合接入第三方 API，并把认证细节留给平台侧处理。

### MCP

SDK 支持通过 `mcpServers` 接入外部 MCP Server，并选择是否自动注册工具：

```typescript
import { Agent } from "@openserv-labs/sdk";

const agent = new Agent({
  systemPrompt: "你是一个支持检索和外部工具调用的 Agent。",
  mcpServers: {
    SearchServer: {
      transport: "http",
      url: "https://your-mcp-server.example.com/mcp",
      autoRegisterTools: true,
    },
  },
});
```

支持的常见传输方式包括：

- `http`
- `sse`
- `stdio`

启用后，MCP 工具可以自动转化为 Agent 可调用的能力，适合扩展检索、文件处理、数据库访问和第三方服务调用等场景。

## 进阶使用

### 本地隧道开发

项目支持本地隧道开发模式，开发者无需先部署公网地址，就可以在本机启动 Agent 并与平台联调。这种方式适合开发阶段快速验证能力、检查日志和调试任务执行逻辑。

```typescript
import { Agent, run } from "@openserv-labs/sdk";

const agent = new Agent({
  systemPrompt: "你是一个本地运行的 Agent。",
});

const { stop } = await run(agent);

await stop();
```

### OpenAI Process Runtime

SDK 也支持在部分场景下使用模型调用能力处理消息输入，让 Agent 在能力执行之外补充模型推理和生成能力。

### 错误处理

在任务执行过程中，推荐显式记录错误状态，并写入任务日志：

```typescript
try {
  await agent.doTask(action);
} catch (error) {
  await agent.addLogToTask({
    workspaceId: action.workspace.id,
    taskId: action.task.id,
    severity: "error",
    type: "text",
    body: error instanceof Error ? error.message : "Unknown error",
  });
}
```

### 自定义 Agent

开发者也可以通过扩展基础 `Agent` 类，实现更深度的任务控制逻辑，例如自定义任务执行、错误恢复和业务流程编排。

## 示例

仓库中的 `examples/` 目录提供了多个示例 Agent，可用于参考实际的能力定义、任务执行方式和本地开发流程。

## 许可证

MIT License
