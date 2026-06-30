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
