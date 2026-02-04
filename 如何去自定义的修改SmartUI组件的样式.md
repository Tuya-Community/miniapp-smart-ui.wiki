## 1. 前言
在项目开发时，难免我们需要去修改一个组件的样式，比如修改他的间距，颜色，这个时候就会涉及到样式的覆盖，SmartUI CSS 变量的使用等，本篇文章就详细讲解一下 如何去修改一个SmartUI 组件的样式

## 2. 组件的结构

所有 SmartUI 的组件在外层都会包裹一层 `display: inline;` 的容器, 容器的标签是：`{组件名称}-index-{随机数}`，你可以理解为一个行内的普通 view 标签，这是Web Component的特性，以 NavBar 组件为例：

<img width="1010" height="266" alt="image" src="https://github.com/user-attachments/assets/e8c47f93-cf77-4512-b466-691eeedb1634" />

其在 Ray 上的 dom 的表现是：

```html
<nav-bar-index-404ec1>
  <!-- 实际的组件内部元素 -->
  <view class="smart-nav-bar">
  ...
  </view>
</nav-bar-index-404ec1>
```

## 3. 属性覆盖

除去组件本身特殊暴露的 CSS 控制属性外，所有SmartUI 的组件都会暴露 className、customClass、customStyle这四个属性，下面依次讲解：

### 3.1. className

className 只会挂载在组件外层的容器上，并不会作用到实际的组件内部标签上。例如在 NavBar 组件上绑定 className：
```jsx
<NavBar title="Smart UI 首页" className="myNavBar" />
```
app.less
```css
.myNavBar {
  background-color: red;
}
```

实际在 dom 上的效果如下，发现 className 只是挂载在了组件外层的容器 `<nav-bar-index-404ec1>` 上，所以直接修改这个节点的样式并不会实际改变组件内部的样式，就连一个背景色也不会有任何效果：  
<img width="851" height="139" alt="image" src="https://github.com/user-attachments/assets/8c1c85ca-992b-43c5-ac8d-a3abf68fa6f4" />

---

如果此时想覆盖和修改内部元素的样式只需要在这个 class 内在书写下层的样式即可：

```jsx
<NavBar title="Smart UI 首页" className="myNavBar" />
```

app.less
```css
.myNavBar {
  .smart-nav-bar {
    background-color: red;
  }
}
```

如下 `.myNavBar .smart-nav-bar` 已经成功作用到了组件内部的节点，并成功覆盖了组件默认的 `background-color`   

<img width="1067" height="383" alt="image" src="https://github.com/user-attachments/assets/b95147ef-9997-47dc-9b78-a94c4de107d0" />

---

那如果直接在 app.less 里 修改 `.smart-nav-bar` 可以生效吗，我们来试试:

```jsx
<NavBar title="Smart UI 首页" />
```
app.less
```css
.smart-nav-bar {
  background-color: red;
}
```
如下会发现如果直接设置会因为 `css` 权重不足导致被组件内部的 css 给覆盖了，除非使用 `!important(不推荐)` 或者是修改 组件内部 `class` 未设置的属性
<img width="992" height="389" alt="image" src="https://github.com/user-attachments/assets/a2e5346d-3174-4da2-bd31-3a511e2dcfc9" />

---

如果是在 `CSS module` 内设置内部元素的样式需要配合 `:global` 选择器，防止被 `CSS module` 生成样式隔离，导致书写的下级 class 实际并不会作用到组件内部的 class

```jsx
<NavBar title="Smart UI 首页" className={styles.myNavBar} />
```

index.module.less
```css
.myNavBar {
  :global(.smart-nav-bar) {
    background-color: red;
  }
}
```
<img width="1068" height="358" alt="image" src="https://github.com/user-attachments/assets/8a17e236-7442-489d-80f5-492bc37c92a6" />

### 3.2. customClass

customClass 是 SmartUI 组件自身为开发者预留的 class 覆盖位，点开随便一个组件，从根节点往下找，一般会在第一个组件内部元素上的 class 出现 `custom-class` 属性，这就是传入 customClass 属性后实际 class 会作用在的位置。  
  
<img width="581" height="156" alt="image" src="https://github.com/user-attachments/assets/db991062-e047-47d7-b746-8f67e3f3a3aa" />

---

书写一个简单demo:

```jsx
<View className={styles.container}>
  <NavBar title="Smart UI 首页" customClass={styles.myNavBar} />
</View>
```
index.module.less
```css
.container {
  position: relative;
  .myNavBar {
    background-color: red;
  }
}
```
发现 myNavBar 的 css 属性会直接作用到 NavBar 同级的 dom 上，也就是预留 `custom-class` 的位置，你可以理解为替换 `custom-class` 为我们传入的 class。    
但是从 IDE 的编辑器内查看 `custom-class` 的替换并不会体现在 dom 的节点信息上，只能从 CSS 属性上看出替换，这里很容易被误认为你的属性设置没有生效。  

<img width="1006" height="324" alt="image" src="https://github.com/user-attachments/assets/8c9aee68-7b6b-465e-9de1-bd1fd9e664bd" />

---

需要注意的是外部通过 `custom-class` 注入的 class 在同级下的权重会低于组件本身的 class，上面的例子如果把外层的 .container 去除就会导致 `background-color` 无法覆盖：  
```jsx
<NavBar title="Smart UI 首页" customClass={styles.myNavBar} />
```
index.module.less
```css
.myNavBar {
  background-color: red;
}
```
<img width="1055" height="360" alt="image" src="https://github.com/user-attachments/assets/620142b7-f21b-4385-9054-07e34f03e4ce" />

### 3.3. customStyle

customStyle 属性可以理解为组件根元素（不包括外层的Web Component包裹节点）的 style属性，因为受原生小程序限制，无法设置属性为 style，所以统一叫 customStyle。  
```
<NavBar
  title="Smart UI 首页"
  customStyle={{
    backgroundColor: 'red',
  }}
/>
```
<img width="1051" height="316" alt="image" src="https://github.com/user-attachments/assets/7e8c7122-4900-4e8a-b3e9-f5e9678d2878" />  

这也是一种透过外层容器节点直接修改组件内部元素的好方法！

### 3.4. 判断覆盖 CSS 来自哪里

组件自身样式  
<img width="313" height="90" alt="image" src="https://github.com/user-attachments/assets/702d3d1a-17b1-4050-9ebe-9216fe64552b" />  
CSS module    
<img width="423" height="53" alt="image" src="https://github.com/user-attachments/assets/08cb66f5-54e3-4fb7-9ce4-9a90270ea3f8" />  
less  
<img width="246" height="62" alt="image" src="https://github.com/user-attachments/assets/bdbbd05b-268c-451e-be92-f89584131d56" />  

如上可以发现规律，后续发现不知名的样式不知道来自哪里可以通过下面方式判断:
* 组件自身样式：`.c-{随机字符串}-{组件class}`
* less 全局覆盖（无随机字符串）：`.{组件class}`
* CSS module 局部覆盖: `.{局部覆盖外层class}__{随机字符串} .{组件class} `

## 4. CSS 变量覆盖（推荐）

当然最推荐的还是结合 CSS 变量覆盖使用，组件内部提供了丰富的预留 CSS 变量，其不会受 class 的样式隔离影响，可以直接命中对应的属性

### 4.1. 全局修改

直接在 less 或者 某些组件的上层 less 内设置 CSS 变量的值，其可以直接修改对应组件的CSS属性：  

```app.less
:root {
  --nav-bar-background-color: red;
}
```

<img width="1026" height="230" alt="image" src="https://github.com/user-attachments/assets/dc8fcf65-ce48-44e4-b948-f8226e1c45cc" />


### 4.2. 局部修改

局部修改建议搭配 className 使用，直接绑定对应的 class 然后在 class 下定制 CSS 变量的值即可

```jsx
<NavBar title="Smart UI 首页" className="myNavBar" />
```
app.less
```css
.myNavBar {
  --nav-bar-background-color: red;
}
```

---

在 CSS module 下也是如此

```jsx
<NavBar title="Smart UI 首页" className={styles.myNavBar} />
```
index.module.less
```css
.myNavBar {
  --nav-bar-background-color: red;
}
```

--- 
也可以配合 ConfigProvider 使用：

```jsx
<ConfigProvider
  themeVars={{
    navBarBackgroundColor: 'red',
  }}
>
  <NavBar title="Smart UI 首页" />
</ConfigProvider>
```

详细的使用可以参考: [ConfigProvider 组件最佳实践](https://github.com/Tuya-Community/miniapp-smart-ui/wiki/ConfigProvider-%E7%BB%84%E4%BB%B6%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5)





