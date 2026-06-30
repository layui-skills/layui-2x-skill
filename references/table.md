# table — 数据表格

**依赖**: `lay`, `i18n`, `laytpl`, `laypage`, `form`, `util`

## 基本用法

```javascript
layui.use(['table', 'layer'], function () {
  'use strict';
  var table = layui.table;
  var layer = layui.layer;
  var $ = layui.$;

  table.render({
    elem: '#demoTable',
    url: '/api/users',
    method: 'get',
    where: { key: 'value' },
    headers: { Authorization: 'token' },
    page: { limit: 20, limits: [10, 20, 30, 50, 100] },
    limit: 20,
    cols: [[  // ← MUST be 2D array
      { type: 'checkbox', fixed: 'left' },
      { field: 'id', title: 'ID', sort: true, width: 80 },
      { field: 'username', title: '用户名' },
      { field: 'role', title: '角色', templet: '#roleTpl' },
      { title: '操作', toolbar: '#barDemo', width: 150 }
    ]],
    toolbar: '#toolbarTpl',
    defaultToolbar: ['filter', 'exports', 'print'],
    height: 500, skin: 'line', even: true,
    autoSort: true,
    initSort: { field: 'id', type: 'desc' },
    // 数据解析
    parseData: function (res) {
      return { code: res.code, msg: res.msg, count: res.count, data: res.data };
    },
    response: {
      statusName: 'code', statusCode: 0,
      msgName: 'msg', dataName: 'data',
      countName: 'count', totalRowName: 'totalRow'
    },
    request: { pageName: 'page', limitName: 'limit' },
    id: 'userTableId',
    done: function (res, curr, count, origin) {
      console.warn('loaded', count);
    }
  });
});
```

## 事件

```javascript
// 工具栏按钮
table.on('toolbar(test)', function (obj) {
  switch (obj.event) { case 'add': break; }
});

// 行工具按钮
table.on('tool(test)', function (obj) {
  var data = obj.data;   // 当前行数据
  var event = obj.event; // lay-event 值
  var tr = obj.tr;       // 行 DOM
  obj.update({ username: 'new' });  // 更新行
  obj.del();                         // 删除行
});

// 排序
table.on('sort(test)', function (obj) {
  table.reloadData('userTableId', { initSort: obj });
});

// 复选框
table.on('checkbox(test)', function (obj) {
  console.warn(obj.checked, obj.data);
  // obj.type === 'all' | 'one'
});

// 行点击
table.on('row(test)', function (obj) { obj.data; obj.tr; });

// 单元格编辑
table.on('edit(test)', function (obj) {
  obj.value; obj.field; obj.data;
});
```

## 重载

```javascript
// 全重载（重置所有配置）
table.reload('userTableId', { url: '/api/new-url', where: {}, page: { curr: 1 } });
// 数据重载（保留结构）
table.reloadData('userTableId', { where: {}, data: [] });
```
