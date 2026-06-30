# upload — 文件上传

**依赖**: `lay`, `i18n`, `layer`

```javascript
layui.use(['upload', 'element', 'layer'], function () {
  'use strict';
  var upload = layui.upload;
  var element = layui.element;
  var layer = layui.layer;
  var $ = layui.$;

  upload.render({
    elem: '#uploadBtn',
    url: '/api/upload',
    method: 'post',
    data: { extra: 'param' },
    headers: { Authorization: 'token' },
    accept: 'images',        // 'images'|'file'|'video'|'audio'
    acceptMime: 'image/*',
    exts: 'jpg|png|gif',
    size: 2048,              // KB — 2MB
    multiple: true,
    number: 5,               // 允许同时上传的文件数
    auto: true,
    field: 'file',
    drag: false,
    text: {                   // 正确 key 名
      error: '上传失败',
      'cross-domain': '跨域上传错误',
      'data-format-error': '数据格式错误',
      'check-error': '文件校验失败',
      'limit-number': '超出最大文件数量',
      'limit-size': '文件大小超出限制'
    },
    choose: function (obj) {
      obj.preview(function (index, file, result) {
        // result = base64
        $('#preview').html('<img src="' + result + '">');
      });
    },
    before: function (obj) {
      this.data = { timestamp: Date.now() };
    },
    done: function (res, index, upload) {
      layer.msg('上传成功');
    },
    error: function (index, upload, res, xhr) {
      layer.msg('上传失败');
    },
    allDone: function (obj) {
      obj.total;        // 总文件数
      obj.successful;   // 成功数（数值）
      obj.failed;       // 失败数（数值）
    },
    progress: function (percent, elem, event, index) {
      element.progress('filter', percent + '%');
    },
    id: 'uploadInstance'
  });
});
```
