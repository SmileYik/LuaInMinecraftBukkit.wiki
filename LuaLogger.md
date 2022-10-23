在全局变量`self`中的`getLogger`方法可以获取到当前lua插件的一个LuaLogger实例,
通过这个实例, 你可以用以下方法向控制台打印一些消息


### :info
+ **Description**:  在控制台显示一条消息.
+ **Return Type**: **void**
+ **Return Desc**: 
+ **Usage**: `:info(obj:Object)`

|Name|Type|Description|
|-|-|-|
|obj|**Object**|要显示的内容.|
### :warning
+ **Description**:  在控制台显示一条警告.
+ **Return Type**: **void**
+ **Return Desc**: 
+ **Usage**: `:warning(obj:Object)`

|Name|Type|Description|
|-|-|-|
|obj|**Object**|要显示的内容.|
### :severe
+ **Description**:  在控制台显示一条错误.
+ **Return Type**: **void**
+ **Return Desc**: 
+ **Usage**: `:severe(obj:Object)`

|Name|Type|Description|
|-|-|-|
|obj|**Object**|要显示的内容.|