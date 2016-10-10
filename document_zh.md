Welcome to the proton wiki!
## 详细导出规则说明
### 1.标记Sheet页为可导出
![](https://github.com/sy-yanghuan/proton/blob/master/raw/zh/sheet.png)  
标识符需满足C语言的命名规则，后面提及的标识符均按此要求。  
### 2.表头格式
## 格式1
![](https://github.com/sy-yanghuan/proton/blob/master/raw/zh/title1.png)  
前4行为表头，描述了导出的格式与信息，下面逐行解释。  
- 第一行是描述信息
- 第二行是字段的类型信息，有基本类型（int,string,double,bool）、数组以及结构体，后面会详细描述
- 第三行是字段名，需满足标识符定义
- 第四行是导出标记，配合命令行参数“-s”使用,可控制此列是否被导出  
- 从第5行开始，是数据部分

## 格式2
![](https://github.com/sy-yanghuan/proton/blob/master/raw/zh/title2.png)  