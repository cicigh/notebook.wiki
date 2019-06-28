## wiki简介：
https://help.github.com/en/articles/about-wikis
>wiki只有在公共仓库才可以用
>Wiki 是一种在网络上开放且可供多人协同创作的超文本系统。

## wiki笔记例子
https://github.com/pezy/blog/wiki

## wiki页面管理：
https://lpd-ios.github.io/2017/07/11/GitHub-Wiki-Introduction/
>* Add a custom footer添加页脚————实际上就是一个普通的 Create new page 页面，不过标题需要设为 _Footer 并且不能修改
>* 可以放置多个超链接在这里供读者在阅读完某一页后快速跳转到关键的章节或页面去,如：
>>[Installation](https://github.com/onevcat/Kingfisher/wiki/Installation-Guide) - [Cheat Sheet](https://github.com/onevcat/Kingfisher/wiki/Cheat-Sheet) - [FAQ](https://github.com/onevcat/Kingfisher/wiki/FAQ) - [API Reference](http://onevcat.github.io/Kingfisher/)
>* Add a custom sidebar添加侧边栏
>>## Getting Started
>>* [Getting Started with Kingfisher](https://github.com/onevcat/Kingfisher/wiki/Getting-Started-with-Kingfisher)
>>* [Install Kingfisher](https://github.com/onevcat/Kingfisher/wiki/Installation-Guide)
>>* [Cheat Sheet](https://github.com/onevcat/Kingfisher/wiki/Cheat-Sheet)
>>* [API Reference](http://onevcat.github.io/Kingfisher/)

## github格式化语法：
https://help.github.com/en/articles/about-writing-and-formatting-on-github
>syntax：句法 
>* 有问题可从查看本页面的help按钮，也可参考https://blog.csdn.net/qq_33373173/article/details/81811199
>* \# ## ###   一级、二级、三级标题  
>* \>  使用引用格式  
>* 有序列表————只需在每行前面加上一个数字
>* 无序列表————可以在每行前加*，+或 -
>* 列表项————可以包含多个段落，但每个段落必须缩进至少4个空格或制表符
>* 代码块————将整个块缩进至少4个空格或一个选项卡。
>>\`\`\`这里写代码\`\`\`
>* 水平线————在一条线上放置三个或更多连字符，星号或下划线。 连字符，星号或下划线之间允许有空格。
>* 内联————要显示给用户的文本放在方括号中——例如，[GitHub]（https://github.com/）内联链接允许相对路径。
>* 引用————要创建参考链接，请使用两组方括号。 [[my internal link | internal-ref]]将链接到内部引用internal-ref。
>* 重点————星号（*）和下划线（_） 
>* 斜体————例如：\_要斜体的文字\_
>* 粗体————使用<strong>标记将双星号（**）或双下划线（__）视为粗体,例如：\*\*要加粗的文字\*\*
>>要创建斜体或粗体文本，只需将单词换成单/双星号/下划线即可。 例如，**我的双重强调文本**成为我的双重强调文本，*我的单一强调文本*成为我的单一强调文本。
>* 文本中间夹杂代码————只需将代码包装在反引号（\`）中。 如\`代码写在这里\`
>* 图像————以感叹号（！）开头的语法。 
>>例如，如果你想用https://github.com/unicorn.png链接到备用文本My Unicorn的图像，你会写！[My Unicorn]（https://github.com/unicorn.png）。

>>\![图片代替文字](图片地址)  //原图显示
>>\![图片代替文字](图片地址=LenthxWidth) //设置高宽
>* 显示实际url的链接————如果要创建显示实际URL的链接，markdown允许您快速将URL包装在<和>中以执行此操作。 例如，通过编写<https://github.com/>可以轻松生成链接https://github.com/。
>* 转义字符————反斜杠（\）转义字符
>* 表格——表格也是可以显示的，最方便的方法是到这个网址复制粘贴：http://www.tablesgenerator.com

|  学号  |   名字  |  年龄  |  性别  |
|--------|--------|--------|-------|
|   01   |   牛牛 |  3     |    /  |

>* 下拉列表————例如：
<details>
  <summary>这里是下拉</summary>
  
  这里是下拉内显示的内容，记得先空一行
</details>