# webpack到底是干什么的

&emsp;&emsp;webpack其实就是一个打包工具。它可以将各种当下主流的sass，less，tsx,vue,jsx,json甚至png,svg等各种格式的文件转化为浏览器可以识别的html，css，js和图片资源文件。将他们按照各种依赖关系，整合在一起，输出到一个bundle文件中。

# 一、创建package.json

&emsp;&emsp;webpack首先本地创建一个webpack-test文件夹，然后打开命令提示符，进入此目录，执行命令npm init（npm是node.js自带的一个包管理工具，安装node.js就会自动安装npm）。

<div align=center><img src="https://github.com/destiny4/-webpack-vue/blob/master/images/webpack-teach/image1.png"/></div>

如上图所示，执行了命令之后，它会让你写一些信息，你可以写，也可以直接使用enter键下一步，使用默认值。最后一句yes之后，就会在webpack-test目录下生成一个package.json的文件。如下图：

<div align=center><img src="https://github.com/destiny4/-webpack-vue/blob/master/images/webpack-teach/image2.png"/></div>


