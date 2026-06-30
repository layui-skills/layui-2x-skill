# layer — 弹层/对话框

**依赖**: `jquery`, `lay`, `i18n`

```javascript
layui.use(['layer'], function () {
  'use strict';
  var layer = layui.layer;
  var $ = layui.$;
```

## 核心方法

```javascript
var index = layer.open({
  type: 1,           // 0=dialog, 1=page, 2=iframe, 3=loading, 4=tips
  title: '标题',
  content: $('#tpl').html(),
  area: ['500px', '400px'],
  offset: 'auto',    // 或 '100px'、['100px','50px']、't'/'b'/'l'/'r'
  btn: ['确认', '取消'],
  btnAlign: 'c',
  shade: 0.3,
  shadeClose: true,
  anim: 0,
  closeBtn: 1,        // 0=无, 1=样式1, 2=样式2
  scrollbar: true,    // 是否允许浏览器滚动条
  fixed: true,
  resize: true,
  maxWidth: 600,
  id: 'myLayer',      // 防止重复
  move: '.layui-layer-title',
  success: function (layero, index) { form.render(); },
  yes: function (index, layero) { layer.close(index); },
  cancel: function (index) { layer.close(index); return false; },
  end: function () { }
});
```

## 快捷方法

```javascript
// Alert
layer.alert('内容', { icon: 1, title: '提示' }, function (index) {
  layer.close(index);
});

// Confirm
layer.confirm('确定删除？', { icon: 3, title: '确认', btn: ['确定', '取消'] },
  function (index) { layer.close(index); },   // yes
  function (index) { layer.close(index); }    // cancel
);

// Msg
layer.msg('操作成功', { icon: 1, time: 2000 });

// Load
var loadIndex = layer.load(1);
layer.close(loadIndex);

// Tips
layer.tips('提示内容', '#someElement', { tips: 2, time: 5000 });

// Prompt
layer.prompt({ title: '请输入', formType: 0 }, function (value, index, elem) {
  layer.close(index);
});
```

## 关闭

```javascript
layer.close(index);          // 按索引关闭
layer.closeAll();            // 关闭全部
layer.closeAll('loading');   // 关闭全部 loading
layer.closeLast();           // 关闭最后一个
```
