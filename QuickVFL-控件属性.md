所有的属性名称都是以冒号开始的。这篇wiki就是要讲述所有的属性的用途。
## :layout 布局
表示当前的控件的布局描述。内容是多条VFL语句。每一条语句以分号分割。你可以自由的用回车对每一行进行分割。例子：
```
":layout":"
   V:|-[widget]-|;
   H:|-[widget|-(>=10)-|;
"
```
你可以使用/**/风格的注释对VFL进行说明。
### layout中使用对齐选项
你可以在VFL语句最后使用花括弧指定对齐，意思是本语句中的所有控件都做对应的对齐。但要注意以下情况：
- V方向只能指定left/right/centerX对齐
- H方向只能指定top/bottom/centerY
- left、right、top、bottom是指多个控件对齐，所以VFL语句中必须要有多个控件
- centerX、centerY是指目标控件相对它的容器居中对齐，所以只要有一个控件就可以

来个例子:
```
":layout":"
   /*在水平方向上去定了widget1的位置*/
   H:|-[widget1|-|;
   /*  另widget1、widget2左右对齐。
    *  因为widget1水平方向位置已经确定，
    *  所以widget2也跟着确认了
    */
   V:|-[widget1]-[widget2]-| {left, right};
"
```

## :scrollV、:scrollH 滚动包容
表示当前控件的内容要用一个scroll view包起来，然后选项的值是scrollView的名字。一般来说，你应该把scrollView映射到你的VC里，因为你给它包起来的控件设置内容导致高度、宽度变化的时候，你要使用scrollView的接口
```
-(void)q_refreshContentView;
```
刷新内容。因此，你不应该给scrollView赋一个匿名的值（以_结尾的名字）。

以下是要注意的条目：
- :scrollV和:scrollH同一时间只能设定一个
- 当前容器内的所以子控件和layout属性会被转移到scrollView的contentView里

来个例子：

布局文件
```
{
    "imageView1_":"UIImageView",
    "imageView2_":"UIImageView",
    "imageView3_":"UIImageView",
    "imageView4_":"UIImageView",
    ":scrollV":"scrollViewContent",
    ":layout":"
        H:|-[imageView1_]-|;
        V:|-[imageView1_]-[imageView2_]-[imageView3_]-[imageView4_]-| {left, right};
    "
}
```

oc代码
```
@interface ScrollViewController ()
@property (nonatomic, weak) UIScrollView* scrollViewContent;
@end

@implementation ScrollViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    QLayoutResult* result = [QLayoutManager layoutForFileName:@"ScrollViewController.json"
                                                     entrance:self.view
                                                       holder:self];
    
    UIImageView* imageView = [result viewNamed:@"imageView1_"];
    imageView.image = [UIImage imageNamed:@"image1.jpeg"];
    imageView.contentMode = UIViewContentModeScaleAspectFit;
    
    imageView = [result viewNamed:@"imageView2_"];
    imageView.image = [UIImage imageNamed:@"image2.jpeg"];
    imageView.contentMode = UIViewContentModeScaleAspectFit;
    
    imageView = [result viewNamed:@"imageView3_"];
    imageView.image = [UIImage imageNamed:@"image1.jpeg"];
    imageView.contentMode = UIViewContentModeScaleAspectFit;
    
    imageView = [result viewNamed:@"imageView4_"];
    imageView.image = [UIImage imageNamed:@"image2.jpeg"];
    imageView.contentMode = UIViewContentModeScaleAspectFit;
    
    
    [self.scrollViewContent q_refreshContentView];
}
@end
```

## :className 控件类名
区分大小写的类名称。所有非容器类型的控件必须都要指定类名。容器类型的控件，假设不指定，则默认为UIView。
- 布局文件里了指定的类名必须跟ViewController或者View里的映射类一致，活着为其的字类。否则在映射的时候会抛异常。
- 布局文件里的所有类必须都是UIView的字类，否则会在分析的时候抛异常

## :stayWhenCompressed、:stayWhenStretched保持原形
处在同一方向上的多个控件，当空间不足活着空间多余时，要有控件出来负责形变以满足约束。约束是使用优先级来完成这工作的。同一容器内，为了逻辑清晰，最后统一都指定它们的值。这样就不会发生意外的事情。此两个属性只针对当前控件。属性的值的格式是"方向@优先级"。方向有以下两个值：
- V 垂直方向
- H 水平方向
优先级必须是0和1000之间的值。
来个例子：
```
{
	"label1":{
            ":className":"UILabel",
            ":stayWhenCompressed":"H@200",
            ":stayWhenStretched":"H@100",
        },
    "label2":{
            ":className":"UILabel",
            ":stayWhenCompressed":"H@100",
            ":stayWhenStretched":"H@200",
        },
    ":layout":"
            V:|-[label1]-|;
            H:|-[label1][label2]-| {top, bottom};
    "
}
```
在这个例子中，空间不足的时候，label1优先保持不动，label2挤压变形；空间多出来的时候，label2优先保持不动，label1拉伸变形。

默认情况下，ios给每个空间设置的挤压保持不变的优先级是1000，拉伸保持不变的优先级是250. 

## :viewData 控件附属数据
在布局的时候，你可以给这个控件绑定一些数据（以Json的格式）。QuickVFL会把它们解析出来，然后原封不动地传给解析它的人。你可以自己写一个这个属性的分析器，然后自动化对控件赋值。这样的话，就可以把设计上的事情完全交给UED他们啦。

来个例子：
```
{
	"label1":{
            ":className":"UILabel",
            ":viewData":{
                "FontSize":24,
                "FontFamily":"WhatEverYouLike"
            }
    }
}
```

## :widthEqual、:heightEqual 设置宽高
对控件的高度和宽度设定参照比。可以指定另外一个控件，也可以指定自身。属性的值的说明：
- 完整版: 参照物@比例@方向
- 同方向：参照物@比例
- 同方向，比例为1: 参照物

注意：当参照物为自身时，方向不能相同。也就是，比如说，使用:widthEqual，你不能指定方向为W

例子：
```
{
	"container1_":{
        "label1_":"UILabel",
        "label2_":"UILabel",
        ":layout":"
            H:|-[label1_(120)]-(>=8)-[label2_(140)]-| {centerY};
            V:|-(>=8)-[label1_(160)]-(>=8)-|;
            V:|-(>=8)-[label2_(200)]-(>=8)-|;
        "
    },
    "container2_":{
        "labelA_":{
            ":className":"UILabel",
            ":widthEqual":"label1_",
            ":heightEqual":"label2_",
        },
        "labelB_":{
            ":className":"UILabel",
            ":widthEqual":"label1_@0.6@h",
            ":heightEqual":"label2_@0.8",
        },
        "labelC_":{
            ":className":"UILabel",
            ":widthEqual":"labelA_@2.@w",
            ":heightEqual":"labelB_@0.8@h",
        },
        "labelD_":{
            ":className":"UILabel",
            ":widthEqual":"labelA_@2.@w",
            ":heightEqual":"labelD_@0.3@w",
        },
        ":layout":"
            H:|-[labelA_];
            V:|-[labelA_]-[labelB_]-[labelC_]-[labelD_]-| {left};
        "
    }
}
```

## 对齐
一共有以下6个选项：
- 顶部对齐     ":topAlign"
- 底部对齐     ":bottomAlign"
- 左边对齐     ":leftAlign"
- 右边对齐     ":rightAlign"
- 水平居中对齐  ":centerXAlign"
- 垂直居中对齐  ":centerYAlign"

其实我们在VFL里可以设置对齐，为什么还要在控件属性里再加呢？原因在于VFL里描述的控件必须是连续的，当我们碰上比较刁钻的非连续的控件进行对齐的时候，我们就要使用属性对齐了。

上下左右的对齐都必须是多个控件的对齐。居中则是控件相对容器的，所以只要有一个就可以了。

一般情况下，只是平级的控件进行对齐。别拿非平级的控件进行对齐。

属性的值的格式是：
"member1,member2,...;memberA,memberB,..."

也就是，用分号分组，然后每组的成员用逗号分隔。

来个例子：
```
"part1_":{
        "labelTitle1_":"UILabel",
        "left1_":"UILabel",
        "middle1_":"UILabel",
        "right1_":"UILabel",
        ":leftAlign":"labelTitle1_,left1_",
        ":centerXAlign":"middle1_",
        ":rightAlign":"labelTitle1_,right1_",
    }
```