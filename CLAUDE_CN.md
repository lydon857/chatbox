# CLAUDE.md（中文版）

此文件为 Claude Code (claude.ai/code) 在此仓库工作时提供指导。

## 项目概述

**Chatbox** 是一个跨平台桌面客户端，用于连接多个 AI 模型（ChatGPT、Claude、Gemini 等），基于 Electron 和 React 构建。代码库支持 Windows、macOS、Linux、Web、iOS 和 Android 平台，使用共享的 React 渲染层。

## 快速开始

### 开发命令

**安装依赖**
```bash
pnpm install
```

**开发模式**
```bash
pnpm run dev                # Electron + 热更新
pnpm run dev:web            # 仅 Web 版本
pnpm run dev:debug          # 带 Node 调试器
```

**构建和测试**
```bash
pnpm run build              # 生产构建
pnpm run package            # 当前平台打包
pnpm run test               # 运行测试
pnpm run lint:fix           # 自动修复代码问题
```

## 项目结构

```
src/
├── main/                    # Electron 主进程
├── renderer/                # React UI（共享代码）
├── preload/                 # IPC 安全网关
└── shared/                  # 共享代码（类型、模型、工具）
```

## 关键信息

### 代码质量
- **工具**: Biome（格式化 + 检查）
- **行长**: 120 字符
- **缩进**: 2 个空格
- **命名**: camelCase（变量），PascalCase（类）

### 技术栈
- **框架**: Electron + React 18 + TanStack Router
- **UI**: Mantine + Tailwind CSS
- **状态**: Jotai（原子化）
- **AI**: Vercel AI SDK
- **测试**: Vitest
- **构建**: Electron Vite + Vite

### IPC 通信
- **主进程 → 渲染**: `mainWindow.webContents.send(channel, data)`
- **渲染 → 主进程**: `ipcRenderer.invoke(channel, data)`
- **预加载**: `src/preload/index.ts` 暴露安全 API

### AI 提供商系统
添加新提供商需要：
1. 在 `src/shared/types.ts` 添加枚举
2. 创建 `src/shared/providers/definitions/provider-name.ts`
3. 在 `src/shared/providers/index.ts` 导入

详见 `docs/adding-new-provider.md`

## 重要文件

- **CLAUDE.md** (本文) - 开发指导（英文版）
- **CLAUDE_CN.md** - 开发指导（中文版）
- **docs/understand-project/** - 详细项目文档（中文）
  - `00-快速开始.md` - 5 分钟快速入门
  - `01-架构概览.md` - 项目整体架构
  - `02-核心功能详解.md` - 对话、提供商、文件处理等
  - `03-技术栈和依赖.md` - 库和框架详解
  - `04-IPC通信设计.md` - 进程间通信详解
  - `05-开发指南和最佳实践.md` - 实践指导

## 开发工作流

```bash
# 1. 创建功能分支
git checkout -b feature/my-feature

# 2. 编写代码
# 遵循代码风格，添加测试

# 3. 检查质量
pnpm run lint:fix
pnpm run check
pnpm run test

# 4. 提交
git add .
git commit -m "feat: 描述你的改动"
git push origin feature/my-feature

# 5. 创建 Pull Request
```

## 常见任务

### 添加新页面
在 `src/renderer/routes/page-name.tsx` 中创建 React 组件，自动生成路由。

### 添加 IPC 通道
```typescript
// 主进程
ipcMain.handle('channel-name', async (event, data) => {
  return result
})

// 渲染进程
const result = await window.electron.ipcRenderer.invoke('channel-name', data)
```

### 编写测试
```bash
pnpm run test:watch          # 监听模式
pnpm run test:ui             # 可视化界面
pnpm run test:coverage       # 覆盖率报告
```

## 代码风格

- **注释**: 仅说明 WHY，不要说 WHAT（代码本身已说明）
- **类型**: 总是添加明确的类型，避免 `any`
- **导入**: 外部 → 内部（父目录）→ 同级 → 副作用导入
- **错误处理**: 在系统边界验证，信任内部代码
- **不要**: 过早抽象、半成品实现、未使用的导出

## 环境变量

- `USE_LOCAL_API=true` - 使用本地 API
- `DEV_WEB_ONLY=true` - 仅 Web 构建
- `CHATBOX_BUILD_PLATFORM=web|ios|android` - 平台特定
- `MAIN_ARGS="--inspect=5858"` - Node 调试

## 调试

**Electron DevTools**: `F12`（开发模式）
**React DevTools**: 浏览器扩展
**错误测试**: `window.errorTestingUtils` (开发模式)
**IPC 日志**: 在预加载脚本中添加 console.log

## 跨平台考虑

- 在浅色/深色主题测试 UI
- 验证 Web 和移动端兼容性
- 使用平台检测处理特定行为
- 注意路径分隔符和文件系统差异

## 资源

- **项目文档**: `docs/` 目录
- **测试策略**: `docs/testing.md`
- **错误处理**: `ERROR_HANDLING.md`
- **存储架构**: `docs/storage.md`
- **中文项目指南**: `docs/understand-project/README.md`

## 依赖管理

- **包管理**: pnpm (v10.17.0+)
- **Node**: 20.x – 22.x
- **工作区**: `pnpm-workspace.yaml`
- **覆盖**: `package.json` 中的 pnpm 字段

---

**快速导航:**
- 📖 详细文档: `docs/understand-project/README.md`
- 🚀 快速开始: `docs/understand-project/00-快速开始.md`
- 🏗️ 架构详解: `docs/understand-project/01-架构概览.md`
- 💻 开发实践: `docs/understand-project/05-开发指南和最佳实践.md`
