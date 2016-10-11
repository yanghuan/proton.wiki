##1.使用python无法运行此程序
只支持python3，还需要安装xlrd库用以支持读取excel。
##2.导出是否快速
在实际使用中，有50多个excel,每个excel一个或者多个需要导出的sheet页，导出2次，一次客户端，一次服务器，后调用自动读取代码生成工具（[CSharpGeneratorForProton](https://github.com/sy-yanghuan/CSharpGeneratorForProton)） 共耗时5-8秒。得益于xlrd良好的性能，导出速度不在是问题。