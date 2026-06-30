# dropdown — 下拉菜单

**依赖**: `i18n`, `jquery`, `laytpl`, `lay`, `util`
> ⚠️ dropdown **不导出** `getInst/getThis`，使用 `dropdown.open(id)` / `dropdown.close(id)`

```javascript
layui.use(['dropdown', 'layer'], function () {
  'use strict';
  var dropdown = layui.dropdown;
  var layer = layui.layer;
  var $ = layui.$;

  dropdown.render({
    elem: '#userMenu',
    trigger: 'click',     // 'click'|'hover'|'contextmenu'
    data: [
      { id: 'edit', title: '编辑' },
      { type: '-' },              // 分隔线
      { id: 'delete', title: '删除', disabled: true }
    ],
    className: '',
    style: 'min-width: 120px',
    show: false,
    isAllowSpread: true,
    isSpreadItem: true,
    closeOnClick: true,
    click: function (data, othis, e) {
      layer.msg('点击了: ' + data.title);
    },
    ready: function (mainElem, elem) { },
    close: function (elem) { }
  });

  // 程序化控制
  dropdown.open('id');
  dropdown.close('id');
});
```

## 右键菜单

```javascript
// 绑定到表格容器
dropdown.render({
  elem: '#demoTable',
  trigger: 'contextmenu',
  data: [{ id: 'edit', title: '编辑' }, { type: '-' }, { id: 'del', title: '删除' }],
  click: function (data, othis) { layer.msg(data.title); }
});
```
