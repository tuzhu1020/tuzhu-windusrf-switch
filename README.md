# Windsurf 无感换号插件

一个 VSCode/Windsurf 插件，实现 Windsurf 账号的无感切换管理。

## 使用方法

### 添加账号

1. 点击侧边栏的 "Windsurf 换号" 图标
2. 点击 "+ 添加账号" 按钮
3. 选择添加方式：
   - **邮箱密码**: 输入 Windsurf 账号的邮箱和密码
   - **Refresh Token**: 输入 Firebase Refresh Token
   - **API Key**: 输入 `sk-ws-xxx` 格式的 API Key

### 切换账号

- **方式一**: 在侧边栏账号列表中点击要切换的账号
- **方式二**: 使用命令面板 (`Ctrl+Shift+P`) 执行 "Windsurf 换号: 切换账号"
- **方式三**: 使用快捷键 `Ctrl+Shift+N` 切换到下一个账号

### 刷新账号信息

- 点击账号右侧的刷新按钮
- 或使用命令 "Windsurf 换号: 刷新所有账号"

## 快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+Shift+N` (Win) / `Cmd+Shift+N` (Mac) | 切换下一个账号 |
| `Ctrl+Shift+A` (Win) / `Cmd+Shift+A` (Mac) | 添加账号 |
