使用“-c”参数可生成内含Excel格式信息的文件。  
例如使用
```json
 python proton.py -p "sample.xlsx sample2.xlsx" -f out -e json -c Schema.json -t Conf
```
导出https://github.com/sy-yanghuan/proton/tree/master/raw/zh 里面的sample.xlsx和sample2.xlsx，会得到Schema.json文件，内容如下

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
内容是个数组，数组的每一项描述了一个sheet页的结构信息，