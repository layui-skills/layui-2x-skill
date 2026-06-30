---
name: layui-2x
description: |
  Generate correct, idiomatic Layui 2.x code using ES5 conventions, 
  proper module system usage, and correct component APIs. Use when 
  building front-end pages with Layui 2.x (table, form, layer, 
  laydate, tree, upload, dropdown, treeTable, tabs, and 12+ other 
  components).
license: MIT
compatibility: Requires Layui 2.x (v2.10+) with layui.js module system
metadata:
  author: sunxiaobin89
  version: "2.13.8"
  category: frontend-framework
  framework: layui
  framework-version: ">=2.10"
---

# Layui 2.x Agent Skill

## Overview

Layui 2.x is a classic modular front-end UI library with a lightweight module system. Key constraints:

- **ES5 syntax only** (`var`, `function`, `'use strict'`, no `const`/`let`/arrow/`Promise`)
- **Module system**: `layui.use()` to load, `layui.define()` to define
- **jQuery**: Available as `layui.$` — always use it for event binding
- **CSS**: Classes prefixed with `.layui-*`

---

## 🔴 CRITICAL: Module Dependency Rule

**Every module whose API you call must be reachable through the dependency chain.**

A module is available in two ways:
1. **Directly listed**: Named in `layui.use(['modA', 'modB'], ...)`
2. **Transitively available**: A listed module's own `layui.define(['dep1', ...])` chain includes it

```javascript
// WRONG — laydate's deps don't include layer
layui.use(['laydate'], function () {  // laydate only depends on ['lay', 'i18n']
  'use strict';
  layer.msg('hi');  // ❌ TypeError: layer is not defined
});

// CORRECT — both modules listed
layui.use(['laydate', 'layer'], function () {
  'use strict';
  layer.msg('hi');  // ✅ Works
});

// SAFE transitive case — layer IS available via tree→form→layer chain
layui.use(['tree'], function () {
  'use strict';
  layer.msg('hi');  // ✅ Works (tree→form→layer)
});
```

⚠️ **Best practice**: Explicitly list all modules you directly use. Code is clearer and avoids breakage if internal dependencies change.

**Rule of thumb:** If you `var x = layui.x;` in your callback, check whether `'x'` is reachable. When in doubt, add it to `layui.use()`.

**Common module combinations:**

| Scenario | layui.use() deps |
|---|---|
| Table page with interactions | `['table', 'form', 'layer']` |
| Form with validation + popup | `['form', 'layer']` |
| Date picker with user feedback | `['laydate', 'layer']` |
| Upload with preview | `['upload', 'layer']` |
| TreeTable | `['treeTable', 'layer']` |
| Tabs | `['tabs']` |
| CRUD with table/form/layer | `['table', 'form', 'layer']` |

---

## 🔴 ES5 Syntax Rules

**Never use ES6+ features.** Layui 2.x targets IE9+.

| ✅ Correct | ❌ Wrong |
|---|---|
| `var x = 1;` | `const x = 1;` or `let x = 1;` |
| `function() { ... }` | `() => { ... }` |
| `'string ' + name` | `` `string ${name}` `` |
| `{ name: name }` | `{ name }` (shorthand) |
| `for (var i = 0; i < items.length; i++)` | `items.map(...)` or `[...items]` spread |
| `var obj = {}; obj.key = value;` | destructuring `var { key } = obj` |
| `var self = this;` | arrow function to bind `this` |
| callbacks / setTimeout | **`new Promise()`** (IE9/10 not supported) |
| `'use strict';` at top of callback | missing `'use strict'` |

---

## 6. Common Anti-Patterns & Pitfalls

### ❌ Table cols as 1D array
```javascript
// WRONG
cols: [{ field: 'id', title: 'ID' }]
// CORRECT — 2D array
cols: [[{ field: 'id', title: 'ID' }]]
```

### ❌ Forgetting form.render() after dynamic DOM
```javascript
$('#mySelect').append('<option value="3">新选项</option>');
form.render('select');  // ← MUST call this
```

### ❌ Not closing layer by index
```javascript
var idx = layer.open({ ... });
// CORRECT
layer.close(idx);
```

### ❌ Wrong laydate range format
```javascript
// WRONG
range: 'Range'
// CORRECT
range: true     // default separator " ~ "
range: '~'      // custom separator
```

### ❌ Using native DOM instead of jQuery
```javascript
// WRONG — Layui uses jQuery, stick to it
document.getElementById('btn').onclick = function () { };
// CORRECT — use layui.$
var $ = layui.$;
$('#btn').on('click', function () { });
```

### ❌ Using console.log instead of console.warn/error
```javascript
// WRONG
console.log('loaded');
// CORRECT
console.warn('loaded');
```

### ❌ Forgetting </script> in templates
```html
<!-- WRONG — </template> is NOT valid -->
<script type="text/html" id="toolbarDemo">
  <button lay-event="add">新增</button>
</template>
<!-- CORRECT -->
<script type="text/html" id="toolbarDemo">
  <button lay-event="add">新增</button>
</script>
```

### ❌ toolbar: true vs toolbar: '#templateId'
```javascript
// WRONG — only default toolbar (filter/exports/print), no custom buttons
table.render({ toolbar: true });
// CORRECT — use a template
table.render({ toolbar: '#toolbarTpl' });
```

### ❌ Missing lay-filter on form elements
```html
<!-- Events won't fire without lay-filter -->
<form class="layui-form" lay-filter="myForm">
  <!-- form.on('submit(myForm)') needs lay-filter -->
</form>
```

---

## Quick HTML Template

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Layui Page</title>
  <link rel="stylesheet" href="src/css/layui.css">
</head>
<body>
  <div class="layui-container">
    <table id="demoTable" lay-filter="demoFilter"></table>
  </div>

  <!-- Toolbar template -->
  <script type="text/html" id="toolbarDemo">
    <button class="layui-btn layui-btn-sm" lay-event="add">新增</button>
  </script>

  <!-- Row action template -->
  <script type="text/html" id="barDemo">
    <a class="layui-btn layui-btn-xs" lay-event="edit">编辑</a>
    <a class="layui-btn layui-btn-xs layui-btn-danger" lay-event="del">删除</a>
  </script>

  <script src="src/layui.js"></script>
  <script>
    layui.use(['table', 'form', 'layer'], function () {
      'use strict';
      var table = layui.table;
      var form = layui.form;
      var layer = layui.layer;
      var $ = layui.$;
      // Your code here
    });
  </script>
</body>
</html>
```

---

---

## Inline API Reference


# carousel — 轮播

**依赖**: `['component']`

```javascript
layui.use(['carousel'], function () {
  'use strict';
  var carousel = layui.carousel;

  var inst = carousel.render({
    elem: '#demo',
    width: '100%', height: '280px',
    arrow: 'hover',        // 'hover'|'always'|'none'
    indicator: 'inside',   // 'inside'|'outside'|'none'
    autoplay: true, interval: 3000,
    anim: '',              // ''|'updown'|'fade'
    trigger: 'click',      // 'click'|'hover'
    index: 0,
    change: function (params) { params.index; params.prevIndex; params.item; }
  });

  inst.goto(2);
});
```


# colorpicker — 颜色选择器

**依赖**: `['i18n', 'component']`

```javascript
layui.use(['colorpicker'], function () {
  'use strict';
  var colorpicker = layui.colorpicker;

  colorpicker.render({
    elem: '#demoColor',
    color: '#16baaa',
    alpha: false,
    format: 'hex',           // 'hex'|'rgb'
    predefine: true,
    size: null,              // 'lg'|'sm'|'xs'|null
    change: function (color) { },
    done: function (color) { },
    close: function (color) { },
    cancel: function (color) { }
  });
});
```


# dropdown — 下拉菜单

**依赖**: `i18n`, `jquery`, `laytpl`, `lay`, `util`
> ⚠️ dropdown **不导出** `getInst/getThis`，使用 `dropdown.open(id)` / `dropdown.close(id)`

```javascript
layui.use(['dropdown', 'layer'], function () {
  'use strict';
  var dropdown = layui.dropdown;
  var layer = layui.layer;
  var $ = layui.$;

  dropdown.render({
    elem: '#userMenu',
    trigger: 'click',     // 'click'|'hover'|'contextmenu'
    data: [
      { id: 'edit', title: '编辑' },
      { type: '-' },              // 分隔线
      { id: 'delete', title: '删除', disabled: true }
    ],
    className: '',
    style: 'min-width: 120px',
    show: false,
    isAllowSpread: true,
    isSpreadItem: true,
    closeOnClick: true,
    click: function (data, othis, e) {
      layer.msg('点击了: ' + data.title);
    },
    ready: function (mainElem, elem) { },
    close: function (elem) { }
  });

  // 程序化控制
  dropdown.open('id');
  dropdown.close('id');
});
```

## 右键菜单

```javascript
// 绑定到表格容器
dropdown.render({
  elem: '#demoTable',
  trigger: 'contextmenu',
  data: [{ id: 'edit', title: '编辑' }, { type: '-' }, { id: 'del', title: '删除' }],
  click: function (data, othis) { layer.msg(data.title); }
});
```


# element — 布局模块

**依赖**: `component`, `laytpl`

```javascript
layui.use(['element'], function () {
  'use strict';
  var element = layui.element;

  // Tab 操作
  element.tabAdd('filter', { title: '新标签', content: '内容', id: 'tabId' });
  element.tabDelete('filter', 'tabId');
  element.tabChange('filter', 'tabId');

  // 进度条
  element.progress('filter', '50%');

  // 渲染（必须在动态添加 element 组件后调用）
  element.render();               // 全部重绘
  element.render('nav');           // 仅导航
  element.render('progress');      // 仅进度条

  // 事件
  element.on('tab(filter)', function (data) { data.index; data.elem; });
  element.on('nav(filter)', function (elem) {
    // ⚠️ elem 是被点击的 <li> 元素本身，不是 { elem } 对象
    $(elem).text();
  });
});
```

## 组件 HTML 结构

### Nav
```html
<ul class="layui-nav" lay-filter="demo">
  <li class="layui-nav-item layui-this"><a href="">首页</a></li>
  <li class="layui-nav-item">
    <a href="">产品</a>
    <dl class="layui-nav-child">
      <dd><a href="">产品A</a></dd>
    </dl>
  </li>
</ul>
```

### Breadcrumb
```html
<span class="layui-breadcrumb" lay-separator=">">
  <a href="">首页</a>
  <a href="">产品</a>
  <a><cite>当前页</cite></a>
</span>
```

### Collapse
```html
<div class="layui-collapse" lay-accordion>
  <div class="layui-colla-item">
    <h2 class="layui-colla-title">标题</h2>
    <div class="layui-colla-content layui-show">内容</div>
  </div>
</div>
```

### Progress
```html
<div class="layui-progress" lay-filter="demo">
  <div class="layui-progress-bar layui-bg-green" lay-percent="50%"></div>
</div>
```


# flow — 流加载

**依赖**: `['i18n', 'component']`

```javascript
layui.use(['flow'], function () {
  'use strict';
  var flow = layui.flow;

  flow.load({
    elem: '#list',
    scrollElem: '',       // 默认 document
    isAuto: true,
    mb: 50,
    moreText: '加载更多',
    end: '没有更多了',
    direction: 'bottom',  // 'bottom'|'top'
    isLazyimg: false,
    done: function (page, next) {
      // page 从 1 递增
      // next(html, status): status=0 表示结束
      setTimeout(function () {
        next('<div>第' + page + '页</div>', page >= 10 ? 0 : 1);
      }, 500);
    }
  });

  flow.lazyimg({ elem: 'img', scrollElem: '', direction: 'bottom' });
});
```


# form — 表单

**依赖**: `lay`, `i18n`, `layer`, `util`

## 自定义验证

```javascript
layui.use(['form', 'layer'], function () {
  'use strict';
  var form = layui.form;
  var layer = layui.layer;
  var $ = layui.$;

  form.verify({
    username: function (value, item) {
      if (!/^[a-zA-Z0-9]{3,12}$/.test(value)) return '用户名须为3-12位字母或数字';
    },
    password: [/^[\S]{6,20}$/, '密码须为6-20位非空白字符'],
    repassword: function (value) {
      if (value !== $('input[name="password"]').val()) return '两次密码输入不一致';
    }
  });
});
```

## 事件

```javascript
// 提交事件 — return false 阻止默认提交
form.on('submit(formDemo)', function (data) {
  data.field;    // 表单数据对象
  data.elem;     // form DOM
  var form = data.form;
  layer.msg(JSON.stringify(data.field));
  return false;
});

// 选择框变更
form.on('select(filter)', function (data) {
  data.elem; data.value; data.othis;
});

// 开关切换
form.on('switch(filter)', function (data) {
  data.elem.checked; data.value;
});
```

## form.render

```javascript
form.render();                 // 全部重绘
form.render('select');         // 仅选择框
form.render(null, 'filter');   // 指定 lay-filter
```

## form.val

```javascript
// 获取
var values = form.val('formFilter');  // { field1: 'value1', field2: 'value2' }
// 设置
form.val('formFilter', { username: 'admin', role: '1' });
```

## 内置验证规则

| 规则 | lay-verify | 说明 |
|------|-----------|------|
| Required | `required` | 非空 |
| Phone | `phone` | `^1\d{10}$` |
| Email | `email` | 标准邮箱 |
| URL | `url` | HTTP/HTTPS |
| Number | `number` | 数字 |
| Date | `date` | yyyy/mm/dd |
| Identity | `identity` | 身份证号 |

多规则: `lay-verify="required|phone"`


# i18n — 国际化

**依赖**: `['lay']`

```javascript
layui.use(['i18n'], function () {
  'use strict';
  var i18n = layui.i18n;

  // 翻译
  var text = i18n.$t('form.validateMessages.required');
  var msg = i18n.$t('form.validateMessages.min', { min: 3 });

  // 切换语言
  i18n.set({
    locale: 'en',
    messages: {
      en: {
        custom: { greeting: 'Hello {name}' }
      }
    }
  });
});

// 可用语言: zh-CN（默认）, en, fr, zh-HK
```


# lay — 工具函数

**依赖**: 无（核心模块，通常无需显式 use）

```javascript
// lay 可通过 layui.lay 或直接通过 layui.xxx() 访问

// 类型检测
layui.type(value);           // 'string'|'number'|'array'|'object'|'date'|...

// 数组判断
layui.isArray([]);           // true

// 排序
layui.sort(arr, 'field', true);  // 按 field 降序

// 对象深拷贝合并
layui.lay.extend({ a: 1 }, { b: 2 });  // { a: 1, b: 2 }

// 树转扁平
layui.lay.treeToFlat(treeData, { childrenKey: 'children' });

// 扁平转树
layui.lay.flatToTree(flatData, { idKey: 'id', parentKey: 'parentId' });

// 数字补零
layui.lay.digit(5);      // '05'
layui.lay.digit(12, 3);  // '012'

// HTML 转义/还原
layui.lay.escape('<div>');     // '&lt;div&gt;'
layui.lay.unescape('&lt;');    // '<'

// 遍历
layui.lay.each([1, 2, 3], function (index, item) { });

// 剪贴板
layui.lay.clipboard.writeText({ text: '复制内容', done: function () { } });
```


# laydate — 日期选择器

**依赖**: `lay`, `i18n`

> ⚠️ 如需在 `done` 回调中使用 `layer` 等模块，必须在 `layui.use()` 中显式列出

```javascript
layui.use(['laydate', 'layer'], function () {
  'use strict';
  var laydate = layui.laydate;
  var layer = layui.layer;

  laydate.render({
    elem: '#date1',
    type: 'date',          // 'year'|'month'|'date'|'time'|'datetime'
    format: 'yyyy-MM-dd',
    range: '~',            // 日期范围分隔符, true=默认 ' ~ '
    value: new Date(),
    isInitValue: true,
    min: '2024-01-01',
    max: '2099-12-31',
    trigger: 'click',
    show: false,
    showBottom: true,
    btns: ['clear', 'now', 'confirm'],
    lang: 'zh-CN',
    theme: 'default',
    calendar: false,
    mark: { '2025-1-1': '元旦' },
    position: 'absolute',  // 'absolute'|'fixed'|'static'
    autoConfirm: true,
    weekStart: 0,          // 0=周日, 1=周一
    done: function (value, date, endDate) {
      layer.msg('选择了: ' + value);
    },
    change: function (value, date, endDate) { }
  });
});
```

## 常用配置速查

```javascript
// 基础日期
laydate.render({ elem: '#test' });
// 日期范围
laydate.render({ elem: '#range', range: '~', done: function (v, d, end) { } });
// 日期时间
laydate.render({ elem: '#dt', type: 'datetime', format: 'yyyy-MM-dd HH:mm:ss' });
// 年份
laydate.render({ elem: '#year', type: 'year' });
// 月份
laydate.render({ elem: '#month', type: 'month' });
// 时间
laydate.render({ elem: '#time', type: 'time', format: 'HH:mm:ss' });
```


# layer — 弹层/对话框

**依赖**: `jquery`, `lay`, `i18n`

```javascript
layui.use(['layer'], function () {
  'use strict';
  var layer = layui.layer;
  var $ = layui.$;
```

## 核心方法

```javascript
var index = layer.open({
  type: 1,           // 0=dialog, 1=page, 2=iframe, 3=loading, 4=tips
  title: '标题',
  content: $('#tpl').html(),
  area: ['500px', '400px'],
  offset: 'auto',    // 或 '100px'、['100px','50px']、't'/'b'/'l'/'r'
  btn: ['确认', '取消'],
  btnAlign: 'c',
  shade: 0.3,
  shadeClose: true,
  anim: 0,
  closeBtn: 1,        // 0=无, 1=样式1, 2=样式2
  scrollbar: true,    // 是否允许浏览器滚动条
  fixed: true,
  resize: true,
  maxWidth: 600,
  id: 'myLayer',      // 防止重复
  move: '.layui-layer-title',
  success: function (layero, index) { form.render(); },
  yes: function (index, layero) { layer.close(index); },
  cancel: function (index) { layer.close(index); return false; },
  end: function () { }
});
```

## 快捷方法

```javascript
// Alert
layer.alert('内容', { icon: 1, title: '提示' }, function (index) {
  layer.close(index);
});

// Confirm
layer.confirm('确定删除？', { icon: 3, title: '确认', btn: ['确定', '取消'] },
  function (index) { layer.close(index); },   // yes
  function (index) { layer.close(index); }    // cancel
);

// Msg
layer.msg('操作成功', { icon: 1, time: 2000 });

// Load
var loadIndex = layer.load(1);
layer.close(loadIndex);

// Tips
layer.tips('提示内容', '#someElement', { tips: 2, time: 5000 });

// Prompt
layer.prompt({ title: '请输入', formType: 0 }, function (value, index, elem) {
  layer.close(index);
});
```

## 关闭

```javascript
layer.close(index);          // 按索引关闭
layer.closeAll();            // 关闭全部
layer.closeAll('loading');   // 关闭全部 loading
layer.closeLast();           // 关闭最后一个
```


# laypage — 分页

**依赖**: `['i18n']`

```javascript
layui.use(['laypage'], function () {
  'use strict';
  var laypage = layui.laypage;

  laypage.render({
    elem: '#demoPage',
    count: 100,               // 数据总数（必填）
    curr: 1, limit: 10,
    limits: [10, 20, 30, 40, 50],
    groups: 5,
    prev: '上一页', next: '下一页',
    first: 1, last: 10,
    layout: ['count', 'prev', 'page', 'next', 'limit', 'skip'],
    countText: '共 x 条',
    hash: false,
    jump: function (obj, first) {
      // obj: { curr, limit, count }
      // first: true=首次渲染, false=跳转
      if (!first) { getData(obj.curr, obj.limit); }
    }
  });
});
```


# laytpl — 模板引擎

**依赖**: 无

```javascript
layui.use(['laytpl'], function () {
  'use strict';
  var laytpl = layui.laytpl;

  var tpl = '<ul>{{# layui.each(d.list, function(i, item){ }}'
    + '<li>{{= item.name }}</li>'
    + '{{# }); }}</ul>';

  var html = laytpl(tpl).render({ list: [{ name: 'A' }, { name: 'B' }] });
  $('#container').html(html);

  // 带回调
  laytpl(tpl).render(data, function (html) { $('#c').html(html); });
});
```

**模板语法：**

| 语法 | 说明 |
|------|------|
| `{{= value }}` | 转义输出 |
| `{{- value }}` | 原文输出 |
| `{{# statement }}` | JS 脚本语句 |
| `{{! comment !}}` | 注释块 |


# rate — 评分

**依赖**: `['component']`

```javascript
layui.use(['rate'], function () {
  'use strict';
  var rate = layui.rate;

  rate.render({
    elem: '#demo',
    length: 5, value: 3,
    half: false, text: false,
    readonly: false, theme: '#FFB800',
    choose: function (value) { },
    setText: function (value) {
      var map = { 1: '很差', 2: '较差', 3: '一般', 4: '满意', 5: '非常满意' };
      return map[value];
    }
  });

  var inst = rate.render({ ... });
  inst.setvalue(4);
});
```


# slider — 滑块

**依赖**: `['component']`

```javascript
layui.use(['slider'], function () {
  'use strict';
  var slider = layui.slider;

  slider.render({
    elem: '#demo',
    type: 'default',       // 'default'|'vertical'
    min: 0, max: 100, value: 50,
    step: 1, showstep: false,
    tips: true, tipsAlways: false,
    input: false, range: false,
    disabled: false, theme: '#16baaa',
    change: function (value) { },
    done: function (value) { },
    setTips: function (value) { return value + '%'; }
  });

  // 实例方法
  var inst = slider.render({ ... });
  inst.setValue(80);
  inst.setValue(30, 0);  // range 模式，index=0|1
});
```


# table — 数据表格

**依赖**: `lay`, `i18n`, `laytpl`, `laypage`, `form`, `util`

## 基本用法

```javascript
layui.use(['table', 'layer'], function () {
  'use strict';
  var table = layui.table;
  var layer = layui.layer;
  var $ = layui.$;

  table.render({
    elem: '#demoTable',
    url: '/api/users',
    method: 'get',
    where: { key: 'value' },
    headers: { Authorization: 'token' },
    page: { limit: 20, limits: [10, 20, 30, 50, 100] },
    limit: 20,
    cols: [[  // ← MUST be 2D array
      { type: 'checkbox', fixed: 'left' },
      { field: 'id', title: 'ID', sort: true, width: 80 },
      { field: 'username', title: '用户名' },
      { field: 'role', title: '角色', templet: '#roleTpl' },
      { title: '操作', toolbar: '#barDemo', width: 150 }
    ]],
    toolbar: '#toolbarTpl',
    defaultToolbar: ['filter', 'exports', 'print'],
    height: 500, skin: 'line', even: true,
    autoSort: true,
    initSort: { field: 'id', type: 'desc' },
    // 数据解析
    parseData: function (res) {
      return { code: res.code, msg: res.msg, count: res.count, data: res.data };
    },
    response: {
      statusName: 'code', statusCode: 0,
      msgName: 'msg', dataName: 'data',
      countName: 'count', totalRowName: 'totalRow'
    },
    request: { pageName: 'page', limitName: 'limit' },
    id: 'userTableId',
    done: function (res, curr, count, origin) {
      console.warn('loaded', count);
    }
  });
});
```

## 事件

```javascript
// 工具栏按钮
table.on('toolbar(test)', function (obj) {
  switch (obj.event) { case 'add': break; }
});

// 行工具按钮
table.on('tool(test)', function (obj) {
  var data = obj.data;   // 当前行数据
  var event = obj.event; // lay-event 值
  var tr = obj.tr;       // 行 DOM
  obj.update({ username: 'new' });  // 更新行
  obj.del();                         // 删除行
});

// 排序
table.on('sort(test)', function (obj) {
  table.reloadData('userTableId', { initSort: obj });
});

// 复选框
table.on('checkbox(test)', function (obj) {
  console.warn(obj.checked, obj.data);
  // obj.type === 'all' | 'one'
});

// 行点击
table.on('row(test)', function (obj) { obj.data; obj.tr; });

// 单元格编辑
table.on('edit(test)', function (obj) {
  obj.value; obj.field; obj.data;
});
```

## 重载

```javascript
// 全重载（重置所有配置）
table.reload('userTableId', { url: '/api/new-url', where: {}, page: { curr: 1 } });
// 数据重载（保留结构）
table.reloadData('userTableId', { where: {}, data: [] });
```


# tabs — 标签页

**依赖**: `['component']`

```javascript
layui.use(['tabs'], function () {
  'use strict';
  var tabs = layui.tabs;

  tabs.render({
    elem: '#demoTabs',
    id: 'tabsId',
    closable: true,
    header: [{ title: '首页', id: 'tab1' }, { title: '新闻', id: 'tab2' }],
    body: ['首页内容', '新闻内容'],
    index: 0
  });

  tabs.add('tabsId', { title: '新标签', content: '内容', id: 'tab3', mode: 'append' });
  tabs.change('tabsId', 'tab1');
  tabs.close('tabsId');
  tabs.closeMult('tabsId', 'other');
  tabs.refresh('tabsId');

  // 事件
  tabs.on('afterChange(tabsId)', function (data) { });
  tabs.on('beforeClose(tabsId)', function (data) { return false; });
});
```


# transfer — 穿梭框

**依赖**: `['i18n', 'laytpl', 'component', 'form']`

```javascript
layui.use(['transfer'], function () {
  'use strict';
  var transfer = layui.transfer;

  transfer.render({
    elem: '#demo',
    title: ['待选', '已选'],
    data: [
      { value: '1', title: '选项1' },
      { value: '2', title: '选项2', disabled: true },
      { value: '3', title: '选项3', checked: true }
    ],
    value: ['2', '4'],
    showSearch: true,
    width: 200, height: 360,
    id: 'transferId',
    text: { none: '无数据', searchNone: '无匹配数据' },
    onchange: function (data, index) {
      // index: 0=向右, 1=向左
    },
    dblclick: function (obj) { },
    parseData: function (item) { return item; }
  });

  var data = transfer.getData('transferId');
});
```


# tree — 树组件

**依赖**: `i18n`, `component`, `form`
> ⚠️ `oncheck` 回调中的属性为 `obj.checked`, `obj.data`, `obj.elem`，**没有** `obj.isAll`

```javascript
layui.use(['tree', 'layer'], function () {
  'use strict';
  var tree = layui.tree;
  var layer = layui.layer;

  tree.render({
    elem: '#treeDemo',
    id: 'treeId',
    data: [
      { id: 1, title: '节点1', spread: true, children: [
        { id: 11, title: '子节点1' }
      ]}
    ],
    showCheckbox: true,
    showLine: true,
    accordion: false,
    onlyIconControl: false,
    isJump: false,
    edit: false,  // 或 ['add','update','del']
    customName: { id: 'id', title: 'title', children: 'children' },
    click: function (obj) {
      obj.data;   // 节点数据
      obj.elem;   // 节点 DOM
      obj.state;  // 节点状态
    },
    oncheck: function (obj) {
      obj.checked;  // true/false
      obj.data;
      obj.elem;
    }
  });

  // 获取/设置选中
  var checkedData = tree.getChecked('treeId');   // 返回节点数据数组（含 id, title, children...）
  tree.setChecked('treeId', [111, 112]);

  // 实例方法
  var inst = tree.getInst('treeId');
  inst.getChecked();
  inst.setChecked([111, 112]);
});
```


# treeTable — 树表格

**依赖**: `['table']`（继承 table 所有配置）

```javascript
layui.use(['treeTable', 'layer'], function () {
  'use strict';
  var treeTable = layui.treeTable;
  var layer = layui.layer;

  var inst = treeTable.render({
    elem: '#orgTable', url: '/api/tree', cols: [[...]],
    tree: {
      customName: { id: 'id', name: 'name', children: 'children', pid: 'parentId', icon: 'icon' },
      view: { showIcon: true, dblClickExpand: true, expandAllDefault: false },
      data: { isSimpleData: false, cascade: 'all', rootPid: null },
      async: { enable: false, url: '', autoParam: ['id=nodeId'], contentType: null, headers: null },
      callback: { beforeExpand: null, onExpand: null }
    },
    id: 'orgTableId'
  });

  treeTable.expandNode('orgTableId', { index: '0-1', expandFlag: true, inherit: true });
  treeTable.expandAll('orgTableId', true);
  var status = treeTable.checkStatus('orgTableId');
  treeTable.getData('orgTableId');           // 树形数据
  treeTable.getData('orgTableId', true);      // 扁平数据
  treeTable.addNodes('orgTableId', { parentIndex: null, data: { name: '新节点' } });
  treeTable.removeNode('orgTableId', node);
  treeTable.reload('orgTableId', { url: '/api/new-url' });
  treeTable.reloadData('orgTableId', { data: [...] });

  // 事件（同 table）
  treeTable.on('tool(filter)', function (obj) { obj.data; obj.del(); obj.update({}); });
  treeTable.on('checkbox(filter)', function (obj) { obj.checked; obj.data; });
});
```


# upload — 文件上传

**依赖**: `lay`, `i18n`, `layer`

```javascript
layui.use(['upload', 'element', 'layer'], function () {
  'use strict';
  var upload = layui.upload;
  var element = layui.element;
  var layer = layui.layer;
  var $ = layui.$;

  upload.render({
    elem: '#uploadBtn',
    url: '/api/upload',
    method: 'post',
    data: { extra: 'param' },
    headers: { Authorization: 'token' },
    accept: 'images',        // 'images'|'file'|'video'|'audio'
    acceptMime: 'image/*',
    exts: 'jpg|png|gif',
    size: 2048,              // KB — 2MB
    multiple: true,
    number: 5,               // 允许同时上传的文件数
    auto: true,
    field: 'file',
    drag: false,
    text: {                   // 正确 key 名
      error: '上传失败',
      'cross-domain': '跨域上传错误',
      'data-format-error': '数据格式错误',
      'check-error': '文件校验失败',
      'limit-number': '超出最大文件数量',
      'limit-size': '文件大小超出限制'
    },
    choose: function (obj) {
      obj.preview(function (index, file, result) {
        // result = base64
        $('#preview').html('<img src="' + result + '">');
      });
    },
    before: function (obj) {
      this.data = { timestamp: Date.now() };
    },
    done: function (res, index, upload) {
      layer.msg('上传成功');
    },
    error: function (index, upload, res, xhr) {
      layer.msg('上传失败');
    },
    allDone: function (obj) {
      obj.total;        // 总文件数
      obj.successful;   // 成功数（数值）
      obj.failed;       // 失败数（数值）
    },
    progress: function (percent, elem, event, index) {
      element.progress('filter', percent + '%');
    },
    id: 'uploadInstance'
  });
});
```


# util — 工具集

**依赖**: `lay`, `i18n`, `jquery`
> ⚠️ `util.digital()` **不存在**，使用 `util.digit()` 补零

```javascript
layui.use(['util', 'layer'], function () {
  'use strict';
  var util = layui.util;
  var layer = layui.layer;

  // Fixbar（固定栏）
  util.fixbar({
    bars: [
      { icon: 'layui-icon layui-icon-location', type: 'location', content: '地图' },
      { icon: 'layui-icon layui-icon-cellphone', type: 'mobile', content: '手机版' }
    ],
    default: true,
    click: function (type) {
      if (type === 'top') window.scrollTo(0, 0);
      else layer.msg('点击了 ' + type);
    }
  });

  // Countdown（对象形式）
  util.countdown({
    date: new Date().getTime() + 3600000,  // 1小时后
    now: new Date().getTime(),
    clock: function (result, inst) {
      // result = { d: 天, h: 时, m: 分, s: 秒 }
      $('#cd').text(result.d + '天 ' + result.h + '时');
    },
    done: function (result, inst) {
      // 倒计时结束
    }
  });

  // timeAgo
  var text = util.timeAgo(Date.now() - 3600000);  // "大约 1 小时前"

  // digit（补零）
  var padded = util.digit(5);    // "05"
  var padded2 = util.digit(12);  // "12"

  // toDateString
  var ds = util.toDateString(new Date(), 'yyyy-MM-dd');
});
```


---

# 传递依赖速查表 & 错误反向索引

## 模块依赖链

| 模块 | define 声明 | 传递可达的模块 |
|------|------------|---------------|
| `table` | `lay,i18n,laytpl,laypage,form,util` | → form→**layer**, i18n, lay, jquery |
| `form` | `lay,i18n,layer,util` | → **layer**, i18n, lay, jquery |
| `layer` | `jquery,lay,i18n` | jquery, lay, i18n |
| `laydate` | `lay,i18n` | lay, i18n（⚠️ 不含 layer） |
| `tree` | `i18n,component,form` | → form→**layer**, jquery, lay |
| `treeTable` | `table` | → table 全部 + → form→**layer** |
| `dropdown` | `i18n,jquery,laytpl,lay,util` | ⚠️ 不含 layer |
| `upload` | `lay,i18n,layer` | → **layer**, lay, i18n |
| `util` | `lay,i18n,jquery` | ⚠️ 不含 layer |
| `transfer` | `i18n,laytpl,component,form` | → form→**layer** |
| `tabs` | `component` | jquery, lay |
| `colorpicker` | `i18n,component` | jquery, lay, i18n |
| `carousel/slider/rate` | `component` | jquery, lay |

## 常见场景最小 use()

| 场景 | 最小 use() |
|------|-----------|
| 树 + 弹窗 | `['tree', 'layer']` 或 `['tree']`（tree→form→layer 传递可达） |
| 日期 + 弹窗 | ⚠️ **必须** `['laydate', 'layer']`（laydate 不含 layer） |
| 上传 + 进度条 | `['upload', 'element', 'layer']` |
| 下拉 + 弹窗 | ⚠️ 建议 `['dropdown', 'layer']`（dropdown 不含 layer） |
| 工具 + 弹窗 | ⚠️ **必须** `['util', 'layer']` |
| 穿梭框 | `['transfer', 'form']`（transfer→form 传递可达） |

## 错误反向索引

### ReferenceError / TypeError

| 错误 | 原因 | 解决 |
|------|------|------|
| `xxx is not defined` | 模块未在 use() 中声明或传递不可达 | 检查依赖链 |
| `layer is not defined` | 使用 layer 但 use() 中未声明且无传递链 | 添加 `'layer'` |
| `xxx is not a function` | API 名称错误或模块未加载 | 确认 API 名称 |
| `table.render is not a function` | table 未在 use 中声明 | 添加 `'table'` |

### 界面问题

| 现象 | 原因 | 解决 |
|------|------|------|
| 表格空白 | url 返回格式不匹配、缺 parseData | 配置 parseData |
| 搜索不生效 | 动态 select 未调用 form.render | 调用 `form.render('select')` |
| 弹层中表单异常 | 未重新渲染 | 在 success 回调中 `form.render()` |
| 日期选择器不弹出 | elem 选择器无效 | 确认 DOM 已渲染 |
| 树节点不显示 | data 格式不符 | 设置 customName |

### 事件不触发

| 现象 | 原因 | 解决 |
|------|------|------|
| `form.on('submit')` 不触发 | 缺少 `class="layui-form"` 或 `lay-filter` | 添加 |
| `table.on('tool')` 不触发 | 模板缺少 `lay-event` | 添加属性 |
| 事件无响应 | lay-filter 名称不匹配 | 确认一致 |
