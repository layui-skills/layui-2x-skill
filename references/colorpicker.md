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
