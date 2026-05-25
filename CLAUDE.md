# CLAUDE.md

此文件为 Claude Code (claude.ai/code) 在此仓库工作时提供指导。

## 项目概述

**Chatbox** 是一个跨平台桌面客户端，用于连接多个 AI 模型（ChatGPT、Claude、Gemini 等），基于 Electron 和 React 构建。代码库支持 Windows、macOS、Linux、Web、iOS 和 Android 平台，使用共享的 React 渲染层。

## 开发命令

### 设置与依赖
```bash
pnpm install                 # 安装所有依赖
corepack enable             # 启用 pnpm（如果未安装）
```

### 开发模式
```bash
pnpm run dev                # 启动开发服务器（Electron + 热更新）
pnpm run dev:local          # 使用本地 API 开发 (USE_LOCAL_API=true)
pnpm run dev:web            # 仅 Web 版本开发 (DEV_WEB_ONLY=true)
pnpm run dev:debug          # 使用 Node 调试器开发（端口 5858）
```

### 构建与打包
```bash
pnpm run build              # 生产环境构建（无打包）
pnpm run package            # 构建并打包当前平台
pnpm run package:all        # 构建并打包所有平台（Windows、macOS、Linux）
pnpm run build:web          # 构建 Web 版本
```

### 代码质量
```bash
pnpm run lint               # 运行 Biome 代码检查
pnpm run lint:fix           # 自动修复代码问题
pnpm run format             # 使用 Biome 格式化代码
pnpm run check              # TypeScript 类型检查（不生成文件）
pnpm run check:ci           # CI 环境代码检查
```

### 测试
```bash
pnpm run test               # 运行所有测试
pnpm run test:watch         # 监听模式运行测试
pnpm run test:ui            # 启动 Vitest UI 界面
pnpm run test:coverage      # 生成覆盖率报告
pnpm run test:integration   # 集成测试（超时 300 秒）
pnpm run test:file-conversation     # 文件对话集成测试
pnpm run test:model-provider        # 模型提供商集成测试
```

### 移动端开发
```bash
pnpm run mobile:ios         # 在 Xcode 中打开 iOS 项目
pnpm run mobile:android     # 在 Android Studio 中打开 Android 项目
pnpm run mobile:sync        # 同步更改到 iOS 和 Android
```

## 项目架构

### 目录结构
```
src/
├── main/              # Electron 主进程
│   ├── adapters/      # IPC 适配器
│   ├── mcp/           # 模型上下文协议（MCP）实现
│   ├── knowledge-base/# 知识库服务
│   ├── main.ts        # 应用入口
│   ├── menu.ts        # 应用菜单
│   ├── store-node.ts  # 数据存储管理
│   └── utils/         # 主进程工具函数
├── renderer/          # React UI（跨桌面、Web、移动平台共享）
│   ├── components/    # UI 组件
│   ├── routes/        # TanStack Router 页面路由
│   │   ├── index.tsx           # 主对话页面
│   │   ├── settings/           # 设置页面
│   │   ├── session/            # 会话管理页面
│   │   ├── image-creator/      # 图像生成页面
│   │   ├── copilots/           # 智能助手页面
│   │   └── task/               # 任务页面
│   ├── hooks/         # 自定义 React 钩子
│   ├── utils/         # 渲染层工具函数
│   ├── assets/        # 图标、样式、图片
│   └── index.tsx      # 应用入口
├── preload/           # Electron 预加载脚本（IPC 桥接）
└── shared/            # 主进程与渲染进程共享代码
    ├── models/        # AI 提供商模型实现
    ├── providers/     # 提供商注册表与定义
    ├── types/         # TypeScript 类型定义
    └── utils/         # 共享工具函数
```

### 核心技术栈
- **框架**: Electron + React 18 + TanStack Router
- **AI SDK**: Vercel AI SDK（多提供商支持）
- **UI 库**: Mantine + Tailwind CSS
- **状态管理**: Jotai（原子化）+ Immer（不可变更新）
- **类型检查**: TypeScript
- **代码质量**: Biome（代码检查 + 格式化）
- **测试**: Vitest + Testing Library
- **构建工具**: Electron Vite
- **存储**: SQLite（@libsql/client，跨平台）
- **移动端**: Capacitor（iOS/Android）
- **集成协议**: 模型上下文协议（MCP）工具集成

## 代码质量标准

### 格式与代码检查
- **行长度限制**: 120 字符
- **缩进**: 2 个空格
- **代码检查工具**: Biome（推荐规则，部分规则设为警告）
- **生产环境日志**: 只使用 `console.error/warn/info`，禁止 `console.log`
- **导入排序**: 使用 Biome 的自动导入整理功能

### TypeScript
- 启用严格模式
- 优先使用显式类型，避免 `any`
- 使用联合类型和判别式联合代替泛型

### 命名约定
- **变量、函数、属性**: camelCase（小驼峰）
- **类与组件**: PascalCase（大驼峰）
- **常量**: UPPER_SNAKE_CASE（大写下划线）
- **私有属性**: 前缀 `_`（很少使用，优先使用公开接口）

## AI 提供商系统（注册表架构）

添加新的 AI 提供商需要以下步骤：

1. **在 `src/shared/types.ts` 中添加枚举条目**
   ```typescript
   export enum ModelProviderEnum {
     YourProvider = 'your-provider',
   }
   ```

2. **创建模型类** （文件: `src/shared/providers/definitions/models/your-provider.ts`）
   - 对于 OpenAI 兼容 API，继承 `OpenAICompatible`
   - 对于自定义 API，继承 `AbstractAISDKModel` 并实现 `streamText()` 和 `callChatCompletion()`

3. **创建提供商定义** （文件: `src/shared/providers/definitions/your-provider.ts`）
   ```typescript
   export const yourProviderProvider = defineProvider({
     id: ModelProviderEnum.YourProvider,
     name: '你的提供商',
     type: ModelProviderType.OpenAI,
     description: '提供商描述',
     // ... 更多配置
   })
   ```

4. **在 `src/shared/providers/index.ts` 中添加副作用导入**

详见 `docs/adding-new-provider.md` 完整指南。

## 测试策略

### 测试框架：Vitest
- `pnpm run test` - 运行所有测试
- `pnpm run test:watch` - 监听模式
- `pnpm run test:ui` - 交互式 UI
- `pnpm run test:coverage` - 覆盖率报告

### 测试位置
- **单元测试**: 源文件所在目录（`.test.ts` 或 `.spec.ts`）
- **集成测试**: `test/integration/`
- **端到端测试**: `test/e2e/`（计划中）

### 测试模式
- 使用 `@ai-sdk/provider-utils/test` 中的 `createTestServer` 进行 API 模拟
- 使用 `NODE_ENV === 'test'` 检查抑制测试中的控制台输出
- 优先使用真实 fetch + 模拟服务器，而非模块模拟
- 流式响应需包含 `data: [DONE]\n\n` 作为最终块

### 当前测试覆盖范围
- ✅ AI 提供商适配器（流式、错误、消息格式）
- ✅ 工具函数（URL 规范化、消息合并、内容处理）
- ✅ 内容处理（Base64 图像、LaTeX、提供商配置解析）
- ✅ 消息处理（角色排序、多部分内容）

## 存储与数据

### 数据库
- **库**: @libsql/client（支持桌面、Web 和移动端）
- **迁移**: 通过 Mastra 集成处理
- **位置**: 桌面版本位于 `~/.chatbox/`

### 会话管理
详见 `docs/new-session-mechanism.md`，包含会话结构和存储机制。

### 提供商配置
- 加密存储
- 通过 `SettingsManager` 服务访问
- 支持导入/导出功能与提供商配置解析

## 重要文件

- `ERROR_HANDLING.md` — 错误边界和全局错误处理策略
- `docs/testing.md` — 完整的测试文档
- `docs/adding-new-provider.md` — 添加提供商的分步指南
- `docs/storage.md` — 存储层架构
- `docs/session-module-split-plan.md` — 会话模块重构计划
- `docs/token-estimation.md` — token 计数实现

## IPC 通信（主进程 ↔ 渲染进程）

Electron 主进程与 React 渲染进程的通信方式：
1. **预加载脚本** (`src/preload/`) — 向渲染进程暴露安全 API
2. **IPC 处理器** (在 `src/main/adapters/` 中) — 处理来自渲染进程的消息
3. **类型化通道** — 使用判别式联合确保类型安全

详见预加载 API 定义了解可用通道。

## 环境变量

常见的开发标志：
- `USE_LOCAL_API=true` — 使用本地 API 服务器
- `DEV_WEB_ONLY=true` — 仅构建 Web 版本（无 Electron）
- `CHATBOX_BUILD_PLATFORM=web|ios|android` — 平台特定构建
- `MAIN_ARGS="--inspect=5858"` — Node 调试器标志

## 依赖与包管理

- **包管理器**: pnpm（必需，v10.17.0+）
- **Node 版本**: 20.x – 22.x
- **工作区**: 使用 pnpm 工作区（见 `pnpm-workspace.yaml`）
- **覆盖配置**: 检查 `package.json` 中的 pnpm 部分了解补丁依赖

## 跨平台考虑

- **桌面**: Electron + 原生菜单和系统集成
- **Web**: 仅浏览器，无文件系统访问，存储受限
- **移动端**: 基于 Capacitor，使用平台插件访问原生功能
- **共享代码**: React 渲染层在所有平台间 90% 共享
- **平台检测**: 使用 `CHATBOX_BUILD_PLATFORM` 和 `CHATBOX_BUILD_TARGET` 标志

进行 UI 更改时，需要在浅色/深色主题间测试，并验证 Web 和移动端布局的兼容性。

## 代码风格建议

- 默认情况下不添加注释；仅当 WHY 不明显时才添加
- 避免过度抽象；三行相似代码优于过早的通用代码
- 相信内部代码和框架保证；仅在系统边界验证（用户输入、外部 API）
- 优先修改现有文件而非创建新文件
- 保持更改专注于当前任务

## 调试

### React DevTools
在开发模式中通过 `react-devtools-installer` 可用。

### Electron DevTools
- 在开发模式下按 F12 打开 DevTools
- 使用 `dev:debug` 脚本通过 Node 调试器调试主进程

### 错误测试（仅开发模式）
错误边界和全局错误处理器在 `window.errorTestingUtils` 中包含测试工具：
- `triggerReactError()` — 测试 React 错误边界
- `triggerGlobalError()` — 测试窗口错误处理器
- `triggerUnhandledRejection()` — 测试 Promise 拒绝处理
- `triggerPropertyError()` — 测试"无法读取属性"错误
- `testSentryCapture()` — 测试 Sentry 集成
- `triggerConsoleError()` — 测试控制台错误拦截

详见 `ERROR_HANDLING.md` 了解完整信息。
