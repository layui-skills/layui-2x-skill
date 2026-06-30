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
