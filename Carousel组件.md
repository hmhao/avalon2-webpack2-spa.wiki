# 参数
- `interval: Number | Boolean` // 自动轮播展示每帧所停留的时间。如果是`false`，轮播不会自动启动
- `indicators: Array\<Object\>` // 轮播指示项
  - `content: String` // 可以是`html`字符串
  - `active: Boolean` // 默认值`false`
- `indicatorsClass: String` // 轮播指示项样式，默认值`carousel-indicators`
- `items: Array\<Object\>` // 轮播数据项
  - `img: String` // 图片`url`
  - `href: String` // 点击图片跳转的`url`，默认值`javascript:void(0)`，不跳转
  - `caption: String` // 可以是`html`字符串
  - `active: Boolean` // 是否显示，默认值`false`
- `control: Boolean` // 是否显示控制器（左右切换箭头），默认值`true`

# 方法
- `prev()` // 向前
- `next()` // 向后
- `to(index)` // 跳转到`index`项

# 事件
- `beforeChange`
- `afterChange`

# [例子](https://github.com/hmhao/avalon2-webpack2-spa/blob/master/src/page/CarouselPanel.js)