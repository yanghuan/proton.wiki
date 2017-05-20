## 详细导出规则说明
### 1.标记Sheet页为可导出
![](https://github.com/yanghuan/proton/blob/master/raw/zh/sheet.png)  
标识符需满足C语言的命名规则，后面提及的标识符均按此要求。  
### 2.表头格式
#### 格式1(常用格式，每一行可认为是一个对象)
![](https://github.com/yanghuan/proton/blob/master/raw/zh/title1.png)  
前4行为表头，描述了导出的格式与信息，下面逐行解释。  
- 第一行是描述信息
- 第二行是字段的类型信息，有基本类型（int,string,double,bool）、数组以及结构体，[后面会详细描述](https://github.com/yanghuan/proton/wiki/document_zh#3%E5%AD%97%E6%AE%B5%E7%B1%BB%E5%9E%8B)
- 第三行是字段名，需满足标识符定义
- 第四行是导出标记，配合命令行参数“-s”使用,可控制此列是否被导出  
- 从第5行开始，是数据部分

#### 格式2（配置参数格式）
![](https://github.com/yanghuan/proton/blob/master/raw/zh/title2.png)  
列数量固定为5，分别是字段名，字段值，字段类型，导出标记，描述信息，表头仅一行，其余为数据部分。  
此种格式一般用来配置一些全局参数或者多语言文本信息等  

## 3.字段类型
包含基本类型（int,string,double,bool）、数组以及结构体，参考C语言语法设计，简洁易懂，下面逐个介绍
- int  整形
- string  字符串类型
- double  小数类型
- bool  布尔类型，填写数值的话，0为假,其余为真,填写字符串的话，false、no、off为假，true，yes，on为真（大小写不敏感）
- []  数组类型，可与基本类型以及结构体嵌套。例如类型为“int[]”, 值可为“[1,2,3,4,5]”,首尾的“[]”可不填写，简易写法为“1,2,3,4,5”
- {}  结构体类型，可与数组嵌套。例如“{string Name:int Age}”,值可为“{张三:23}”，首尾的“{}”可不填写,简易写法为“张三:23”  

## 4.注释(使部分数据不导出)
- 行注释，此行第一列的单元格为空或者第一个字符为“#”，表明注释掉此行，此行数据不导出
- 列注释，此列的字段名，字段类型中有一个不填写，此列不完整，此列不会导出
- 段落注释，从某一行开始，连续3行均为空白行，后续行跳过，均不会导出

## 5.外键关联检查
经常2张表之间存在关联，例如表A中存在字段“IdOfB”,此字段的值来自B表中的主键“Id”
![](https://github.com/yanghuan/proton/blob/master/raw/zh/check.png)  
只允许int或者string类型的字段存在外键关联语法，语法大致表述为 int|string([sheet].[field])  
*此功能在项目中实际使用较少，在自动生成的配置读取代码的框架中可通过继承的方式在派生类中进行检查、关联、重组织表结构等，具体可参考[CSharpGeneratorForProton](https://github.com/yanghuan/CSharpGeneratorForProton)*

## 6.Merging multiple sheet pages
![](https://github.com/yanghuan/proton/blob/master/raw/zh/combine.png)  
This configuration will merge the following configuration items into the first configuration item and export it. The first configuration item has a header format of [format 2](https://github.com/yanghuan/proton/wiki/document_en#format-2-configuration-parameter-format).

## 实例工程
https://github.com/yanghuan/proton#实例工程

交流讨论
-------
- [常见问题](https://github.com/yanghuan/proton/wiki/FAQ_zh)
- [Issues](https://github.com/yanghuan/proton/issues)
- 邮箱：sy.yanghuan@gmail.com



## *Please Enjoy*