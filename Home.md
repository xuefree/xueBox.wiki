xueBox为一款供初学者研究学习的jquery弹窗插件，使用给JQuery对象下添加命名空间方式开发，并非基于对象方式开发，不能直接应用于jquery对象，调用时请自行编写对象调用代码，您可以方便进行二次开发。
另外本插件主要供学习使用，并未进行深度美化，若你想使用于项目中请修改代码自行美化
xueBox提供遮罩层功能，并提供了普通内容载入、载入jquery选择器内容、载入ajax内容、载入iframe页面、信息提示、确认提示等主流功能。
使用方法：
引入jquery及xueBox js文件

`<script type="text/javascript" src="/jquery-1.11.1.min.js"></script>`
`<script type="text/javascript" src="/jquery.xuebox.js"></script>`
初始化xuebox传入配置选项，

`var option = {boxPosition:'center', maskOpacity: 80}`
`//所有可用配置参数，见下面，使用默认设置可不传递option`
`$.xuebox(option);`
可覆盖重写的默认配置参数
`//默认标题`
`boxTitle:'提示信息',`
`//遮罩层id`
`maskId: 'xueMask',`
`//内容框id`
`boxId: 'xueBox',`
`//关闭事件类名`
`closeClass:'xueClose',`
`//是否显示遮罩层`
`hasMask: true,`
`//遮罩颜色`
`maskColor: '#000',`
`//点击遮罩是否关闭`
`maskClose: true,`
`//遮罩层透明度`
`maskOpacity: 50,`
`//内容框位置 center居中，top顶部`
`boxPosition:'center'`