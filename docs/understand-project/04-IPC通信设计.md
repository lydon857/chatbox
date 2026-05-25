# Chatbox IPC 通信设计

## 1. IPC 架构概述

### 1.1 三层通信模型

```
┌─────────────────────────┐
│  React 渲染进程          │
│  (src/renderer/)        │
└──────────┬──────────────┘
           │
           │ IPC 消息
           │ (JSON)
           │
┌──────────▼──────────────┐
│  预加载脚本              │
│  (src/preload/)         │
│  - 消息序列化           │
│  - API 暴露             │
└──────────┬──────────────┘
           │
           │ 内部通信
           │
┌──────────▼──────────────┐
│  Electron 主进程         │
│  (src/main/)            │
│  - IPC 处理器           │
│  - 业务逻辑             │
│  - 文件系统访问         │
└─────────────────────────┘
```

### 1.2 通信方式

**主进程 → 渲染进程** (单向)：
```typescript
mainWindow.webContents.send('channel-name', data)
```

**渲染进程 → 主进程** (双向)：
```typescript
// 渲染进程
ipcRenderer.invoke('channel-name', arg1, arg2)

// 主进程
ipcMain.handle('channel-name', async (event, arg1, arg2) => {
  return result
})
```

**事件监听**：
```typescript
// 渲染进程
ipcRenderer.on('event-name', (event, data) => {
  // 处理事件
})

// 主进程
mainWindow.webContents.send('event-name', data)
```

## 2. 预加载脚本设计

### 2.1 安全性考虑

预加载脚本是主进程和渲染进程之间的安全网关。

```typescript
// src/preload/index.ts

// ❌ 不安全：直接暴露 require
// window.require = require

// ❌ 不安全：暴露整个 nodeAPI
// window.nodeAPI = require('module')

// ✅ 安全：选择性暴露 API
const ipcAPI = {
  // 只暴露必要的 IPC 方法
  invoke: (channel: string, ...args: any[]) => 
    ipcRenderer.invoke(channel, ...args),
  
  on: (channel: string, listener: any) =>
    ipcRenderer.on(channel, listener),
    
  off: (channel: string, listener: any) =>
    ipcRenderer.removeListener(channel, listener),
}

contextBridge.exposeInMainWorld('ipcAPI', ipcAPI)
```

### 2.2 预加载脚本导出接口

```typescript
// src/preload/index.ts

export const ipcRenderer = {
  // 发送消息到主进程（期望回复）
  invoke: (channel: string, ...args: any[]): Promise<any>,
  
  // 监听来自主进程的消息
  on: (channel: string, listener: (event: any, ...args: any[]) => void): void,
  
  // 移除监听器
  off: (channel: string, listener: any): void,
  
  // 一次性监听
  once: (channel: string, listener: (event: any, ...args: any[]) => void): void,
}

// 在 window 对象上暴露
contextBridge.exposeInMainWorld('electron', {
  ipcRenderer,
})
```

## 3. IPC 通道设计

### 3.1 通道命名规范

**格式**: `action:resource` 或 `resource:action`

**示例**:
```
send-message              # 发送消息
get-sessions              # 获取会话列表
update-settings          # 更新设置
delete-session           # 删除会话
parse-file               # 解析文件
stream-chunk             # 流数据块（来自主进程）
tool-call-result         # 工具调用结果
```

### 3.2 数据格式

所有 IPC 消息都是 JSON 序列化的数据。

```typescript
// 请求格式
interface IPCRequest {
  type: string      // 操作类型
  data?: any        // 有效数据
  id?: string       // 可选：请求 ID，用于关联响应
}

// 响应格式
interface IPCResponse {
  success: boolean
  data?: any        // 响应数据
  error?: string    // 错误信息
  id?: string       // 关联的请求 ID
}
```

## 4. 主要通道详解

### 4.1 消息相关通道

#### 发送消息
```typescript
// 渲染进程
const response = await ipcRenderer.invoke('send-message', {
  sessionId: 'session-123',
  content: 'Hello, AI!',
  files?: [
    {
      path: '/path/to/file',
      type: 'image/png'
    }
  ]
})

// 主进程处理
ipcMain.handle('send-message', async (event, payload) => {
  const { sessionId, content, files } = payload
  
  // 1. 保存用户消息到数据库
  const userMessage = await saveMessage(sessionId, 'user', content)
  
  // 2. 加载提供商和模型
  const provider = await loadProvider(settings.selectedProvider)
  
  // 3. 构建 API 请求
  const messages = await buildMessageList(sessionId)
  
  // 4. 调用 AI 模型（流式）
  const result = await provider.streamText({
    messages,
    onChunk: (chunk) => {
      // 发送数据块给渲染进程
      event.sender.send('stream-chunk', {
        delta: chunk.text,
        messageId: userMessage.id
      })
    }
  })
  
  // 5. 返回最终结果
  return {
    success: true,
    messageId: userMessage.id,
    finalContent: result.text
  }
})
```

#### 编辑消息
```typescript
ipcMain.handle('edit-message', async (event, payload) => {
  const { messageId, newContent } = payload
  
  // 获取该消息的会话和位置
  const message = await getMessageById(messageId)
  const sessionMessages = await getSessionMessages(message.sessionId)
  const messageIndex = sessionMessages.findIndex(m => m.id === messageId)
  
  // 保留该消息之前的所有消息
  const contextMessages = sessionMessages.slice(0, messageIndex + 1)
  
  // 更新消息内容
  contextMessages[messageIndex].content = newContent
  
  // 调用 AI 重新生成（同上面的发送消息逻辑）
  // ...
  
  // 删除该消息之后的所有回复
  await deleteMessagesAfter(message.sessionId, messageIndex)
})
```

### 4.2 会话相关通道

#### 获取会话列表
```typescript
ipcMain.handle('get-sessions', async (event) => {
  const sessions = await db.query(
    'SELECT id, title, updated_at FROM sessions ORDER BY updated_at DESC'
  )
  
  return {
    sessions: sessions.map(s => ({
      id: s.id,
      title: s.title,
      updatedAt: s.updated_at
    }))
  }
})
```

#### 创建会话
```typescript
ipcMain.handle('create-session', async (event, payload) => {
  const { title, systemPrompt } = payload
  const sessionId = uuid()
  
  await db.execute(
    'INSERT INTO sessions (id, title, created_at, updated_at, settings) VALUES (?, ?, ?, ?, ?)',
    [
      sessionId,
      title || '新对话',
      Date.now(),
      Date.now(),
      JSON.stringify({ systemPrompt })
    ]
  )
  
  return { sessionId }
})
```

#### 加载会话
```typescript
ipcMain.handle('get-session', async (event, sessionId) => {
  const session = await db.query(
    'SELECT * FROM sessions WHERE id = ?',
    [sessionId]
  )
  
  const messages = await db.query(
    'SELECT * FROM messages WHERE session_id = ? ORDER BY created_at',
    [sessionId]
  )
  
  return {
    ...session,
    messages
  }
})
```

#### 删除会话
```typescript
ipcMain.handle('delete-session', async (event, sessionId) => {
  // 删除会话的所有消息
  await db.execute('DELETE FROM messages WHERE session_id = ?', [sessionId])
  
  // 删除会话本身
  await db.execute('DELETE FROM sessions WHERE id = ?', [sessionId])
  
  return { success: true }
})
```

### 4.3 设置相关通道

#### 获取设置
```typescript
ipcMain.handle('get-settings', async (event) => {
  const settings = store.get('settings') || {}
  
  // 不返回敏感数据（API 密钥）
  const sanitized = {
    ...settings,
    providers: Object.keys(settings.providers || {}).reduce((acc, key) => {
      acc[key] = { ...settings.providers[key], apiKey: '***' }
      return acc
    }, {})
  }
  
  return sanitized
})
```

#### 更新设置
```typescript
ipcMain.handle('update-settings', async (event, payload) => {
  const { section, data } = payload
  
  const current = store.get('settings') || {}
  const updated = {
    ...current,
    [section]: {
      ...current[section],
      ...data
    }
  }
  
  store.set('settings', updated)
  
  // 广播更新给所有窗口
  BrowserWindow.getAllWindows().forEach(win => {
    win.webContents.send('settings-updated', updated)
  })
  
  return { success: true }
})
```

#### 保存 API 密钥
```typescript
ipcMain.handle('save-api-key', async (event, payload) => {
  const { provider, apiKey } = payload
  
  // 使用加密存储
  store.set(`settings.providers.${provider}.apiKey`, apiKey)
  
  // 验证 API 密钥（调用一个测试接口）
  try {
    const model = loadProvider(provider, { apiKey })
    await model.testConnection()
    
    return { success: true }
  } catch (error) {
    // 如果验证失败，删除密钥
    store.delete(`settings.providers.${provider}.apiKey`)
    
    return {
      success: false,
      error: error.message
    }
  }
})
```

### 4.4 文件处理通道

#### 解析文件
```typescript
ipcMain.handle('parse-file', async (event, filePath) => {
  try {
    const content = await parseFile(filePath)
    
    return {
      success: true,
      content,
      mimeType: getMimeType(filePath)
    }
  } catch (error) {
    return {
      success: false,
      error: error.message
    }
  }
})
```

## 5. 流式数据处理

### 5.1 流式消息推送

```typescript
// 主进程
async function streamResponse(sessionId: string, event: IpcMainEvent) {
  const model = await loadModel()
  const messages = await getSessionMessages(sessionId)
  
  const result = await model.streamText({
    messages,
    onChunk: (chunk) => {
      // 逐块发送数据
      event.sender.send('stream-chunk', {
        delta: chunk.text,
        messageId: generateId(),
        timestamp: Date.now()
      })
    }
  })
  
  // 完成时发送最终信息
  event.sender.send('stream-complete', {
    finalContent: result.text,
    usage: result.usage
  })
}
```

### 5.2 渲染进程接收流

```typescript
// React 组件
useEffect(() => {
  let buffer = ''
  
  const unsubscribeChunk = ipcRenderer.on('stream-chunk', (event, data) => {
    buffer += data.delta
    setContent(buffer)
  })
  
  const unsubscribeComplete = ipcRenderer.on('stream-complete', (event, data) => {
    // 流完成，保存消息
    saveMessage(data.finalContent)
  })
  
  return () => {
    unsubscribeChunk()
    unsubscribeComplete()
  }
}, [])
```

## 6. 错误处理

### 6.1 IPC 错误标准化

```typescript
// 主进程
ipcMain.handle('some-action', async (event, payload) => {
  try {
    // 执行操作
    const result = await doSomething(payload)
    
    return {
      success: true,
      data: result
    }
  } catch (error) {
    // 标准化错误响应
    return {
      success: false,
      error: {
        message: error.message,
        code: error.code,
        stack: process.env.NODE_ENV === 'development' ? error.stack : undefined
      }
    }
  }
})

// 渲染进程
try {
  const result = await ipcRenderer.invoke('some-action', payload)
  
  if (!result.success) {
    console.error('操作失败:', result.error.message)
  } else {
    processData(result.data)
  }
} catch (error) {
  // IPC 超时或其他网络错误
  showErrorNotification('通信失败: ' + error.message)
}
```

### 6.2 超时处理

```typescript
// 为 IPC 调用添加超时
async function invokeWithTimeout(channel: string, data: any, timeout: number = 30000) {
  const timeoutPromise = new Promise((_, reject) => {
    setTimeout(() => reject(new Error('IPC 超时')), timeout)
  })
  
  return Promise.race([
    ipcRenderer.invoke(channel, data),
    timeoutPromise
  ])
}
```

## 7. 跨平台兼容性

### 7.1 Web 版本的 IPC 模拟

在 Web 版本中，IPC 通道需要模拟（使用 localStorage 或 WebSocket）。

```typescript
// src/preload/index.ts

if (isWeb()) {
  // 使用 localStorage 模拟 IPC
  window.ipcAPI = createWebIPCAdapter()
} else {
  // 使用真实 IPC
  window.ipcAPI = contextBridge.exposeInMainWorld('ipcAPI', realIPC)
}
```

## 8. 性能优化

### 8.1 消息批处理

不要逐条发送大量小消息，应该批处理：

```typescript
// ❌ 低效
messages.forEach(msg => {
  event.sender.send('message', msg)
})

// ✅ 高效
event.sender.send('messages-batch', {
  messages,
  count: messages.length
})
```

### 8.2 数据压缩

对于大的 JSON 对象，考虑压缩：

```typescript
import pako from 'pako'

const compressed = pako.gzip(JSON.stringify(largeData))
event.sender.send('large-data', compressed)

// 接收端
const decompressed = JSON.parse(pako.ungzip(compressed, { to: 'string' }))
```

## 9. IPC 通道检查表

常用通道列表：

| 通道名 | 方向 | 描述 |
|--------|------|------|
| `send-message` | invoke | 发送用户消息 |
| `stream-chunk` | send | 接收 AI 响应块 |
| `stream-complete` | send | 响应完成 |
| `get-sessions` | invoke | 获取会话列表 |
| `create-session` | invoke | 创建新会话 |
| `get-session` | invoke | 加载单个会话 |
| `delete-session` | invoke | 删除会话 |
| `update-session` | invoke | 更新会话 |
| `get-settings` | invoke | 获取设置 |
| `update-settings` | invoke | 更新设置 |
| `save-api-key` | invoke | 保存 API 密钥 |
| `parse-file` | invoke | 解析文件 |
| `settings-updated` | send | 设置更新通知 |
| `error` | send | 错误通知 |

---

IPC 设计的关键原则：
1. **安全性**: 最小化暴露 API，验证所有输入
2. **可靠性**: 实现错误处理和超时机制
3. **性能**: 批处理消息，避免频繁小通信
4. **可维护性**: 使用统一的通道命名和数据格式
