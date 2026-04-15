# TeaAdmin-Platform - E-commerce Admin Dashboard

---

## 📌 Overview | 项目简介

TeaAdmin is a frontend admin dashboard for a Pu’er tea e-commerce system, built with Vue 3 and TypeScript. It provides core management functionalities including product management, order processing, and user administration.

The system is designed with a modular architecture and follows RESTful API conventions, making it scalable and ready for backend integration.  
Currently, the system uses mock data and has not yet been integrated with a real backend API.
 
TeaAdmin 是一个基于 Vue 3 + TypeScript 构建的普洱茶电商后台管理系统，提供商品管理、订单处理和用户管理等核心功能。

系统采用模块化架构设计，并遵循 RESTful API 规范，具备良好的扩展性，支持后端接口对接。  
当前系统使用模拟数据，尚未接入真实后端 API。

---

## 🚀 Features | 功能模块

### 1. Authentication | 登录认证
- Support admin login (test account: admin / 123456)  
- Token-based authentication mechanism  
- Route guards for protected pages  

- 支持管理员登录（测试账号：admin/123456）
- 基于本地 token 的认证机制
- 路由守卫保护需要登录的页面

---

### 2. Dashboard | 仪表盘
- Data overview cards (orders, revenue, pending shipments, total products)  
- Quick action shortcuts  
- Recent order list  

- 数据统计卡片（今日订单、销售额、待发货订单、商品总数）
- 快捷操作入口
- 最近订单列表

---

### 3. Product Management | 商品管理
- Product list with search and pagination  
- Create and edit product information  
- Product publish/unpublish toggle  
- Category management  

- 商品列表展示（支持搜索、分页）
- 新增/编辑商品信息
- 商品上架/下架状态切换
- 商品分类管理

---

### 4. Order Management | 订单管理
- Order list with status and date filters  
- Order detail view  
- Shipping operations  
- Order status management  

- 订单列表（支持按状态筛选、日期范围筛选）
- 订单详情查看
- 订单发货操作
- 订单状态管理

---

### 5. User Management | 用户管理
- User list  
- User detail view  
- User information editing  
- Membership level management  

- 用户信息列表
- 用户详情查看
- 用户信息编辑
- 会员等级管理

---

## 🎯 Highlights | 项目亮点

- Modular admin system architecture with clear separation of concerns  
- API-driven design with centralized request handling  
- Scalable frontend structure prepared for backend integration  
- Complete admin modules (product, order, user management)  

- 模块化后台系统架构，职责清晰  
- 面向 API 的设计，统一请求管理  
- 可扩展前端结构，支持后端对接  
- 完整后台模块（商品 / 订单 / 用户管理）  

---

## 🛠️ Tech Stack | 技术栈

### Frontend Framework | 前端框架
- **Vue 3** - Progressive JavaScript framework  
- **TypeScript** - Typed superset of JavaScript  
- **Vite** - Next-generation frontend build tool  

- **Vue 3** - 渐进式 JavaScript 框架  
- **TypeScript** - 类型安全的 JavaScript 超集  
- **Vite** - 下一代前端构建工具  

---

### State Management | 状态管理
- **Pinia** - Official state management library for Vue  

- **Pinia** - Vue 官方推荐的状态管理库  

---

### Routing | 路由管理
- **Vue Router 4** - Official routing solution  

- **Vue Router 4** - 官方路由管理器  

---

### UI Library | UI 组件库
- **Element Plus** - Vue 3 component library  

- **Element Plus** - 基于 Vue 3 的组件库  

---

### HTTP Client | HTTP 请求
- **Axios** - Promise-based HTTP client  

- **Axios** - 基于 Promise 的 HTTP 客户端  

---

## 📁 Project Structure | 项目结构

```text
src/
├── api/           # API abstraction layer
├── components/    # Shared components
├── layout/        # Layout components
├── router/        # Routing configuration
├── store/         # State management
├── views/         # Page modules
│   ├── Login.vue           # Login page
│   ├── Dashboard.vue       # Dashboard
│   ├── products/           # Product module
│   ├── orders/             # Order module
│   └── users/              # User module
├── App.vue        # Root component
└── main.ts        # Entry point
```
---

## ⚙️ Getting Started | 本地运行

### Requirements | 环境要求

* Node.js >= 16.0.0
* npm >= 7.0.0

---

### Install Dependencies | 安装依赖

```bash
npm install
```

---

### Run Development Server | 开发环境运行

```bash
npm run dev
```

访问：[http://localhost:3000](http://localhost:3000)

---

### Build for Production | 生产环境构建

```bash
npm run build
```

---

### Preview Production Build | 预览生产构建

```bash
npm run preview
```

---

## 🔌 API Integration | 接口对接说明

### API Convention | 后端接口约定

* All APIs use `/api` as prefix

* Follow RESTful API design

* Token required in request headers

* 所有接口统一以 `/api` 开头

* 使用 RESTful API 设计风格

* 请求头需要携带认证 token

---

### API Encapsulation | 接口封装

The API layer is centralized under the `src/api` directory to improve maintainability and scalability.

项目已预留接口封装位置，所有 API 调用统一在 `src/api` 目录下管理：

```typescript
// src/api/product.ts
import request from '@/utils/request'

export const getProductList = (params: any) => {
  return request.get('/api/products', { params })
}

export const createProduct = (data: any) => {
  return request.post('/api/products', data)
}

export const updateProduct = (id: string, data: any) => {
  return request.put(`/api/products/${id}`, data)
}

export const deleteProduct = (id: string) => {
  return request.delete(`/api/products/${id}`)
}
```

---

### Backend Integration Steps | 对接真实后端步骤

1. Configure baseURL in `src/utils/request.ts`

2. Implement API methods in `src/api`

3. Call APIs in components

4. Handle response data

5. 在 `src/utils/request.ts` 中配置 baseURL

6. 在 `src/api` 目录下实现具体的接口方法

7. 在各页面组件中调用真实的 API 方法

8. 处理接口返回的数据格式

---

## 🧑‍💻 Development Guidelines | 开发规范

### Code Style | 代码风格

* TypeScript strict mode

* Vue 3 Composition API

* ESLint + Prettier

* 使用 TypeScript 严格模式

* 遵循 Vue 3 Composition API 规范

* 使用 ESLint + Prettier 代码格式化

---

### Component Rules | 组件规范

* Use `<script setup>`

* PascalCase naming

* Page components in `views`

* Reusable components in `components`

* 使用 `<script setup>` 语法

* 组件命名使用 PascalCase

* 页面组件放置在 `views` 目录

* 可复用组件放置在 `components` 目录

---

### State Management | 状态管理

* Use Pinia

* Modular store design

* Follow unidirectional data flow

* 使用 Pinia 进行状态管理

* 按模块划分 store

* 遵循单向数据流原则

---

## 🚀 Deployment | 部署说明

### Build

```bash
npm run build
```

---

### Deploy

Deploy the `dist` folder to a web server (e.g., Nginx, Apache)

将 `dist` 目录下的文件部署到 Web 服务器（如 Nginx、Apache）即可。

---

### Environment Variables | 环境变量

```env
VITE_API_BASE_URL=http://your-api-server.com
```

---

## 📈 Future Improvements | 未来扩展

### Features

* Data visualization

* Inventory warning system

* Membership points

* Marketing campaigns

* Data export

* 数据统计图表

* 库存预警功能

* 会员积分系统

* 营销活动管理

* 数据导出功能

---

### Technical Enhancements

* Request interceptor optimization

* Unified error handling

* Performance monitoring

* PWA support

* 接口请求拦截器优化

* 错误处理统一化

* 性能监控接入

* PWA 支持

---

## 📄 License | 许可证

MIT License

