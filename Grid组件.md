# 参数
- `title: String` // 表格标题
- `style: Array\<String\>` // 表格样式，参考`bootstrap`
- `columns: Array\<Object\>` // 表格列定义
  - `field: String` // 字段名
  - `title: String` // 标题
  - `width: String` // 列宽度
  - `sort: Boolean` // 是否可排序，默认值`false`
  - `sortOrder: String` // 排序方向，可选值`up`和`down`
  - `sortFn: Function` // 排序函数，默认使用`avalon.filters.orderBy`
  - `formatter: String | Function` // 格式化函数，如果传递`datetime`或`date`则使用`avalon.filters.date`
- `multiple: Boolean` // 是否允许多选，默认值`true`
- `pageSize: Number` // 表格每页显示的数目，默认值`5`

# 方法
- `setData(data, append)` // `data`为`columns`定义一致的数据，`append`为是否追加数据
- `getSelected()` // 获取当前选中的表格项

# 事件
- `onSelect`

# [例子](https://github.com/hmhao/avalon2-webpack2-spa/blob/master/src/page/GridPanel.js)
