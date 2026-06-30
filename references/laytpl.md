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
