# element — 布局模块

**依赖**: `component`, `laytpl`

```javascript
layui.use(['element'], function () {
  'use strict';
  var element = layui.element;

  // Tab 操作
  element.tabAdd('filter', { title: '新标签', content: '内容', id: 'tabId' });
  element.tabDelete('filter', 'tabId');
  element.tabChange('filter', 'tabId');

  // 进度条
  element.progress('filter', '50%');

  // 渲染（必须在动态添加 element 组件后调用）
  element.render();               // 全部重绘
  element.render('nav');           // 仅导航
  element.render('progress');      // 仅进度条

  // 事件
  element.on('tab(filter)', function (data) { data.index; data.elem; });
  element.on('nav(filter)', function (elem) {
    // ⚠️ elem 是被点击的 <li> 元素本身，不是 { elem } 对象
    $(elem).text();
  });
});
```

## 组件 HTML 结构

### Nav
```html
<ul class="layui-nav" lay-filter="demo">
  <li class="layui-nav-item layui-this"><a href="">首页</a></li>
  <li class="layui-nav-item">
    <a href="">产品</a>
    <dl class="layui-nav-child">
      <dd><a href="">产品A</a></dd>
    </dl>
  </li>
</ul>
```

### Breadcrumb
```html
<span class="layui-breadcrumb" lay-separator=">">
  <a href="">首页</a>
  <a href="">产品</a>
  <a><cite>当前页</cite></a>
</span>
```

### Collapse
```html
<div class="layui-collapse" lay-accordion>
  <div class="layui-colla-item">
    <h2 class="layui-colla-title">标题</h2>
    <div class="layui-colla-content layui-show">内容</div>
  </div>
</div>
```

### Progress
```html
<div class="layui-progress" lay-filter="demo">
  <div class="layui-progress-bar layui-bg-green" lay-percent="50%"></div>
</div>
```
