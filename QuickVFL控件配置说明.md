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

### 系统控件的配置说明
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

<table>
    <tr>
        <th>关键词</th>
        <th>类型</th>
        <th>说明</th>
    </tr>
    <tr>
        <td>className</td>
        <td>字符串</td>
        <td>指定当前控件的类名</td>
    </tr>
    <tr>
        <td>tapEvent</td>
        <td>字符串</td>
        <td>点击事件的回调。请注意，在你布局的时候，<br>传进来的holder里必须要响应此方法，否则会抛异常。<br>这里的处理和UIControl的tapEvent的处理差别在于，<br>这里使用Tap手势识别进行处理。例子<br>"tapEvent":"onMaskTapped"</td>
    </tr>
    <tr>
        <td>backgroundColor</td>
        <td>字符串</td>
        <td>必须以#打头，并且是16进制的颜色值。可以带上Alpha值。例子：<br>"backgroundColor":"#00FF00", "backgroundColor":"#FF0000FF"</td>
    </tr>
    <tr>
        <td>tintAdjustMode</td>
        <td>整数</td>
        <td>tint颜色调整模式。它有以下值：<br>
    0: UIViewTintAdjustmentModeAutomatic<br>
    1: UIViewTintAdjustmentModeNormal<br>
    2: UIViewTintAdjustmentModeDimmed</td>
    </tr>
    <tr>
        <td>tintColor</td>
        <td>字符串</td>
        <td>tint颜色。定义跟backgroundColor一致。</td>
    </tr>
    <tr>
        <td>alpha</td>
        <td>浮点数</td>
        <td>视图的透明度。0～1之间的数值。</td>
    </tr>
    <tr>
        <td>tag</td>
        <td>整数</td>
        <td>视图的tag</td>
    </tr>
    <tr>
        <td>enableInteraction</td>
        <td>布尔值</td>
        <td>是否开启用户交互。例子：<br>"enableInteraction":false</td>
    </tr>
    <tr>
        <td>clipSubviews</td>
        <td>布尔值</td>
        <td>是否限制子视图的范围。</td>
    </tr>
    <tr>
        <td>contentMode</td>
        <td>整数</td>
        <td>视图边界发生变化时，内容布局方式。它的值有如下：<br>
            0: 拉伸填充<br>
            1: 按比例拉伸适配（宽和高有一者填满，其他为透明色）<br>
            2: 按比例拉伸填充（宽和高有一者填满，另外一者超出）<br>
            3: 重绘  (调用 -setNeedsDisplay)<br>
            4: 置中  （保持原大小）<br>
            5: 置顶 <br>
            6: 置底 <br>
            7: 置左 <br>
            8: 置右 <br>
            9: 置顶左 <br>
            10: 置顶右 <br>
            11: 置底左 <br>
            12: 置底右
        </td>
    </tr>
    <tr>
        <td>boarderColor</td>
        <td>视图边框颜色。</td>
        <td>视图边框颜色。调试用。定义跟backgroundColor一致。如果没有配合设置boarderWidth，则会自动设置boarderWidth为1.</td>
    </tr>
    <tr>
        <td>boarderWidth</td>
        <td>浮点数</td>
        <td>视图边框线条粗细度。调试用。</td>
    </tr>
</table>

### UIControl
以下的配置项适用所有的UIControl的子类
<table>
    <tr>
        <th>关键词</th>
        <th>类型</th>
        <th>说明</th>
    </tr>
    <tr>
        <td>tapEvent</td>
        <td>字符串</td>
        <td>点击事件的回调。请注意，在你布局的时候，<br>传进来的holder里必须要响应此方法，否则会抛异常。例子<br>"tapEvent":"onSubmitButtonClicked:"</td>
    </tr>
    <tr>
        <td>valueChangedEvent</td>
        <td>字符串</td>
        <td>control的值发生变化时的回调。请注意，在你布局的时候，<br>传进来的holder里必须要响应此方法，否则会抛异常。例子：<br>"valueChangedEvent":"onSliderValueChanged:"</td>
    </tr>
</table>

### UILabel
以下配置适用于标签类及其子类
<table>
    <tr>
        <th>关键词</th>
        <th>类型</th>
        <th>说明</th>
    </tr>
    <tr>
        <td>text</td>
        <td>字符串</td>
        <td>标签的文本</td>
    </tr>
    <tr>
        <td>attributedText</td>
        <td>列表</td>
        <td>富文本标题。具体定义请看“AttributedString 配置说明”章节</td>
    </tr>
    <tr>
        <td>numberOfLines</td>
        <td>整数</td>
        <td>标签的最大行数。如果是0，则表示任意多行</td>
    </tr>
    <tr>
        <td>textColor</td>
        <td>字符串</td>
        <td>文本颜色。定义跟backgroundColor一致。</td>
    </tr>
    <tr>
        <td>fontSize</td>
        <td>浮点数</td>
        <td>字体的大小</td>
    </tr>
    <tr>
        <td>font</td>
        <td>字符串</td>
        <td>字体名称。如果没能找到字体，则使用系统字体</td>
    </tr>
    <tr>
        <td>textAlignment</td>
        <td>整数</td>
        <td>文本的对齐方式。值分别有如下：<br>
            0: 左对齐<br>
            1: 居中对齐<br>
            2: 右对齐<br>
            3: Justified<br>
            4: Natual</td>
    </tr>
    <tr>
        <td>lineBreak</td>
        <td>整数</td>
        <td>文本换行模式。值分别有如下：<br>
            0: 单词分界<br>
            1: 字母分界<br>
            2: 简单截取<br>
            3: 头截断，...wxyz<br>
            4: 尾截断，abcd...<br>
            5: 中间截断，ab...yz
    </tr>
    <tr>
        <td>baselineAdjustment</td>
        <td>整数</td>
        <td>文本太长时，如何调整文本的底线。它的值有如下：<br>
            0: 对齐底线(默认值)<br>
            1: 对齐中间<br>
            2: 不调整<br>
    </tr>
</table>

### UIButton
以下配置适用于按钮类及其子类
<table>
    <tr>
        <th>关键词</th>
        <th>类型</th>
        <th>说明</th>
    </tr>
    <tr>
        <td>text</td>
        <td>字符串</td>
        <td>按钮的文本。如果要针对状态进行设置，请参看”状态配置说明“章节</td>
    </tr>
    <tr>
        <td>attributedText</td>
        <td>列表</td>
        <td>富文本标题。具体定义请看“AttributedString 配置说明”章节。<br>如果要针对状态进行设置，请参看”状态配置说明“章节</td>
    </tr>
    <tr>
        <td>textColor</td>
        <td>字符串</td>
        <td>文本颜色。定义跟backgroundColor一致。如果要针对状态进行设置，请参看”状态配置说明“章节</td>
    </tr>
    <tr>
        <td>fontSize</td>
        <td>浮点数</td>
        <td>title字体的大小</td>
    </tr>
    <tr>
        <td>font</td>
        <td>字符串</td>
        <td>字体名称。如果没能找到字体，则使用系统字体</td>
    </tr>
</table>

### UITextField
以下配置适用于UITextField类及其子类
<table>
    <tr>
        <th>关键词</th>
        <th>类型</th>
        <th>说明</th>
    </tr>
    <tr>
        <td>text</td>
        <td>字符串</td>
        <td>输入框的文本</td>
    </tr>
    <tr>
        <td>placeHolder</td>
        <td>字符串</td>
        <td>输入框的占位字符串</td>
    </tr>
    <tr>
        <td>textColor</td>
        <td>字符串</td>
        <td>文本颜色。定义跟backgroundColor一致。</td>
    </tr>
    <tr>
        <td>fontSize</td>
        <td>浮点数</td>
        <td>字体的大小</td>
    </tr>
    <tr>
        <td>font</td>
        <td>字符串</td>
        <td>字体名称。如果没能找到字体，则使用系统字体</td>
    </tr>
    <tr>
        <td>secureText</td>
        <td>布尔值</td>
        <td>是否要加密文本</td>
    </tr>
    <tr>
        <td>adjustToFit</td>
        <td>布尔值</td>
        <td>是否自动调整字体大小</td>
    </tr>
    <tr>
        <td>minFontSize</td>
        <td>浮点数</td>
        <td>调整的最小字体</td>
    </tr>
    <tr>
        <td>borderStyle</td>
        <td>整数</td>
        <td>输入框的边界风格。值分别有如下：<br>
            0: UITextBorderStyleNone<br>
            1: UITextBorderStyleLine<br>
            2: UITextBorderStyleBezel<br>
            3: UITextBorderStyleRoundedRect<br>
    </td>
    </tr>
</table>

### UISegmentedControl
以下配置适用于UISegmentedControl类及其子类
<table>
    <tr>
        <th>关键词</th>
        <th>类型</th>
        <th>说明</th>
    </tr>
    <tr>
        <td>titles</td>
        <td>列表</td>
        <td>标题列表</td>
    </tr>
    <tr>
        <td>momentary</td>
        <td>布尔值</td>
        <td>是否在被选中后即刻取消选中效果</td>
    </tr>
</table>

### UISlider
以下配置适用于UISlider类及其子类
<table>
    <tr>
        <th>关键词</th>
        <th>类型</th>
        <th>说明</th>
    </tr>
    <tr>
        <td>min</td>
        <td>浮点数</td>
        <td>最小值</td>
    </tr>
    <tr>
        <td>max</td>
        <td>浮点数</td>
        <td>最大值</td>
    </tr>
    <tr>
        <td>current</td>
        <td>浮点数</td>
        <td>当前值</td>
    </tr>
</table>

### UISwitch
以下配置适用于UISwitch类及其子类
<table>
    <tr>
        <th>关键词</th>
        <th>类型</th>
        <th>说明</th>
    </tr>
    <tr>
        <td>on</td>
        <td>布尔值</td>
        <td>是否处于打开状态i</td>
    </tr>
</table>

### UIActivityIndicatorView
以下配置适用于UIActivityIndicatorView类及其子类
<table>
    <tr>
        <th>关键词</th>
        <th>类型</th>
        <th>说明</th>
    </tr>
    <tr>
        <td>animating</td>
        <td>布尔值</td>
        <td>是否正在转</td>
    </tr>
        <tr>
        <td>hideOnStopped</td>
        <td>布尔值</td>
        <td>是否不转的时候自动隐藏</td>
    </tr>
        <tr>
        <td>style</td>
        <td>整数</td>
        <td>菊花类型。可用值有：<br>
            0: 大白风格<br>
            1: 小白风格<br>
            2：灰色风格<br><br>
            Note: 如果要订制其他大小，请用动画的拉伸效果处理。
        </td>
    </tr>
</table>

### UIProgressView
以下配置适用于UIProgressView类及其子类
<table>
    <tr>
        <th>关键词</th>
        <th>类型</th>
        <th>说明</th>
    </tr>
    <tr>
        <td>style</td>
        <td>整数</td>
        <td>进度条的风格。可选值有如下：<br>
            0: 默认风格<br>
            1: 在工具条里的风格<br>
        </td>
    </tr>
    <tr>
        <td>progress</td>
        <td>浮点数</td>
        <td>进度，0～1之间的值。</td>
    </tr>
</table>

### UIPageControl
以下配置适用于UIPageControl类及其子类
<table>
    <tr>
        <th>关键词</th>
        <th>类型</th>
        <th>说明</th>
    </tr>
    <tr>
        <td>count</td>
        <td>整数</td>
        <td>总页数</td>
    </tr>
    <tr>
        <td>current</td>
        <td>整数</td>
        <td>当前页码</td>
    </tr>
    <tr>
        <td>hideForSingle</td>
        <td>布尔值</td>
        <td>当只有一页的时候自动隐藏</td>
    </tr>
    <tr>
        <td>deferDisplay</td>
        <td>布尔值</td>
        <td>延后展示变化</td>
    </tr>
</table>

## 状态配置说明
某些控件，譬如UIButton，设置某些属性的时候，可以指定目标状态。比如，设置UIButton的title，你可以指定为Normal状态。配置控件的时候，可以把值摊开，然后使用状态。比如：
```
"text":"button title"
```
```
"text":{
    "normal":"button title",
    "disabled": "button disabled"
}
```

关键词|说明
-|-
normal|正常状态
disabled|禁用状态
selected|被选中状态
highLighted|高亮状态
focused|（触屏）集中状态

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
<table>
    <tr>
        <th>关键词</th>
        <th>类型</th>
        <th>说明</th>
    </tr>
    <tr>
        <td>text</td>
        <td>字符串</td>
        <td>段内文本内容,必须要有</td>
    </tr>
    <tr>
        <td>clear</td>
        <td>布尔值</td>
        <td>是否要清除此前的段的属性</td>
    </tr>
    <tr>
        <td>fontSize</td>
        <td>浮点数</td>
        <td>字体的大小</td>
    </tr>
    <tr>
        <td>font</td>
        <td>字符串</td>
        <td>字体名称。如果没能找到字体，则使用系统字体</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td><s>NSParagraphStyleAttributeName ->设置文本段落排版格式，取值为 NSParagraphStyle 对象</s></td>
    </tr>
    <tr>
        <td>foregroundColor</td>
        <td>字符串</td>
        <td>前景颜色</td>
    </tr>
    <tr>
        <td>backgroundColor</td>
        <td>字符串</td>
        <td>字体所在区域背景颜色</td>
    </tr>
    <tr>
        <td>ligature</td>
        <td>布尔值</td>
        <td>是否使用默认连体字符</td>
    </tr>
    <tr>
        <td>kern</td>
        <td>整数</td>
        <td>字符间距，正值间距加宽，负值间距变窄</td>
    </tr>
    <tr>
        <td>strike</td>
        <td>布尔值</td>
        <td>是否使用删除线</td>
    </tr>
    <tr>
        <td>strikeColor</td>
        <td>字符串</td>
        <td>删除线颜色，默认为黑色</td>
    </tr>
    <tr>
        <td>underline</td>
        <td>整数</td>
        <td>下划线风格。它有以下类型：<br>
            0: 没有下划线<br>
            1: 单线<br>
            2: 粗线<br>
            9: 双线<br> </td>
    </tr>
    <tr>
        <td>underlineColor</td>
        <td>字符串</td>
        <td>下划线颜色</td>
    </tr>
    <tr>
        <td>stroke</td>
        <td>布尔值</td>
        <td>是否使用空心字体效果</td>
    </tr>
    <tr>
        <td>strokeColor</td>
        <td>字符串</td>
        <td>空心效果颜色</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td><s>NSShadowAttributeName ->设置阴影属性，取值为 NSShadow 对象</s></td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td><s>NSTextEffectAttributeName ->设置文本特殊效果，取值为 NSString 对象，目前只有图版印刷效果可用</s></td>
    </tr>
    <tr>
        <td>baselineOffset</td>
        <td>浮点数</td>
        <td>基线偏移值,正值上偏,负值下偏</td>
    </tr>
    <tr>
        <td>obliqueness</td>
        <td>浮点数</td>
        <td>字形倾斜度，正值右倾，负值左倾 </td>
    </tr>
    <tr>
        <td>expansion</td>
        <td>浮点数</td>
        <td>文本横向拉伸属性，正值横向拉伸文本，负值横向压缩文本</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td><s>NSWritingDirectionAttributeName ->设置文字书写方向，从左向右书写或者从右向左书写</s></td>
    </tr>
    <tr>
        <td><s>verticalGlyphForm</s></td>
        <td><s>布尔值</s></td>
        <td><s>是否要竖排排版</s></td>
    </tr>
    <tr>
        <td><s>link</s></td>
        <td><s>字符串</s></td>
        <td><s>链接URL地址</s></td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td><s>NSAttachmentAttributeName ->设置文本附件,取值为NSTextAttachment对象,常用于文字图片混排</s></td>
    </tr>
</table>