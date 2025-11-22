# Vuetify 集成指南

本指南介绍如何在 Nuxt 3 项目中集成 Vuetify 3。

## 安装依赖

首先，安装 Vuetify 和相关依赖包：

```bash
npm i -D vuetify vite-plugin-vuetify
npm i @mdi/font
```

## 配置步骤

### 1. 更新 Nuxt 配置

编辑 `nuxt.config.ts` 文件，添加 Vuetify 相关配置：

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  compatibilityDate: "2025-07-15",
  devtools: { enabled: true },

  css: [
    'vuetify/styles',
    '@mdi/font/css/materialdesignicons.min.css'
  ],

  build: {
    transpile: ['vuetify']
  }
});
```

**配置说明：**
- `css`：引入 Vuetify 的样式和 Material Design Icons 字体
- `build.transpile`：确保 Vuetify 被正确转译，避免兼容性问题

### 2. 创建 Vuetify 插件

在项目根目录下创建 `plugins/vuetify.ts` 文件：

```typescript
// plugins/vuetify.ts
import '@mdi/font/css/materialdesignicons.css'
import 'vuetify/styles'
import { createVuetify } from 'vuetify'
import * as components from 'vuetify/components'
import * as directives from 'vuetify/directives'

export default defineNuxtPlugin((nuxtApp) => {
  const vuetify = createVuetify({
    components,
    directives,
  })

  nuxtApp.vueApp.use(vuetify)
})
```

**插件说明：**
- 导入所有 Vuetify 组件和指令
- 创建 Vuetify 实例并注册到 Vue 应用中
- Nuxt 会自动加载 `plugins` 目录下的文件

### 3. 更新应用入口

编辑 `app/app.vue`，使用 Vuetify 的根组件 `v-app`：

```vue
<template>
  <v-app>
    <v-main>
      <v-container>
        <h1>Vuetify + Nuxt 3 Hello World</h1>
        <v-btn color="primary" class="mt-4">
          Hello Vuetify!
        </v-btn>
        <v-card class="mt-4" max-width="400">
          <v-card-title>Welcome to Vuetify</v-card-title>
          <v-card-text>
            This is a simple Hello World example using Vuetify 3 with Nuxt 3.
          </v-card-text>
          <v-card-actions>
            <v-btn color="primary" variant="outlined">Learn More</v-btn>
          </v-card-actions>
        </v-card>
      </v-container>
    </v-main>
  </v-app>
</template>
```

**组件说明：**
- `v-app`：Vuetify 的必需根容器
- `v-main`：主要内容区域
- `v-container`：响应式容器
- `v-btn`：Material Design 风格的按钮
- `v-card`：卡片组件，用于组织内容

## 运行项目

启动开发服务器：

```bash
cd web
npm run dev
```

访问 `http://localhost:3000` 查看效果。

## 常用组件示例

### 按钮

```vue
<v-btn color="primary">Primary Button</v-btn>
<v-btn color="secondary">Secondary Button</v-btn>
<v-btn variant="outlined">Outlined Button</v-btn>
<v-btn variant="text">Text Button</v-btn>
```

### 卡片

```vue
<v-card>
  <v-card-title>Card Title</v-card-title>
  <v-card-text>Card content goes here</v-card-text>
  <v-card-actions>
    <v-btn>Action</v-btn>
  </v-card-actions>
</v-card>
```

### 表单

```vue
<v-text-field label="Username" />
<v-textarea label="Message" />
<v-select :items="['Option 1', 'Option 2']" label="Select" />
<v-checkbox label="Accept terms" />
```

## 更多资源

- [Vuetify 官方文档](https://vuetifyjs.com/)
- [Nuxt 官方文档](https://nuxt.com/)
- [Material Design Icons](https://materialdesignicons.com/)
