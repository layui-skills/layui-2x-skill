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
