# 参数
- text: String
- type: String // alter样式
- autoClose: Boolean // 是否自动关闭，默认值true
- delay: Number // 自动关闭前等待时间，默认值1000
- global: Boolean // 是否全局定位，默认值false

# 方法
- alert(data) // data是包含text、type、autoClose和delay的对象

调用`avalon.alter`时，显示的是全局的`Alter`组件（应当有且仅有一个传参`global: true`的`Alter`组件）

组件内调用`alter`时，需要给`Alter`组件加入`ref="msg"`参数(`ref`值与后面`$$ref`后的属性要一致)，然后`this.$$ref.msg.alert`

# 例子
- [例子1](https://github.com/hmhao/avalon2-webpack2-spa/blob/master/src/App.js)
- [例子2](https://github.com/hmhao/avalon2-webpack2-spa/blob/master/src/page/GridPanel.js)