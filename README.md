# 🍅 论文写作番茄钟 - Notion同步版

一个与 Notion 数据库同步的番茄钟应用，专为论文写作设计。

## 功能特点

- 📝 与 Notion 数据库完全同步
- ⏱️ 25分钟专注番茄钟 + 5分钟休息
- 📊 每日统计（完成/进行中/已放弃）
- ⭐ 专注度评分（1-5星）
- 📝 产出字数记录
- 🐛 困难描述和下一步行动记录
- 🎯 三级数据库结构（阶段-任务-番茄钟）
- 🔄 自动同步到 Notion Timeline 视图

## 项目结构

```
pomodoro/
├── src/                    # 前端源码
│   ├── components/         # React组件
│   │   ├── Timer.jsx      # 计时器组件
│   │   ├── TaskSelector.jsx  # 任务选择器
│   │   └── PomodoroForm.jsx  # 完成表单
│   ├── utils/
│   │   └── notion.js      # Notion API调用
│   ├── App.jsx            # 主应用
│   └── main.jsx           # 入口文件
├── server/                # 代理服务器
│   ├── proxy.js           # Express代理服务器
│   └── package.json
├── .env                   # 环境变量
└── package.json           # 前端依赖
```

## 快速开始

### 1. 安装依赖

```bash
# 安装前端依赖
npm install

# 安装代理服务器依赖
cd server
npm install
cd ..
```

### 2. 配置环境变量

确认 `.env` 文件已正确配置：

```env
VITE_NOTION_API_KEY=your_notion_api_key
VITE_TASKS_DATABASE_ID=your_tasks_database_id
VITE_POMODOROS_DATABASE_ID=your_pomodoros_database_id
```

### 3. 启动应用

**方法一：使用启动脚本（推荐）**

最简单的方式是双击项目根目录下的批处理文件：

1. 双击 `start-proxy.bat` 启动代理服务器
2. 双击 `start-app.bat` 启动前端应用

然后打开浏览器访问 http://localhost:5173

**方法二：手动启动**

需要同时启动两个服务：

终端1 - 启动代理服务器：
```bash
cd server
npm start
```
代理服务器将在 http://localhost:3001 运行

终端2 - 启动前端开发服务器：
```bash
npm run dev
```
前端应用将在 http://localhost:5173 运行

### 4. 使用应用

1. 打开浏览器访问 http://localhost:5173
2. 从下拉列表选择一个任务
3. 输入番茄钟描述（例如："精读文献第3章 p.45-67"）
4. 点击"开始番茄钟"
5. 专注25分钟
6. 完成后填写专注度评分、产出字数等信息
7. 数据自动同步到 Notion

## 数据库结构

### 1. Phases 数据库（阶段）
- 阶段名称（Title）
- 时间段（Date）
- 状态（Status）

### 2. Tasks 数据库（任务）
- 任务名称（Title）
- 所属阶段（Relation → Phases）
- 任务状态（Status：Not Started/In Progress/Done）
- 优先级得分（Number）
- 时间段（Date）

### 3. Pomodoros 数据库（番茄钟）
- 番茄钟描述（Title）
- 所属任务（Relation → Tasks）
- 执行日期（Date）
- 番茄钟状态（Status：Active/Completed/Abandoned）
- 专注度评分（Select：⭐/⭐⭐/⭐⭐⭐/⭐⭐⭐⭐/⭐⭐⭐⭐⭐）
- 产出字数（Number）
- 遇到困难（Checkbox）
- 困难描述（Text）
- 下一步行动（Text）

## 注意事项

### CORS 限制
Notion API 不支持浏览器直接调用（CORS 限制），所以需要使用代理服务器。

### Notion Integration 配置
1. 在 Notion 中创建 Integration
2. 复制 API Key 到 `.env` 文件
3. **重要**：为三个数据库添加 Integration 权限
   - 打开每个数据库
   - 点击右上角 `...` → `Add connections`
   - 选择你的 Integration

## 开发说明

### 技术栈
- React 18 - 前端框架
- Vite - 构建工具
- Tailwind CSS - 样式框架
- Express - 代理服务器
- Notion API - 数据同步

### 构建生产版本

```bash
npm run build
```

构建产物在 `dist` 目录，可部署到任何静态网站托管服务。

## 常见问题

**Q: 无法连接 Notion？**
A: 检查以下几点：
1. 代理服务器是否运行（http://localhost:3001）
2. API Key 是否正确
3. 是否为数据库添加了 Integration 权限
4. Database ID 是否正确

**Q: 创建番茄钟失败？**
A: 确认数据库属性名称与代码中完全一致（包括中文名称）

**Q: 如何查看代理服务器日志？**
A: 在运行 `npm start` 的终端中查看

## 部署建议

### 生产环境部署
1. 前端部署到 Vercel/Netlify
2. 代理服务器部署到 Railway/Render/Vercel Serverless
3. 更新前端 API 地址为生产环境地址

### 免费部署方案
- 前端：Vercel（免费）
- 代理：Vercel Serverless Functions（免费额度）

## License

MIT
