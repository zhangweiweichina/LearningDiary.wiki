[原文链接](https://www.runoob.com/markdown/md-tutorial.html)

## VSCode支持Markdown

### 插件列表
    1. MarkdownAllInOne Markdown 各种常见的插件
    2. Markdown Preview Github Styling Github预览插件 
    
### Markdown语法

#### 1. 标题分级

#：  一级标题   
##： 二级标题   
以此类推

##### 注意：
A. 标题一共六级     
B. #之后必须有空格

#### 2. 段落
换行：两个及以上空格+回车或者使用一个空行  

```  
段落A

段落B  
```

### 3.字体
斜体 ： 用 * 或者 _ 包裹  
粗体 ： 用 ** 或者 __ 包裹  
斜粗体：用 *** 或者 ___ 包裹  
删除线：用 ~~ 包裹  
下划线：用< U >标签(去空格)  


### 4.分割线
三个以上的*-_，且当前行不能用其他的文本。  

### 5. 脚注
注释内容 [^ 注释名称]。  
[^ 注释名称]: 注释

效果如下：
Visual Studio [^DevTool]。 
[^DevTool]: 微软推出的一种编程工具。  

### 6. 列表
使用*/+/-作为标记，嵌套需要多加四个空格

效果如下：
* 第一项
    * 子项一
    * 子项二
        * 子子项一
        * 子子项二
* 第二项


### 7.区块
使用>开头,可以嵌套

效果如下：  
> 区块A  
内容
> > 子区块

> 区块B

在区块中使用列表，必须使用区块标识>


### 8.代码
A. 使用```开头，并可以指定一种语言做高亮显示
B. 使用`包裹

效果如下：
```cs
Console.WriteLine("Test");
```
或者   
这是函数`function()`的作用

语言列表
| 语言 | 缩写 |
| ---  | --- |
| C++ | cpp |
| C# | cs |
| CSS | CSS |
| Javascript | javascript |
| JSON | json |


### 9.链接
A. [链接名称] (链接地址)  
B. <链接地址> 
    
效果如下:

[QQ](QQ.COM)

QQ.COM

### 10.图片
语法：  
![alt 属性文本] (图片地址)  
![alt 属性文本] (图片地址 “ 可选标题”)

效果如下：
![RUNOOB 图标](http://static.runoob.com/images/runoob-logo.png)

![RUNOOB 图标](http://static.runoob.com/images/runoob-logo.png "RUNOOB")


### 11.表格
语法：  
|是列分隔符   
|--- 是表头和内容行的分隔符  

对齐方式：  
-:  右对齐
:-  左对齐
:-: 居中对齐
