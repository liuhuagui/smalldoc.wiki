### 库类型
为提高`接口文档的可读性`以及`文档的生成速度`，有时我们需要忽略一些参数类型的`源码结构`和`注释`，让smalldoc不去解析它。通常，这些类是我们耳熟能详的。smalldoc默认包含的库类型如下：
- 八大基本类型，以及他们的包装类型
- <kbd>java.</kbd>包下的所有类，例如`java.lang.String`、`java.math.BigDecimal`
- <kbd>javax.</kbd>包下的所有类，例如`javax.servlet.http.HttpServletRequest`、`javax.servlet.http.HttpServletResponse`
- <kbd>org.springframework.</kbd>包下的所有类，例如`org.springframework.web.multipart.MultipartFile`、`org.springframework.web.multipart.MultipartRequest`

特殊的，我们可以使用属性`smalldoc.library-type-qualified-names`或`smalldoc.library-type-packages`来增加额外的`库类型`，详情可见 [属性附录...](https://github.com/liuhuagui/smalldoc/wiki/Properties-Appendix)

### 实体类型
不是`库类型`就是实体类型。

### 实体字段
`实体类型`的字段，都称为`实体字段`

### 非实体字段
`库类型`的字段，都称为`非实体字段`

### 继承字段
继承于父类或祖先类的字段都称为`继承字段`

### 非继承字段
在当前类中直接声明的字段都成为`非继承字段`

### 文档化类
需要生成文档的类，通常是指定义API接口的`Controller`类。如果这部分类没有在`source-paths`给出的默认路径中包含，那么你需要把包含这些类的目录的绝对路径，使用`source-paths`指定。详情可见 [属性附录...](https://github.com/liuhuagui/smalldoc/wiki/Properties-Appendix)

### 非文档化类
有些类，并不需要生成文档，但是它们可能是声明API接口的参数，返回值，甚至是注解的类，大多数时候我们需要它们包含在源码中的注释信息用来丰富文档的内容。同样的，像 **文档化类** 一样，如果这部分类没有在`source-paths`给出的默认路径中包含，那么你需要把包含这些类的目录的绝对路径，使用`source-paths`指定。详情可见 [属性附录...](https://github.com/liuhuagui/smalldoc/wiki/Properties-Appendix)
