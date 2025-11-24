# 创建 Vue 项目

```shell
npm create vue@latest

cd <project name>
npm install
npm run format
npm run dev

npm run build

# 可选：使用以下命令在项目目录中初始化 Git：
git init && git add -A && git commit -m "initial commit"
```

# 修改配置

> 请确保已安装所需依赖
> ```shell
> npm install -D unplugin-auto-import unplugin-vue-components element-plus
> ```

**vite.config.ts**

```typescript
import {fileURLToPath, URL} from 'node:url'

import {defineConfig} from 'vite'
import vue from '@vitejs/plugin-vue'
import vueDevTools from 'vite-plugin-vue-devtools'

import AutoImport from 'unplugin-auto-import/vite'
import Components from 'unplugin-vue-components/vite'
import {ElementPlusResolver} from 'unplugin-vue-components/resolvers'

// https://vite.dev/config/
export default defineConfig({
    plugins: [
        vue(),
        vueDevTools(),

        // 自动导入 API（如 ref, reactive, onMounted 等）和 Element Plus 组件的按需引入
        // 避免手动 import，提升开发体验
        AutoImport({
            resolvers: [ElementPlusResolver()],
        }),

        // 自动注册 Vue 组件（包括 Element Plus 的组件）
        // 使用时无需手动 import 和 components 注册
        Components({
            resolvers: [ElementPlusResolver()],
        }),
    ],

    resolve: {
        alias: {
            '@': fileURLToPath(new URL('./src', import.meta.url))
        },
    },

    // 添加构建配置
    build: {
        emptyOutDir: true, // 👈 显式允许清空外部目录

        // 确保资源路径正确
        outDir: './ui-state',
        assetsDir: 'assets',

        assetsInlineLimit: 4096,
    },

    // 设置资源加载路径
    base: './'
})
```

# 自动拼接后端 URL

```typescript
const response = await fetch('/api/translation', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({translation: text}),
    signal: abortController.signal  // 添加取消信号
})
```
可以自动把当前地址放到前面

# 修改 router

**./src/router/index.ts**
```typescript
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  {
    path: '/',
    name: 'home',
    component: () => import('../App.vue')
  }
]

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes
})

export default router
```
