# 参数
- accordion: Array\<Object\>
  - title: String
  - content: String // 可以是html字符串
  - active: Boolean // 是否打开，默认值false
- multiple: Boolean // 是否允许多开，默认值false

# 方法
- toggle(item) // item为accordion数组里的对象

# 事件
- onExpand
- onCollapse

# [例子](https://github.com/hmhao/avalon2-webpack2-spa/blob/master/src/page/AccordionPanel.js)
