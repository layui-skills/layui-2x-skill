# treeTable — 树表格

**依赖**: `['table']`（继承 table 所有配置）

```javascript
layui.use(['treeTable', 'layer'], function () {
  'use strict';
  var treeTable = layui.treeTable;
  var layer = layui.layer;

  var inst = treeTable.render({
    elem: '#orgTable', url: '/api/tree', cols: [[...]],
    tree: {
      customName: { id: 'id', name: 'name', children: 'children', pid: 'parentId', icon: 'icon' },
      view: { showIcon: true, dblClickExpand: true, expandAllDefault: false },
      data: { isSimpleData: false, cascade: 'all', rootPid: null },
      async: { enable: false, url: '', autoParam: ['id=nodeId'], contentType: null, headers: null },
      callback: { beforeExpand: null, onExpand: null }
    },
    id: 'orgTableId'
  });

  treeTable.expandNode('orgTableId', { index: '0-1', expandFlag: true, inherit: true });
  treeTable.expandAll('orgTableId', true);
  var status = treeTable.checkStatus('orgTableId');
  treeTable.getData('orgTableId');           // 树形数据
  treeTable.getData('orgTableId', true);      // 扁平数据
  treeTable.addNodes('orgTableId', { parentIndex: null, data: { name: '新节点' } });
  treeTable.removeNode('orgTableId', node);
  treeTable.reload('orgTableId', { url: '/api/new-url' });
  treeTable.reloadData('orgTableId', { data: [...] });

  // 事件（同 table）
  treeTable.on('tool(filter)', function (obj) { obj.data; obj.del(); obj.update({}); });
  treeTable.on('checkbox(filter)', function (obj) { obj.checked; obj.data; });
});
```
