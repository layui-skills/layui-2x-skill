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
