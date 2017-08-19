# 参数
- `tabs: Array\<Object\>` // 标签页
  - `title: String` // 标题
  - `content: String` // 内容，可以是`html`字符串
- `index: Number` // 当前激活的标签`index`值，默认值`0`
- `trigger: String` // 标签页触发切换的事件，可选值`click | hover`，默认值`click`
- `delay: Number` // 标签页切换前等待的时间，当`trigger`为`hover`时防止鼠标只是经过时引起切换，默认值`300`
- `active: String` // 标签页激活时的`class`，默认值`active`

# 事件
- `beforeSwitch`
- `afterSwitch`

# [例子](https://github.com/hmhao/avalon2-webpack2-spa/blob/master/src/page/TabsPanel.js)
