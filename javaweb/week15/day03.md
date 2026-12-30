# 第 15 周 Day 03 - 2026.12.30

> 今天推进 P153–P155（Vue 工程化），约 1h35m
> 状态：有事耽误，只看了视频 + 简单跑了下案例

## 今天学了

| 集 | 时长 | 内容 |
|---|---|---|
| P153 | 18:03 | Vue 工程化-介绍&环境准备 |
| P154 | 36:44 | Vue 工程化-vue 项目介绍&开发流程 |
| P155 | 40:49 | Vue 工程化-API 风格&案例 |

**进度：JavaWeb 155 / 200 集**

## 1) 环境准备（P153）

### Node.js 和 npm

| 工具 | 作用 |
|---|---|
| **Node.js** | JavaScript 的运行环境（让 JS 能在浏览器外跑） |
| **npm** | Node 的包管理器（装依赖、跑脚本） |
| **Vite** | 构建工具（开发服务器 + 打包），`npm create vue@latest` 默认用它 |

检查是否装好：

```bash
node -v    # v24.19.0
npm -v     # 11.17.0
```

> 今天装 Node.js 时安装器报 "ended prematurely" —— 其实是**早就装过 v24.19.0**，重装时冲突退出。`node -v` 有输出就不影响使用。

### 换 npm 镜像

```bash
npm config set registry https://registry.npmmirror.com
```

国内直连 npm 官方源很慢，换了之后 `npm install` 快很多。

## 2) Vue 项目结构（P154）

用脚手架创建项目：

```bash
npm create vue@latest      # 按提示选选项
cd 项目目录
npm install                # 装依赖
npm run dev                # 启动开发服务器 → http://localhost:5173
```

生成的项目结构：

```
vue-project/
├── index.html            入口 HTML（只有一个 #app 挂载点）
├── package.json          依赖与脚本
├── vite.config.js        构建配置（后面配代理要用）
├── src/
│   ├── main.js           入口 JS：createApp(App).mount('#app')
│   ├── App.vue           根组件
│   ├── components/       组件
│   └── assets/           静态资源
└── node_modules/         依赖（不提交 git）
```

**核心链路**：

```
index.html 的 <div id="app"></div>
  → main.js  createApp(App).mount('#app')
  → App.vue  渲染到 #app 上
```

### `.vue` 单文件组件的三段结构

```vue
<script setup>
// JS：数据和行为
</script>

<template>
  <!-- HTML：页面结构 -->
</template>

<style scoped>
/* CSS：样式，scoped 表示只作用于当前组件 */
</style>
```

## 3) API 风格（P155）

| 风格 | 写法 | 特点 |
|---|---|---|
| **选项式 API** | `data() { return {...} }`、`methods: {}` | Vue 2 风格，P25–P30 学过 |
| **组合式 API** | `<script setup>` + `ref()` | Vue 3 推荐，新项目默认 |

### 组合式 API 的典型案例

```vue
<script setup>
// 引入 ref 函数
import { ref, onMounted } from 'vue';

// 声明响应式数据
const count = ref(0);

// 声明函数 —— 组合式 API 里没有 this
function increment() {
    count.value++;
}

// 生命周期钩子
onMounted(() => {
    console.log('Vue Mounted ...');
});
</script>

<template>
    <button @click="increment">
        count: {{ count }}
    </button>
</template>
```

### 四个必须记住的点

**1) `ref(0)` 创建的是"响应式引用对象"，不是普通数字**

```js
const count = ref(0);
count.value;   // 取值必须 .value
count.value++; // 改值也要 .value
```

**但在 `<template>` 里不用写 `.value`**，Vue 会自动解包：

```html
count: {{ count }}    <!-- 模板里直接写 count -->
```

**2) 组合式 API 里没有 `this`**

所有东西都是显式导入、显式声明，这也是它和选项式最大的区别。

**3) 生命周期钩子改名了**

| Vue 2（选项式） | Vue 3（组合式） |
|---|---|
| `mounted() {}` | `onMounted(() => {})` |
| `created() {}` | `onMounted` 之前不需要，直接写 setup 里 |
| `updated()` | `onUpdated` |
| `destroyed()` | `onUnmounted` |

**4) `@click="increment"` 不要加括号**

```html
<button @click="increment">        <!-- ✅ 传函数引用 -->
<button @click="increment()">      <!-- 也行，但没必要 -->
```

## 今天踩的坑：函数名拼错导致整页白屏

```js
import { ref, onMountedounted } from 'vue';   // ❌ 多写了 ounted
```

**现象**：页面完全空白，控制台报错 `does not provide an export named 'onMountedounted'`。

**原因**：Vue 没有这个导出 → 模块加载失败 → 整个组件渲染不出来。

**改法**：改成 `onMounted`，调用处同样改过来。

> **记忆点**：`on` + `Mounted`（挂载完成）。**输入 `onM` 等 IDE 自动补全，别手打全名。**

## 明天计划（12.31 周四 · week15 Day04）

- [ ] **P156–P159** ElementPlus（2h01m）
- [ ] **P160** 开始 Tlias 案例（如时间够）
- [ ] 力扣 1–2 题（week15 配额 **0/5**，已欠 3 天）
- [ ] 当天 commit：第15周Day04笔记

> **时间很紧了**：本周还剩 4 天，要完成 P156–P181（约 11.5h 视频 + Tlias 案例跟敲）。
> Tlias 案例（9h40m）是唯一能写进简历的完整项目，**不能再往后拖**。
