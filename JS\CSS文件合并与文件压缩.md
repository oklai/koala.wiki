### 在文件头部插入其他文件内容
```js
// @koala-prepend "jquery.js"

// jQuery is ready
$(function(){
  // TODO
})
```

### 在文件底部插入其他文件内容
```js
// @koala-prepend "jquery.js"
// @koala-append "other.js"

$(function(){
  // TODO
})

// the content of other.js will be combine into here
```

### 合并CSS "@import" 文件
```css
@import url("reset.css");
@import "./libs/jquery.ui/jquery.ui.css";

/*For this page*/
body {}
```
![combine import option](http://ww1.sinaimg.cn/small/6fb2c1e4gw1e889utn06pj205d04v0so.jpg)

默认不开启这个功能，需选中`Combine Import`选项；开启后将合并import文件代码至源文件。

### Convert CSS images to base64
css中的图片url可转换为base编码，启用规则为在image url末尾增加参数"?base64".

*(注意base64转换仅限本地图片)*

Source code:
```css
#test {
	background: url(../img/logo.png?base64) no-repeat;
}
```

Output Code:
```css
#test {
	background: url(data:image/png;base64,R0lGODlhEAAQAMQAAORHHOVS.....) no-repeat;
}
```