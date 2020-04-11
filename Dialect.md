### 库类型
为提高`接口文档的可读性`以及`文档的生成速度`，有时我们需要忽略一些参数类型的`源码结构`和`注释`，让smalldoc不去解析它。通常，这些类是我们耳熟能详的。smalldoc默认包含的库类型如下：
- 八大基本类型，以及他们的包装类型
- <kbd>java.</kbd>包下的所有类，例如`java.lang.String`、`java.math.BigDecimal`
- <kbd>javax.</kbd>包下的所有类，例如`javax.servlet.http.HttpServletRequest`、`javax.servlet.http.HttpServletResponse`
- <kbd>org.springframework.</kbd>包下的所有类，例如`org.springframework.web.multipart.MultipartFile`、`org.springframework.web.multipart.MultipartRequest`

特殊的，我们可以使用属性`smalldoc.library-type-qualified-names`或`smalldoc.library-type-packages`来增加额外的`库类型`，详情可见 [属性附录...](https://github.com/liuhuagui/smalldoc/wiki/Properties-Appendix)