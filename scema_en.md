Use the "-c" parameter to generate a file that contains Excel format information.
例如使用
```cmd
 python proton.py -p "sample.xlsx sample2.xlsx" -f out -e json -c Schema.json -t Conf
```
Export https://github.com/sy-yanghuan/proton/tree/master/raw/en inside sample.xlsx and sample2.xlsx, will be Schema.json file, as follows
```json
[
 {
  "item": "Hero", 
  "exportfile": "out\\HerosConf.xml", 
  "root": "HerosConf", 
  "schema": {
   "Id": [
    "int", 
    "索引"
   ], 
   "Name": [
    "string", 
    "名称"
   ], 
   "MountId": [
    "int", 
    "坐骑"
   ], 
   "Sex": [
    "bool", 
    "性别"
   ], 
   "Height": [
    "double", 
    "身高"
   ], 
   "Weapons": [
    [
     "int"
    ], 
    "武器"
   ], 
   "Property": [
    {
     "Hp": [
      "int"
     ], 
     "Magic": [
      "int"
     ]
    }, 
    "主要属性"
   ], 
   "Bags": [
    [
     {
      "Id": [
       "int"
      ], 
      "Count": [
       "int"
      ]
     }
    ], 
    "背包"
   ]
  }
 }, 
 {
  "item": null, 
  "exportfile": "out\\GlobalConf.xml", 
  "root": "GlobalConf", 
  "schema": {
   "NameLimit": [
    "int", 
    "名字字数限制"
   ], 
   "HitCorrection": [
    "double", 
    "命中修正系数"
   ], 
   "LevelRange": [
    {
     "Min": [
      "int"
     ], 
     "Max": [
      "int"
     ]
    }, 
    "等级区间"
   ], 
   "InitItems": [
    [
     "int"
    ], 
    "初始任务获得道具"
   ]
  }
 }, 
 {
  "item": "Mount", 
  "exportfile": "out\\MountsConf.xml", 
  "root": "MountsConf", 
  "schema": {
   "Id": [
    "int", 
    "索引"
   ], 
   "Name": [
    "string", 
    "名称"
   ]
  }
 }
]
```  
内容是个数组，数组的每一项描述了一个Sheet页的结构信息，其是一个json对象拥有4个字段，下面具体描述。  
- item  当表头格式为[格式1](https://github.com/sy-yanghuan/proton/wiki/document_zh#%E6%A0%BC%E5%BC%8F1%E5%B8%B8%E7%94%A8%E6%A0%BC%E5%BC%8F%E6%AF%8F%E4%B8%80%E8%A1%8C%E5%8F%AF%E8%AE%A4%E4%B8%BA%E6%98%AF%E4%B8%80%E4%B8%AA%E5%AF%B9%E8%B1%A1)时,为Sheet页导出标识。当表头格式为[格式2](https://github.com/sy-yanghuan/proton/wiki/document_zh#%E6%A0%BC%E5%BC%8F2%E9%85%8D%E7%BD%AE%E5%8F%82%E6%95%B0%E6%A0%BC%E5%BC%8F)时，为null

- root 当表头格式为格式1时，为Sheet页导出标识 + ‘s’ + 参数“-t”追加的后缀信息。当表头格式为格式2时，不含中间的字符's'。此字符串也会是生成的配置文件名

- exportfile 导出的配置文件路径

- schema 格式信息，json对象，每个字段对应Excel中一个字段的导出信息。字段名同Excel中的字段名，字段值是一个数组，数组第一项，是类型描述，第二项是字段文本描述信息，一般用来生成注释

读取并分析此json文件，便可以完成代码生成工具的开发，具体编码可参考[CSharpGeneratorForProton](https://github.com/sy-yanghuan/CSharpGeneratorForProton)。