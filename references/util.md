# util — 工具集

**依赖**: `lay`, `i18n`, `jquery`
> ⚠️ `util.digital()` **不存在**，使用 `util.digit()` 补零

```javascript
layui.use(['util', 'layer'], function () {
  'use strict';
  var util = layui.util;
  var layer = layui.layer;

  // Fixbar（固定栏）
  util.fixbar({
    bars: [
      { icon: 'layui-icon layui-icon-location', type: 'location', content: '地图' },
      { icon: 'layui-icon layui-icon-cellphone', type: 'mobile', content: '手机版' }
    ],
    default: true,
    click: function (type) {
      if (type === 'top') window.scrollTo(0, 0);
      else layer.msg('点击了 ' + type);
    }
  });

  // Countdown（对象形式）
  util.countdown({
    date: new Date().getTime() + 3600000,  // 1小时后
    now: new Date().getTime(),
    clock: function (result, inst) {
      // result = { d: 天, h: 时, m: 分, s: 秒 }
      $('#cd').text(result.d + '天 ' + result.h + '时');
    },
    done: function (result, inst) {
      // 倒计时结束
    }
  });

  // timeAgo
  var text = util.timeAgo(Date.now() - 3600000);  // "大约 1 小时前"

  // digit（补零）
  var padded = util.digit(5);    // "05"
  var padded2 = util.digit(12);  // "12"

  // toDateString
  var ds = util.toDateString(new Date(), 'yyyy-MM-dd');
});
```
