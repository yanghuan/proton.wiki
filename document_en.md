## Detailed export rule description
### 1.Make the Sheet page available for export
![](https://github.com/sy-yanghuan/proton/blob/master/raw/en/sheet.png)  
Identifiers need to meet the C language naming rules, the following mentioned identifier are required.
### 2.Table Header Rules
#### Format 1 (common format, each row can be considered an object)
![](https://github.com/sy-yanghuan/proton/blob/master/raw/en/title1.png)  
The first 4 behavior headers, which describe the format and information of the export, are explained below. 
- The first line is descriptive information
- The second line is the type of the field information, there are basic types (int, string, double, bool), an array and the structure, [will be described in detail later]().
- The third line is the field name, need to meet the definition of the identifier
- The fourth line is the export tag, with the command line parameter "-s" to use, can control this column is exported 
- Starting at line 5, is the data section

#### Format 2 (configuration parameter format)
![](https://github.com/sy-yanghuan/proton/blob/master/raw/zh/title2.png)  
Column number is fixed to 5, respectively, the field name, field value, field type, export tags, description information, header only one row, the rest for the data part.
This format is generally used to configure some global parameters or multi-language text information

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
- 列注释，此列的描述信息，字段名，字段类型中有一个不填写，此列不完整，此列不会导出
- 段落注释，从某一行开始，连续3行均为空白行，后续行跳过，均不会导出

## 5.外键关联检查
经常2张表之间存在关联，例如表A中存在字段“IdOfB”,此字段的值来自B表中的主键“Id”
![](https://github.com/sy-yanghuan/proton/blob/master/raw/zh/check.png)  
只允许int或者string类型的字段存在外键关联语法，语法大致表述为 int|string([sheet].[field])  
*此功能在项目中实际使用较少，在自动生成的配置读取代码的框架中可通过继承的方式在派生类中进行检查、关联、重组织表结构等，具体可参考[CSharpGeneratorForProton](https://github.com/sy-yanghuan/CSharpGeneratorForProton)*

交流讨论
-------
- [FAQ](https://github.com/sy-yanghuan/proton/wiki/FAQ_en)
- [Issues](https://github.com/sy-yanghuan/proton/issues)
- 邮箱：sy.yanghuan@gmail.com

## *Please Enjoy*