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
