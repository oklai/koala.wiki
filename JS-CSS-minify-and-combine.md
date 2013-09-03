### Combine js files
#### prepend a file at the begining of another file.
```js
// @koala-prepend "jquery.js"

// jQuery is ready
$(function(){
  // TODO
})
```

#### append a file at the end of another file.
```js
// @koala-prepend "jquery.js"
// @koala-append "other.js"

$(function(){
  // TODO
})

// the content of other.js will be combine into here
```

### Combine imported CSS files
```css
@import url("reset.css");
@import "./libs/jquery.ui/jquery.ui.css";

/*For this page*/
body {}
```
![combine import option](http://ww1.sinaimg.cn/small/6fb2c1e4gw1e889utn06pj205d04v0so.jpg)

Checked `Combine Import` will combine imported CSS files.

### Convert CSS images to base64
Add this parameter behind the relative image url: `?base64`.

*(This feature only supports css currently.)*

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