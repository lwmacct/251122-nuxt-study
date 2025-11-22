# 故障排除指南

本文档记录在开发过程中遇到的常见问题及其解决方案。

## 编译原生 Node.js 模块

### 问题：better-sqlite3 绑定文件缺失

#### 症状

运行 Nuxt 开发服务器时出现以下错误：

```bash
ERROR  Could not locate the bindings file. Tried:
→ /path/to/node_modules/.pnpm/better-sqlite3@12.4.6/node_modules/better-sqlite3/build/better_sqlite3.node
→ /path/to/node_modules/.pnpm/better-sqlite3@12.4.6/node_modules/better-sqlite3/lib/binding/node-v137-linux-arm64/better_sqlite3.node
```

#### 原因分析

`better-sqlite3` 是一个包含原生 C/C++ 代码的 Node.js 模块，需要为特定的平台和 Node.js 版本编译二进制绑定文件。在以下情况下可能缺少预编译的绑定文件：

- **ARM64 架构**：在 ARM 架构的机器或容器上运行（如 Apple Silicon Mac、ARM 服务器）
- **新版本 Node.js**：使用较新的 Node.js 版本，官方尚未提供预编译二进制
- **容器环境**：在 Docker 等容器中，架构可能与主机不同

::: info 什么是原生模块？
原生模块是使用 C/C++ 编写的 Node.js 扩展，通过 Node.js 的 N-API 或 V8 API 直接访问底层系统资源。常见的原生模块包括：
- `better-sqlite3` - SQLite3 数据库
- `sharp` - 图像处理
- `canvas` - Canvas 图形绘制
- `bcrypt` - 密码哈希
:::

#### 解决步骤

##### 1. 检查构建工具

确保系统已安装必要的构建工具：

```bash
# 检查 Python（node-gyp 需要）
python3 --version

# 检查 C++ 编译器
g++ --version

# 检查 Make
make --version
```

如果缺少工具，请根据系统安装：

::: code-group

```bash [Ubuntu/Debian]
sudo apt-get update
sudo apt-get install -y python3 build-essential
```

```bash [macOS]
xcode-select --install
```

```bash [Alpine Linux]
apk add --no-cache python3 make g++
```

:::

##### 2. 重新编译原生模块

进入模块目录并重新构建：

```bash
cd nuxt-app/node_modules/.pnpm/better-sqlite3@*/node_modules/better-sqlite3
npm run build-release
```

::: details 构建过程说明
编译过程会执行以下步骤：
1. **下载 Node.js 头文件**：node-gyp 下载当前 Node.js 版本的 C/C++ 头文件
2. **配置构建**：根据 `binding.gyp` 配置生成 Makefile
3. **编译 C/C++ 代码**：使用 g++ 编译 SQLite3 和 better-sqlite3 的 C++ 代码
4. **链接二进制文件**：生成 `.node` 二进制文件（本质上是一个动态链接库）
:::

##### 3. 验证编译结果

成功编译后，应该看到：

```bash
gyp info ok
```

并且生成了绑定文件：

```bash
ls -l build/Release/better_sqlite3.node
```

##### 4. 测试应用

重新启动开发服务器：

```bash
cd /path/to/nuxt-app
pnpm run dev
```

### 常见问题

#### Q: 为什么 `pnpm rebuild` 不起作用？

`pnpm rebuild` 在某些情况下可能不会触发完整的重新编译。建议直接在模块目录中运行 `npm run build-release`。

#### Q: 可以使用预编译的二进制文件吗？

可以，但需要确保二进制文件与你的系统架构和 Node.js 版本完全匹配。`better-sqlite3` 在安装时会尝试从 GitHub Releases 下载预编译版本，如果不匹配才会触发本地编译。

#### Q: Docker 容器中如何处理？

在 Dockerfile 中添加构建工具，并在安装依赖后重新构建：

```dockerfile
FROM node:24-alpine

# 安装构建工具
RUN apk add --no-cache python3 make g++

WORKDIR /app
COPY package*.json ./

# 安装依赖
RUN npm install

# 重新构建原生模块（如果需要）
RUN npm rebuild better-sqlite3

COPY . .
CMD ["npm", "start"]
```

## 其他原生模块问题

上述解决方案同样适用于其他原生模块，如：

- `sharp` - 图像处理库
- `canvas` - Canvas 实现
- `sqlite3` - SQLite3 官方绑定
- `bcrypt` - 密码哈希

只需将模块名称替换即可：

```bash
cd node_modules/.pnpm/<module-name>@*/node_modules/<module-name>
npm run install  # 或 npm run build-release
```

## 参考资源

- [node-gyp 文档](https://github.com/nodejs/node-gyp)
- [better-sqlite3 文档](https://github.com/WiseLibs/better-sqlite3)
- [Node.js 原生模块指南](https://nodejs.org/api/addons.html)
