## QuickVFL支持配置的层次
QuickVFL支持多个层次的配置，你可以根据你项目的情况进行选择
- 子类的配置。当你要写自己的View时，必须要使用这个方式进行配置。方式是实现方法-(BOOL)QConfigWithKey:value:
- 系统控件的配置。你直接使用了系统的控件。如果你要做配置，用这种方式是最直接的。方式是在Category里实现方法-(BOOL)q_configWithKey:value:
- QuickVFL对系统控件的配置。

### 三种方式的优先级别
子类配置>你定义的系统控件配置>QuickVFL对系统控件的配置

对于一个关键词，优先级高的方式优先应用。

### 子类配置的说明
API：
```
/**
 *  控件使用键值进行自我配置。
 *
 * @param key 目标键
 * @param value 可以使用的值
 *
 * @return 是否已经成功处理了此键值对。如果没有成功处理，框架会
 * 继续寻找其他的配置器。
 **/
-(BOOL)QConfigWithKey:(NSString *)key value:(id)value;
```
你只要实现这方法就可以。QuickVFL会自动探测并调用。

### 系统控件的配置
你碰不到系统控件的代码，你能做的就只有添加一个category，然后附加上配置行为。因此，对于一个控件，你不能在多个地方做配置。

API：
```
/**
 *  控件使用键值进行自我配置。
 *
 * @param key 目标键
 * @param value 可以使用的值
 *
 * @return 是否已经成功处理了此键值对。如果没有成功处理，框架会
 * 继续寻找其他的配置器。
 **/
-(BOOL)q_configWithKey:(NSString *)key value:(id)value;
```

## QuickVFL已经支持的控件和配置项
### UIView
以下的配置项适用所有的UIView的子类
- backgroundColor: 字符串。必须以#打头，并且是16进制的颜色值。可以带上Alpha值。例子：#00FF00, #FF0000FF
- alpha: 浮点数。0～1之间的数值。
### UILabel
- text: 字符串。标签的文本。
- numberOfLines: 整数。标签的最大行数。
- textColor: 字符串。定义跟backgroundColor一致。
- fontSize: 浮点数。字体的大小。
- textAlignment: 整数。文本的对齐方式。值分别有如下：
	- 0: 左对齐
	- 1: 居中对齐
	- 2: 右对齐
	- 3: Justified
	- 4: Natual

### UIButton
- text: 字符串。按钮的文本。
- textColor: 文本颜色。定义跟backgroundColor一致。

### UITextField
- placeHolder: 字符串。输入框的占位字符串
- text: 字符串。输入框的文本。
- textColor: 字符串。定义跟backgroundColor一致。
- fontSize: 浮点数。字体的大小。