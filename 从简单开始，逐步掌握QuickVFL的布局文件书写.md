本Wiki希望能从简单到复杂说明QuickVFL的配置文件结构，让你充分了解如何在配置文件中构建视图。

## 最简单的配置
### 配置文件内容
```
{
	"labelTitle":"UILabel",
	":layout":"H:|-[labelTitle]-|;V:|-[labelTitle]-(>=8)-|;"
}
```
这个VC或者视图里，只有一个UILabel。上左右到super view的距离都是8。

这里唯一能让你觉得恐怖的，估计就只是VFL的语法了。[点这里](https://github.com/Sody666/QuickVFL2/wiki/%E5%AD%A6%E4%B9%A0VFL)快速上手吧
### 源代码部分
```
@interface ViewController ()
@property (nonatomic, weak) UILabel* labelTitle;
@end

@implementation ViewController
- (void)viewDidLoad {
    [super viewDidLoad];
    
    [QLayoutManager layoutForFileName:@"ViewController.json"
                             entrance:self.view
                               holder:self];
}
```
源代码里要做的事情就这些啦！做完这些后，QuickVFL会帮你把视图创建出来，并且挂在到VC的view下面，最后把控件给你映射到VC里。我擦，这是不是意味着我们又可以把写代码的效率提高一大截了？

## 加多几个控件
现在产品经理来了，要求在UILabel下加两个水平平铺的按钮。这也不是什么难事。
```
{
	"labelTitle":"UILabel",
	"buttonWrapper_":{
		"button1":"UIButton",
		"button2":"UIButton",
		":layout":"V:|-[button1]-|; H:|-[button1]-[button2(button1)]-| {top, bottom};"
	},
	":layout":"H:|-[labelTitle]-|;V:|-[labelTitle]-[buttonWrapper_]-(>=8)-| {left, right};"
}
```
因为布局的大方向是从上到下，你现在要从左到右加按钮，唯有加一个UIView，然后把按钮放在里面，从左到右布局。然后两个按钮怎么布，VFL怎么写，外层压根不用关心。要做的事情只是把新加的按钮容器安置好就可以了。

这里的按钮容器命名要注意一下。它在后面有一节小尾巴_，是表示这个控件是匿名控件，并不期待它能显式的映射到VC里。因而在映射过程中，如果不成功，则会直接跳过。实际上我们也真的不关心它的存在。我只要在布局的时候需要它出现一下而已。点[这里](https://github.com/Sody666/QuickVFL2#控件名称的特点)了解何为匿名控件。

### 联想一下
如果按钮容器里在需要加数值方向的控件呢？很简单，如法炮制，给它一个名字，再来一个字典，然后往字典里添加子控件和布局内容就可以了。Easy and funny!

### 源代码部分
其实源代码除了要使用property把控件声明一下外，没别的改动了，所以就不把源代码贴出来了。

## 定制一下按钮
讨厌的产品经理又来了，然后脑洞大开地说，要把button1占满容器的1/3，button2占剩余的2/3。要是你使用的是xib，估计你要打人。但在这里，我们只需要一个小小的改动：
```
{
	"labelTitle":"UILabel",
	"buttonWrapper_":{
		"button1":{
			":className":"UILabel",
			":widthEqual":"buttonWrapper_@0.334"
		},
		"button2":"UIButton",
		":layout":"V:|-[button1]-|; H:|-[button1]-[button2]-| {top, bottom};"
	},
	":layout":"H:|-[labelTitle]-|;V:|-[labelTitle]-[buttonWrapper_]-(>=8)-| {left, right};"
}
```
修改的地方就是把button1的定义使用复杂的方式，摊开来定义。然后再改一下本层的VFL。Job Done!

如果你想知道这个复杂定义的细节[点这里](https://github.com/Sody666/QuickVFL2#控件值的特点)查看。

结合众多的[控件属性](https://github.com/Sody666/QuickVFL2/wiki/QuickVFL-%E6%8E%A7%E4%BB%B6%E5%B1%9E%E6%80%A7)，你完完全全可以轻松满足那该死的产品经理的各种“无理”要求。

## 给控件配置内容
“还有sei！”在你咆哮办公室的时候，旁边的老铁受不了众多的匿名控件了。他说，把它们从LayoutResult里拿出来，再一次又一次地设置内容，做同样的动作，无不无聊啊！还真有道理。但QuickVFL还是能轻松帮你解决这问题。简单点吧，我们来看看布局文件：
```
{
	"labelTitle":{
		":className":"UILabel",
		":viewData":{
			"title":"Hello World!",
			"fontSize":24,
			"backgroundColor":"#FF0000"
		}
	},
	"buttonWrapper_":{
		"button1":{
			":className":"UILabel",
			":widthEqual":"buttonWrapper_@0.334"
		},
		"button2":"UIButton",
		":layout":"V:|-[button1]-|; H:|-[button1]-[button2]-| {top, bottom};"
	},
	":layout":"H:|-[labelTitle]-|;V:|-[labelTitle]-[buttonWrapper_]-(>=8)-| {left, right};"
}
```
为了让我们的布局文件好看点，我只把labelTitle摊开写了一下。你完全可以如法炮制配置其他的控件。

当程序运行起来，看到浓墨重彩的Hello World、UED那朱红的设计时，你除了还想吼一声“还有sei”外，想不想早点下班轻松一下？

OK，当你的布局文件可以分发到服务器上，然后应用动态更新时，你就可以有更多的时间和老铁们躺在沙发上撸农药，而不是在公司撸键盘了。

[点这里](https://github.com/Sody666/QuickVFL2/wiki/QuickVFL-%E6%A1%86%E6%9E%B6DEMO%EF%BC%9A%E5%9C%A8%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E9%87%8C%E9%85%8D%E7%BD%AE%E6%8E%A7%E4%BB%B6%E5%86%85%E5%AE%B9)了解更多配置控件的细节。