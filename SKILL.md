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
  author: layui-skills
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

## API Reference

Complete API documentation for each module is available in the `references/` directory:

| Module | File | Key APIs |
|--------|------|----------|
| table | `references/table.md` | render, reload, reloadData, on events |
| form | `references/form.md` | verify, on, render, val |
| layer | `references/layer.md` | open, alert, confirm, msg, tips, prompt, load |
| laydate | `references/laydate.md` | render with type/range/format |
| tree | `references/tree.md` | render, getChecked, setChecked |
| dropdown | `references/dropdown.md` | render, open, close |
| upload | `references/upload.md` | render with all 6 callbacks |
| util | `references/util.md` | fixbar, countdown, timeAgo, digit |
| treeTable | `references/treeTable.md` | render, expandNode, checkStatus |
| tabs | `references/tabs.md` | render, add, change, close |
| colorpicker | `references/colorpicker.md` | render with format/alpha |
| slider | `references/slider.md` | render, setValue |
| rate | `references/rate.md` | render, setvalue |
| transfer | `references/transfer.md` | render, getData |
| flow | `references/flow.md` | load, lazyimg |
| laypage | `references/laypage.md` | render with jump callback |
| laytpl | `references/laytpl.md` | template string rendering |
| lay | `references/lay.md` | type, isArray, sort, extend, treeToFlat |
| element | `references/element.md` | tab operations, progress, nav events |
| i18n | `references/i18n.md` | $t, set, locale switching |

### All built-in module names

```
lay, i18n, laytpl, laypage, laydate, jquery, component, layer, util,
dropdown, slider, colorpicker, tab, nav, breadcrumb, progress, collapse,
element, upload, form, table, treeTable, tabs, tree, transfer, carousel,
rate, flow, code
```

---

## Appendix Resources

- **`assets/dependency-graph.md`**: Complete module dependency chain reference + error reverse index
