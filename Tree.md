# 参数
- `nodes: Array\<Object\>` // 树节点
  - `nodes: Array\<Object\>` // 树子节点
  - `text: String` // 树节点文本
  - `state: String` // 树节点状态，可选值`expand`和`collapse`
- `$nodeIcon`: String // 节点图标`class`，默认值`''`
- `$checkbox`: Boolean // 节点是否带`checkbox`，默认值`false`
- `$checkedIcon`: String // 选中的复选框图标`class`，默认值`icon-check`
- `$uncheckedIcon`: String // 没选中的复选框图标`class`，默认值`icon-unchecked`
- `$expandIcon`: String // 展开图标`class`，默认值`icon-minus`
- `$collapseIcon`: String // 收起图标`class`，默认值`icon-plus`
- `$cascadeCheck`: Boolean // 是否级联检查，默认值`true`

# 方法
- `getSelected()` // 获取选中的节点
- `getParents(node)` // 获取指定节点`node`的父节点
- `getNode(path)` // 获取指定`path`的节点
- `expandNode(node)` // 展开指定`node`
- `collapseNode(node)` // 收起指定`node`
- `toggleSelect(node)` // 展开或收起指定`node`

# 事件
- `onBeforeSelect`
- `onSelect`
- `onBeforeExpand`
- `onExpand`
- `onBeforeCollapse`
- `onCollapse`
- `onCheck`

# [例子](https://github.com/hmhao/avalon2-webpack2-spa/blob/master/src/page/TreePanel.js)
