
![91SX(_IWMVN3C 02(LK2Q(6](https://user-images.githubusercontent.com/108640492/177074419-9741a11d-12f2-4d6c-92ca-29811f40469c.png)






2022-7-03 Day-1：
HTML开始 to HTML CSS

2022-7-04 Day-2:

**HTML 图像：**

涉及到相关标签：图像标签<img>和源属性（Src）
<img>是空标签，只含属性且没有闭合标签（</img>）
源属性(src)指“sorce”。源属性的值是图像的 URL 地址。
 eg: img src="url"
URL 指存储图像的位置。如果名为 "boat.gif" 的图像位于 www.luobin.com.cn 的 images 目录中，那么其 URL 为 http://www.luobin.com.cn/images/boat.gif。
浏览器将图像显示在文档中图像标签出现的地方。如果你将图像标签置于两个段落之间，那么浏览器会首先显示第一个段落，然后显示图片，最后显示第二段。

替换文本属性（Alt）

alt 属性用来为图像定义一串预备的可替换的文本。替换文本属性的值是用户定义的。
img src="boat.gif" alt="Big Boat" * 
相关应用：

背景图片：<body background="/i/eg_background.jpg">
![D2$K~HWR{R56VF@1RE{20}5](https://user-images.githubusercontent.com/108640492/177070108-6944079f-c58a-42dd-8295-646d800a420f.png)

图片排列：<p>图像 img src="url" align="bottom" 在文本中</p>
<p>图像 img src="url" align="middle" 在文本中</p>
<p>图像 img src="url" align="top" 在文本中</p>

图片浮动：（img src ="url" align ="left" ）（img src ="url" align ="right"） 

（align 对齐属性 ， left/right控制左右）

图片大小： 通过width（宽）height(高) 两个属性的值来规定图片大小
 
图像链接：< a href="url" > <img src="url> < /a>
通过在<a>标签中嵌入<img>标签来实现

图像映射：利用map定义图像地图
利用标签area定义图片可点击的部分

eg：通过map定义图像地图，然后在map标签内部通过area定义图片可以点击的部分从而实现点击图片某一部分然后打开指定网页的目的

map  area /map

图片标签整理：

img (定义图像)

map(定义图像地图)

area(定义图像可点击部分)

**HTML表格**

每个表格都由//<table>标签开始

每个表格行都由//<tr>标签开始

每个表格数据都由//<td>标签开始

表格还具有frame（边框）属性

HTML  iframe

用于在网页内显示网页

用法： //<iframe src="url"> </iframe> 

width height 设置页面内页面的宽度与高度

//<iframe src="url" width="xxx" height="xxx"> </iframe>

HTML 文件路径：

文件路径描述了网站文件夹结构中某个文件的位置

文件路径在链接外部文件时会被用到：

1.网页

2.图像

3.样式表

4.javascript

类型：

绝对文件路径(指向因特网文件的完整URL)
// img src="https://www.xxx.com.cn/images/picture.jpg"

相对文件路径(指向了相对于当前页面的文件)
eg:// img src="/xxx/xxx.jpg"

2022-7-04 Day-3:
HTML DOM学习

事件监听器-addEventListener（）
