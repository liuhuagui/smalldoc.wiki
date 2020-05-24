1. @RequestMapping中produces与consumes在类级别与方法级别的覆盖顺序 （bug）✔️
2. 新增参数配置注释：支持嵌套字段，以.连接  ✔️
3. 将@return扩展，绑定到返回值中（enhancement）
   1. 支持返回结果注释，绑定到TypeVariable或返回结果上
4. Delete Patch Put不支持formdata，要使用Content-Type:application/x-www-form-urlencoded发送（bug）✔️
5. smalldoc-ui，测试数据不可修改（bug）✔️
6. 使支持Valitation，增加`should`列作为提示