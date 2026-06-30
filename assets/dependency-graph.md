# 传递依赖速查表 & 错误反向索引

## 模块依赖链

| 模块 | define 声明 | 传递可达的模块 |
|------|------------|---------------|
| `table` | `lay,i18n,laytpl,laypage,form,util` | → form→**layer**, i18n, lay, jquery |
| `form` | `lay,i18n,layer,util` | → **layer**, i18n, lay, jquery |
| `layer` | `jquery,lay,i18n` | jquery, lay, i18n |
| `laydate` | `lay,i18n` | lay, i18n（⚠️ 不含 layer） |
| `tree` | `i18n,component,form` | → form→**layer**, jquery, lay |
| `treeTable` | `table` | → table 全部 + → form→**layer** |
| `dropdown` | `i18n,jquery,laytpl,lay,util` | ⚠️ 不含 layer |
| `upload` | `lay,i18n,layer` | → **layer**, lay, i18n |
| `util` | `lay,i18n,jquery` | ⚠️ 不含 layer |
| `transfer` | `i18n,laytpl,component,form` | → form→**layer** |
| `tabs` | `component` | jquery, lay |
| `colorpicker` | `i18n,component` | jquery, lay, i18n |
| `carousel/slider/rate` | `component` | jquery, lay |

## 常见场景最小 use()

| 场景 | 最小 use() |
|------|-----------|
| 树 + 弹窗 | `['tree', 'layer']` 或 `['tree']`（tree→form→layer 传递可达） |
| 日期 + 弹窗 | ⚠️ **必须** `['laydate', 'layer']`（laydate 不含 layer） |
| 上传 + 进度条 | `['upload', 'element', 'layer']` |
| 下拉 + 弹窗 | ⚠️ 建议 `['dropdown', 'layer']`（dropdown 不含 layer） |
| 工具 + 弹窗 | ⚠️ **必须** `['util', 'layer']` |
| 穿梭框 | `['transfer', 'form']`（transfer→form 传递可达） |

## 错误反向索引

### ReferenceError / TypeError

| 错误 | 原因 | 解决 |
|------|------|------|
| `xxx is not defined` | 模块未在 use() 中声明或传递不可达 | 检查依赖链 |
| `layer is not defined` | 使用 layer 但 use() 中未声明且无传递链 | 添加 `'layer'` |
| `xxx is not a function` | API 名称错误或模块未加载 | 确认 API 名称 |
| `table.render is not a function` | table 未在 use 中声明 | 添加 `'table'` |

### 界面问题

| 现象 | 原因 | 解决 |
|------|------|------|
| 表格空白 | url 返回格式不匹配、缺 parseData | 配置 parseData |
| 搜索不生效 | 动态 select 未调用 form.render | 调用 `form.render('select')` |
| 弹层中表单异常 | 未重新渲染 | 在 success 回调中 `form.render()` |
| 日期选择器不弹出 | elem 选择器无效 | 确认 DOM 已渲染 |
| 树节点不显示 | data 格式不符 | 设置 customName |

### 事件不触发

| 现象 | 原因 | 解决 |
|------|------|------|
| `form.on('submit')` 不触发 | 缺少 `class="layui-form"` 或 `lay-filter` | 添加 |
| `table.on('tool')` 不触发 | 模板缺少 `lay-event` | 添加属性 |
| 事件无响应 | lay-filter 名称不匹配 | 确认一致 |
