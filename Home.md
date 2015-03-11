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

根据不同使用场景调用相应api，可调用api如下

`/**显示基本内容框`  

 `* content ：显示内容`

 `* title ：窗口标题（不传则使用默认）`

 `*/`

`$.xuebox.open(content,title)`

`/**显示载入jquery选择器内容`

 `* selector ：要显示内容的有效jquery选择器`

 `* title ：窗口标题（不传则使用默认）`

 `*/`

`$.xuebox.local(selector, title)`

 
`/**信息提示框`

 `* msg ：显示内容`

 `* title ：窗口标题（不传则使用默认）`

 `*/`


`$.xuebox.dialog (msg,title)`

 
`/**信息确认框`

 `* msg ：显示内容`

 `* redirect:确认后跳转地址`

 `* title ：窗口标题（不传则使用默认）`

 `*/`

`$.xuebox.confirm (msg,redirect,title)`

 
`/**ajax内容载入`

 `* url: ajax请求地址`

 `* title ：窗口标题（不传则使用默认）`

 `*/`

`$.xuebox.ajax(url, title)`

 
`/**iframe内容载入`

 `* url: iframe载入页面地址`

 `* title ：窗口标题（不传则使用默认）`

 `*/`

`$.xuebox.iframe (url, title)`

 
`/*`

 `* 关闭弹窗`

 `*/`

`$.xuebox.close ()`

api调用，观看使用实例点击 [xueBox Demo](http://blog.xuefree.com/xuebox/xuebox_demo.html)

   ` //简单内容载入框`

	`$("#simple").click(function(){`

		`$.xuebox.open('这是一个简单内容载入框，简单测试','内容测试标题');`

	`})`

	`//载入jquery选择器内容`

	`$("#selector").click(function(){`

		`$.xuebox.local('#selectorCon');`

	`})`

	`//信息提示框`

	`$("#dialog").click(function(){`

		`$.xuebox.dialog('重要信息提示！');`

	`})`

	`//确认信息框`

	`$("#confirm").click(function(){`

		`$.xuebox.confirm('确认后将跳转到http://blog.xuefree.com', 'http://blog.xuefree.com', '确认跳转吗？');`

	`})`

	`//ajax内容`

	`$("#ajaxCon").click(function(){`

		`$.xuebox.ajax('http://blog.xuefree.com/xuebox/test.html', '载入test页面');`

	`})`

	`//iframe内容`

	`$("#iframeCon").click(function(){`

		`$.xuebox.iframe('http://www.baidu.com', '载入iframe页面');`

	`})`
高级应用场景实例
`       //内容列表中删除确认功能`

       `//如：<a class="del" href="delete.php?id=1">删除</a>`

       `//    <a class="del" href="delete.php?id=1">删除</a>`

 
       `$(".del").click(function(){`

		`$.xuebox.confirm('确认删除吗？', '提示:', this.href);`

	`})`
若用任何问题，请发信到下面邮件，或本页留言，共同探讨学习。

**Email:** admin@xuefree.com