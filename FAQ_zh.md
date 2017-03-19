## 1.使用python无法运行此程序
只支持python3，还需要安装xlrd库用以支持读取excel。
## 2.导出是否迅速
在实际使用中，有50多个excel,每个excel一个或者多个需要导出的sheet页，导出2次，一次客户端，一次服务器，后调用自动读取代码生成工具（[CSharpGeneratorForProton](https://github.com/sy-yanghuan/CSharpGeneratorForProton)） 共耗时5-8秒。得益于xlrd良好的性能，导出速度不在是问题。
## 3.Excel中格式有错误，如何解决
错误会有良好的错误输出信息，并包含对应的说明，以及行号，列号，可快速定位出错的位置。
## 4.Excel内容更改了，却没有导出
导出时会比对Excel与生成的目标文件的时间戳，若Excel上次修改时间不大于目标文件修改时间，则认为此Excel未修改，不会进行导出操作。可尝试删除目标文件或者强制保存Excel，在进行导出操作。
## 5.没有需要的自动读取代码生成工具
我主要使用C#开发，所以只实现了C#版的工具，其他语言使用者，可自行实现，欢迎提供实现的代码链接，以供需要的同学使用。使用“-c”参数可生成内含excel格式信息的json文件，各个语言可据此实现自动生成读取代码的工具，[具体格式说明](https://github.com/sy-yanghuan/proton/wiki/schema_zh)。
