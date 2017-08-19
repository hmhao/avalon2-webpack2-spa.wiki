# 参数
- `showPages: Number` // 可点选的页目数量，默认值`5`
- `totalPages: Number` // 总页数，默认值`1`
- `currentPage: Number` // 当前页，默认值`1`
- `align: Number` // 对齐，可选值 `-1`:左 | `0`:中 | `1`:右，默认值`-1`
- `firstText: String` // 首页文本，空字符时不显示，默认值`''`
- `prevText: String` // 上一页文本，默认值`上一页`
- `nextText: String` // 下一页文本，默认值`下一页`
- `lastText: String` // 末页文本，空字符时不显示，默认值`''`

# 方法
- `toPage(page)` // `page`为跳转的页数


# 事件
- `onPageChange`

# 例子
- [例子1](https://github.com/hmhao/avalon2-webpack2-spa/blob/master/src/page/ListPanel.js)
- [例子2](https://github.com/hmhao/avalon2-webpack2-spa/blob/master/src/page/GridPanel.js)
