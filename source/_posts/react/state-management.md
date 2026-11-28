---
title: 状态管理
date: 2026-11-15
updated: 2026-11-15
top_img: /img/series/react.jpg
cover: /img/covers/react/state-management.jpg
series: react
categories:
  - React
---

## 基本概念

`React` 的全局状态管理本质是解决 **跨组件共享数据** 的问题。

当多个 **不相邻的组件** 需要读取或修改同一份数据时，如果用 `props` 逐层传递，代码会变得非常脆弱且难以维护。全局状态管理的目标就是把这部分 **共享数据** 抽离出来，放在一个集中的地方，让任何组件都能直接访问和更新。

在众多状态管理方案中，`React` 原生的 `Context API` 和轻量级的 `Zustand` 是两个常见的选择：前者是 `React` **内置的透传机制**，后者是专注于高效更新的 **外部状态库**。

## Context API

### 实现原理

利用 `Context API` 实现 **全局状态管理**，核心逻辑是把 **状态和修改状态的方法** 一并放到 `Provider` 组件的 `value` 中，提供给其他组件。

可以把 `useState` 返回的 `state` 和 `set` 函数放到 `value` 中，例如：

```jsx
import { createContext, useState } from "react";

const ThemeContext = createContext(null);

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export { ThemeContext, ThemeProvider };
```

在根组件中挂载 `Provider`：

```jsx
function App() {
  return (
    <ThemeProvider>
      <ToggleButton />
    </ThemeProvider>
  );
}
```

在其他组件中消费 `Context`：

```jsx
function ToggleButton() {
  const { theme, setTheme } = useContext(ThemeContext);
  return (
    <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>
      {theme}
    </button>
  );
}
```

{% note warning %}
`ThemeProvider` 会在 **父组件带动它重新渲染** 时创建一个新的 `value`，导致所有调用 `useContext` 的组件都重新渲染，即使 `theme` 没有改变。
{% endnote %}

`useState` 返回的 `state` 可以是一个对象，拥有多个不同类型的字段，但更新时需要写为 `setState(prev => ({ ...prev, theme: 'dark' }))`，**一旦写错就会覆盖所有其他字段**。可以通过 `useReducer` 把分散的更新逻辑收敛成一个 `reducer` 函数，更新时只需要写对应的字段，例如 `dispatch({ theme: 'dark' })`。

### 示例代码

通过 `useReducer` 和 `Context API` 实现的全局状态管理：

```tsx
import React, { createContext, useReducer } from "react";

interface IExamState {}

type TExamContext = {
  state: IExamState;
  dispatch: React.Dispatch<Record<string, any>> | null;
};

const DEFAULT_STATE = {};

const ExamContext = createContext<TExamContext>({
  state: DEFAULT_STATE,
  dispatch: null,
});

const ExamReducer = (prevState: IExamState, update: Partial<IExamState>) => {
  return { ...prevState, ...update };
};

const ExamProvider = ({ children }: { children: React.ReactNode }) => {
  const [state, dispatch] = useReducer(ExamReducer, DEFAULT_STATE);

  return (
    <ExamContext.Provider value={{ state, dispatch }}>
      {children}
    </ExamContext.Provider>
  );
};

export { ExamContext, ExamProvider };
```

### 注意事项

只要 `Provider` 的 `value` 引用发生变化，所有调用 `useContext` 的组件都会重新渲染。如果把频繁更新的业务状态（例如表单输入）放进 `Context`，就会导致所有的消费者被高频刷新。`Context API` 适用于 **中小型应用或状态更新不频繁** 的场景，应用规模增长后其维护成本和渲染代价会上升。

{% note info %}
`Context API` 适合稳定依赖的传递，不适合 **承载高频变化的全局业务状态**。
{% endnote %}

## Zustand

### 基本用法

`Zustand` 是一个轻量且可扩展的 `React` 状态管理库，它的核心设计理念是 **极简 API、无样板代码**，旨在解决 `Redux` 等方案的繁琐问题，同时保持足够的灵活性和性能。

{% note info %}
`Zustand` 的状态管理本身并不绑定 `React`，`React` 只是它最主要的使用场景。
{% endnote %}

`Zustand` 的 `create` 函数用于创建一个与 `React` 绑定的 `Store`，它接收一个 **状态创建函数**（定义了状态的初始值和所有更新逻辑）作为参数，返回一个自定义 `Hook`：

```jsx
import { create } from "zustand";

const useBearStore = create((set) => ({
  bears: 0,
  increasePopulation: () => set((state) => ({ bears: state.bears + 1 })),
  removeAllBears: () => set({ bears: 0 }),
}));
```

{% note info %}
`create` 函数返回一个 `React Hook`，它必须在组件顶层调用，但 `Zustand` 也提供了 **不依赖 `React` 的 API**，例如 `createStore`。
{% endnote %}

`set` 函数用于更新 `Store` 的状态，并在更新后通知订阅的组件重新渲染。

可以在组件中直接使用 `useBearStore.setState(...)` 来更新状态，但这样会破坏 `Store` 的封装性，最佳实践是让组件只调用 `Action`，在 `Store` 内部 **统一处理状态更新**。

{% note info %}
`Action` 是定义在 `Store` 里的普通函数，内部调用了 `Zustand` 注入的 `set` 函数来修改状态。
{% endnote %}

`set` 函数的结构为 `set(partial, replace?)`：

- `partial` 是 **要更新的部分状态**，`set` 函数默认会 **浅合并状态**，无需手动展开整个 `State`。`partial` 可以直接传入一个对象，例如 `set({ bears: 10 })`；如果需要 **基于上一次的状态进行计算**，可以传入一个函数，例如 `set((state) => ({ bears: state.bears + 1 }))`；
- `replace` 是可选的，默认值为 `false`。传 `true` 时 `set` 函数会 **整体替换状态**，而不是浅合并。

{% note warning %}
浅拷贝会复制第一层的引用，**不会导致深层字段丢失**。浅拷贝只复制第一层，**深层对象共享引用**；深拷贝会递归复制每一层，**深层对象是全新的**。
{% endnote %}

`useBearStore` 的结构为 `useBearStore(selector?, equalityFn?)`，它会返回 `selector` 的结果：

- `selector` 是一个 **返回选中状态** 的函数，例如 `(state) => state.bears`，不传则返回整个 `state`；
- `equalityFn` 是一个 **比较函数**，用于判断 `selector` 前后两次的返回值是否相同，默认是 `Object.is`，比较两个状态的值或引用地址是否相等。

`Zustand` 会在当前 `Store` 的状态发生变化时通知 **所有订阅它的组件**，组件内部通过 `equalityFn` 函数判断 `selector` 函数前后两次的返回值是否相等，以此来决定是否重新渲染：

```jsx
function BearCounter() {
  const bears = useBearStore((state) => state.bears);
  return <h1>{bears} 只熊在这里...</h1>;
}

function Controls() {
  const increasePopulation = useBearStore((state) => state.increasePopulation);
  return <button onClick={increasePopulation}>增加一只</button>;
}
```

{% note info %}
`State` 是数据本身，`Store` 是管理这份数据的容器。
{% endnote %}

状态创建函数的参数是由 `Zustand` 注入的 `set` 函数（等效于 `useBearStore.setState`）和 `get` 函数（等效于 `useBearStore.getState`），返回值是整个 `State` 对象。

`get` 函数没有参数，调用时会返回最新的完整 `State` 对象：

```jsx
import { create } from "zustand";

const useUserStore = create((set, get) => ({
  user: null,
  isLoading: false,

  fetchUser: async (id) => {
    set({ isLoading: true });

    const res = await fetch(`/api/user/${id}`);
    const data = await res.json();

    if (get().isLoading) {
      set({ user: data, isLoading: false });
    }
  },
}));
```

`set({ bears: get().bears + 1 })` 等价于 `set((state) => ({ bears: state.bears + 1 }))`，两者都能拿到最新值，但 `set(fn)` 的回调必须返回新状态（或返回原 `state` 跳过渲染），而 `get()` 可以在状态更新函数的外部调用，**读取和更新是解耦的**。

### 示例代码

在 `TypeScript` 中调用 `Zustand` 的 `create` 函数时，通常会使用 `create<T>()(...)` 的柯里化写法（多了一层空调用），**让类型推断能正确穿过中间件**：

```tsx
import { create } from "zustand";

interface CounterState {
  count: number;
  loading: boolean;
  increment: (by?: number) => void;
  fetchCount: () => Promise<void>;
}

export const useCounterStore = create<CounterState>()((set, get) => ({
  count: 0,
  loading: false,

  increment: (by = 1) => set((s) => ({ count: s.count + by })),

  fetchCount: async () => {
    set({ loading: true });
    await new Promise((r) => setTimeout(r, 500));
    set({ count: get().count + 10, loading: false });
  },
}));
```

### 注意事项

当 `selector` 函数返回的是一个对象时（例如 `useBearStore((s) => ({ bears: s.bears, food: s.food }))`），每次 `State` 更新后，`selector` 都会重新执行并返回一个 **新的引用地址**，导致 `equalityFn` 函数判断为不相等，从而触发组件重新渲染。

可以把 `selector` 拆分成多个 **单字段的选择器**：

```jsx
const bears = useBearStore((s) => s.bears);
const food = useBearStore((s) => s.food);
```

也可以用 `useShallow` 包裹 `selector`：

```jsx
import { useShallow } from "zustand/react/shallow";

const { bears, food } = useBearStore(
  useShallow((s) => ({ bears: s.bears, food: s.food })),
);
```

`useShallow` 会浅比较返回对象的第一层字段，如果所有字段都没变，就跳过重新渲染，适用于对象字段是 **基本类型或稳定引用** 的场景。

---

{% series react %}
