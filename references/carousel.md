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
