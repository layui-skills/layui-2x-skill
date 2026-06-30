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
