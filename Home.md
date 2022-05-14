这里是关于sudathesis的简介和使用说明。
sudathesis项目源自于毕业论文写作需要，又因为LATEX高度适用于科技类论文的写作需求，所以基于中国科学院大学ucasthesis(莫晃锐版)进行修改，其中大部分底层代码和逻辑继承前者，所做修改工作只是将其适用于苏州大学学位论文排版格式要求。

当前sudathesis 模板满足最新的苏州大学学位论文撰写要求和封面设定。sudathesis 的目标在于提高学位论文的撰写速度，利用LATEX 格式与内容分离的特征，模板将格式设计好后，作者可只需关注论文内容。因为ucasthesis(莫晃锐版)的代码结构一致，注解详细，很大程度上降低了修改要求。
在此感谢前人所做的基础性开发。

以下是使用中涉及的常见情况说明，如果没有提及或者需要了解更加详细的使用可参考[**ucasthesis知识小站**](https://github.com/mohuangrui/ucasthesis/wiki)。

### * [基本说明](https://github.com/sudathesis/sudathesis/wiki/%E5%9F%BA%E6%9C%AC%E8%AF%B4%E6%98%8E)
> #### [系统要求](https://github.com/sudathesis/sudathesis/wiki/%E5%9F%BA%E6%9C%AC%E8%AF%B4%E6%98%8E#%E7%B3%BB%E7%BB%9F%E8%A6%81%E6%B1%82)
> #### [模板编译](https://github.com/sudathesis/sudathesis/wiki/%E5%9F%BA%E6%9C%AC%E8%AF%B4%E6%98%8E#%E6%A8%A1%E6%9D%BF%E7%BC%96%E8%AF%91)
> #### [盲审格式](https://github.com/sudathesis/sudathesis/wiki/%E7%9B%B2%E5%AE%A1%E6%A0%BC%E5%BC%8F)
> #### [基本代码格式](https://github.com/sudathesis/sudathesis/wiki/%E5%9F%BA%E6%9C%AC%E4%BB%A3%E7%A0%81%E6%A0%BC%E5%BC%8F)
### * [文件介绍](https://github.com/sudathesis/sudathesis/wiki/%E6%96%87%E4%BB%B6%E4%BB%8B%E7%BB%8D)
#### 如果以前有使用Latex的经历，除需要关注图注表注以及模板的字体定义外，没有其他需要注意的，下面的常用介绍也不需细看。
#### 请注意。在`Tex/Frontinfo.tex`和`Tex/Frontmatter`中存在多次设置相同信息，例如中英文标题、多位指导教师问题，有的在中间有`\\`，有的在末尾有`\\`，这只是为了满足排版要求，请注意。
### * 格式定义
以下内容部分直接引用自[ucasthesis知识小站](https://github.com/mohuangrui/ucasthesis/wiki)，提供链接跳转。
> #### 字体字号
常用字体如宋体、楷体等可参考[常用字体修改](https://github.com/sudathesis/sudathesis/wiki/%E5%AD%97%E4%BD%93%E5%AD%97%E5%8F%B7#%E5%B8%B8%E7%94%A8%E5%AD%97%E4%BD%93%E4%BF%AE%E6%94%B9)；希腊字符等可参考[特殊字符](https://github.com/sudathesis/sudathesis/wiki/%E5%AD%97%E4%BD%93%E5%AD%97%E5%8F%B7#%E7%89%B9%E6%AE%8A%E5%AD%97%E7%AC%A6)。
>> ###### [字体配置](https://github.com/sudathesis/sudathesis/wiki/%E5%AD%97%E4%BD%93%E5%AD%97%E5%8F%B7#%E5%AD%97%E4%BD%93%E9%85%8D%E7%BD%AE)
>> ###### [常用字体修改](https://github.com/sudathesis/sudathesis/wiki/%E5%AD%97%E4%BD%93%E5%AD%97%E5%8F%B7#%E5%B8%B8%E7%94%A8%E5%AD%97%E4%BD%93%E4%BF%AE%E6%94%B9)
>> ###### [特殊字符](https://github.com/sudathesis/sudathesis/wiki/%E5%AD%97%E4%BD%93%E5%AD%97%E5%8F%B7#%E7%89%B9%E6%AE%8A%E5%AD%97%E7%AC%A6)
> #### 表格设置
推荐使用[Tables Generator](https://www.tablesgenerator.com/)生成所需表格，表格添加标注，标签等可参考[表格常用形式](https://github.com/sudathesis/sudathesis/wiki/%E8%A1%A8%E6%A0%BC%E5%B8%B8%E7%94%A8%E5%BD%A2%E5%BC%8F)；此外，使用下面链接中的表格样式时，需要注意替换标注，将` \bicaption`修改为`\caption`
>> ###### [表格常用形式](https://github.com/sudathesis/sudathesis/wiki/%E8%A1%A8%E6%A0%BC%E5%B8%B8%E7%94%A8%E5%BD%A2%E5%BC%8F) 
>> ###### [添加表注](https://github.com/mohuangrui/ucasthesis/wiki/%E8%A1%A8%E6%B3%A8%E5%9B%BE%E6%B3%A8#%E6%B7%BB%E5%8A%A0%E8%A1%A8%E6%B3%A8)
>> ###### [横排表格](https://github.com/mohuangrui/ucasthesis/wiki/%E6%A8%AA%E6%8E%92%E5%9B%BE%E8%A1%A8)
>> ###### [添加子表](https://github.com/mohuangrui/ucasthesis/wiki/%E5%AD%90%E5%9B%BE%E5%AD%90%E8%A1%A8#%E5%AD%90%E8%A1%A8)
>> ###### [跨页长表](https://github.com/mohuangrui/ucasthesis/wiki/%E8%B7%A8%E9%A1%B5%E9%95%BF%E8%A1%A8)
>> ###### [子表引用](https://github.com/mohuangrui/ucasthesis/wiki/%E5%AD%90%E5%9B%BE%E5%AD%90%E8%A1%A8#%E5%AD%90%E5%9B%BE%E5%AD%90%E8%A1%A8%E5%BC%95%E7%94%A8)
> #### 图片设置
>> ###### [图片常用形式](https://github.com/sudathesis/sudathesis/wiki/%E5%9B%BE%E7%89%87%E5%B8%B8%E7%94%A8%E5%BD%A2%E5%BC%8F)
>> ###### [添加图注](https://github.com/mohuangrui/ucasthesis/wiki/%E8%A1%A8%E6%B3%A8%E5%9B%BE%E6%B3%A8#%E6%B7%BB%E5%8A%A0%E5%9B%BE%E6%B3%A8)
>> ###### [横排图片](https://github.com/mohuangrui/ucasthesis/wiki/%E6%A8%AA%E6%8E%92%E5%9B%BE%E8%A1%A8)
>> ###### [添加子图](https://github.com/mohuangrui/ucasthesis/wiki/%E5%AD%90%E5%9B%BE%E5%AD%90%E8%A1%A8#%E5%AD%90%E5%9B%BE)
>> ###### [跨页长图](https://github.com/mohuangrui/ucasthesis/wiki/%E8%B7%A8%E9%A1%B5%E9%95%BF%E5%9B%BE)
>> ###### [子图引用](https://github.com/mohuangrui/ucasthesis/wiki/%E5%AD%90%E5%9B%BE%E5%AD%90%E8%A1%A8#%E5%AD%90%E5%9B%BE%E5%AD%90%E8%A1%A8%E5%BC%95%E7%94%A8)
> #### [插入公式](https://github.com/sudathesis/sudathesis/wiki/%E6%8F%92%E5%85%A5%E5%85%AC%E5%BC%8F)
> #### [数学环境](https://github.com/sudathesis/sudathesis/wiki/%E6%95%B0%E5%AD%A6%E7%8E%AF%E5%A2%83)
> #### [参考文献](https://github.com/mohuangrui/ucasthesis/wiki/%E6%96%87%E7%8C%AE%E6%A0%B7%E5%BC%8F)
