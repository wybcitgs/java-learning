# 第 15 周 Day 05 - 2027.01.01

> 今天推进 P160–P162（Tlias 案例-准备工作 + 整体布局动态菜单），约 1h29m
> 进度落后：原计划今天到 P163–P164

## 今天学了

| 集 | 时长 | 内容 |
|---|---|---|
| P160 | 23:52 | Tlias 案例-准备工作 |
| P161 | 43:06 | Tlias 案例-整体布局-动态菜单（VueRouter） |
| P162 | 21:51 | Tlias 案例-整体布局-动态菜单（VueRouter-嵌套路由） |

**进度：JavaWeb 162 / 200 集**

## 1) 准备工作（P160）

### 案例结构

Tlias 案例是**前后端分离**的完整项目：

```
前端（Vue3 + ElementPlus + VueRouter）  ← 运行在 5173
        │  axios 请求（带 token）
        ▼
后端（Spring Boot，就是之前写的 tlias-web-management）← 运行在 8080
```

### Tlias 前端工程（跟着视频建的项目）

按 P160 的步骤建了前端工程 `vue-tlias-management`：

```
vue-tlias-management/
├── src/router/index.js     路由表（今天手敲的：嵌套路由 + 重定向）
├── src/views/layout/       整体布局（今天手敲的）
├── src/views/index/  dept/  clazz/  emp/  stu/  log/  report/  login/
└── vite.config.js
```

依赖里包含：`vue-router`、`element-plus`、`@element-plus/icons-vue`、`axios`。

```bash
npm install     # 装依赖
npm run dev     # 启动 → 5173
```

### Vite 配置

`vite.config.js` 当前只有 alias：

```js
resolve: {
  alias: { '@': fileURLToPath(new URL('./src', import.meta.url)) }
}
```

**`@` 指向 `src` 目录**——所以 `import DeptView from '@/views/dept/index.vue'` 才写得通。

**注意 `vite.config.js` 里暂时没有 `server.proxy`**：前端发请求要直接打到后端地址（或后面加代理解决跨域）。

## 2) VueRouter（P161）

### 安装与配置

```bash
npm install vue-router
```

```js
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', component: Home },
    { path: '/dept', component: DeptView }
  ]
})
export default router
```

```js
// main.js
import router from './router'
createApp(App).use(router).mount('#app')
```

### 两个核心标签

| 标签 | 作用 |
|---|---|
| `<router-link to="/dept">部门管理</router-link>` | 路由跳转（类似 `<a>`，但不刷新页面） |
| `<router-view></router-view>` | **路由出口**——当前路由对应的组件渲染在这 |

**`<router-view>` 就是"占位符"**：访问 `/dept` 时，把该路由的组件塞到这个位置。

### 动态菜单

Tlias 的左侧菜单是**根据路由表自动生成**的：

```js
const routes = [ ... ]
```

```vue
<el-menu :default-active="$route.path" router>
  <el-menu-item v-for="item in menuList" :index="item.path">
    {{ item.title }}
  </el-menu-item>
</el-menu>
```

**`router` 属性**让 `el-menu-item` 的 `index` 直接当路由路径用——点菜单就是跳路由。

## 3) 嵌套路由（P162）

Tlias 的页面结构是：

```
整体布局（顶部导航 + 左侧菜单）
├── /dept      部门管理   ← 在布局的 <router-view> 里
├── /clazz     班级管理
└── /student   学员管理
```

**布局是外层，子页面是内层**——用嵌套路由实现：

```js
{
  path: '/',
  component: Layout,          // 外层：整体布局
  redirect: '/dept',          // 访问 / 时跳到 /dept
  children: [
    { path: 'dept', component: DeptView },
    { path: 'clazz', component: ClazzView },
    { path: 'student', component: StudentView }
  ]
}
```

**两个要点**：

1) **`children` 的 path 不写 `/`**（相对路径）——写成 `dept` 而不是 `/dept`，会自动拼成 `/dept`
2) **Layout 组件里也要有 `<router-view>`**——外层布局里的出口渲染子页面，形成"套娃"

```
App.vue 的 <router-view>
  → Layout（顶部 + 左侧菜单 + 又一个 <router-view>）
       → DeptView / ClazzView / ...
```

### 路由重定向

```js
redirect: '/dept'
```

访问 `/` 时自动跳到 `/dept`——不然首页是空白的。

## 今天的状态

- 只完成 P160–P162，**比计划（P160–P164）少 2 集**
- 今天手敲了三个文件：`src/router/index.js`（嵌套路由 + redirect）、`src/views/layout/index.vue`（整体布局）、`src/App.vue`
- 力扣：**week15 配额仍 0/5**（已欠 5 天）

## 明天计划（1.2 周六 · week15 Day06）

- [ ] **P163–P165**（部门管理-列表查询 + 程序优化）
- [ ] 对照 `src/router/index.js` 和 `views/layout/index.vue` 把 P161–P162 的路由结构看懂
- [ ] 把前端工程跑起来，确认布局页能打开
- [ ] 力扣 1–2 题
- [ ] 当天 commit：第15周Day06笔记

> **距离 1.10 JavaWeb 完结只剩 8 天**，还剩 P163–P199（37 集，约 14.5h）。
> Tlias 案例（P163–P181）是唯一能写进简历的项目，**必须边看边敲**。
> 如果 1.3 前追不上计划，优先砍 **week15 复盘** 的深度，别砍案例动手时间。
