参看了QuickVFL对UILabel的配置可用选项，发现其并没有对AttributedString有支持，现在准备针对此功能做一下扩展。

## 来自产品经理的需求
我们的attributed string可以分段设置字体大小。如果某段没有指名大小，则使用Label的当前字体大小。

## 实现配置延伸
### 步骤一：创建一个Category文件
#### 头文件
```
//
//  UILabel+WidgetSetup.h

#import <UIKit/UIKit.h>

@interface UILabel (WidgetSetup)

@end
```
是的，你没看错，只要声明一下就可以了，不用暴露任何接口

***

#### m文件
```
//
//  UILabel+WidgetSetup.m

#import "UILabel+WidgetSetup.h"

#define MY_ATTRIBUTED_STR   @"attributedText"
@implementation UILabel (WidgetSetup)
-(BOOL)q_configWithKey:(NSString *)key value:(id)value holder:(id)holder{
    if([MY_ATTRIBUTED_STR isEqualToString:key]){
        if(![value isKindOfClass:[NSArray class]]){
            return NO;
        }
        
        NSMutableAttributedString* result = [[NSMutableAttributedString alloc] init];
        NSString* content;
        NSNumber* size;
        for (NSDictionary* segment in value) {
            content = [segment objectForKey:@"text"];
            
            if(content.length == 0){
                continue;
            }
            
            size = [segment objectForKey:@"fontSize"];
            if(size == nil){
                size = @(self.font.pointSize);
            }
            
            [result appendAttributedString:[[NSAttributedString alloc] initWithString:content
                                            attributes:@{NSFontAttributeName: [UIFont systemFontOfSize:size.floatValue]}]];
            
        }
        
        self.attributedText = result;
    } else {
        return NO;
    }
    
    return YES;
}
@end
```
直接简单粗暴地实现方法q_configWithKey:value:holder:就可以了。

在我们的例子里，我们AttributedString的内容是一个列表。列表里的元素分别是描述每段内容的字典。

这里，返回NO的意思是，在我们定制的延伸里并没有设置好此关键词，所以让框架用其他方式看是否可以配置起来。

写到这里，就已经完成了！不用暴露任何接口，不用import任何其他东西！


### 步骤二，验证配置
我们用这个只有一个Label的VC去验证结果。在配置AttributedString之前，我们先看看展示普通文本的样子。

VC：
```
{
    "labelContent_":{
        ":className":"UILabel",
        ":viewData":{
            "text":"Hello World!"
        }
    },
    ":layout":"H:|-[labelContent_]-|; V:|-[labelContent_]-(>=8)-|;"
}
```
然后运行起来之后，结果是这样的:

![normal](https://github.com/Sody666/QuickVFL2/blob/master/WikiResources/helloWorld.png)

然后，我们配置AttributedString进去：
```
{
    "labelContent_":{
        ":className":"UILabel",
        ":viewData":{
            "attributedText":[
                {
                    "text":"Hel",
                    "fontSize": 16
                },
                {
                    "text":"llo",
                },
                {
                    "text":"W!",
                    "fontSize": 60
                },
                {
                    "text":"orld!",
                    "fontSize": 10
                }
            ]
        }
    },
    ":layout":"H:|-[labelContent_]-|; V:|-[labelContent_]-(>=8)-|;"
}
```
然后，激动人心的时候来了：

![attributed](https://github.com/Sody666/QuickVFL2/blob/master/WikiResources/helloWorld2.png)

## 其他要注意的问题
- 因为使用的是Category方式做扩展，所以一个项目里只能有一个地方进行配置。一般情况下，我们应该把所有的系统控件配置集中到一个源代码文件里进行实现
- 按目前的方式做的扩展优先级比较高，所以如果你实现了QuickVFL已经支持的关键词，则会使用你的配置
- 如果你的扩展里没有实现关键词的配置，则会fallback到框架的配置。如果框架也没有扩展它，则此关键词会被忽略

## 更多阅读
- [控件配置说明](https://github.com/Sody666/QuickVFL2/wiki/QuickVFL%E6%8E%A7%E4%BB%B6%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)