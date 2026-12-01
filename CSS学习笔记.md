# CSS 学习笔记

> 汪元杰 · 202621092034

## 一、三种引入方式

```html
<!-- 1. 外链（推荐） -->
<link rel="stylesheet" href="assets/style.css">
```

```html
<!-- 2. 页内 -->
<style> h1 { color: red; } </style>
```

```html

<h1 style="color: red">标题</h1>


## 二、选择器与优先级

```css
h1 { }                 
.card { }              
#notes { }             
.nav a:hover { }       
.card::before { }      
```



## 三、盒模型

```
margin  |  外边距（盒子之间）
border  |  边框
padding |  内边距（内容到边框）
content |  内容
```

```css
* { box-sizing: border-box; }
```


**居中**：

```css
/* 水平居中 */
.box { margin: 0 auto; }
/* Flex 居中 */
.box { display: flex; align-items: center; justify-content: center; }
/* Grid 居中 */
.box { display: grid; place-items: center; }
```

## 四、布局

### Flex

```css
.row {
  display: flex;
  justify-content: space-between;  
  align-items: center;             
  gap: 12px;                      
  flex-wrap: wrap;                
}
```

### Grid

```css
.board {
  display: grid;
  grid-template-columns: repeat(3, 1fr); 
  gap: 14px;
}
```

1fr 是"剩下的空间按份分"。repeat(3, 1fr) 等于 1fr 1fr 1fr`。
aspect-ratio: 1 / 1 可以让格子永远是正方形，配合 1fr 做自适应棋盘特别好用。

**选哪个**：一行或一列的排列用 Flex；需要同时控制行和列（棋盘、卡片墙）用 Grid。

## 五、定位

| 值 | 参照 | 常见用途 |
| --- | --- | --- |
| static | 默认 | 什么都不做 |
| relative | 自己原来的位置 | 当 absolute子元素的参照 |
| absolute | 最近的定位祖先 | 角标、浮层 |
| fixed | 视口 | 右下角"回到顶部" |
| sticky | 滚动到阈值后吸附 | 吸顶导航 |



## 六、变量与主题

```css
:root {
  --bg: #0a0f1e;
  --accent: #5eead4;
  --radius: 18px;
}

html[data-theme="light"] {
  --bg: #f4f6fb;
  --accent: #0d9488;
}

body { background: var(--bg); color: var(--accent); }
```


## 七、响应式

```css
h1 { font-size: clamp(34px, 6.4vw, 62px); }   

@media (max-width: 820px) {
  .nav__links { display: none; }   
}
```


## 八、动画

```css
.btn { transition: transform 0.18s ease; }       
.btn:hover { transform: translateY(-2px); }

@keyframes blink { 50% { opacity: 0; } }        
.caret { animation: blink 1s steps(1) infinite; }
```

## 九、新特性与兜底

```css
.card { border-color: var(--accent); }                              
.card { border-color: color-mix(in srgb, var(--accent) 45%, black); } 
```


## 十、待学习

- `container` 容器查询
- `:has()` 父选择器
- CSS 变量做主题切换时的过渡动画（`color-mix` + `transition`）
### 参考菜鸟教程 :https://www.runoob.com/
