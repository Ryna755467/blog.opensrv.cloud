---
title: React Hooks
date: 2026-11-06
updated: 2026-11-06
top_img: /img/series/react.jpg
cover: /img/covers/react/hooks.jpg
series: react
categories:
  - React
---

## 基本概念

`React Hooks` 是以 `use` 开头的特殊 JavaScript 函数，**可以访问并操作当前组件的内部状态**（即 `Fiber` 节点的 `memoizedState` 字段）。

`React Hooks` 分为内置 `Hooks` 和 自定义 `Hook`。内置 `Hooks` 和普通函数的核心区别是它可以 **跨渲染周期保存信息**；而自定义 `Hook` 和普通函数的核心区别是它可以 **调用其他 `Hooks` 函数**。

**核心作用**

`React` 的函数组件最开始只是 **无状态的纯渲染组件**。`React 16.8` 引入的 `Hooks` 让函数组件拥有了状态、副作用等原本只有类组件才有的能力，并且规避了类组件生命周期逻辑分散、`this` 指向容易出错等缺陷，成为现代 `React` 组件的标准写法。

**使用规则**

1. `Hooks` 只能在函数组件或自定义 `Hook` 内部调用；
2. `Hooks` 必须在顶层调用，不能写在循环、条件语句或嵌套函数中。

**运行原理**

函数组件的每次渲染，本质上就是重新执行了一遍函数，它没有类组件那样的 `this` 实例来持久化数据。**为了在函数组件中记录内部状态**，`React` 会在首次渲染时按顺序把每个 `Hook` 产生的数据存储为一条 `Hooks` 链表，挂在 `Fiber` 节点的 `memoizedState` 字段上，下次渲染时 **按完全相同的顺序遍历这条链表**，取出对应的数据。

这也是 `Hooks` 必须在顶层调用的根本原因：**它们必须按相同的顺序执行**。

## 内置 Hooks

### useState

`useState` 替代了类组件中 `this.state` 的角色，让函数组件能够 **携带跨渲染的信息**。

**调用示例**

`useState` 接收一个 **任意类型** 的参数作为初始状态，返回一个包含两个元素的 **数组**：只读的状态快照和对应的更新函数，可以用解构赋值来接收。更新函数的名称通常以 `set` 开头，但不是强制约束。

{% note info %}
函数组件的 `state` 可以是 **任意类型**，而类组件的 `this.state` 必须是一个 **对象**。
{% endnote %}

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

这里 `onClick` 传入的是一个 **函数表达式** `() => setCount(count + 1)`（本质是一个函数类型的值）而非 **函数调用表达式** `setCount(count + 1)`（本质是表达式，计算后得到一个值）。你也可以传入一个正确的函数调用表达式，它会在组件渲染期间执行并将返回值赋值给 `onClick`。

**运行原理**

函数组件在每次渲染时都会被重新调用，**普通的局部变量不能跨渲染存活**，而 `useState` 会在初次渲染时将组件状态挂载到长期存活在内存中的 `Fiber` 节点上，后续渲染都会从已有的 `Hooks` 链表中取出状态。

函数组件每次渲染时都会执行一次 `useState` 函数，**从 `Hooks` 链表中读取本次渲染的状态快照**。除了初次渲染外，后续的渲染都会忽略掉初始值（不管它是否改变），如果你传入的是一个函数调用表达式，它必须先被执行然后才能作为 `useState` 的参数，这意味着每次渲染都会进行一些无意义的计算。

{% note warning %}
把一个表达式作为 `useState` 的参数时，`useState` 收到的其实是 **表达式的结果，而不是表达式本身**。JS 引擎会先执行表达式，把它的结果作为参数，然后再执行 `useState` 函数。
{% endnote %}

如果你传入的不是一个表达式，而是一个函数值，那么 `React` 就可以控制只在初次渲染时执行它，避免无意义的计算。`useState` 的参数会 **区分函数和普通值**，当传入的是一个函数时，`React` 会进行 **惰性初始化**，只在初次渲染时调用这个函数，**后续渲染不会再执行**，例如：

```jsx
// 传入一个表达式，每次渲染都会执行
const [index, setIndex] = useState(buildSearchIndex(items));

// 传入一个函数值，只在初次渲染执行
const [index, setIndex] = useState(() => buildSearchIndex(items));
```

`set` 函数可以接收任意类型的值，`React` 本身不会做类型检查或强制约束。但和 `useState` 一样，`set` 函数的参数也会 **区分函数和普通值**，当传入的是一个函数时，`React` 会把 **前一个状态值** 作为参数调用它，并把这个函数的返回值作为新状态，例如 `setCount(prev => prev + 1)`。

{% note warning %}
`set` 函数传入的 **前一个状态值** 是更新队列中最新的状态值，不是闭包中的快照。
{% endnote %}

`React` 会对 `set` 函数进行 **批处理**，如果 `set` 函数传入的值和旧的状态相同，会跳过这次重新渲染。`set` 函数会进行浅比较（对于对象或数组，比较的是内存地址），**修改对象的属性不会触发更新**。

`useState` 也可以用来保存一个函数：

```jsx
const [fn, setFn] = useState(() => initialFn);
...
setFn(() => anotherFn);
```

与 `useCallback` 的核心区别是 `useState` 没有缓存的概念，它可以切换到全新的函数，而不是 **让同一个函数保持引用稳定**。

**注意事项**

1. `state` 是 **静态的快照值**，在一次渲染中不会改变；
2. `state` 应该 **避免冗余**：如果某个值可以从 `props` 或其他 `state` 计算得出，就不要再创建 `state`；
3. 必须通过 `set` 函数更新状态，直接修改 `state` 不会触发渲染；
4. `set` 函数是跨渲染稳定的，**不应该写到依赖数组中**；
5. 需要 **重置所有状态** 时，可以给组件传入不同的 `key`，直接重新创建，比手动清空更彻底。

{% note warning %}
`props` 中传入的 `set` 函数理论上也可以在依赖数组中省略，但如果 **不能直观地区分它是普通函数还是 `set` 函数**，就应该把它写进依赖数组。
{% endnote %}

### useReducer

`useReducer` 是 `useState` 的替代方案，用于 **管理更复杂的状态逻辑**。`useReducer` 把状态更新规则集中到一个纯函数 `reducer` 中，事件处理函数只负责派发指令，不直接计算新状态。

**调用示例**

`useReducer` 比 `useState` 多了一个 `reducer` 函数作为参数，它接收当前状态 `state` 和一个 `action` 参数，返回新的状态。其中 `state` 和 `action` 的名称和类型是任意的，通常情况下它们都是一个 **对象**。

```jsx
import { useReducer } from "react";

// 根据 action 返回新的 state
function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + action.step };
    case "decrement":
      return { count: state.count - action.step };
    case "reset":
      return { count: 0 };
    default:
      throw Error("Unknown action: " + action.type);
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });

  return (
    <>
      <p>当前：{state.count}</p>
      <button onClick={() => dispatch({ type: "increment", step: 2 })}>
        +2
      </button>
      <button onClick={() => dispatch({ type: "decrement", step: 1 })}>
        -1
      </button>
      <button onClick={() => dispatch({ type: "reset" })}>重置</button>
    </>
  );
}
```

{% note warning %}
`try/catch` 只能捕获 **同步抛出的异常**，无法捕获 `React` **渲染过程中发生的错误**（异常会出现在 `React` 的调用栈中），这些错误会直接导致页面白屏，只有错误边界 `Error Boundary` 才能处理。
{% endnote %}

`useReducer` 通过 `dispatch` 函数（**名称任意**）更新状态，`dispatch(action)` 类似于 `setState(prev => reducer(prev, action))`。

**运行原理**

执行 `dispatch(action)` 时，`React` 会自动调用 `reducer` 函数，传入当前状态和这个 `action` 参数，并把返回值作为新的状态。

`React` 也会对 `dispatch` 函数进行 **批处理**，和 `set` 函数一样，如果 `reducer` 返回的值和旧的状态相同（浅比较），组件会跳过这次重新渲染。因此 `reducer` **必须返回新对象**，直接修改并返回原对象不会触发更新。

`useReducer` 支持 **惰性初始化**，对应它的第三个参数，例如 `useReducer(reducer, initialArg, init)`。如果不传第三个参数，初始状态就是 `initialArg`；如果传了 `init`，初始状态就是 `init(initialArg)`。`init` 函数只会在 **组件挂载时调用一次**，后续渲染不会再执行。

{% note info %}
当状态是简单的原始类型时，应该使用 `useState`；当状态是包含多个属性的对象且 **更新逻辑复杂** 时，应该使用 `useReducer` 把状态更新的规则集中到一处。
{% endnote %}

**注意事项**

1. `reducer` 是接收 `(state, action)` 返回新 `state` 的纯函数，**不能执行副作用操作**；
2. `reducer` 函数必须返回 **完整的 `state`**，不能只返回修改的部分；
3. `dispatch` 函数是跨渲染稳定的，通常不需要放进依赖数组。

{% note modern no-icon %}
**严格模式**

`<StrictMode>` 是一个 **仅在开发环境生效** 的检查工具，它不渲染任何可见 UI，而是通过重复调用某些函数，提前发现代码中的隐患。`<StrictMode>` 只作用于它包裹的子组件树：

1. 渲染阶段会 **执行两次组件函数**，验证渲染逻辑是否是纯函数；
2. 正常挂载时，`useEffect` 只执行 `setup`；严格模式下会执行 `setup`（回调函数）→ `cleanup`（清理函数）→ `setup`，验证副作用是否有完整的清理逻辑。

`<StrictMode>` 的核心作用就是检查 **不纯的渲染逻辑** 和 **缺失的副作用清理**。
{% endnote %}

### useContext

`useContext` 用于读取和订阅 `Context`，它的核心作用是 **让深层组件能直接获取祖先组件提供的数据**，无需在中间的每一层手动传递 `props`。

`Context` 的运行机制涉及三个部分：

- `createContext(defaultValue)`：创建一个 `Context` 对象，并保存一个默认值；
- `<Context.Provider value={...}>`：在组件树的上方为它 **包裹的所有后代组件** 提供数据；
- `useContext(Context)`：在任意深度的后代组件中读取数据，返回最近的 `Provider` 提供的值。

**调用示例**

`createContext` 接收一个 **任意类型** 的参数作为默认值，它会返回一个 `Context` 对象，包含 `Provider` 组件和 `Consumer` 组件：

- `Context.Provider` 用于向下传递 `value`；
- `Context.Consumer` 用于在类组件中读取 `value`，函数组件对应的是 `useContext`。

```jsx
import { createContext } from "react";

// 只导出一个 Context 对象，不参与任何组件逻辑
export const ThemeContext = createContext("light");
```

{% note modern no-icon %}
**模块缓存机制**

在 JavaScript 中导入一个 **模块的内容** 时（例如组件或函数，**模块本身是一个文件**），该模块的 **所有顶层代码都会执行一遍**，后续这个模块中的任何内容再被任何地方导入时都不会重复执行顶层代码。

组件在重新渲染时，只会执行组件函数本身，**不会再次执行组件所在文件的顶层代码**。
{% endnote %}

`Context` 对象本身是一个 **稳定的标识**，它存储了一个默认值，当组件调用 `useContext(ThemeContext)` 但向上匹配不到任何 `Provider` 组件时，就会读取这个默认值。

`Context.Provider` 用于在组件树的某个位置，为它 **包裹的所有后代组件** 提供一个共享的 `value`。`Provider` 组件本身不存储值，`value` 是作为 `Provider` 组件的 `props` 传入的：

```jsx
import { useState } from "react";
import { ThemeContext } from "./ThemeContext";

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("dark");

  return (
    <ThemeContext.Provider value={theme}>{children}</ThemeContext.Provider>
  );
}
```

`useContext` 用于在函数组件中读取该 `Context` 保存的数据，当一个 `useContext` 函数向上可以匹配到多个对应的 `Provider` 组件时，它会 **读取最近的一个 `Provider` 中保存的值**：

```jsx
import { useContext } from "react";
import { ThemeContext } from "./ThemeContext";

export function ThemedButton() {
  const theme = useContext(ThemeContext);
  return <button className={theme}>{theme}</button>;
}
```

**运行原理**

当 `Provider` 的 `value` 发生变化时，`React` 会重新渲染所有调用了该 `useContext`（和 `Provider` 对应同一个 `Context` 对象） 的组件，无论中间隔了多少层，但通常 **只会触发一次调度任务**。

`Context` 本身 **不存储可变状态**，可以在 `Provider` 所在的组件中使用 `useState` 管理状态，并将状态作为 `value` 传递给 `Provider`；或者把状态和对应的更新函数（`set` 或 `dispatch` 函数）作为 `value` 对象的属性传递给 `Provider`。

{% note warning %}
如果传给 `Provider` 的 `value` 是一个对象，那么父组件每次渲染时都可能创建新的引用，**导致所有订阅的组件重新渲染**，可以使用 `useMemo` 来优化。
{% endnote %}

`useContext` 使用的 `Context` 对象通常是 **导入的内容**。`Context` 对象的身份需要稳定，而 `createContext` 每次调用都会返回一个新的 `Context` 对象，因此 `createContext` 通常 **写在模块顶层，而不是组件内部**。

**注意事项**

1. 对象类型的 `value` 可能会引发重复渲染，可以 **使用缓存函数来优化**；
2. `createContext` 不区分传入的参数是否为函数，它通常写在模块顶层，**不需要惰性初始化**；
3. 必须把 `Provider` 放在调用 `useContext` 组件的 **祖先组件** 中，`useContext` 读不到同一个组件内部 `Provider` 提供的 `value`。

### useRef

`useRef` 用于在多次渲染之间记住某些信息，**修改它不会触发重新渲染**。

{% note info %}
参与渲染的信息应该用 `useState`；只在 **事件处理函数或副作用** 中使用的信息应该用 `useRef`。
{% endnote %}

`useRef` 的核心用途有两种：

1. 跨渲染周期保存数据；
2. 引用 `DOM` 节点。

**调用示例**

`useRef` 接收一个 **任意类型** 的参数作为初始值，返回一个结构为 `{ current: initialValue }` 的对象。这个对象在组件的整个生命周期内 **保持不变**，可以通过 `ref.current` 读写数据。

{% note warning %}
如果 `useRef` 直接返回普通值，调用方就 **无法修改到跨渲染保存的那份数据**，它必须返回一个引用地址，`{ current: value }` 就是最简化的结构。
{% endnote %}

`useRef` 可以用来 **保存一个不影响渲染的值**：

```jsx
import { useState, useRef } from "react";

function Timer() {
  const [seconds, setSeconds] = useState(0);
  const timerId = useRef(null); // 存放 interval ID

  const start = () => {
    if (timerId.current !== null) return;
    timerId.current = setInterval(() => setSeconds((s) => s + 1), 1000);
  };

  const stop = () => {
    clearInterval(timerId.current);
    timerId.current = null;
  };

  return (
    <div>
      <p>{seconds}s</p>
      <button onClick={start}>开始</button>
      <button onClick={stop}>停止</button>
    </div>
  );
}
```

`useRef` 也可以用来 **获取一个 `DOM` 元素**：

```jsx
import { useRef } from "react";

function Form() {
  const inputRef = useRef(null);

  function handleClick() {
    inputRef.current.focus(); // 直接操作 DOM
  }

  return (
    <>
      <input ref={inputRef} />
      <button onClick={handleClick}>聚焦输入框</button>
    </>
  );
}
```

{% note warning %}
直接修改 `DOM` 可能会与 `React` 的更新产生冲突，只适用于 **命令式动作**（例如焦点切换、媒体播放等）；而声明式 UI （例如显示隐藏）应该 **通过状态驱动更新**。
{% endnote %}

**运行原理**

`useRef` 返回的 `ref` 对象会被记录到组件对应的 `Fiber` 节点中。首次渲染时会创建该对象，后续渲染 **直接从 `Hooks` 链表返回它**，因此 `current` 的值可以跨渲染保留。

在旧版本中，函数组件不能直接接收 `ref` 属性，因为函数组件本身没有实例。如果意图是把 `ref` 作为子组件的 `props` 传入，需要配合 `forwardRef` 才能将它转发到内部的 `DOM` 节点上，设计初衷是为了让开发者明确意识到 **正在暴露一个命令式接口**。

在 `React 19` 之后，函数组件的 `ref` 属性 **不再被特殊拦截**，它会被当作组件的 `props` 传入，而 `forwardRef` 的包装被证明是不必要的样板代码，**将在未来的版本中被废弃**。

**注意事项**

1. `useRef` 传入的初始值可以是任意类型，这个初始值 **在后续渲染中会被忽略**；
2. `ref` 对象是 **跨渲染稳定** 的，每次渲染时 `useRef` 返回的都是同一个对象；
3. `useRef` 会把传入的参数原样保存为初始值，不区分该参数是否为函数，即 **不支持惰性初始化**；
4. 组件本身应该是纯函数，对 `ref.current` 的读写操作应该放在 **事件处理函数或副作用** 中。

### useEffect

`useEffect` 用于执行 **副作用操作**（即渲染之外的操作），关联外部系统。

**调用示例**

`useEffect` 接收两个参数：一个 `setup` 函数和一个依赖数组。`setup` 函数可以 **返回一个 `cleanup` 函数**（可选），用于撤销它建立的任何连接或订阅。

```jsx
import { useState, useEffect } from "react";
import { createConnection } from "./chat";

function ChatRoom({ roomId }) {
  const [messages, setMessages] = useState([]);

  useEffect(() => {
    const connection = createConnection(roomId);
    connection.connect();

    connection.on("message", (msg) => {
      setMessages((prev) => [...prev, msg]);
    });

    return () => {
      connection.disconnect();
    };
  }, [roomId]);

  return <div>收到 {messages.length} 条消息</div>;
}
```

**运行原理**

`useEffect` 的执行过程为：

- 在组件挂载时执行一次 `setup` 函数；
- 当依赖数组发生变化时，先用旧的依赖值执行一次 `cleanup`，再用新的依赖值执行一次 `setup`；
- 在组件卸载时执行最后一次 `cleanup` 函数。

`setup` 和 `cleanup` 函数都会在浏览器 **绘制完成之后异步执行**，不会阻塞页面更新。

`setup` 必须是 **同步函数**，它的返回值要么是 `undefined`，要么是一个 `cleanup` 函数。`async` 函数会返回一个 `Promise`，不是 `useEffect` 预期的结果，正确的写法是在 `setup` 内部定义一个 `async` 函数并调用它：

```jsx
useEffect(() => {
  async function fetchData() {
    const res = await fetch(url);
    // ...
  }
  fetchData();
}, [url]);
```

或者写成 **匿名的自执行函数**：

```jsx
useEffect(() => {
  (async () => {
    const res = await fetch(url);
    // ...
  })();
}, [url]);
```

**注意事项**

1. `setup` 和 `cleanup` 函数不是跨渲染稳定的，**每次渲染都会新建**；
2. 对象和函数依赖容易导致 `useEffect` 过度执行，需要检查它们的引用是否稳定；
3. 在 `useEffect` 中直接发送请求时，快速切换依赖可能导致旧请求晚于新请求返回，并 **覆盖新数据**。

`useEffect` 中多个异步请求并发时，最终展示的结果 **取决于谁后返回**。这个问题的解决方式有两种：

在 `setup` 函数内部定义一个 **局部变量** `isActive`，并在清理函数中修改它的状态。异步函数和 `cleanup` 函数会 **捕获这个局部变量**：

```jsx
useEffect(() => {
  let isActive = true;

  (async () => {
    const res = await fetch(`/api/${id}`);
    const json = await res.json();
    if (isActive) {
      setData(json);
    }
  })();

  return () => {
    isActive = false;
  };
}, [id]);
```

{% note warning %}
函数在每次执行时都会 **创建一个新的函数作用域**，内部定义的局部变量在不同执行之间是 **互相隔离** 的。
{% endnote %}

`isActive` 可以避免数据被覆盖，但 **网络传输仍在继续**，只是结果被丢弃了。可以用 `AbortController`（**浏览器原生 API**）真正取消请求：

```jsx
useEffect(() => {
  const controller = new AbortController();
  const signal = controller.signal;

  (async () => {
    try {
      const res = await fetch(`/api/${id}`, { signal });
      const json = await res.json();
      setData(json);
    } catch (err) {
      // 主动取消的请求会抛出 abort 错误
      if (err.name !== "AbortError") {
        console.error(err);
      }
    }
  })();

  return () => controller.abort();
}, [id]);
```

### useLayoutEffect

`useLayoutEffect` 和 `useEffect` 唯一的区别在于 **执行时机**：`useLayoutEffect` 会在 `React` 修改 `DOM` 之后、浏览器完成绘制之前 **同步执行**，它会阻塞页面更新。

`useLayoutEffect` 的核心作用是在真实 `DOM` 修改完成后，**读取布局信息并再次修改 `DOM`，同时避免用户看到中间状态**。

{% note primary %}
在 `useLayoutEffect` 中修改状态时，`React` 会同步处理这次更新并 **重新渲染**，浏览器会 **跳过本次绘制**，等待新一轮 `DOM` 变更完成后再执行。
{% endnote %}

**调用示例**

`Tooltip` 需要知道自身高度（**读取真实 `DOM`**）才能判断应该显示在目标元素上方还是下方：

```jsx
import { useState, useRef, useLayoutEffect } from "react";

function Tooltip({ targetRect, children }) {
  const ref = useRef(null);
  const [tooltipHeight, setTooltipHeight] = useState(0);

  useLayoutEffect(() => {
    const { height } = ref.current.getBoundingClientRect();
    setTooltipHeight(height); // 测量后立刻更新，跳过本次绘制
  }, []);

  let top = targetRect.top - tooltipHeight;
  if (top < 0) {
    top = targetRect.bottom; // 上方空间不够，改到下方
  }

  return (
    <div ref={ref} style={{ position: "absolute", top, left: targetRect.left }}>
      {children}
    </div>
  );
}
```

**运行原理**

`React` 会在 `Commit` 阶段完成 `DOM` 更新之后，**同步调用** `useLayoutEffect`，此时 `DOM` 已经是最新的，可以读取准确的布局信息。

如果在 `useLayoutEffect` 中调用了 `setState`，`React` 会立即处理这次更新，并在 **同一个绘制周期内完成重新渲染**，用户不会看到页面的中间状态。

在当前代码执行完毕、**主线程空闲下来之后**，浏览器才会进行样式计算、布局和绘制。`useLayoutEffect` 触发的更新就是在 `DOM` 修改完成后、这个任务结束前的窗口期 **同步执行** 的。

{% note info %}
浏览器使用 **同一个主线程** 来运行页面上的 JavaScript 代码和生成样式计算、布局、绘制的指令，这些任务是互斥的，**同一时间只能执行其中一个**。
{% endnote %}

**注意事项**

1. 优先使用 `useEffect`，`useLayoutEffect` 会阻塞浏览器绘制，**过度使用会让应用变慢**；
2. `useLayoutEffect` 也有 `setup` 和可选的 `cleanup` 函数，执行顺序与 `useEffect` 一致，但它们都会被 **同步执行**。

### useMemo

`useMemo` 用于在多次渲染之间 **缓存计算结果**，它会 **保持引用稳定**：当依赖不变时，返回同一个值（包括对象、数组等），避免不必要的更新。

{% note info %}
`useMemo` 缓存的是值，不是函数。如果需要缓存函数，应该直接用 `useCallback`，两者本质上是等价的，`useCallback(fn, deps)` 相当于 `useMemo(() => fn, deps)`。
{% endnote %}

`useMemo` 的核心用途有两种：

1. 缓存复杂计算的结果；
2. 保持引用稳定。

**调用示例**

`useMemo` 接收一个计算函数 `fn` 和一个依赖数组 `deps`，返回 **计算函数的返回值**。

`useMemo` 可以用来 **缓存复杂计算的结果**：

```jsx
import { useMemo } from "react";

function TodoList({ todos, tab }) {
  const visibleTodos = useMemo(() => {
    return filterTodos(todos, tab);
  }, [todos, tab]); // 只有 todos 或 tab 变化时才会重新计算

  return <List items={visibleTodos} />;
}
```

`useMemo` 也可以用来 **保持引用稳定**，避免 `useEffect` 重复执行：

```jsx
import { useState, useMemo, useEffect } from "react";

function SearchResults({ query }) {
  const [results, setResults] = useState([]);
  const options = useMemo(() => ({ query, limit: 20 }), [query]);

  useEffect(() => {
    fetchResults(options).then(setResults);
  }, [options]); // options 的引用是稳定的

  return <List items={results} />;
}
```

**运行原理**

`React` 会在首次渲染时调用计算函数并把 **计算结果和依赖数组的快照** 保存到 `Fiber` 节点的 `memoizedState` 中（指向 `Hooks` 链表的头节点）。

后续渲染时，如果依赖数组中的每一项都与上次相同（浅比较），就直接从 `Hooks` 链表中读取缓存值，否则重新执行计算函数并更新缓存。

**注意事项**

1. 所有依赖数组的比较都是 **浅比较**，对于引用类型，比较的是内存地址；
2. `useMemo` 的代价是 **每次渲染都要比较依赖数组**，简单的计算不应该使用；
3. `useMemo` 可以用来缓存函数，但语义不够清晰，缓存函数应该直接用 `useCallback`。

### useCallback

`useCallback` 用于在多次渲染之间 **缓存函数定义**，它会 **保持引用稳定**：当依赖不变时，返回同一个函数定义，避免不必要的更新。`useCallback(fn, deps)` 等价于 `useMemo(() => fn, deps)`。

`useCallback` 的核心用途有两种：

1. 该函数被用作其他 `Hooks` 的依赖数组，需要保持稳定；
2. 该函数作为 `props` 传给被 `memo` 包裹的组件，希望在引用不变时跳过渲染。

**调用示例**

`useCallback` 接收一个函数 `fn` 和一个依赖数组 `deps`，返回 **该函数的一个缓存版本**：

```jsx
import { useState, useCallback, useEffect } from "react";

function Search({ keyword }) {
  const [results, setResults] = useState([]);

  const fetchResults = useCallback(async () => {
    const res = await fetch(`/api/search?q=${encodeURIComponent(keyword)}`);
    const json = await res.json();
    setResults(json);
  }, [keyword]);

  useEffect(() => {
    const timer = setTimeout(fetchResults, 300); // 300ms 的防抖
    return () => clearTimeout(timer);
  }, [fetchResults]);

  return <List items={results} />;
}
```

**运行原理**

`useCallback` 的缓存机制与 `useMemo` 相同。

**注意事项**

1. `useCallback` 和 `useMemo(() => fn, deps)` 都可以 **缓存异步函数**；
2. `useCallback` **不会阻止函数被创建**，`React` 只是在依赖不变时丢弃它并返回旧的缓存。

{% note info %}
`useMemo` 在依赖不变时虽然不会执行计算函数，但每次渲染仍然会创建它。
{% endnote %}

## 自定义 Hook

自定义 `Hook` 用于 **复用有状态的逻辑**，名称必须以 `use` 开头。自定义 `Hook` 内部可以调用其他 `Hooks` 函数，这是它与普通函数的核心区别。

**调用示例**

`useStorage` 是 `useState` 的持久化版本，实现了组件状态与 `Web Storage` 的双向绑定：

```typescript
import { useState, useEffect } from "react";

const useStorage = <T>(key: string, initialValue: T, storage: Storage) => {
  const [value, setValue] = useState<T>(() => {
    try {
      const item = storage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      console.error(`Error reading from storage: ${error}`);
      return initialValue;
    }
  });

  // 写入 WebStorage
  useEffect(() => {
    try {
      storage.setItem(key, JSON.stringify(value));
    } catch (error) {
      console.error(`Error writing to storage: ${error}`);
    }
  }, [value, key, storage]);

  // 跨标签页状态同步
  useEffect(() => {
    if (storage !== window.localStorage) return;

    const listener = (ev: StorageEvent) => {
      if (ev.key === key) {
        try {
          const newValue = ev.newValue ? JSON.parse(ev.newValue) : null;
          if (newValue !== null) {
            setValue(newValue);
          }
        } catch (error) {
          console.error(`Error parsing storage change: ${error}`);
        }
      }
    };

    window.addEventListener("storage", listener);
    return () => {
      window.removeEventListener("storage", listener);
    };
  }, [key]);

  return [value, setValue] as const;
};

export default useStorage;
```

**运行原理**

自定义 `Hook` 本身就是一个普通函数，真正保存状态的是它调用的内置 `Hooks`，`React` **不会为它创建特殊的运行时结构**。自定义 `Hook` 的语义是 **复用逻辑，而不是复用状态**（每次调用都会创建独立的状态）。

{% note info %}
自定义 `Hook` 只是把内置 `Hooks` 的调用打包成了一个函数，展开后仍然会 **按顺序对应到 `Hooks` 链表**。
{% endnote %}

---

{% series react %}
