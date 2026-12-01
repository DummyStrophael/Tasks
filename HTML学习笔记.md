# HTML 学习笔记
## 一、最小结构

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>页面标题（显示在标签页上）</title>
  <link rel="stylesheet" href="assets/style.css">
</head>
<body>
  <h1>页面上唯一的一级标题</h1>
  <p>正文。</p>
</body>
</html>
```

- `<!DOCTYPE html>`：告诉浏览器这是 HTML5，不写会进入"怪异模式"，盒模型会变。
- `<html lang="zh-CN">`：声明语言，影响读屏发音和浏览器翻译提示。
- `<head>` 里装的是给浏览器看的东西（编码、标题、样式、图标），`<body>` 里才是给人看的。
- `<meta charset="UTF-8">` 必须写在 `<head>` 最前面，否则中文可能变乱码。
- `<meta name="viewport">` 是手机适配的前提，不写手机上会按 980px 缩放着显示。

## 二、常用标签

| 标签 | 用途 | 备注 |
| --- | --- | --- |
| `h1`–`h6` | 标题 | 按层级用，一页只一个 `h1` |
| `p` | 段落 | 不要用 `<br>` 手动换行排版 |
| `a` | 链接 | `href` 必填，跳页用 |
| `button` | 按钮 | 触发 JS 动作用 |
| `img` | 图片 | `src` + `alt` 必填 |
| `ul` / `ol` / `li` | 列表 | 导航、菜单本质上都是列表 |
| `div` / `span` | 无语义容器 | 没有更好的选择时才用 |
| `strong` / `em` | 强调 | 语义上的重点，不是"加粗工具" |
| `code` / `pre` | 代码 | `pre` 保留空白 |

## 三、属性

- class：可以重复，用来挂样式（.card）。
- id：必须唯一，用来做锚点（#notes）和 JS 查找（querySelector('#notes')）。
- data-*：自定义数据，如 data-tab="css"，JS 里用 element.dataset.tab 读。

- alt：图片的描述，图片加载失败时显示，读屏软件靠它念出来。

## 四、表单

```html
<label for="email">邮箱</label>
<input id="email" name="email" type="email" placeholder="you@example.com" required>
```

- `label` 的 `for` 要等于 `input` 的 `id`，点文字也能聚焦输入框。
- `type` 决定键盘和校验：`text` / `email` / `password` / `number` / `checkbox` / `radio` / `range` / `date`。
- 表单提交默认会刷新页面，用 JS 接管时要 `e.preventDefault()`。

## 五、踩的坑

1. <img> 只写 src不写 alt，检查工具会报无障碍问题。
2. 用 `div onclick>当按钮：鼠标能点，键盘按不了。应该直接用 <button>。
3. 路径写错：assets/style.css 是相对当前 HTML 文件的路径，少一层或多一层都 404。
4. 中文乱码：<meta charset> 没写或写在了 <title> 后面。
5. 把 <br> 当排版工具

## 六、接下来要学习的

- <picture>与响应式图片
- <dialog> 原生弹窗
- 结构化数据（JSON-LD）
