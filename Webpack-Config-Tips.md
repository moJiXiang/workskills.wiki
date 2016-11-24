1. 引用sass包中有引用字体的
```sass
@font-face{
  font-family:element-icons;
  src:url(./fonts/element-icons.eot?t=1472440741),
      url(./fonts/element-icons.woff?t=1472440741) format('woff'),
      url(./fonts/element-icons.ttf?t=1472440741) format('truetype'),
      url(./fonts/element-icons.svg?t=1472440741#el-icon) format('svg');
      font-weight:400;
      font-style:normal}
```
配置如下
```javascript
      { 
        test: /\.(png|woff|woff2|eot|ttf|svg)$/,
        loader: 'url-loader?limit=100000' 
      }

```