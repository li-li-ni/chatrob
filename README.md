# AI 聊天应用

一个极简的 AI 聊天网站，支持实时通信和后台管理。

## 技术栈

- Next.js 14
- React 18
- Tailwind CSS
- Supabase (数据库 + 实时通信)

## 功能

### 用户端
- ChatGPT 风格的聊天界面
- 支持发送消息
- 实时显示回复（带思考效果）
- 聊天记录展示
- 移动端适配

### 后台管理端
- 查看所有用户会话列表
- 点击用户查看聊天记录
- 发送回复
- 新消息实时刷新
- 新消息提示

## 项目目录结构

```
ai-chat-app/
├── app/
│   ├── admin/
│   │   └── page.tsx          # 后台管理页面
│   ├── globals.css           # 全局样式
│   ├── layout.tsx            # 根布局
│   └── page.tsx              # 用户聊天页面
├── lib/
│   └── supabase.ts           # Supabase 客户端配置
├── .env.local.example        # 环境变量示例
├── next.config.js
├── package.json
├── postcss.config.js
├── supabase.sql              # Supabase SQL 脚本
├── tailwind.config.js
└── tsconfig.json
```

## 本地运行步骤

### 1. 准备 Supabase

1. 访问 [Supabase](https://supabase.com) 并创建一个新项目
2. 在 SQL Editor 中执行 `supabase.sql` 文件中的代码
3. 获取你的 Project URL 和 Anon Key（在 Settings → API 中）

### 2. 配置环境变量

复制 `.env.local.example` 为 `.env.local`：

```bash
cp .env.local.example .env.local
```

编辑 `.env.local`，填入你的 Supabase 配置：

```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 3. 安装依赖并运行

```bash
cd ai-chat-app
npm install
npm run dev
```

应用将在 `http://localhost:3000` 启动。

## 访问地址

- 用户聊天页面: `http://localhost:3000`
- 后台管理页面: `http://localhost:3000/admin`

## Vercel 部署步骤

### 1. 准备 GitHub 仓库

将代码推送到 GitHub 仓库。

### 2. 在 Vercel 中部署

1. 访问 [Vercel](https://vercel.com) 并登录
2. 点击 "New Project"
3. 选择你的 GitHub 仓库
4. 在 "Environment Variables" 部分添加：
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
5. 点击 "Deploy"

### 3. 配置 Supabase

在 Supabase 项目设置中，将 Vercel 域名添加到 Authentication → URL Configuration 中。

## 使用说明

1. 用户访问首页开始聊天
2. 访问 `/admin` 进入后台管理
3. 在后台选择用户并回复
4. 用户会实时收到回复

## 注意事项

- 当前版本为 MVP，没有登录认证
- 后台管理页面所有人都可以访问，生产环境需要添加权限控制
- 建议在生产环境中配置更严格的 Supabase RLS 策略
