---
title: Webpack 参考文档
date: 2026-11-29
updated: 2026-11-29
top_img: /img/series/webpack.jpg
cover: /img/covers/webpack.jpg
tags:
  - Webpack
---

## 基本概念

### 设计目标

`webpack` 是一个 **静态** 的模块打包工具，它从入口文件开始 **递归地构建依赖图**，最终将项目所需的所有模块组合成一个或多个 `bundle`（即合并后的产物），以供浏览器加载。

{% note info %}
打包工具通常都依赖构建时的静态分析来生成 `bundle`，而运行时才解析和组装模块的被称为 **模块加载器**。
{% endnote %}

`webpack` 的设计目标并非是单一维度的打包，而是围绕 **前端工程化问题** 与 **提升开发效率** 展开的。

**统一模块与资源处理**

`webpack` 的模块概念比 `Node.js` 更宽泛，它 **把一切静态资源都视为模块**，通过 `Loader` 机制将样式表、图片、字体等转换为 JavaScript 模块，可以在代码中直接 `import`，统一了依赖的管理方式。

在 `index.js` 中导入各类资源：

```javascript
// 导入样式表，依赖 css-loader 和 style-loader
import "./styles.css";

// 导入图片，webpack5 内置 Asset Modules，不需要 loader
import logoUrl from "./logo.png";

// 导入字体，同样是 Asset Modules
import fontUrl from "./font.woff2";

// 导入 JSON，webpack 原生支持，直接得到对象
import data from "./data.json";

// 使用导入的资源
const img = document.createElement("img");
img.src = logoUrl; // 打包后图片的站点相对路径
document.body.appendChild(img);

const style = document.createElement("style");
style.textContent = `
  @font-face {
    font-family: 'MyFont';
    src: url('${fontUrl}') format('woff2');
  }
`;
document.head.appendChild(style);

console.log(data); // 直接读取 JSON 解析后的对象
```

对应的 `Loader` 配置：

```javascript
module.exports = {
  module: {
    rules: [
      // css-loader 负责把 CSS 文件转换成 JS 模块，style-loader 负责把样式注入到页面中
      {
        test: /\.css$/,
        use: ["style-loader", "css-loader"],
      },
      // webpack5 内置了 Asset Modules，根据大小自动选择 base64 或输出文件并返回路径
      {
        test: /\.(png|jpe?g|gif|svg|woff2?|ttf|eot)$/,
        type: "asset",
      },
    ],
  },
};
```

`import './styles.css'` 的目的是 **让样式表被纳入依赖图并处理**，它并没有接收返回值然后像其他依赖那样直接在代码中使用，因此 `CSS` 文件需要多一个 `style-loader` 把它挂载到页面上。

**自动依赖管理与打包**

`webpack` 会从命令行或配置文件中定义的入口开始 **自动解析** 其中的 `import` 或 `require` 语句，对于每个被依赖的模块，继续 **递归解析** 它内部的依赖，直到所有的可达模块都被纳入。这个过程会构建出一张记录了应用中 **所有模块及其相互引用关系** 的依赖图，它是 `webpack` 做打包、优化决策和增量更新的核心依据。

在 `webpack` 内部，模块会被组合成 `Chunk`，每个入口对应一个初始 `Chunk`，通过 `import()` 动态导入会产生一个非初始 `Chunk`，可以 **按需懒加载**。每个 `Chunk` 都对应一个输出文件 `bundle`，`webpack` 会根据初始 `Chunk` 和非初始 `Chunk` 的配置来命名这些文件，将他们 **写入磁盘** 或在 `dev-server` 场景下 **保留在内存中**。

{% note info %}
`Chunk` 是打包过程中的 **逻辑单元**，存储在内存中，不对外暴露；`Bundle` 是 `Chunk` 在磁盘上的 **输出结果**。它们不是固定的一一对应关系，但通常 `chunk` 会直接对应输出的 `bundle`。
{% endnote %}

{% note info %}
将分散的文件打包合并成一个 `bundle` 可以大量减少 HTTP 请求，**提升页面加载速度**，并为优化（`tree-shaking`、代码压缩、作用域提升等）提供 **统一的操作对象**。
{% endnote %}

**加载优化与代码拆分**

`webpack` 不会把应用当成一个巨大的文件一次性塞给浏览器，而是在构建时按逻辑边界拆分成多个 `chunk`，首屏只加载必需的代码，其余部分 **按需懒加载**。

`import()` 动态导入是懒加载的主要语法，当 `webpack` 遇到 `import()` 时，会为被导入的模块单独创建一个非初始 `chunk`，默认不会在首屏加载，而是在代码执行到那一行时才发起网络请求，**减小了首屏需要加载的代码量**。

{% note warning %}
懒加载强调的是 **在逻辑断点处触发加载**，它应该放在事件回调、路由切换等 **延迟执行的上下文** 中。如果只是把代码拆出去但页面加载就立刻请求它，那么不仅没有收益，反而多了一次请求。
{% endnote %}

`webpack` 内置的 `SplitChunksPlugin` 插件会自动分析模块的共享情况并 **提取公共依赖**，把被多个 `chunk` 复用的模块（例如 `node_modules` 中的第三方库）提取到独立的 `chunk` 中，单独拆出后可以 **长期缓存**。

**开发体验与可扩展性**

通过 `file://` 协议预览页面会让浏览器进入一种 **受限的文件查看模式**，而不是正常的网页运行环境，页面的源会被标记为 `null`（即 **不透明来源**）：

1. `import/export` 会被 `CORS` 策略拦截，导致 **模块代码无法运行**；
2. 读取本地文件或需要 `CORS` 校验的请求都会被拦截，**无法进行数据交互**；
3. 以 `/` 开头的路径会被解析为 **当前磁盘的根目录**，而不是项目文件夹；
4. 没有实时重载或热模块替换，每次修改完代码 **需要手动刷新**。

{% note warning %}
在浏览器中直接执行 `import` 代码会 **发起网络请求** 获取对应的模块文件，而通过 `webpack` 打包的 `import` 代码只是 **静态的依赖标记**，`webpack` 会在编译时把依赖直接打包进 `bundle` 中。
{% endnote %}

当项目涉及到模块化、网络请求、文件路径或需要高效调试时，就必须使用 **开发服务器**，它的核心作用是在本地开发阶段，持续把最新的编译产物以 `HTTP` 服务的形式提供给浏览器，并主动通知浏览器更新。`webpack` 官方提供了 `webpack-dev-server` 作为开发服务器，通过 `WebSocket` 实现浏览器的 **实时重载** 或 **热模块替换**。

`webpack` 的可扩展性主要体现在 `Loader` 和 `Plugin` 中：`Loader` 让一切静态资源都能像普通 JavaScript 模块一样进入依赖图，而 `Plugin` 可以在构建的任意环节 **执行自定义逻辑**。

### 配套工具

`webpack` 的配套工具主要包括 `webpack-cli` 和 `webpack-dev-server`，通常都使用 **局部安装** 的方式，这样做的好处是每个项目可以独立指定和升级自己的 `webpack` 版本，避免项目之间或项目与全局环境之间的 **版本冲突**。

{% note info %}
**局部安装** 的依赖存放在当前项目的 `node_modules` 中，只属于当前项目，而 **全局安装** 的依赖存放在全局目录中，任何位置都能访问这些命令，但整台机器 **只能有一个版本**。
{% endnote %}

**webpack-cli**

`webpack-cli` 是一个 **命令行工具**，用于在终端运行 `webpack`。你也可以直接调用 `webpack()` 完成打包，`CLI` 工具本质上也是执行了一段包含 `webpack()` 的代码，例如：

```javascript
const webpack = require("webpack");
const path = require("path");

// 定义配置
const config = {
  mode: "production",
  entry: path.resolve(__dirname, "src/index.js"),
  output: {
    path: path.resolve(__dirname, "dist"),
    filename: "bundle.js",
  },
};

// 调用 webpack()，传入配置和回调
webpack(config, (err, stats) => {
  if (err) {
    console.error("编译失败：", err);
    return;
  }

  // 3. 处理 Stats 对象
  if (stats.hasErrors()) {
    console.error("构建有错误：");
    console.error(stats.toString({ colors: true }));
    return;
  }

  console.log("构建完成：");
  console.log(stats.toString({ colors: true }));
});
```

`stats` 是 `webpack` 编译完成后返回的 **统计信息对象**，包含了这次构建过程的全部结果数据。

{% note info %}
`webpack` 运行在 `Node.js` 环境，使用 `ESM` 的条件是文件扩展名为 `.mjs` 或在 `package.json` 中设置了 `"type": "module"`，而 `CJS` 的 `require` 方法导入模块是兼容性最好的写法。
{% endnote %}

在终端执行 `npx webpack --mode production --config webpack.config.js`，`webpack-cli` 会加载 `webpack.config.js` 并用命令行参数 **覆盖同名配置**，然后调用 `webpack()` 完成打包，效果和执行 `node build.js` 基本一致：

```javascript
// build.js
const webpack = require("webpack");
const config = require("./webpack.config.js");

webpack({ ...config, mode: "production" }, (err, stats) => {
  console.log(stats.toString({ colors: true }));
});
```

对于简单的一次性构建，手写脚本也完全够用。一旦涉及 `watch`（监听文件变化，**自动重新编译**）或 `serve`（启动开发服务器，**自动刷新页面**）等复杂场景，`webpack-cli` 就能省下大量边界情况的处理。

**webpack-dev-server**

`webpack-dev-server` 会启动一个基于 `Node.js` 的 `HTTP` 服务器，当 `webpack` 监听到文件变化并完成一次编译后，`webpack-dev-server` 通过 `WebSocket` 连接向浏览器发送消息，浏览器端 **注入的客户端代码**（只在开发环境中存在）接收到消息后，会根据配置执行实时重载或热模块替换。

{% note modern no-icon %}
**自动更新机制**

开发服务器启动时会与浏览器客户端建立一个 `WebSocket` 连接，用于在编译完成后 **向浏览器推送状态**，主要有两种机制：**实时重载** 和 **热模块替换**。

1. 实时重载 `Live Reload`：在编译成功后，服务器通知浏览器 **刷新整个页面**，这是最基础的更新方式；
2. 热模块替换 `HMR`：浏览器接收到新的模块 `hash` 后，**在不刷新页面的前提下替换掉旧模块**，可以保留当前的运行状态（表单输入、滚动位置等），如果 `HMR` 失败，通常会回退到 `Live Reload`。

`webpack-dev-server` 默认使用实时重载，`HMR` 需要额外配置。
{% endnote %}

{% note warning %}
浏览器 **只能作为客户端**，`HTTP` 服务器和 `WebSocket` 服务器都不能在浏览器环境下运行。浏览器环境的 JavaScript 代码运行在沙箱中，**没有创建服务器相关的 API**。
{% endnote %}

{% note info %}
**沙箱** 是一种安全机制，目的是 **在受限的环境中运行不可信的代码**，限制它可能造成的破坏。与桌面软件不同，浏览器运行的代码都来自第三方，无法直接访问用户的磁盘、网络或显示设备。
{% endnote %}

实时编译能力是 `webpack` 提供的，`webpack` 的 `Compiler` 实例支持监听，当调用 `compiler.watch()` 或开启 `watch: true` 时，`webpack` 在完成首次构建后不会退出，而是进入监听状态，一旦监听到文件变化就会触发一次新的编译，重新生成产物。开启 `webpack` 的实时编译有三种方式：

通过 `webpack-cli` 开启：

```json
{
  "scripts": {
    "watch": "webpack --watch --mode development"
  }
}
```

通过配置文件的 `watch` 字段开启：

```javascript
module.exports = {
  watch: true,
  watchOptions: {
    ignored: /node_modules/, // 忽略 node_modules
    aggregateTimeout: 300, // 文件变化后延迟 300ms 再编译，合并短时间内的多次保存
  },
};
```

通过 `Node.js API` 开启，`webpack()` 在 **只传入配置不传回调函数时** 会返回一个 `compiler` 实例，可以手动调用 `compiler.run()` 或 `compiler.watch()` 来控制编译过程：

```javascript
const webpack = require("webpack");
const config = require("./webpack.config.js");

const compiler = webpack(config);

const watching = compiler.watch({ aggregateTimeout: 300 }, (err, stats) => {
  if (err) {
    console.error(err);
    return;
  }
  console.log("重新编译完成：", stats.toString({ colors: true }));
});

// watching.close(() => console.log('监听已停止'));
```

`webpack` 本身会把实时编译的产物 **写入磁盘**，不会启动服务器或刷新浏览器。`webpack-dev-server` 在 `watch` 的基础上额外提供了 `HTTP` 服务器和 `Live Reload / HMR` 能力。

`webpack-dev-server` 通常使用 `webpack-cli` 运行：

```javascript
{
  "scripts": {
    "dev": "webpack serve --mode development"
  }
}
```

服务器默认监听 `localhost:8080`，可以在 `webpack.config.js` 的 `devServer` 字段中配置自定义端口、自动打开浏览器、静态目录等：

```javascript
module.exports = {
  devServer: {
    port: 3000,
    open: true,
    hot: true,
    static: "./public",
  },
};
```

`webpack-dev-server` 启动后，编译产物就会 **保存在内存中**，不写入磁盘。

{% note info %}
直接运行 `webpack` 命令或 `compiler.watch()` 时，编译产物会写入 **磁盘**；通过 `webpack-dev-server`（即 `webpack serve`）运行时，产物会保存在 **内存** 中，以供快速访问。
{% endnote %}

### 核心配置

**Entry**

`Entry` 是 `webpack` 构建过程的起点，`webpack` 会从入口文件开始，递归地分析代码中的导入语句，找出所有直接和间接依赖的模块，最终构建出一张完整的依赖关系图。

`Entry` 本质是 **页面级的构建起点**，每个 `HTML` 页面通常对应一个入口，单页应用 `SPA` **配置一个入口**，多页应用 `MPA` 则为每个页面 **配置各自的入口**。

`Entry` 的类型定义为 `type Entry = string | string[] | EntryObject | EntryFn`，对应四种写法。

`string` 适合 **只有一个逻辑入口** 的项目，如单页应用或库：

```javascript
module.exports = {
  entry: "./src/index.js",
};
```

`string[]` 中的文件会按顺序加载，最终 **合并为一个 `chunk`**，例如在业务代码之前注入 `polyfill`，避免在每个源文件中手动导入：

```javascript
module.exports = {
  entry: ["./src/polyfills.js", "./src/index.js"],
};
```

{% note info %}
`polyfill` 是一类方案的统称，用于给低版本浏览器补上缺失的 `JS API`，属于 **运行时补丁**。例如旧版本浏览器没有 `Promise`，引入对应的 `polyfill` 后就能直接使用。
{% endnote %}

`EntryObject` 的每个键会作为 `chunk` 的名称，值是对应的入口文件，这是 **多页应用的标准写法**：

```javascript
module.exports = {
  entry: {
    home: "./src/home.js",
    about: "./src/about.js",
  },
};
```

{% note info %}
`output.filename` 的值默认是 `[name].js`，其中 `[name]` 占位符会被替换为 `chunk` 的名称。
{% endnote %}

`EntryFn` 函数在启动和重新构建时会被调用，可以返回 `Promise`，适合入口路径需要 **从外部动态获取** 的场景：

```javascript
module.exports = {
  entry: () => "./src/index.js",
};
```

`string | string[]` 的设计目标就是 **单入口场景**，生成的 `chunk` 默认名为 `main`，多页应用应该使用对象形式的 `EntryObject` 写法获得正确的依赖图划分和优化能力。

**Output**

`Output` 用于指定编译后的文件 **写到哪个目录，以及如何命名**。

{% note info %}
只能指定一个 `Output` 对象，因此多入口的输出文件 **必须使用占位符来命名**，而不是逐个指定。
{% endnote %}

`Output` 的常用配置项包括 `path` / `publicPath` / `filename` / `chunkFilename` / `clean`：

1. `path` 指定编译文件 **写入磁盘的绝对路径**，通常设置为 `path.resolve(__dirname, "dist")`；
2. `publicPath` 指定运行时 **所有引用资源的基础路径**，输出文件在运行时都会以 `publicPath` 为前缀被引用；
3. `filename` 指定 **输出的文件名**。对于单入口，可以写死为 `"bundle.js"`；对于多入口或代码分割，必须使用 **占位符**（例如 `"[name].[contenthash:8].js"`）来确保文件名唯一；
4. `chunkFilename` 命名非初始 `chunk` 输出的文件（例如 `import()` 动态导入产生的文件），如果不配置，默认会使用 `filename` 配置的规则；
5. `clean` 用于 **在构建前清空输出目录**。设置为 `true` 后，`webpack` 会在每次构建前自动清空 `output.path` 指定的目录，避免旧文件残留。

{% note warning %}
`clean` 默认为 `false`，**同名文件直接覆盖**，不同名的旧文件会保留，不会自动删除。
{% endnote %}

`filename` 和 `chunkFilename` 的常用 **占位符** 包括：

- `[name]`：入口或 `chunk` 的名称（由 `Entry` 的键决定）；
- `[contenthash]`：基于文件内容生成的哈希值，内容不变，哈希就不变；
- `[ext]`：文件扩展名，通常用于 `assetModuleFilename`。

`Output` 的配置示例：

```javascript
const path = require("path");

module.exports = {
  output: {
    path: path.resolve(__dirname, "dist"),
    filename: "[name].[contenthash:8].js",
    chunkFilename: "[name].[contenthash:8].chunk.js",
    publicPath: "/",
    clean: true,
  },
};
```

**Loaders**

`Loaders` 是 `webpack` 处理 **非 JavaScript 模块** 的核心机制。`loader` 本质是一个 **转换函数**，接收文件内容作为输入，返回 `webpack` 能够理解的 JavaScript 代码或交给下一个 `loader` 处理的内容。

`loader` 通常会借助 **解析器** 把文件转成 JS 结构，例如：

```javascript
// yaml-loader.js
const YAML = require("yaml");

module.exports = function (source) {
  // 借助解析器把 YAML 文本 转成 JS 数据结构（通常是一个对象）
  const data = YAML.parse(source.toString());

  // 返回一个导出语句
  return `export default ${JSON.stringify(data, null, 2)};`;
};
```

{% note warning %}
`loader` 链的中间环节可以返回任意类型的内容，但最终返回的必须是 **一段合法的 JavaScript 代码**。通常是一个 **导出语句**，例如 `export default ...` 或 `module.exports = ...`。
{% endnote %}

在 `webpack5` 中，许多常见资源的转换已经 **由内置功能覆盖**，不需要安装额外的 `loader`：

- `JavaScript` / `JSON`（本质是一个解析为 JavaScript 对象的字符串）原生支持；
- 图片、字体、媒体文件由 `Asset Modules` 处理，替代了旧的 `file-loader` / `url-loader`。

处理上述范围之外的文件时，才需要引入 `loader`。

`Loaders` 通常在 `module.rules` 中配置。`module.rules` 是一个数组，每条规则通过 `test` 正则匹配文件和 `use` 指定 `loader`：

```javascript
module.exports = {
  module: {
    rules: [
      {
        test: /\.scss$/,
        use: ["style-loader", "css-loader", "sass-loader"],
      },
    ],
  },
};
```

`Loaders` 的执行顺序是 **从右到左、从下到上**。上例的执行顺序是先用 `sass-loader` 把 `SCSS` 编译成 `CSS`，再用 `css-loader` 把 `CSS` 转成 `JS` 模块，最后用 `style-loader` 把样式注入页面。

{% note info %}
`import './styles.css'` 并没有接收返回值然后像其他依赖那样 **直接在代码中使用**，因此 `CSS` 文件需要多一个 `style-loader` 把它挂载到页面上。
{% endnote %}

{% note warning %}
`use: ['style-loader', 'css-loader']` 等价于 `styleLoader(cssLoader(source))`，函数嵌套是先执行内层，再执行外层，因此 `Loaders` 的 **执行顺序与配置顺序相反**。
{% endnote %}

每个 `loader` 可以接收一个 `options` 对象来调整行为。数组中只有需要设置 `options` 的 `loader` 应该写成对象，其余可以直接写成字符串：

```javascript
{
  test: /\.js$/,
  use: [
    {
      loader: 'babel-loader',
      options: {
        cacheDirectory: true,
      },
    },
    'eslint-loader',
  ],
}
```

`eslint-loader` 应该先执行，检查原始代码的规范性或语法问题，而不是 `Babel` 转译之后的代码。

{% note info %}
`ESLint` 本身是一个独立的工具，既可以在命令行中独立运行，也可以通过 `loader` 或 `plugin` 的形式被 `webpack` 调用。
{% endnote %}

`babel-loader` 的作用是让 `webpack` 能够调用 `Babel`（需要单独安装），把包含新语法的 JavaScript 文件 **转译成目标环境兼容的旧版本 JavaScript 代码**；`cacheDirectory` 将 `Babel` 的转译结果缓存到磁盘中，后续构建直接读取缓存，避免重复执行耗时的转译过程。

`Loaders` 可以串联，`loader` 链的中间环节可以传递任意格式，但 **最终必须返回 JavaScript 代码**。

{% note info %}
`Loaders` 运行在 `Node.js` 环境中，可以执行文件读写、调用外部命令等操作。
{% endnote %}

**Plugins**

`Plugins` 是 `webpack` 构建系统的核心。`Loaders` 专注于转换文件，而 `Plugins` 能够深入到构建流程的 **各个生命周期节点**，执行更广泛、更复杂的任务。

{% note info %}
`Loaders` 工作在模块级别，而 `Plugins` 工作在 **构建流程** 级别。
{% endnote %}

`Plugin` 本质上是一个带有 `apply` 方法的 JavaScript 对象，`webpack` 会在启动时调用这个 `apply` 方法，并传入 `compiler` 对象，插件内部通过 `compiler.hooks` 挂载自己的逻辑。

`Plugin` 最常用的是 **类写法**，每次通过 `new` 调用都会创建一个独立实例，状态互不干扰：

```javascript
class DoneLogPlugin {
  apply(compiler) {
    compiler.hooks.done.tap("DoneLogPlugin", () => {
      console.log("构建完成");
    });
  }
}

module.exports = DoneLogPlugin;

// 使用
const DoneLogPlugin = require("./plugins/DoneLogPlugin");

module.exports = {
  plugins: [new DoneLogPlugin()],
};
```

**工厂函数写法** 依靠闭包实现实例间状态隔离：

```javascript
function createDoneLogPlugin() {
  return {
    apply(compiler) {
      compiler.hooks.done.tap("DoneLogPlugin", () => {
        console.log("构建完成");
      });
    },
  };
}

module.exports = createDoneLogPlugin;

// 使用
const createDoneLogPlugin = require("./plugins/createDoneLogPlugin");

module.exports = {
  plugins: [createDoneLogPlugin()],
};
```

**字面量对象写法** 直接导出一个插件对象，本质是单例，多处引用共享同一份状态：

```javascript
const doneLogPlugin = {
  apply(compiler) {
    compiler.hooks.done.tap("DoneLogPlugin", () => {
      console.log("构建完成");
    });
  },
};

module.exports = doneLogPlugin;

// 使用
const doneLogPlugin = require("./plugins/doneLogPlugin");

module.exports = {
  plugins: [doneLogPlugin],
};
```

不管使用哪种写法，`plugins` 最终传入的都是一个带有 `apply` 方法的 **对象数组**。

{% note warning %}
`Plugins` 运行在 `Node.js` 环境，默认使用 `CommonJS` 语法，因此插件的导入和导出通常都使用 `require` 和 `module.exports`。
{% endnote %}

**Mode**

`Mode` 是 `webpack` 配置中的一个顶层选项，核心作用是告诉 `webpack` 当前处于什么环境，从而启用相应的 **内置优化策略**。`Mode` 有三种取值，默认为 `production`：

`development` 用于 **提升构建速度和调试体验**，它会将 `process.env.NODE_ENV` 设为 `development`，并为模块和代码块启用可读的名称（而非混淆后的 `ID`），方便在开发者工具中快速定位，**默认不压缩代码**。

`production` 用于 **优化产物体积与运行性能**，它会将 `process.env.NODE_ENV` 设为 `production`，并启用一系列优化插件，例如用于代码压缩的 `TerserPlugin`、用于作用域提升的 `ModuleConcatenationPlugin` 等，模块和代码块的 `ID` 会使用混淆名称，以利于 **长期缓存**。

{% note info %}
`TerserPlugin` 等插件是 `webpack` 内置的，它们在生产模式下 **默认自动启用**，不需要手动引入。
{% endnote %}

`none` 会 **退出所有默认优化**，如果希望手动控制所有优化项，或者构建产物不需要任何预设处理，可以使用此模式。

{% note modern no-icon %}
**Node.js 环境变量**

`Node.js` 应用 **运行时的环境变量** 都挂载在全局对象 `process.env` 上。

`.env` 文件本身只是一个存放键值对配置的文本文件，内部的配置会在应用启动时通过 `dotenv` 等第三方库挂载到 `process.env` 对象上，代码中可以通过 `process.env.KEY` 读取到。

`.env` 文件的每行都是 `KEY=VALUE` 的形式，所有值都会被 **解析为字符串**，即使写 `PORT=3000` 或 `DEBUG=true`，在 `process.env` 中读到的也是字符串 `'3000'` 和 `'true'`。

`NODE_ENV` 是 `Node.js` 进程中的一个普通环境变量，通常用它来 **标识应用当前的运行环境**。
{% endnote %}

`Mode` 通过改变以下选项的默认值（**不会覆盖已有配置**）来生效：

| 配置项                  | development          | production        |
| :---------------------- | :------------------- | :---------------- |
| `devtool`               | `"eval"`             | `false`           |
| `cache`                 | `{ type: "memory" }` | `false`           |
| `optimization.minimize` | `false`              | `true`            |
| `optimization.nodeEnv`  | `"development"`      | `"production"`    |
| `optimization.chunkIds` | `"named"`            | `"deterministic"` |
| `performance.hints`     | `false`              | `"warning"`       |

`Mode` 可以在 `webpack.config.js` 中直接设置：

```javascript
module.exports = {
  mode: "development", // 或 'production' / 'none'
  // ... 其他配置
};
```

或者通过 `CLI` 传递：`webpack --mode=production`，这会覆盖配置文件中的设置。

## 运行原理

### 核心对象

`Compiler` 与 `Compilation` 是 `webpack` 构建过程中 **最核心的两个对象**，通常会在 `Plugins` 代码中调用。插件通过 `apply(compiler)` 方法拿到 `Compiler` 实例，再在其钩子中访问 `Compilation`，从而介入构建流程。

**Compiler**

`Compiler` 对象在 `webpack` 初始化时只创建一次，它代表了完整的 `webpack` 环境，并持有 **需要在多次构建之间存活** 的状态（解析后的配置、文件系统、缓存等）。

`Compiler` 用于 **驱动整个构建流程**。它本身不直接处理模块，而是通过调用 `run` 或 `watch` 方法来启动构建，并创建一个新的 `Compilation` 实例来委托实际工作。

{% note info %}
在 `watch` 模式下，`Compiler` 始终存在。每次文件变动触发的重新构建，都是在同一个 `Compiler` 上创建一个新的 `Compilation`。
{% endnote %}

`Compiler` 对象的核心属性：

| 属性         | 说明                                                                                                      |
| :----------- | :-------------------------------------------------------------------------------------------------------- |
| `hooks`      | 插件介入构建的主要入口，包含各类生命周期钩子，例如 `beforeRun`、`emit`、`done`，用于 **注册自定义逻辑**。 |
| `webpack`    | 当前运行实例导出的内部对象，例如 `webpack.Compilation`、`webpack.sources`。                               |
| `options`    | 经过默认值填充和规范化后的最终构建配置。                                                                  |
| `context`    | 打包的 **基准根目录**，用于解析配置中的相对路径。                                                         |
| `outputPath` | 输出目录（即 `output.path`）解析后的绝对路径。                                                            |
| `watching`   | 用于 **控制监听**，例如调用 `invalidate` 触发重建，或 `close` 停止监听。                                  |

{% note info %}
`webpack.Compilation` 是一个类（即构造函数），但引用类型都是 `Object` 的派生，原型链最终都指向 `Object.prototype`，本质上都属于对象。
{% endnote %}

在 `Plugin` 中读取：

```javascript
class ConfigInspectorPlugin {
  apply(compiler) {
    compiler.hooks.beforeRun.tap("ConfigInspectorPlugin", () => {
      console.log("输出目录:", compiler.options.output.path);
      console.log("入口:", compiler.options.entry);
      console.log("模式:", compiler.options.mode);
    });
  }
}
```

{% note modern no-icon %}
**Tapable**

`tap` 是 `Tapable` 库提供的同步订阅方法，用于 **给钩子注册回调函数**。

`hook.tap(pluginName, callback)` 用于 **注册一个同步回调**，在钩子触发时执行。`pluginName` 用于在报错、调试时标识来源。

`tapAsync` 和 `tapPromise` 是用于 **注册异步回调** 的两种写法。

1. `hook.tapAsync(pluginName, (...args, callback) => {})` 在第二个参数内部可以执行异步逻辑，但必须在完成后手动调用 `callback()`（空参数）通知 `webpack` 插件逻辑已经执行完毕；
2. `hook.tapPromise(pluginName, (...args) => Promise)` 需要返回一个 `Promise`，通过 `resolve/reject` 方法通知 `webpack` 插件逻辑已经执行完毕，这是最推荐的注册异步回调的写法。
   {% endnote %}

`Compiler` 对象的核心方法：

| 方法                            | 说明                                                                                |
| :------------------------------ | :---------------------------------------------------------------------------------- |
| `run(callback)`                 | 执行单次构建，回调函数接收 `(err, stats)` 参数。                                    |
| `watch(watchOptions, handler)`  | 启动监听模式，在文件变化时自动重建，返回一个 `Watching` 实例用于 **控制监听过程**。 |
| `close(callback)`               | 关闭编译器，停止监听并释放资源。                                                    |
| `getCache(name)`                | 用于在构建之间 **存取缓存数据**。                                                   |
| `getInfrastructureLogger(name)` | 获取一个用于输出编译器日志的 `logger` 实例。                                        |

`compiler.run(callback)` 用于 **手动执行单次构建**，它的使用场景是在脚本中编程式调用 `webpack`，而非通过 `CLI` 工具调用：

```javascript
const webpack = require("webpack");
const config = require("./webpack.config.js");

const compiler = webpack(config);

// run 执行单次构建
compiler.run((err, stats) => {
  if (err) {
    console.error("构建失败:", err);
    return;
  }

  // stats 提供构建结果的详细信息
  console.log(stats.toString({ colors: true, chunks: false }));

  // 单次构建完成后需要关闭 compiler，释放资源
  compiler.close((closeErr) => {
    if (closeErr) console.error("关闭失败:", closeErr);
  });
});
```

`compiler.watch(watchOptions, handler)` 用于 **开启监听模式**，改动文件会自动触发重新编译：

```javascript
const compiler = webpack(config);

const watching = compiler.watch(
  {
    aggregateTimeout: 300, // 文件变化后延迟 300ms 再重建
    poll: 1000, // 每隔 1000ms 扫描一次文件是否变化
    ignored: /node_modules/,
  },
  (err, stats) => {
    if (err) {
      console.error("构建失败:", err);
      return;
    }
    console.log(stats.toString({ colors: true }));
  },
);

// 停止监听
setTimeout(() => {
  watching.close(() => console.log("停止监听"));
}, 5000);
```

{% note warning %}
`webpack` 默认会通过 `Node.js` 的 `fs.watch` 接口，利用操作系统提供的 **文件系统事件** 来感知变化，通过 `poll` 开启 **定时轮询** 更可靠，但是 `CPU` 占用更高。
{% endnote %}

**Compilation**

`Compilation` 对象由 `Compiler` 在每次构建时创建，代表对当前依赖图的一次完整构建过程。它是所有模块解析、优化和资源生成的 **实际操作对象**，构建结束后即被丢弃。

`Compilation` 承载了 **单次构建的全部状态**，包括模块依赖图、`Chunk` 以及最终生成的资源。

`Compilation` 对象的核心属性：

| 属性                  | 说明                                                                 |
| :-------------------- | :------------------------------------------------------------------- |
| `assets`              | 本次构建产出的所有资源对象。                                         |
| `hooks`               | `Compilation` 级别的生命周期钩子集合，例如 `processAssets`、`seal`。 |
| `modules`             | 本次构建涉及的所有模块的集合。                                       |
| `chunks`              | 本次构建生成的所有 `Chunk` 的集合。                                  |
| `errors` / `warnings` | 本次构建产生的错误和警告数组。                                       |
| `hash`                | 本次 `Compilation` 的哈希值。                                        |

`compilation.hooks` 的触发时机嵌套在 `compiler.hooks` 的宏观流程之中。`compiler.hooks` 告诉你 **现在处于构建的哪个阶段**，而 `compilation.hooks` 告诉你在这个阶段内部，**具体进行到了哪一步**。

在 `Plugin` 中读取：

```javascript
const { sources } = require("webpack");

class AssetAppenderPlugin {
  apply(compiler) {
    compiler.hooks.thisCompilation.tap("AssetAppenderPlugin", (compilation) => {
      // processAssets 在所有资源已经生成到内存中但还未写入磁盘时调用
      compilation.hooks.processAssets.tap(
        {
          name: "AssetAppenderPlugin",
          stage: compilation.PROCESS_ASSETS_STAGE_ADDITIONS,
        },
        (assets) => {
          for (const name in assets) {
            if (name.endsWith(".js")) {
              // 用 getAsset 获取标准化的资源对象
              const asset = compilation.getAsset(name);
              const original = asset.source.source();

              // 用 updateAsset 更新资源内容
              compilation.updateAsset(
                name,
                // 在每个输出的 .js 文件顶部追加一行注释 /* appended */
                new sources.RawSource(`/* appended */\n${original}`),
              );
            }
          }
        },
      );
    });
  }
}
```

`compilation` 和 `assets` 都是对应 `hook` 传入的参数。

{% note warning %}
有些插件内部会单独拉起一次独立的 `webpack` 编译（例如 `html-webpack-plugin` 内部编译模版），`thisCompilation` 会在 `compilation` 钩子之前触发，它注册的回调 **不会被复制到子编译器中**。
{% endnote %}

`Compilation` 对象的核心方法：

| 方法                                                                 | 说明                                                              |
| :------------------------------------------------------------------- | :---------------------------------------------------------------- |
| `emitAsset(file, source, assetInfo?)`                                | 向本次构建产出的资源中添加一个新文件。                            |
| `updateAsset(file, newSourceOrFunction, assetInfoUpdateOrFunction?)` | 更新已有资源的内容或元信息。                                      |
| `deleteAsset(file)`                                                  | 从本次构建的产出中移除指定资源。                                  |
| `getAsset(file)`                                                     | 获取指定资源对象。                                                |
| `getAssets()`                                                        | 获取本次构建的所有资源数组。                                      |
| `getCache(name)`                                                     | 优先于 `compiler.getCache` 使用，使缓存条目归属于正在进行的构建。 |
| `addModule(module, callback)`                                        | 向当前 `Compilation` 添加一个模块。                               |

在 `Plugin` 中调用：

```javascript
class SimpleCompilationPlugin {
  apply(compiler) {
    const { Compilation, sources } = compiler.webpack;

    compiler.hooks.thisCompilation.tap(
      "SimpleCompilationPlugin",
      (compilation) => {
        // processAssets 在所有资源已经生成到内存中但还未写入磁盘时调用
        compilation.hooks.processAssets.tap(
          {
            name: "SimpleCompilationPlugin",
            stage: Compilation.PROCESS_ASSETS_STAGE_ADDITIONS,
          },
          () => {
            // 通过 emitAsset 添加一个新资源
            compilation.emitAsset(
              "hello.txt",
              new sources.RawSource("hello webpack"),
            );

            // 通过 getAsset 和 updateAsset 更新已有资源
            for (const name of Object.keys(compilation.assets)) {
              if (name.endsWith(".js")) {
                const original = compilation.getAsset(name).source.source();
                compilation.updateAsset(
                  name,
                  new sources.RawSource(`/* banner */\n${original}`),
                );
              }
            }

            // 通过 deleteAsset 删除不需要的资源
            if (compilation.getAsset("unwanted.js")) {
              compilation.deleteAsset("unwanted.js");
            }
          },
        );
      },
    );
  }
}
```

`const { Compilation, sources } = compiler.webpack;` 中的 `Compilation` 是一个类（本质是一个 **构造函数**），主要用于读取静态常量；而 `thisCompilation` 传入的 `compilation` 参数是通过该构造函数创建的一个 **实例对象**。

{% note info %}
`Compiler` 负责 **宏观调度** 与状态管理，`Compilation` 负责单次构建的 **微观执行**，而插件则通过钩子在整个串行流程中精准地 **插入自定义逻辑**。
{% endnote %}

### 构建流程

`webpack` 的构建流程是一个由 `Compiler` 驱动的串行过程，包括初始化、编译 `make`、封装生成 `seal`、输出 `emit` 四个阶段。每个阶段都会触发特定的 `Tapable` 钩子，插件以此介入并扩展功能。

**初始化阶段**

初始化阶段主要是 **读取配置、创建 `Compiler` 和注册插件**：

1. 合并配置：从配置文件（`webpack.config.js`）和命令行参数中读取并合并，得出最终的配置参数；
2. 创建 `Compiler`：用配置参数实例化全局唯一的 `Compiler` 对象，驱动整个构建生命周期；
3. 加载插件：依次调用所有配置插件的 `apply` 方法，将 `compiler` 实例传入；
4. 准备解析器：初始化 `resolver`，它负责在文件系统中按照配置的规则（扩展名、别名等）寻找文件。

{% note modern no-icon %}
**resolver**

`webpack` 在读文件之前，要先准备好一个专门负责 **查找文件** 的工具，也就是 `resolver`：

- `import foo from './bar'` 中的 `./bar` 对应哪个文件取决于 `resolve.extensions` 的配置；
- `@/utils` 中的 `@` 指向哪个目录取决于 `resolve.alias` 配置。

`webpack` 用一个独立的 `resolver` 对象来封装这套 **查找逻辑**，初始化阶段就是把这个 `resolver` 按配置准备好，后续编译时直接调用它。
{% endnote %}

**编译阶段**

`make` 阶段从入口文件开始，递归地解析、转换并收集所有模块，最终构建出一张完整的 **模块依赖图**。

第一步是创建本次构建的 `Compilation` 实例，然后触发 `compiler.hooks.make` 钩子。`EntryPlugin` 监听了这个钩子，在其中调用 `compilation.addEntry`，将配置的入口文件作为构建的起点。

然后从入口文件开始，对每一个模块重复执行以下步骤，直到没有新的依赖产生：

1. 创建模块对象：根据文件类型创建对应的 `Module` 实例；
2. 调用 `Loader` 转译：将各类源文件转换为 `webpack` 能理解的标准 JavaScript 文本；
3. 解析为 `AST` 并收集依赖：将转译后的 JS 代码解析为 **抽象语法树**，识别其中的 `import` / `require` 等语句，每遇到一个依赖语句，就创建一个 `Dependency` 对象，并通过 `module.addDependency` 将其加入到当前模块的 **依赖列表** 中；
4. 递归处理新依赖：该模块的 `AST` 遍历完毕后，再递归处理所有依赖的模块。

当递归终止时，`Compilation` 对象上持有：

- 所有被处理过的 `Module` 实例（即 **依赖图的节点**）；
- 模块之间的依赖关系（即 **依赖图的边**）。

两者合在一起，就是完整的模块依赖图 `ModuleGraph`，它完整记录了项目 **从入口出发能触达的所有模块及其关系**，后续的 `seal` 阶段将基于这张图进行 `Chunk` 划分和代码生成。

插件可以在 `make` 阶段介入的 `Compilation` 级钩子包括：

- `buildModule`：模块开始构建前触发；
- `succeedModule`：模块成功构建后触发；
- `finishMake`：所有模块构建完成后触发。

**封装生成阶段**

`seal` 阶段负责把已有的模块封装成 `Chunk`，并生成最终的资源文件。

第一步是把模块依赖图转化为 `Chunk` 图。`webpack` 会遍历入口信息，为每个入口创建对应的 `Chunk`，然后建立 `Chunk` 与 `Module` 之间的归属关系，根据入口和动态导入等规则，将模块分配到不同的 `Chunk` 中。

{% note info %}
**入口及其所有同步依赖** 通常构成一个初始 `Chunk`，而动态导入的模块则形成独立的非初始 `Chunk`。
{% endnote %}

`Chunk` 划分完成后，会依次触发一系列优化钩子，`Tree Shaking` 和 `Scope Hoisting` 等优化就在这个时机介入。优化结束后为每个 `Chunk` 生成最终的 `JavaScript` 代码字符串。

{% note warning %}
`seal` 阶段本身只会生成 JavaScript 代码字符串存入 `compilation.assets`，但 `Plugins` 可以生成其他类型的文件一并存入 `assets` 中。
{% endnote %}

`compilation.hooks.processAssets` 是 `seal` 阶段专门用于处理资源的钩子。

**输出阶段**

`emit` 是构建流程的最后一步，将 `seal` 阶段生成并存入 `compilation.assets` 的资源（**存放在内存**）写入到输出目录中。

`emit` 阶段对应两个主要的 `Compiler` 钩子：

- `emit`：在资源写入磁盘前触发（修改资源内容应该在 `compilation.hooks.processAssets` 中进行）；
- `afterEmit`：在资源写入磁盘后触发，可以执行一些依赖最终文件的后续操作。

单次编译流程结束后，`webpack` 会触发 `compiler.hooks.done` 钩子。在 **监听模式** 下，`Compiler` 会等待下一次文件变动，然后基于同一个 `Compiler` 创建新的 `Compilation` 重复上述流程。

{% note warning %}
`webpack-dev-server` 为了 **提高编译和热更新速度**，默认会阻止 `webpack` 将产物写入磁盘，而是 **保存在内存中** 直接提供给浏览器。
{% endnote %}

## 使用示例

### 配置文件

为了避免开发和生产环境配置重复，通常会将基础的入口、输出和通用加载器等配置抽离到 **公共的配置文件** 中：

```javascript
// webpack.common.js
const path = require("path");

module.exports = {
  entry: "./src/index.js",
  output: {
    filename: "[name].[contenthash:8].js",
    path: path.resolve(__dirname, "dist"),
    clean: true,
  },

  module: {
    rules: [...],
  },
  plugins: [...],

  resolve: {
    extensions: ['.js', '.ts', '.json'],
    alias: {
      '@': path.resolve(__dirname, '../src'),
    },
  },
};
```

{% note info %}
`output.filename` 中的 `[contenthash]` 是生产环境的标配，确保了用户浏览器在代码未更新时 **稳定使用本地缓存**，而在更新后又能立即获取到新的文件。
{% endnote %}

`resolve` 是用来 **解析模块路径**（`import / require`）的配置。

`resolve.extensions` 用于在导入模块时 **省略后缀**，例如 `import utils from './utils.ts'` 可以简写为 `import utils from './utils'`，`webpack` 会按数组顺序逐个尝试拼接。

`resolve.alias` 用于设置 **路径别名**，例如 `import Button from '../../components/Button'` 可以简写为 `import Button from '@/components/Button'`，`@` 会直接映射到 `src` 目录。

`resolve` 只是 `webpack` 打包的解析规则，编辑器识别导入路径的别名需要在 `tsconfig.json` 中同步配置：

```JSON
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  }
}
```

然后编写生产环境的专用配置，通过 `webpack-merge` 合并公共配置，并注入生产环境特有的优化项：

```javascript
// webpack.prod.js
const { merge } = require("webpack-merge");
const common = require("./webpack.common.js");
const CssMinimizerPlugin = require("css-minimizer-webpack-plugin");

module.exports = merge(common, {
  mode: "production", // 自动启用 tree-shaking 和作用域提升等内置优化
  devtool: "hidden-source-map", // 生成 source-map 文件但不对浏览器暴露

  module: {
    rules: [...],
  },
  plugins: [...],

  optimization: {
    minimize: true,
    minimizer: [
      new TerserPlugin({ extractComments: false }), // JS压缩
      new CssMinimizerPlugin() // CSS压缩
    ],

    // 将第三方库单独抽离为一个 chunk，最大化利用浏览器缓存
    splitChunks: {
      chunks: "all", // 同步和异步模块都做分割
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: "vendors",
          priority: 10, // 设置高优先级，确保这条规则被命中
        },
      },
    },

    // 将运行时代码单独抽离，避免因主文件变动导致 vendor 的 hash 失效
    runtimeChunk: "single",
  },

  // 产物过大时警告，不会阻断打包
  performance: {
    maxAssetSize: 250 * 1024, // 单个资源的上限为 250KB
    maxEntrypointSize: 250 * 1024, // 单个入口关联的所有资源上限
  },
});
```

{% note modern no-icon %}
**SourceMap**

`SourceMap` 是一个后缀为 `.map`（例如 `main.a1b2c3d4.js.map`）的 `JSON` 文件，记录了 **打包后的代码和原始代码之间的映射关系**。

打包后的代码是 **压缩、混淆** 后的紧凑代码，线上报错时堆栈信息无法对应到源码，而 `Source Map` 记录了压缩代码与源码的映射关系，让错误能还原到原始文件和行号。

当 `devtool` 设置为 `"source-map"` 时，除了生成 `.map` 文件外，还会在打包后的代码文件末尾追加 `//# sourceMappingURL=main.js.map` 注释，**打开开发者工具时**，浏览器会下载 `.map` 文件然后自动映射，这样报错堆栈就会显示源码路径和源码行号。

`"hidden-source-map"` 也会生成 `.map` 文件，但不会在打包后的代码文件末尾追加 `sourceMappingURL` 注释，报错堆栈依旧是压缩后的位置。这个设置不会对浏览器暴露 `.map` 文件的路径，可以避免源码泄露，但必须将 `.map` 文件上传后 **在服务端做错误分析**，而不是在浏览器端。
{% endnote %}

`minimize` 控制是否开启压缩，`minimizer` 用来替换 `webpack` 默认的压缩工具。生产环境默认 `minimize: true` 且默认启用 `TerserPlugin`，但如果手动设置了 `minimizer` 数组就会 **覆盖默认的压缩工具**，因此需要显式配置 `TerserPlugin`。

`splitChunks` 是代码分割配置，用于把满足条件的模块抽离出来，生成独立的 `chunk`，可以 **复用缓存和减少重复打包**。所有 `node_modules` 中满足条件的依赖会统一打包到 `vendors.js` 中。

{% note info %}
第三方库的改动频率极低，业务代码更新时，`vendors.js` 的 `hash` 不变，浏览器就会直接读缓存，不用重新下载。
{% endnote %}

`performance` 是产物体积告警配置，用来约束产物大小，防止资源过大、页面加载变慢，**不会阻断打包**。

{% note warning %}
`tree-shaking` 依赖静态分析，只对 `ES Module` 生效；`CommonJS` 的 `require` 是 **运行时的函数调用**，可以写在分支、循环里，路径可以拼接，做不到精准的 `tree-shaking`。
{% endnote %}

开发环境的专用配置 `webpack.dev.js`：

```javascript
// webpack.dev.js
const { merge } = require("webpack-merge");
const common = require("./webpack.common.js");

module.exports = merge(common, {
  mode: "development",

  // 构建速度优先的 source map（能看到原始源码，但不做列级映射）
  devtool: "eval-cheap-module-source-map",

  module: {
    rules: [...],
  },
  plugins: [...],

  devServer: {
    port: 8080, // 开发服务器监听的端口
    open: true, // 启动后自动打开浏览器
    hot: true, // 开启热模块替换，需要配置 module.hot.accept

    // 当路由匹配不到真实资源时，返回 index.html，而不是 404
    historyApiFallback: true,

    // 代理配置，用于转发请求，绕过跨域限制
    proxy: {
      "/api": {
        target: "http://localhost:3000", // 请求以 `/api` 开头的接口会转发到 `http://localhost:3000`
        changeOrigin: true, // 修改请求头的 Origin 字段为 target 配置的地址
      },
    },

    // 文件监听
    watchFiles: {
      paths: ["src/**/*"],
      options: { ignored: /node_modules/ },
    },

    // 编译报错时，直接在浏览器页面弹出全屏红色遮罩，警告不弹出
    client: {
      overlay: {
        errors: true,
        warnings: false
      },
    },
  },

  // 开发环境关闭产物体积警告
  performance: false,
});
```

{% note info %}
开发服务器默认只监听本机 `127.0.0.1`，但可以配置为 `host: '0.0.0.0'` 监听所有地址，这样 **其他设备也可以访问**。
{% endnote %}

`historyApiFallback: true` 会在路由匹配不到真实资源时，返回 `index.html`，**交给前端路由处理**。`SPA` 应用只有一个 `index.html`，路由是前端控制的，不开启这个配置访问 `/about` 时，`devServer` 会从产物目录找 `about` 文件，找不到就返回 `404` 页面。

`devServer.proxy` 是开发环境的请求代理配置，线上环境的页面和接口部署在同一个域名和端口，**浏览器不存在跨域**；而开发环境的 `devServer` 和本地启动的后端服务在不同的域名和端口，需要配置 `proxy` 利用服务器转发 **绕过浏览器的跨域限制**。

{% note warning %}
`proxy` 和 `devServer` 是 **同一个进程、同一个服务**。
{% endnote %}

`devServer.watchFiles` 用于配置 `devServer` 监听的文件，文件变更后会触发重新编译。

在 `package.json` 中定义构建命令，方便在 `CI/CD` 或命令行中执行：

```json
{
  "scripts": {
    "dev": "webpack serve --config webpack.dev.js",
    "build": "webpack --config webpack.prod.js"
  }
}
```

### Loaders

**babel-loader**

`babel-loader` 用于在 `webpack` 打包过程中 **调用 `Babel`** 将 `ES6+` 语法或 `jsx/tsx` 语法转译为 **兼容目标环境** 的代码。

需要安装的核心依赖：

- `babel-loader`：在 `webpack` 中调用 `Babel`；
- `@babel/core`：`Babel` 的核心依赖包；
- `@babel/preset-env`：根据目标浏览器自动加载对应的转换插件。

在 `webpack.common.js` 中配置规则：

```javascript
module.exports = {
  module: {
    rules: [
      {
        test: /\.(?:js|mjs|cjs)$/, // 匹配 .js .mjs .cjs
        exclude: /node_modules/, // 跳过第三方库
        use: {
          loader: "babel-loader",
          options: {
            presets: ["@babel/preset-env"], // 按目标环境自动转换语法
            cacheDirectory: true, // 转译结果缓存到磁盘，后续构建直接复用
          },
        },
      },
    ],
  },
};
```

`Babel` 的具体转换规则（目标浏览器、启用插件等）也可以写在独立的 `babel.config.js` 或 `.babelrc` 文件中，`babel-loader` 会自动读取并与 `options` 中的配置合并。

**ts-loader**

`ts-loader` 用于在 `webpack` 打包过程中调用 `TypeScript` 的官方编译器 `tsc` 来编译 `ts/tsx` 文件。

需要安装的核心依赖：

- `ts-loader`：在 `webpack` 中调用 `tsc`；
- `typescript`：即 `tsc` 编译器，用于将 `ts` 编译为 `js`，同时做类型检查。

在 `webpack.common.js` 中配置规则：

```javascript
module.exports = {
  resolve: {
    extensions: [".ts", ".tsx", ".js"], // 配置的后缀名可以省略，webpack 会自动匹配
  },
  module: {
    rules: [
      {
        test: /\.tsx?$/, // 匹配 .ts .tsx
        exclude: /node_modules/,
        use: "ts-loader",
      },
    ],
  },
};
```

`babel-loader` 和 `ts-loader` 都可以编译 `ts/tsx` 文件，但 `babel-loader` 只擦除类型，不做检查，**类型错误在构建时不会暴露**；`ts-loader` 会做类型检查，类型错误会直接导致 `webpack` **构建失败**，但构建会变慢。

**less-loader**

`less-loader` 用于在 `webpack` 打包过程中调用 `Less` 编译器将 `.less` 文件编译成标准的 `CSS`。

需要安装的核心依赖：

- `less-loader`：在 `webpack` 中调用 `less` 编译器；
- `less`：`Less` 预处理器的核心编译器，负责把 `.less` 编译成原生 `CSS`。

在 `webpack.common.js` 中配置规则：

```javascript
module.exports = {
  module: {
    rules: [
      {
        test: /\.less$/, // 匹配 .less
        use: ["style-loader", "css-loader", "less-loader"],
      },
    ],
  },
};
```

`less-loader` 先编译，`css-loader` 再解析 `CSS` 依赖，`style-loader` 最后将样式注入 `DOM`。

**postcss-loader**

`postcss-loader` 用于在 `webpack` 打包过程中运行 `PostCSS` 的相关插件。

需要安装的核心依赖：

- `postcss-loader`：在 `webpack` 中调用 `PostCSS`；
- `postcss`：把 `CSS` 解析成 **抽象语法树**，让各种插件能够在这个树上进行修改和转换；
- `postcss-preset-env`：本身是一个 `PostCSS` 插件，内部打包了多个常用插件的能力。

在 `webpack.common.js` 中配置规则：

```javascript
{
  test: /\.less$/, // 匹配 .less
  use: [
    'style-loader',
    'css-loader',
    {
      loader: 'postcss-loader',
      options: {
        postcssOptions: {
          plugins: [
            ['postcss-preset-env', { stage: 3 }]
          ]
        }
      }
    },
    'less-loader'
  ]
}
```

`postcssOptions` 是传给 `PostCSS` 的配置项，用于 **指定插件列表**。

### Plugins

**HtmlWebpackPlugin**

`webpack` 专门用于打包 JavaScript 模块，通过 `import` 或 `require` 构建依赖图。`HTML` 文件通常 **不在模块的依赖路径中**，而是作为一个入口引用这些模块。

`webpack` 打包生成的 `js/css` 文件名通常 **带有哈希值**，每次构建都可能发生变化，手动在 `HTML` 里维护这些引用很麻烦，`HtmlWebpackPlugin` 的作用就是 **自动生成 `HTML` 文件并引用构建产物**。

安装 `html-webpack-plugin` 后，在 `webpack.common.js` 的 `plugins` 数组中实例化即可：

```javascript
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  plugins: [new HtmlWebpackPlugin()],
};
```

默认会在 `dist` 目录生成一个包含所有 `js/css` 引用的 `index.html`：

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Webpack App</title>
  </head>
  <body>
    <script type="text/javascript" src="main.js"></script>
  </body>
</html>
```

可以通过 `template` 指定自定义模版，插件会把资源注入到这个模板中，而不是生成一个空白页面：

```javascript
new HtmlWebpackPlugin({
  template: "./public/index.html",
});
```

配置 **多入口** 需要把 `entry` 改为对象形式，然后为每一个入口分别创建一个 `HtmlWebpackPlugin` 实例，通过 `chunks` 指定该 `HTML` 文件注入哪个入口的产物：

```javascript
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  // key 就是 [name] 占位符的值
  entry: {
    main: "./src/main.js",
    admin: "./src/admin.js",
  },
  output: {
    filename: "[name].[contenthash].js",
    path: path.resolve(__dirname, "dist"),
    clean: true,
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: "./src/index.html",
      filename: "index.html",
      chunks: ["main"], // 只注入 main 的产物
    }),
    new HtmlWebpackPlugin({
      template: "./src/admin.html",
      filename: "admin.html",
      chunks: ["admin"], // 只注入 admin 的产物
    }),
  ],
};
```

{% note warning %}
如果不指定 `chunks`，默认行为是所有打包的 `js/css` 都会被注入到每一个生成的 `HTML` 中。
{% endnote %}

**CopyWebpackPlugin**

`CopyWebpackPlugin` 用于将项目中 **已经存在且不需要经过 `webpack` 打包流程处理** 的文件或目录直接复制到输出目录中。

安装 `copy-webpack-plugin` 后，在 `webpack.common.js` 的 `plugins` 数组中实例化即可：

```javascript
const CopyPlugin = require("copy-webpack-plugin");

module.exports = {
  plugins: [
    new CopyPlugin({
      patterns: [
        { from: "public", to: "." }, // 把 public 目录的内容复制到输出根目录
      ],
    }),
  ],
};
```

`patterns` 是唯一的顶层选项，接收一个数组，每个元素描述一组复制规则，`from` 可以是文件路径、目录路径。

**MiniCssExtractPlugin**

`MiniCssExtractPlugin` 的作用是把 `CSS` 从 `JavaScript` 打包产物中抽离出来，生成独立的 `.css` 文件，解决了开发环境使用 `style-loader` 时，样式被打包进 `.js` 文件导致体积膨胀、无法并行加载和难以缓存的问题。

使用时需要在 `module.rules` 中用 `MiniCssExtractPlugin.loader` 替换 `style-loader`，并在 `plugins` 中实例化插件：

```javascript
const MiniCssExtractPlugin = require("mini-css-extract-plugin");

module.exports = {
  module: {
    rules: [
      {
        test: /\.css$/,
        use: [MiniCssExtractPlugin.loader, "css-loader"],
      },
    ],
  },
  plugins: [new MiniCssExtractPlugin()],
};
```

`MiniCssExtractPlugin` 和 `style-loader` 是二选一的关系，两者功能互斥，同时使用会导致 **提取逻辑失效**。推荐在开发环境中使用 `style-loader`，因为它的热更新更快；而在生产环境中使用 `MiniCssExtractPlugin`，通过 `NODE_ENV` 做判断即可：

```javascript
const isProduction = process.env.NODE_ENV === "production";

// rules
use: [
  isProduction ? MiniCssExtractPlugin.loader : "style-loader",
  "css-loader",
];

// plugins
plugins: [
  isProduction &&
    new MiniCssExtractPlugin({
      filename: "[name].[contenthash].css",
    }),
].filter(Boolean);
```

**CssMinimizerWebpackPlugin**

`CssMinimizerWebpackPlugin` 用于 **压缩和优化生产环境的 `CSS` 文件**，使用 `MiniCssExtractPlugin` 将 `CSS` 抽离为独立文件后，就需要用它来进一步减小 `CSS` 的体积。

`CssMinimizerWebpackPlugin` 必须配置在 `optimization.minimizer` 中，而不是 `plugins` 数组。如果手动配置了 `minimizer`，`webpack` 默认的压缩器配置就会被覆盖，需要用 `'...'` 保留它：

```javascript
const CssMinimizerPlugin = require("css-minimizer-webpack-plugin");

module.exports = {
  optimization: {
    minimizer: [
      `...`, // 保留默认的 JS 压缩（TerserPlugin）
      new CssMinimizerPlugin(),
    ],
  },
};
```

`webpack` 的 `minimize` 配置在 `mode: 'production'` 时默认为 `true`，在 `mode: 'development'` 时默认为 `false`，即压缩逻辑默认 **只在生产环境生效**。

**ProgressPlugin**

`ProgressPlugin` 用于在构建过程中 **输出进度信息**。它不参与打包逻辑，只是显示构建大致进行到了哪一步。

`ProgressPlugin` 是内置插件，直接从 `webpack` 引入即可，不需要额外安装：

```javascript
const webpack = require("webpack");

module.exports = {
  plugins: [new webpack.ProgressPlugin()],
};
```

不传任何参数时，它会用默认处理器 **在终端输出一个简单的百分比进度**。

`Loaders` 有严格的执行顺序，但大多数 `Plugins` 监听的是 **不同的生命周期钩子**，所以通常不用刻意排序。

{% note info %}
`webpack` 运行在 `Node.js` 环境中，`Loaders`、`Plugins` 和相关依赖都是基于 `Node API` 实现的，通常都写在 `devDependencies` 中。
{% endnote %}

### HMR

`devServer` 默认是 **整页刷新** `Live Reload`，**热模块替换** `HMR` 需要先在配置中启用：

```javascript
// webpack.dev.js
module.exports = merge(common, {
  mode: "development",
  devServer: {
    hot: true, // 开启 HMR
    ...
  },
  ...
});
```

开启 `hot: true` 后，`devServer` 会自动启用内置的 `HotModuleReplacementPlugin`，与浏览器客户端建立 `WebSocket` 连接，以下发更新的模块。当一个模块被修改时，`webpack` 会沿着所有的依赖链向上寻找 `accept` 处理逻辑。

`module.hot.accept` 可以 **处理自身的更新**：

```javascript
if (module.hot) {
  module.hot.accept();
}
```

该模块被修改时，**模块顶层的所有语句都会重新执行一遍**，但引入它的模块不会重新执行。

{% note warning %}
`module` 是 `webpack` 在打包时注入到每个模块作用域里的一个参数，在生产环境的构建中 `module.hot` 是 `undefined`。
{% endnote %}

`module.hot.accept` 也可以 **监听指定的依赖**：

```javascript
import { print } from "./print.js";
print();

if (module.hot) {
  // 监听 ./print.js 模块的更新，在改变时触发这个回调
  module.hot.accept("./print.js", () => {
    // 回调中的 print 是模块更新后导出的函数
    print();
  });
}
```

`./print.js` 内部没有接受自身的更新，当该模块被修改时，`webpack` 会沿着依赖链向上寻找 **所有的 `accept` 回调** 并执行，在单条依赖路径中找到一个回调后就 **不会再继续向上冒泡**。如果有一条依赖路径没有被 `accept` 拦截，这次更新就会 **降级为整页刷新**，所有已经找到的 `accept` 回调都不会执行。

`webpack` 原生的 **热模块替换** 需要在所有的模块中手写 `accept` 处理逻辑，但在 `React` 和 `Vue` 中可以引入相关的插件处理组件的 `HMR` 逻辑，不需要在业务代码中手写 `accept`。

{% note info %}
`CSS` 的自动热替换依赖 `style-loader`，它的内部也已经写好了 `module.hot.accept`。
{% endnote %}
