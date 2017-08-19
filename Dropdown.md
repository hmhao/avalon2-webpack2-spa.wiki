# 参数
- `type: String` // 下拉框样式，可选值`dropdown | btn-group`，默认值`dropdown`
- `trigger: String` // 下拉框触发打开的事件，可选值`click | hover`，默认值`click`
- `text: String` // 文本
- `reverse: Boolean` // 下拉框打开列表的方向，默认值`false`表示向下
- `list: Array\<Object\>` // 下拉框列表
  - `text: String` // 列表项文本
  - `href: String` // 列表项跳转`url`
  - `cb: Function` // 列表项回调，点击时触发

# 事件
- `onOpen`
- `onClose`

# [例子](https://github.com/hmhao/avalon2-webpack2-spa/blob/master/src/page/DropdownPanel.js)
