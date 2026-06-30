# lay — 工具函数

**依赖**: 无（核心模块，通常无需显式 use）

```javascript
// lay 可通过 layui.lay 或直接通过 layui.xxx() 访问

// 类型检测
layui.type(value);           // 'string'|'number'|'array'|'object'|'date'|...

// 数组判断
layui.isArray([]);           // true

// 排序
layui.sort(arr, 'field', true);  // 按 field 降序

// 对象深拷贝合并
layui.lay.extend({ a: 1 }, { b: 2 });  // { a: 1, b: 2 }

// 树转扁平
layui.lay.treeToFlat(treeData, { childrenKey: 'children' });

// 扁平转树
layui.lay.flatToTree(flatData, { idKey: 'id', parentKey: 'parentId' });

// 数字补零
layui.lay.digit(5);      // '05'
layui.lay.digit(12, 3);  // '012'

// HTML 转义/还原
layui.lay.escape('<div>');     // '&lt;div&gt;'
layui.lay.unescape('&lt;');    // '<'

// 遍历
layui.lay.each([1, 2, 3], function (index, item) { });

// 剪贴板
layui.lay.clipboard.writeText({ text: '复制内容', done: function () { } });
```
