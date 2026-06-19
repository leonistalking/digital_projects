# 项目上下文

### 版本技术栈

- **Framework**: Next.js 16 (App Router)
- **Core**: React 19
- **Language**: TypeScript 5
- **UI 组件**: shadcn/ui (基于 Radix UI)
- **Styling**: Tailwind CSS 4

## 项目概述

**产品方案设计协作平台** - 一个轻量级的产品方案设计协作平台，实现方案设计阶段的多角色协作。

### 核心功能

1. **工作台首页** (`/`)
   - 最近项目展示
   - 待办事项管理
   - 最新动态消息流
   - 快捷入口导航

2. **项目协同空间** (`/projects`)
   - 项目列表视图（支持搜索、状态/类型筛选）
   - 项目看板视图（按状态分组）
   - 项目详情页（包含5个Tab）
   - 新建项目表单

3. **文档管理中心** (`/documents`)
   - 文档列表/网格视图
   - 按项目分组展示
   - 类型筛选

4. **个人空间** (`/profile`)
   - 个人信息管理
   - 消息通知
   - 偏好设置

### 页面路由

| 路由 | 描述 |
|------|------|
| `/` | 工作台首页 |
| `/projects` | 项目列表/看板 |
| `/projects/new` | 新建项目 |
| `/projects/[id]` | 项目详情页 |
| `/documents` | 文档中心 |
| `/profile` | 个人空间 |

### API 接口

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/fetch-url` | POST | 获取外部URL内容（用于PRD文档解析） |

## 目录结构

```
├── src/
│   ├── app/                    # 页面路由
│   │   ├── page.tsx           # 工作台首页
│   │   ├── projects/          # 项目相关页面
│   │   │   ├── page.tsx       # 项目列表
│   │   │   ├── new/page.tsx   # 新建项目
│   │   │   └── [id]/page.tsx  # 项目详情
│   │   ├── documents/page.tsx # 文档中心
│   │   ├── profile/page.tsx   # 个人空间
│   │   └── api/               # API路由
│   │       └── fetch-url/     # URL内容获取
│   ├── components/
│   │   ├── layout/            # 布局组件
│   │   └── ui/               # Shadcn UI组件
│   └── lib/
│       └── mock-data.ts      # 模拟数据
├── public/                    # 静态资源
└── package.json
```

## 包管理规范

**仅允许使用 pnpm** 作为包管理器，**严禁使用 npm 或 yarn**。

## 开发规范

### 编码规范

- 默认按 TypeScript `strict` 心智写代码
- 禁止隐式 `any` 和 `as any`
- 函数参数、返回值必须有明确类型
- 清理未使用的变量和导入

### Hydration 问题防范

1. 严禁在 JSX 渲染逻辑中直接使用 `typeof window`、`Date.now()`、`Math.random()` 等动态数据
2. **禁止使用 head 标签**，优先使用 metadata

### UI 设计与组件规范

- 使用 shadcn/ui 组件库，位于 `src/components/ui/` 目录
- 默认采用 shadcn/ui 风格
- Tailwind CSS 4 进行样式定制

## 常用命令

```bash
# 安装依赖
pnpm install

# 开发环境
pnpm dev

# 构建生产版本
pnpm build

# 启动生产环境
pnpm start

# 代码检查
pnpm lint
```

## 数据模型

### Project（项目）
- `id`: string - 项目唯一标识
- `name`: string - 项目名称
- `client`: string - 客户名称
- `productType`: string - 产品类型
- `status`: ProjectStatus - 项目状态
- `owner`: User - 项目负责人
- `members`: User[] - 项目成员
- `createdAt`: string - 创建时间
- `updatedAt`: string - 更新时间

### User（用户）
- `id`: string - 用户唯一标识
- `name`: string - 用户姓名
- `role`: UserRole - 用户角色

### 项目状态 (ProjectStatus)
- `draft` - 草稿
- `in_progress` - 进行中
- `pending_review` - 待审核
- `paused` - 已暂停
- `archived` - 已归档
- `completed` - 已结项

## Cursor Cloud specific instructions

- Package manager is `pnpm` (enforced by the `preinstall` `only-allow pnpm` hook). Dependencies install fine; `.npmrc` points at `registry.npmmirror.com` but the public npm registry resolves too if the mirror is slow.
- The application source (`src/`) is currently NOT present in this repo — only config files were committed. `next dev`/`build` therefore fail with "Couldn't find any `pages` or `app` directory" until `src/app` (the product pages described above) is added/committed.
- `pnpm dev`, `pnpm build`, and `pnpm start` do NOT work on Linux: they shell out to Windows `scripts\*.cmd` files, and `.coze` references `scripts/*.sh` that are injected only by the external `coze` CLI (not installed here). To run the dev server directly once `src/` exists, use `./node_modules/.bin/next dev -p 5000` (the app is expected on port 5000 per `README.md`). For prod: `next build` then `next start -p 5000`.
- `pnpm lint` (`eslint`) and `pnpm ts-check` (`tsc -p tsconfig.json`) work directly and do not depend on the missing scripts.
