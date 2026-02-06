## 前言

开发中常需调整组件样式（间距、颜色等），会涉及样式覆盖与 CSS 变量。本文说明如何正确修改 SmartUI 组件样式。

---

## 一、组件结构说明

SmartUI 基于 Web Component，Ray 在编译时会为每个原生组件外层生成唯一的标签名，命名规则为：`{组件目录名}-{文件名}-{路径哈希}`，其中路径哈希是组件完整路径的 MD5 值（取前6位），用于确保不同来源的同名组件不会产生冲突。例如：

- 项目自定义组件：src/components/nav-bar/index → nav-bar-index-abc123
- npm 包组件：node_modules/@tuya-miniapp/smart-ui/dist/nav-bar/index → nav-bar-index-404ec1

所以SmartUI组件外层都有一个 **行内样式的标签**，可视为一个普通的行内 `view`。

以 NavBar 为例，在 Ray 上的 DOM 结构为：

<img width="1010" height="266" alt="image" src="https://github.com/user-attachments/assets/e8c47f93-cf77-4512-b466-691eeedb1634" />

```html
<nav-bar-index-404ec1>
  <!-- 组件内部内容 -->
  <view class="smart-nav-bar"> ... </view>
</nav-bar-index-404ec1>
```

**要点**：样式要生效，需作用到内部的 `view` 等节点，而非仅作用在外层组件标签上。

---

## 二、三种样式覆盖属性

除组件自带的 CSS 控制属性外，SmartUI 组件统一提供 **className**、**customClass**、**customStyle** 三个属性，用于样式覆盖。

### 2.1 className

**作用位置**：仅挂载在外层组件标签（如 `<nav-bar-index-404ec1>`）上，不直接作用到内部节点。

若只给该节点设样式（如背景色），内部看不到效果：

```jsx
<NavBar title="Smart UI 首页" className="myNavBar" />
```

```less
// app.less
.myNavBar {
  background-color: red; /* 无效：只作用在外层容器 */
}
```

<img width="851" height="139" alt="image" src="https://github.com/user-attachments/assets/8c1c85ca-992b-43c5-ac8d-a3abf68fa6f4" />

**正确用法**：在 `className` 对应的 class 下，写**子选择器**命中内部 class（如 `.smart-nav-bar`）：

```less
// app.less
.myNavBar {
  .smart-nav-bar {
    background-color: red;
  }
}
```

<img width="1067" height="383" alt="image" src="https://github.com/user-attachments/assets/b95147ef-9997-47dc-9b78-a94c4de107d0" />

**注意**：若在全局直接写 `.smart-nav-bar { ... }`，会因选择器权重低于组件内部样式而被覆盖，但是也不推荐用 `!important`，建议通过上述「父 class + 子 class」或后文 CSS 变量方式覆盖。

--- 

若使用 **CSS Modules**，内部 class 需用 `:global()` 包裹，否则会被编译成带 hash 的 class，无法命中组件内部：

```jsx
<NavBar title="Smart UI 首页" className={styles.myNavBar} />
```

```less
// index.module.less
.myNavBar {
  :global(.smart-nav-bar) {
    background-color: red;
  }
}
```

<img width="1068" height="358" alt="image" src="https://github.com/user-attachments/assets/8a17e236-7442-489d-80f5-492bc37c92a6" />

---

### 2.2 customClass

**作用位置**：组件内部预留的「自定义 class 位」，对应 DOM 上的 `custom-class`，一般挂在第一个内部根节点。传入的 class 会替换/合并到该位置。

```jsx
<View className={styles.container}>
  <NavBar title="Smart UI 首页" customClass={styles.myNavBar} />
</View>
```

```less
// index.module.less
.container {
  .myNavBar {
    background-color: red;
  }
}
```

<img width="1006" height="324" alt="image" src="https://github.com/user-attachments/assets/8c9aee68-7b6b-465e-9de1-bd1fd9e664bd" />

**注意**：

- DOM 上会仍显示 `custom-class`，实际样式已由传入的 class 生效，以最终渲染效果为准。
- 注入的 class 权重低于组件自身 class，单独写 `.myNavBar { background-color: red }` 可能被覆盖，可放在父级选择器下（如 `.container .myNavBar`）提高权重。

若去掉外层 `.container`，仅用 `customClass={styles.myNavBar}` 且全局只写 `.myNavBar`，会无法覆盖：

<img width="1055" height="360" alt="image" src="https://github.com/user-attachments/assets/620142b7-f21b-4385-9054-07e34f03e4ce" />

---

### 2.3 customStyle

**作用位置**：组件**内部根元素**的内联样式（不包含外层组件标签）。因小程序限制不能直接用 `style` 属性，故命名为 `customStyle`。

直接改内部根节点样式，无需关心 class 权重：

```jsx
<NavBar
  title="Smart UI 首页"
  customStyle={{
    backgroundColor: "red",
  }}
/>
```

<img width="1051" height="316" alt="image" src="https://github.com/user-attachments/assets/7e8c7122-4900-4e8a-b3e9-f5e9678d2878" />

适合快速微调单个组件的外观。

---

### 2.4 如何判断样式来源

调试时可根据选择器特征判断样式来自哪里：

| 来源                   | 选择器特征                              |
| ---------------------- | --------------------------------------- |
| SmartUI组件自身样式    | `.c-{随机串}-{组件 class}`              |
| 项目内全局 less        | `.{组件 class}`（无随机串）             |
| 项目内 CSS Module 覆盖 | `.{你的 class}__{随机串} .{组件 class}` |

<img width="313" height="90" alt="image" src="https://github.com/user-attachments/assets/702d3d1a-17b1-4050-9ebe-9216fe64552b" />  
<br/>
<img width="246" height="62" alt="image" src="https://github.com/user-attachments/assets/bdbbd05b-268c-451e-be92-f89584131d56" />  
<br/>
<img width="423" height="53" alt="image" src="https://github.com/user-attachments/assets/08cb66f5-54e3-4fb7-9ce4-9a90270ea3f8" />  

---

## 三、CSS 变量覆盖（推荐）

组件内部预留了丰富的 **CSS 变量**, SmartUI 是不会定义这些 CSS 变量的值的，只是预留的空引用，所以开发者可以轻松在任何位置覆盖他们，不受 class 隔离影响，**推荐优先使用**。

### 3.1 全局修改

在全局 less 或页面顶层样式中设置变量：

```less
// app.less
:root {
  --nav-bar-background-color: red;
}
```

<img width="1026" height="230" alt="image" src="https://github.com/user-attachments/assets/dc8fcf65-ce48-44e4-b948-f8226e1c45cc" />

### 3.2 局部修改

配合 `className`，在对应 class 下覆盖变量，只影响该实例：

```jsx
<NavBar title="Smart UI 首页" className="myNavBar" />
```

```less
// app.less
.myNavBar {
  --nav-bar-background-color: red;
}
```

CSS Module 中同样在 `className` 对应的 class 下写变量即可：

```jsx
<NavBar title="Smart UI 首页" className={styles.myNavBar} />
```

```less
// index.module.less
.myNavBar {
  --nav-bar-background-color: red;
}
```

### 3.3 配合 ConfigProvider

主题级配置可使用 ConfigProvider 的 `themeVars`：

```jsx
<ConfigProvider
  themeVars={{
    navBarBackgroundColor: "red",
  }}
>
  <NavBar title="Smart UI 首页" />
</ConfigProvider>
```

详细用法见：[ConfigProvider 组件最佳实践](https://github.com/Tuya-Community/miniapp-smart-ui/wiki/ConfigProvider-%E7%BB%84%E4%BB%B6%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5)
