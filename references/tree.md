# tree — 树组件

**依赖**: `i18n`, `component`, `form`
> ⚠️ `oncheck` 回调中的属性为 `obj.checked`, `obj.data`, `obj.elem`，**没有** `obj.isAll`

```javascript
layui.use(['tree', 'layer'], function () {
  'use strict';
  var tree = layui.tree;
  var layer = layui.layer;

  tree.render({
    elem: '#treeDemo',
    id: 'treeId',
    data: [
      { id: 1, title: '节点1', spread: true, children: [
        { id: 11, title: '子节点1' }
      ]}
    ],
    showCheckbox: true,
    showLine: true,
    accordion: false,
    onlyIconControl: false,
    isJump: false,
    edit: false,  // 或 ['add','update','del']
    customName: { id: 'id', title: 'title', children: 'children' },
    click: function (obj) {
      obj.data;   // 节点数据
      obj.elem;   // 节点 DOM
      obj.state;  // 节点状态
    },
    oncheck: function (obj) {
      obj.checked;  // true/false
      obj.data;
      obj.elem;
    }
  });

  // 获取/设置选中
  var checkedData = tree.getChecked('treeId');   // 返回节点数据数组（含 id, title, children...）
  tree.setChecked('treeId', [111, 112]);

  // 实例方法
  var inst = tree.getInst('treeId');
  inst.getChecked();
  inst.setChecked([111, 112]);
});
```
