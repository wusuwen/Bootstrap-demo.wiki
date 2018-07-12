1.默认的导航栏
 .创建一个默认的导航栏的步骤如下：
   向 <nav> 标签添加 class .navbar、.navbar-default* 。
   向上面的元素添加 role="navigation"，有助于增加可访问性。
   向 <div> 元素添加一个标题 class .navbar-header，内部包含了带有 class navbar-brand 的 <a> 元素。这会让文本看起来更大一号。
   为了向导航栏添加链接，只需要简单地添加带有 class .nav、.navbar-nav 的无序列表即可。
2.响应式的导航栏
   要折叠的内容<div>中必须要包含class .collapse、.navbar-collapse    
3.导航栏中的表单
   使用 .navbar-form class。这确保了表单适当的垂直对齐
4.导航栏中的按钮
   可以使用 class .navbar-btn 向不在 <form> 中的 <button> 元素添加按钮，按钮在导航栏上垂直居中。.navbar-btn 可被使用在 <a> 和 <input> 元素上。
5.导航栏中的文本
  使用 class .navbar-text。这通常与 <p> 标签一起使用，确保适当的前导和颜色。
6.结合图标的导航链接
  使用 class glyphicon glyphicon-* 来设置图标
7.组件对齐方式
  使用实用工具 class .navbar-left 或 .navbar-right 向左或向右对齐导航栏中的 导航链接、表单、按钮或文本 这些组件。这两个 class 都会在指定的方向上添加 CSS 浮动。
8.固定到顶部
  想要让导航栏固定在页面的顶部，请向 .navbar class 添加 class .navbar-fixed-top
9.固定到底部
  想要让导航栏固定在页面的底部，请向 .navbar class 添加 class .navbar-fixed-bottom
10.静态的顶部
  创建能随着页面一起滚动的导航栏，请添加 .navbar-static-top class。该 class 不要求向 <body> 添加内边距（padding）
11.反色的导航栏
  为了创建一个带有黑色背景白色文本的反色的导航栏，只需要简单地向 .navbar class 添加 .navbar-inverse class 即可 
navbar-inverse
面包屑导航（Breadcrumbs）
面包屑导航（Breadcrumbs）是一种基于网站层次信息的显示方式。以博客为例，面包屑导航可以显示发布日期、类别或标签。它们表示当前页面在导航层次结构内的位置。
Bootstrap 中的面包屑导航（Breadcrumbs）是一个简单的带有 .breadcrumb class 的无序列表

