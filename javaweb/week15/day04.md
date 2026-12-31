# 第 15 周 Day 04 - 2026.12.31

> 今天推进 P156–P159（ElementPlus），约 2h01m
> 另：把昨天的员工列表案例用 ElementPlus 改完，修了布局和头像两个问题

## 今天学了

| 集 | 时长 | 内容 |
|---|---|---|
| P156 | 22:31 | ElementPlus-快速入门 |
| P157 | 31:48 | ElementPlus-常见组件-表格组件 & 分页组件 |
| P158 | 28:39 | ElementPlus-常见组件-对话框组件 & 表单组件 |
| P159 | 38:42 | ElementPlus-案例 |

**进度：JavaWeb 159 / 200 集**

## 1) ElementPlus 快速入门（P156）

### 三步安装

```bash
npm install element-plus --save
```

```ts
// main.ts
import { createApp } from 'vue'
import App from './App.vue'
import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'   // ← 样式文件，漏了就没有样式

createApp(App).use(ElementPlus).mount('#app')
```

**`import 'element-plus/dist/index.css'` 这一行漏了的话，组件能渲染但完全没有样式**——今天上午页面"丑"的另一种可能。

### 组件用法

```vue
<el-button type="primary">主要按钮</el-button>
```

**前缀 `el-`**，属性用短横线命名（`type="primary"`）。

## 2) 表格组件 & 分页组件（P157）

### el-table

```vue
<el-table :data="userList" style="width: 100%">
    <el-table-column type="index" label="序号" width="80"></el-table-column>
    <el-table-column prop="name" label="姓名"></el-table-column>
    <el-table-column prop="entrydate" label="入职时间"></el-table-column>
</el-table>
```

| 属性 | 作用 |
|---|---|
| `:data` | 要渲染的数组（**要加冒号**，传的是变量） |
| `prop` | 字段名（对应数据对象的属性） |
| `label` | 列标题 |
| `type="index"` | 自动生成序号列（从 1 开始） |

**自定义列内容**用插槽（比如把性别 1/2 变成"男/女"）：

```vue
<el-table-column label="性别">
    <template #default="{ row }">
        {{ row.gender === 1 ? '男' : '女' }}
    </template>
</el-table-column>
```

`{ row }` 是当前行的数据对象。

### el-pagination

```vue
<el-pagination
    background
    layout="total, sizes, prev, pager, next, jumper"
    :total="total"
    :page-size="pageSize"
    :current-page="page"
    @current-change="handleCurrentChange"
    @size-change="handleSizeChange"
/>
```

| 属性/事件 | 作用 |
|---|---|
| `:total` | 总记录数 |
| `:page-size` | 每页条数 |
| `:current-page` | 当前页码 |
| `layout` | 显示哪些部分（`total,sizes,prev,pager,next,jumper`） |
| `@current-change` | 页码变化时触发，参数是新页码 |
| `@size-change` | 每页条数变化时触发 |

## 3) 对话框 & 表单组件（P158）

```vue
<el-dialog v-model="dialogVisible" title="新增员工" width="500">
    <el-form :model="form" :label-width="80">
        <el-form-item label="姓名">
            <el-input v-model="form.name"></el-input>
        </el-form-item>
        <el-form-item label="性别">
            <el-select v-model="form.gender" placeholder="请选择性别">
                <el-option label="男" value="1"></el-option>
                <el-option label="女" value="2"></el-option>
            </el-select>
        </el-form-item>
    </el-form>
    <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" @click="submit">保存</el-button>
    </template>
</el-dialog>
```

**三个要点**：

1) **`v-model="dialogVisible"`** —— 弹窗显隐由变量控制（true 开 / false 关）
2) **`el-form` 的 `:model`** 绑定数据对象，里面的 `el-input` 用 `v-model="form.xxx"`
3) **`el-option` 的 `value` 是真实值**，`label` 是显示文字——`value="1"` 存的是字符串 `"1"`

## 4) 案例（P159）

用 ElementPlus 把昨天那个"员工列表查询"重写了一遍：表格、分页、查询表单、新增对话框。

**对比纯手写 HTML 的差异**：

| | 原生 HTML | ElementPlus |
|---|---|---|
| 表格 | `<table><tr><td>` | `<el-table :data>` |
| 分页 | 自己实现 | `<el-pagination>` |
| 弹窗 | 自己写 div + 显隐 | `<el-dialog>` |
| 样式 | 自己写 CSS | 组件自带 |

## 今天修的问题：员工列表案例布局错乱

现象：**页面被分成左右两栏，表单在左、表格在右**。

原因：Vite 脚手架自带的 `src/assets/main.css` 里有：

```css
@media (min-width: 1024px) {
  #app {
    display: grid;
    grid-template-columns: 1fr 1fr;   /* 两栏布局 */
  }
}
```

**解决**：把 `main.css` 重置成最简样式：

```css
@import './base.css';

body {
  margin: 0;
  padding: 24px 0;
  background: #fff;
  color: #333;
}

#app {
  width: 90%;
  margin: 0 auto;
}
```

### 另一个问题：头像显示 403

接口返回的头像地址（`web-framework.oss-cn-hangzhou.aliyuncs.com`）现在返回 **403**，这是对方服务器的限制（加 Referer、换 http 都试过，一样）。

**处理**：给 `<img>` 加 `@error` 兜底：

```js
const onImgError = (e) => {
  e.target.src = `data:image/svg+xml;utf8,<svg ...><text>?</text></svg>`
}
```

```html
<img :src="..." @error="onImgError">
```

**知识点**：原生图片加载失败会触发 `error` 事件，可以借此显示占位图，避免页面出现"破图"图标。

## 明天计划（1.1 周五 · week15 Day05）

- [ ] **P160** Tlias 案例-需求分析 & 环境搭建（开工）
- [ ] **P161–P163** Tlias 案例推进
- [ ] 力扣 1–2 题（week15 配额 **0/5**，已欠 4 天）
- [ ] 当天 commit：第15周Day05笔记

> **Tlias 案例（P160–P181，9h40m）还剩 3 天（1.1–1.3）**。
> 必须真敲。如果 1.3 完不成，允许把 week15 复盘顺延，但**案例不能只看不敲**。
