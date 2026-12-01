# JavaScript 学习笔记

## 一、脚本怎么放进页面

```html

<script src="assets/main.js"></script>


<script src="assets/main.js" defer></script>
```


## 二、变量与类型

```js
const name = '汪元杰';     
let score = 0;              

const isRunning = false;     
const list = [1, 2, 3];      
const obj = { a: 1 };        

const text = `得分：${score}`;   
```

## 三、函数

```js
function add(a, b) { return a + b; }

const add2 = (a, b) => a + b;             
document.addEventListener('click', () => { 
  console.log('clicked');
});
```
。

## 四、操作 DOM

```js
const el = document.querySelector('#score');       
const all = document.querySelectorAll('.hole');     
all.forEach((h) => h.classList.add('x'));           

el.textContent = '10';                              
el.innerHTML = '<b>10</b>';                         
el.classList.add('is-up');                          
el.classList.toggle('is-open');                     
el.style.color = 'red';                             
```



## 五、事件

```js
btn.addEventListener('click', (e) => {
  console.log(e.target);            
});

board.addEventListener('click', (e) => {
  const hole = e.target.closest('.hole');
  if (!hole) return;
  // ...
});
```



## 六、定时器

```js
const id = setInterval(() => { 每秒 }, 1000);
clearInterval(id);

const t = setTimeout(() => { 只执行一次 }, 300);
clearTimeout(t);
```



```js
let state = { running: false };
function start() {
  clearTimers();                 
  state.running = true;
  // ...
}
function tick() {
  if (!state.running) return;    
  // ...
}
```


## 七、数组与随机

```js
[1, 2, 3].forEach((v) => console.log(v));
[1, 2, 3].map((v) => v * 2);        
[1, 2, 3].filter((v) => v > 1);     

const idx = Math.floor(Math.random() * 9);  
```



## 八、localStorage

```js
localStorage.setItem('best', 120);         
const best = Number(localStorage.getItem('best') || 0);  
```



## 九、待学习

- `async` / `await` 与 `fetch` 请求数据
- 模块化 `import` / `export`
- `IntersectionObserver`、`ResizeObserver` 的更多用法
