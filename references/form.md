# form — 表单

**依赖**: `lay`, `i18n`, `layer`, `util`

## 自定义验证

```javascript
layui.use(['form', 'layer'], function () {
  'use strict';
  var form = layui.form;
  var layer = layui.layer;
  var $ = layui.$;

  form.verify({
    username: function (value, item) {
      if (!/^[a-zA-Z0-9]{3,12}$/.test(value)) return '用户名须为3-12位字母或数字';
    },
    password: [/^[\S]{6,20}$/, '密码须为6-20位非空白字符'],
    repassword: function (value) {
      if (value !== $('input[name="password"]').val()) return '两次密码输入不一致';
    }
  });
});
```

## 事件

```javascript
// 提交事件 — return false 阻止默认提交
form.on('submit(formDemo)', function (data) {
  data.field;    // 表单数据对象
  data.elem;     // form DOM
  var form = data.form;
  layer.msg(JSON.stringify(data.field));
  return false;
});

// 选择框变更
form.on('select(filter)', function (data) {
  data.elem; data.value; data.othis;
});

// 开关切换
form.on('switch(filter)', function (data) {
  data.elem.checked; data.value;
});
```

## form.render

```javascript
form.render();                 // 全部重绘
form.render('select');         // 仅选择框
form.render(null, 'filter');   // 指定 lay-filter
```

## form.val

```javascript
// 获取
var values = form.val('formFilter');  // { field1: 'value1', field2: 'value2' }
// 设置
form.val('formFilter', { username: 'admin', role: '1' });
```

## 内置验证规则

| 规则 | lay-verify | 说明 |
|------|-----------|------|
| Required | `required` | 非空 |
| Phone | `phone` | `^1\d{10}$` |
| Email | `email` | 标准邮箱 |
| URL | `url` | HTTP/HTTPS |
| Number | `number` | 数字 |
| Date | `date` | yyyy/mm/dd |
| Identity | `identity` | 身份证号 |

多规则: `lay-verify="required|phone"`
