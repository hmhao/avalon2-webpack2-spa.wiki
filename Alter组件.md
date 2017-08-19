# 参数
- `text: String`
- `type: String` // `alter`样式
- `autoClose: Boolean` // 是否自动关闭，默认值`true`
- `delay: Number` // 自动关闭前等待时间，默认值`1000`
- `global: Boolean` // 是否全局定位，默认值`false`

# 方法
- `alert(data)` // `data`是包含`text`、`type`、`autoClose`和`delay`的对象

调用`avalon.alter`时，显示的是全局的`Alter`组件（应当有且仅有一个传参`global: true`的`Alter`组件）

组件内调用`alter`时，需要给`Alter`组件加入`ref="msg"`参数(`ref`值与后面`$$ref`后的属性要一致)，然后`this.$$ref.msg.alert`

# 例子
- [例子1](https://github.com/hmhao/avalon2-webpack2-spa/blob/master/src/App.js)
- [例子2](https://github.com/hmhao/avalon2-webpack2-spa/blob/master/src/page/GridPanel.js)