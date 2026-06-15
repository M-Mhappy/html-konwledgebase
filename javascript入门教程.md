# 🚀 JavaScript 入门教程

> 覆盖 22 个核心知识点 · 附代码示例 · 小白友好的第一份 JS 指南 | 更新时间：2026年6月

---

## 目录

1. [基础语法](#1-基础语法)
   - [1.1 变量声明 — let / const](#11-变量声明--let--const)
   - [1.2 基本数据类型](#12-基本数据类型)
   - [1.3 字符串常用操作](#13-字符串常用操作)
   - [1.4 模板字符串（反引号）](#14-模板字符串反引号)
   - [1.5 运算符](#15-运算符)
   - [1.6 if / else 条件判断](#16-if--else-条件判断)
   - [1.7 三元运算符 ? :](#17-三元运算符--)
   - [1.8 switch 多分支](#18-switch-多分支)
2. [数据容器](#2-数据容器)
   - [2.1 数组 — 有序列表](#21-数组--有序列表)
   - [2.2 数组遍历与变换](#22-数组遍历与变换)
   - [2.3 对象 — 键值对集合](#23-对象--键值对集合)
3. [函数与流程](#3-函数与流程)
   - [3.1 函数声明](#31-函数声明)
   - [3.2 箭头函数 =>](#32-箭头函数-)
   - [3.3 循环 — for / while](#33-循环--for--while)
4. [浏览器与交互](#4-浏览器与交互)
   - [4.1 DOM 操作 — 修改网页内容](#41-dom-操作--修改网页内容)
   - [4.2 事件处理 — 让页面动起来](#42-事件处理--让页面动起来)
   - [4.3 定时器 — setTimeout / setInterval](#43-定时器--settimeout--setinterval)
5. [实用工具](#5-实用工具)
   - [5.1 Math 对象 — 数学运算](#51-math-对象--数学运算)
   - [5.2 JSON — 数据交换格式](#52-json--数据交换格式)
   - [5.3 解构赋值 — 快速取值](#53-解构赋值--快速取值)
   - [5.4 展开运算符 ...](#54-展开运算符-)
   - [5.5 异常处理 try / catch](#55-异常处理-try--catch)
6. [下一步建议](#6-下一步建议)

---

## 1. 基础语法

### 1.1 变量声明 — `let` / `const`

`let` 用于可变的量，`const` 用于不可变的量（常量）。老式的 `var` 已不推荐，建议只用 `let` 和 `const`。

```javascript
let name = "小明";
name = "小红";       // ✅ let 可以重新赋值

const pi = 3.14;
pi = 3;              // ❌ const 不能重新赋值
```

### 1.2 基本数据类型

JavaScript 中值有几种常见类型：数字、字符串、布尔、空值、未定义。

```javascript
const age      = 25;               // 🔢 数字 (Number)
const price    = 19.9;             // 🔢 浮点数也是 Number
const greeting = "你好";           // 🔤 字符串 (String)
const isOk     = true;             // ✅ 布尔 (Boolean)
const empty    = null;             // 🚫 空 (null)
let notSet;                        // ❓ 未定义 (undefined)

console.log(typeof age);           // → "number"
```

### 1.3 字符串常用操作

拼接、长度、大小写转换、包含判断……字符串是开发中最常用的类型之一。

```javascript
const s = "Hello World";
s.length;                 // → 11
s.toUpperCase();          // → "HELLO WORLD"
s.toLowerCase();          // → "hello world"
s.includes("World");      // → true
s.slice(0, 5);            // → "Hello"
"你好" + " " + "JS";     // → "你好 JS"
```

### 1.4 模板字符串（反引号）

用反引号 `` ` `` 包裹，支持换行和内嵌表达式 `${}`，比加号拼接更清爽。

```javascript
const name = "小明";
const age  = 18;

const msg = `我叫 ${name}，今年 ${age} 岁。`;
// → "我叫 小明，今年 18 岁。"

// 支持换行
const html = `
  <div>
    <h2>${name}</h2>
  </div>
`;
```

### 1.5 运算符

算术 `+ - * / %`、比较 `=== !== > <`、逻辑 `&& || !`。

> ⚠️ **重点**：永远用 `===` 而非 `==`，它不会自动转换类型。

```javascript
// 算术
10 + 3   // → 13
10 % 3   // → 1（取余）

// 比较（=== 是严格相等）
"5" === 5  // → false（类型不同）
"5" == 5   // → true（不推荐，会类型转换）

// 逻辑
true && false  // → false
true || false  // → true
!true          // → false
```

### 1.6 `if / else` 条件判断

根据条件执行不同代码块，是程序做「决策」的基础。

```javascript
const score = 85;

if (score >= 90) {
  console.log("优秀");
} else if (score >= 60) {
  console.log("及格");
} else {
  console.log("不及格");
}
// → "及格"
```

### 1.7 三元运算符 `? :`

`条件 ? 值1 : 值2` —— 简洁版 if/else，适合简单的二选一赋值。

```javascript
const age = 20;
const msg = age >= 18 ? "已成年" : "未成年";
// → "已成年"
```

### 1.8 `switch` 多分支

当有多个固定值需要判断时，`switch` 比一堆 `if/else` 更清晰。

```javascript
const day = 3;
let dayName;

switch (day) {
  case 1: dayName = "周一"; break;
  case 2: dayName = "周二"; break;
  case 3: dayName = "周三"; break;
  default:  dayName = "未知";
}
// → "周三"
```

---

## 2. 数据容器

### 2.1 数组 — 有序列表

用 `[]` 创建，从下标 0 开始访问。可放不同类型的数据。

```javascript
const fruits = ["苹果", "香蕉", "橘子"];
fruits[0];               // → "苹果"
fruits.length;           // → 3
fruits.push("葡萄");     // 末尾添加
fruits.pop();            // 删除末尾
fruits.indexOf("香蕉");  // → 1
```

### 2.2 数组遍历与变换

`forEach` 遍历、`map` 映射、`filter` 过滤——日常开发最常用的三个方法。

```javascript
const nums = [1, 2, 3, 4];

// forEach — 遍历
nums.forEach(n => console.log(n));

// map — 每个元素做变换，返回新数组
const doubled = nums.map(n => n * 2);
// → [2, 4, 6, 8]

// filter — 过滤出符合条件的元素
const evens = nums.filter(n => n % 2 === 0);
// → [2, 4]
```

### 2.3 对象 — 键值对集合

用 `{}` 创建，通过 `.` 或 `["key"]` 访问属性。适合描述「一个事物」的多个特征。

```javascript
const user = {
  name: "小明",
  age:  18,
  isStudent: true
};

user.name;               // → "小明"
user["age"];             // → 18
user.city = "北京";      // 新增属性

// 对象数组 — 非常常见
const users = [
  { name: "小明", age: 18 },
  { name: "小红", age: 20 }
];
```

---

## 3. 函数与流程

### 3.1 函数声明

函数是可复用的代码块。用 `function` 关键字定义，通过 `return` 返回值。

```javascript
// 定义
function add(a, b) {
  return a + b;
}

// 调用
const result = add(3, 5);   // → 8

// 不写 return 返回 undefined
function sayHi(name) {
  console.log(`你好，${name}！`);
}
```

### 3.2 箭头函数 `=>`

更简洁的函数写法。如果只有一行且一个返回值，可以省略 `{}` 和 `return`。

```javascript
// 完整写法
const add = (a, b) => { return a + b; };

// 简写（一个表达式时自动 return）
const add2 = (a, b) => a + b;

// 一个参数可省略括号
const double = n => n * 2;

// 无参数要写括号
const hello = () => console.log("Hello!");
```

### 3.3 循环 — `for` / `while`

重复执行代码。遍历数组最常用 `for...of`，传统 `for` 用于需要索引的场景。

```javascript
// for 传统
for (let i = 0; i < 5; i++) {
  console.log(i);   // 0, 1, 2, 3, 4
}

// for...of（遍历数组）⭐ 推荐
const colors = ["红", "绿", "蓝"];
for (const color of colors) {
  console.log(color);
}

// while
let count = 0;
while (count < 3) {
  count++;
}
```

---

## 4. 浏览器与交互

> 💡 以下内容仅在浏览器环境中可用（Node.js 中无 `document` 对象）。

### 4.1 DOM 操作 — 修改网页内容

`document.querySelector` 是最常用的获取元素方法。拿到元素后可以改内容、改样式。

```javascript
// 获取元素
const title = document.querySelector("h1");
const btn   = document.querySelector("#myBtn");
const items = document.querySelectorAll(".item");

// 修改内容
title.textContent = "新标题";
title.innerHTML    = "<em>新标题</em>";

// 修改样式
title.style.color = "red";
title.classList.add("highlight");
```

### 4.2 事件处理 — 让页面动起来

用 `addEventListener` 监听用户的点击、输入等操作，执行对应的函数。

```javascript
const btn = document.querySelector("#btn");

btn.addEventListener("click", () => {
  console.log("按钮被点击了！");
});

// 常见事件：click / input / submit / mouseover / keydown
const input = document.querySelector("input");
input.addEventListener("input", (e) => {
  console.log(`当前输入：${e.target.value}`);
});
```

### 4.3 定时器 — `setTimeout` / `setInterval`

`setTimeout` 延迟执行一次，`setInterval` 每隔一段时间重复执行。

```javascript
// 2 秒后执行一次
setTimeout(() => {
  alert("时间到！");
}, 2000);

// 每隔 1 秒执行一次
const timer = setInterval(() => {
  console.log("tick");
}, 1000);

// 停止计时器
clearInterval(timer);
```

---

## 5. 实用工具

### 5.1 Math 对象 — 数学运算

生成随机数、取整、求最大/最小值等常用数学功能。

```javascript
Math.random();            // 0~1 之间的随机小数
Math.floor(3.9);          // → 3（向下取整）
Math.round(3.5);          // → 4（四舍五入）
Math.max(1, 5, 3);        // → 5
Math.min(1, 5, 3);        // → 1

// 生成 1~100 的随机整数
const r = Math.floor(Math.random() * 100) + 1;
```

### 5.2 JSON — 数据交换格式

前后端通信、本地存储都离不开 JSON。`stringify` 把对象变字符串，`parse` 把字符串变回对象。

```javascript
const user = { name: "小明", age: 18 };

// 对象 → JSON 字符串
const jsonStr = JSON.stringify(user);
// → '{"name":"小明","age":18}'

// JSON 字符串 → 对象
const obj = JSON.parse(jsonStr);
// → { name: "小明", age: 18 }
```

### 5.3 解构赋值 — 快速取值

从数组或对象中「拆包」取出值，一次性赋给多个变量。代码更简洁。

```javascript
// 对象解构
const user = { name: "小明", age: 18, city: "北京" };
const { name, age } = user;
// name → "小明", age → 18

// 重命名 + 默认值
const { name: userName, country = "中国" } = user;

// 数组解构
const colors = ["红", "绿", "蓝"];
const [first, second] = colors;
// first → "红", second → "绿"
```

### 5.4 展开运算符 `...`

把数组或对象「展开」，常用于复制、合并、传参。非常实用！

```javascript
// 数组展开
const a = [1, 2, 3];
const b = [...a, 4, 5];   // → [1, 2, 3, 4, 5]

// 对象展开（复制 + 覆盖）
const base = { x: 0, y: 0 };
const point = { ...base, x: 5 };  // → { x: 5, y: 0 }

// 函数传参
const nums = [3, 5, 1];
Math.max(...nums);   // → 5（等同 Math.max(3,5,1)）
```

### 5.5 异常处理 `try / catch`

防止程序因为一个错误就崩溃。把可能出错的代码放在 `try` 里，出错时执行 `catch`。

```javascript
try {
  // 可能出错的代码
  JSON.parse("这不是 JSON");
} catch (error) {
  console.error("解析失败：", error.message);
} finally {
  console.log("无论如何都会执行");
}
```

---

## 6. 下一步建议

> 🎯 学完这些基础知识后，可以尝试：

1. ✅ **写一个「待办清单」小应用**（增删改操作）
2. ✅ **用 `fetch` 请求一个公开 API 展示数据**
3. ✅ **学一点 Vue / React 框架做完整项目**

---

## 速查表：知识点一览

| # | 知识点 | 分类 | 关键点 |
|---|--------|------|--------|
| 1 | `let` / `const` | 基础语法 | 可变用 `let`，不可变用 `const` |
| 2 | 数据类型 | 基础语法 | Number / String / Boolean / null / undefined |
| 3 | 字符串操作 | 基础语法 | `length` / `includes` / `slice` / 拼接 |
| 4 | 模板字符串 | 基础语法 | 反引号 `` ` `` + `${}` 插值 |
| 5 | 运算符 | 基础语法 | 算术 / 比较(`===`) / 逻辑 |
| 6 | `if/else` | 基础语法 | 条件分支决策 |
| 7 | 三元 `?:` | 基础语法 | 简洁二选一赋值 |
| 8 | `switch` | 基础语法 | 多固定值分支 |
| 9 | 数组 | 数据容器 | `push` / `pop` / `indexOf` |
| 10 | 数组方法 | 数据容器 | `forEach` / `map` / `filter` |
| 11 | 对象 | 数据容器 | `{}` 键值对 / `.` 属性访问 |
| 12 | 函数 | 函数与流程 | `function` / `return` |
| 13 | 箭头函数 | 函数与流程 | `=>` 简洁写法 |
| 14 | 循环 | 函数与流程 | `for` / `for...of` / `while` |
| 15 | DOM 操作 | 浏览器与交互 | `querySelector` / `textContent` |
| 16 | 事件 | 浏览器与交互 | `addEventListener` |
| 17 | 定时器 | 浏览器与交互 | `setTimeout` / `setInterval` |
| 18 | Math | 实用工具 | `random` / `floor` / `max` |
| 19 | JSON | 实用工具 | `stringify` / `parse` |
| 20 | 解构赋值 | 实用工具 | `{ name }` / `[a, b]` |
| 21 | 展开运算符 | 实用工具 | `...` 数组/对象展开 |
| 22 | 异常处理 | 实用工具 | `try / catch / finally` |

---

> 📝 **说明**：本文基于 HTML 教程文档转换整理。JavaScript 语言本身持续演进，建议以 [MDN Web Docs](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript) 为权威参考。
