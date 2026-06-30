# tabs — 标签页

**依赖**: `['component']`

```javascript
layui.use(['tabs'], function () {
  'use strict';
  var tabs = layui.tabs;

  tabs.render({
    elem: '#demoTabs',
    id: 'tabsId',
    closable: true,
    header: [{ title: '首页', id: 'tab1' }, { title: '新闻', id: 'tab2' }],
    body: ['首页内容', '新闻内容'],
    index: 0
  });

  tabs.add('tabsId', { title: '新标签', content: '内容', id: 'tab3', mode: 'append' });
  tabs.change('tabsId', 'tab1');
  tabs.close('tabsId');
  tabs.closeMult('tabsId', 'other');
  tabs.refresh('tabsId');

  // 事件
  tabs.on('afterChange(tabsId)', function (data) { });
  tabs.on('beforeClose(tabsId)', function (data) { return false; });
});
```
