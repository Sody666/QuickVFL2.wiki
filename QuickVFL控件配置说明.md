## QuickVFL支持配置的层次
QuickVFL支持多个层次的配置：
- 子类的配置。当你要写自己的View时，必须要使用这个方式进行配置。
- 系统控件的配置。你直接使用了系统的控件。如果你要做配置，用这种方式是最直接的。
- QuickVFL对系统控件的配置。

### 三种层次的优先关系
子类配置>你定义的系统控件配置>QuickVFL对系统控件的配置

对于一个关键词，优先级高的配置方式优先应用。

### 子类配置的说明
API：
```
/**
 *  控件使用键值进行自我配置。
 *
 * @param key 目标键
 * @param value 可以使用的值
 * @param holder 控件的持有者。一般情况下是VC
 *
 * @return 是否已经成功处理了此键值对。如果没有成功处理，框架会
 * 继续寻找其他的配置器。
 **/
-(BOOL)QConfigWithKey:(NSString *)key value:(id)value holder:(id)holder;
```
你只要在你的子类里实现这方法，QuickVFL会在布局的时候自动探测并调用。

### 系统控件的配置
你碰不到系统控件的代码，你能做的就只有添加一个category，然后附加上配置行为。因此，对于一个控件，你不能在多个地方做配置。

API：
```
/**
 *  控件使用键值进行自我配置。
 *
 * @param key 目标键
 * @param value 可以使用的值
 * @param holder 控件的持有者。一般情况下是VC
 *
 * @return 是否已经成功处理了此键值对。如果没有成功处理，框架会
 * 继续寻找其他的配置器。
 **/
-(BOOL)q_configWithKey:(NSString *)key value:(id)value holder:(id)holder;
```

## QuickVFL默认支持的控件和配置项
### UIView
以下的配置项适用所有的UIView的子类
- backgroundColor: 字符串。必须以#打头，并且是16进制的颜色值。可以带上Alpha值。例子：#00FF00, #FF0000FF
- tintColor: 字符串。tint颜色。定义跟backgroundColor一致。
- tintAdjustMode: 整数。tint颜色调整模式。它有以下值：
    - 0: UIViewTintAdjustmentModeAutomatic,
    - 1: UIViewTintAdjustmentModeNormal,
    - 2: UIViewTintAdjustmentModeDimmed
- alpha: 浮点数。0～1之间的数值。
- tag: 整数。视图的tag
- enableInteraction: 布尔值。是否开启用户交互。例子: "enableInteraction":false
- clipSubviews: 布尔值。是否限制子视图的范围。
### UILabel
- text: 字符串。标签的文本。
- attributedText: 富文本标题。具体定义请看“AttributedString 配置说明”章节
- numberOfLines: 整数。标签的最大行数。
- textColor: 字符串。文本颜色。定义跟backgroundColor一致。
- fontSize: 浮点数。字体的大小。
- textAlignment: 整数。文本的对齐方式。值分别有如下：
    - 0: 左对齐
    - 1: 居中对齐
    - 2: 右对齐
    - 3: Justified
    - 4: Natual

### UIButton
- text: 字符串。按钮的文本。
- attributedText: 富文本标题。具体定义请看“AttributedString 配置说明”章节
- textColor: 字符串。文本颜色。定义跟backgroundColor一致。
- tapEvent: 字符串。点击事件要响应的回调。比如 "onSubmitButtonClicked:"。请注意，在你布局的时候，传进来的holder里必须要响应此方法，否则会抛异常。

### UITextField
- placeHolder: 字符串。输入框的占位字符串
- text: 字符串。输入框的文本。
- textColor: 字符串。定义跟backgroundColor一致。
- fontSize: 浮点数。字体的大小。
- borderStyle: 整数。输入框的边界风格。值分别有如下：
    - 0: UITextBorderStyleNone,
    - 1: UITextBorderStyleLine,
    - 2: UITextBorderStyleBezel,
    - 3: UITextBorderStyleRoundedRect
- secureText: 布尔值。是否要加密文本。
- adjustToFit: 布尔值。是否自动调整字体大小。
- minFontSize: 浮点数。调整的最小字体。

## AttributedString 配置说明
如果你要使用attributedString配置文本，可使用分段的描述体说明清楚你的样式。每段样式必须要有text字段。每一个分段的样式会自动继承上一段的样式。来一个例子：
```
"attributedText":[
    {
        "text":"Hello",
        "fontSize":10,
        "forgroundColor":"#FF00FF"
    }, {
        "text":"World",
        "fontSize":20,
    },
]
```
以下是支持的关键词：
- text：字符串。必须要有，表示段内文本内容
- clear：布尔值。表示是否要清除此前的段的属性
- fontSize: 浮点数。字体大小。
- ~~NSParagraphStyleAttributeName ->设置文本段落排版格式，取值为 NSParagraphStyle 对象~~
- foregroundColor: 字符串。前景颜色。必须以#打头，并且是16进制的颜色值。可以带上Alpha值。例子：#00FF00, #FF0000FF  
- backgroundColor: 字符串。字体所在区域背景颜色。定义跟前景颜色一致。
- ligature: 布尔值。true表示使用默认连体字符；false表示不使用。
- kern: 整数。设置字符间距，正值间距加宽，负值间距变窄。
- strike: 布尔值。true表示使用删除线，fasle表示不使用。
- strikeColor: 字符串。删除线颜色。定义跟前景颜色一致。 
- underline: 整数。下划线风格。它有以下类型：
    - 0: 没有下划线
    - 1: 单线
    - 2: 粗线
    - 9: 双线 
- underlineColor: 字符串。下划线颜色。定义跟前景颜色一致。  
- stroke: 布尔值。true中空效果，fasle表示填充效果。
- strokeColor: 字符串。填充部分颜色。定义跟前景颜色一致。
- ~~NSShadowAttributeName ->设置阴影属性，取值为 NSShadow 对象~~
- ~~NSTextEffectAttributeName ->设置文本特殊效果，取值为 NSString 对象，目前只有图版印刷效果可用~~
- baselineOffset: 浮点数。设置基线偏移值,正值上偏,负值下偏。
- obliqueness: 浮点数。设置字形倾斜度，正值右倾，负值左倾 
- expansion: 浮点数。设置文本横向拉伸属性，正值横向拉伸文本，负值横向压缩文本 
- ~~NSWritingDirectionAttributeName ->设置文字书写方向，从左向右书写或者从右向左书写~~
- ~~verticalGlyphForm: 布尔值。文字排版方向，true竖排文本，false表示横排文本~~
- ~~link: 字符串，表示设置链接URL地址~~
- ~~NSAttachmentAttributeName ->设置文本附件,取值为NSTextAttachment对象,常用于文字图片混排~~