## 效果图
运行效果跟[展示／隐藏View的Demo](https://github.com/Sody666/QuickVFL2/wiki/QuickVFL-%E6%A1%86%E6%9E%B6DEMO%EF%BC%9A%E9%9A%90%E8%97%8F%EF%BC%8F%E5%B1%95%E7%A4%BAView)一样，不一样的是在配置文件里直接配置控件的内容。

## QuickVFL 布局文件内容
```
{
    "wrapper1":{
        "label1_":{
            ":className":"UILabel",
            ":viewData":{
                "text":"Red Label",
                "backgroundColor":"#FF0000",
                "textColor":"#FFFFFF",
            }
        },
        ":layout":"V:|-(8@250)-[label1_]-(8@250)-|;H:|-[label1_]-|;"
    },
    "wrapper2":{
        "label2_":{
            ":className":"UILabel",
            ":viewData":{
                "text":"Green Label",
                "backgroundColor":"#00FF00",
                "textColor":"#FFFFFF",
            }
        },
        ":layout":"V:|-(8@250)-[label2_]-(8@250)-|;H:|-[label2_]-|;"
    },
    "wrapper3":{
        "label3_":{
            ":className":"UILabel",
            ":viewData":{
                "text":"Blue Label",
                "backgroundColor":"#0000FF",
                "textColor":"#FFFFFF",
            }
        },
        ":layout":"V:|-(8@250)-[label3_]-(8@250)-|;H:|-[label3_]-|;"
    },
    "buttonWrapper_":{
        "button1":{
            ":className":"UIButton",
            ":viewData":{
                "title":"Hide",
                "backgroundColor":"#FF0000"
            }
        },
        "button2":{
            ":className":"UIButton",
            ":viewData":{
                "title":"Hide",
                "backgroundColor":"#00FF00"
            }
        },
        "button3":{
            ":className":"UIButton",
            ":viewData":{
                "title":"Hide",
                "backgroundColor":"#0000FF"
            }
        },
        ":layout":"
            V:|[button1]|;
            H:|-[button1]-[button2(button1)]-[button3(button1)]-| {top, bottom};
        "
    },
    ":layout":"
        H:|[wrapper1]|;
        V:|-[wrapper1][wrapper2][wrapper3]-20-[buttonWrapper_]-(>=0)-| {left,right};
    "
}
```
相比之前的Demo，我们在配置文件的有一些控件使用:viewData进行了配置

## 源代码
代码注释掉的部分就是相比较之前的Demo，可以省掉的部分
```
#import "VisibleViewController.h"

@interface VisibleViewController ()

@property (nonatomic, weak) UIView* wrapper1;
@property (nonatomic, weak) UIView* wrapper2;
@property (nonatomic, weak) UIView* wrapper3;
@property (nonatomic, weak) UIButton* button1;
@property (nonatomic, weak) UIButton* button2;
@property (nonatomic, weak) UIButton* button3;

@end

@implementation VisibleViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    /*QLayoutResult* result = */ [QLayoutManager layoutForFileName:@"VisibleViewController.json"
                                    				 entrance:self.view
                                      				   holder:self];
    
    /*
	 *   UILabel* label = [result viewNamed:@"label1_"];
	 *   label.text = @"Red Label";
	 *   label.backgroundColor = [UIColor redColor];
	 *   label.textColor = [UIColor whiteColor];
	 *   
	 *   label = [result viewNamed:@"label2_"];
	 *   label.text = @"Green Label";
	 *   label.backgroundColor = [UIColor greenColor];
	 *   label.textColor = [UIColor whiteColor];
	 *   
	 *   label = [result viewNamed:@"label3_"];
	 *   label.text = @"Blue Label";
	 *   label.backgroundColor = [UIColor blueColor];
	 *   label.textColor = [UIColor whiteColor];
     *
     **/

    /*
     *	[self.button1 setTitle:@"Hide" forState:UIControlStateNormal];
     *	self.button1.backgroundColor = [UIColor redColor];
     **/
    [self.button1 addTarget:self
                     action:@selector(onButtonClicked:)
           forControlEvents:UIControlEventTouchUpInside];
    /*
     *	[self.button2 setTitle:@"Hide" forState:UIControlStateNormal];
     *	self.button2.backgroundColor = [UIColor greenColor];
     **/	
    [self.button2 addTarget:self
                     action:@selector(onButtonClicked:)
           forControlEvents:UIControlEventTouchUpInside];
    
    /*
     *	[self.button3 setTitle:@"Hide" forState:UIControlStateNormal];
     *	self.button3.backgroundColor = [UIColor blueColor];
     **/	
    [self.button3 addTarget:self
                     action:@selector(onButtonClicked:)
           forControlEvents:UIControlEventTouchUpInside];
}

-(void)onButtonClicked:(UIButton*)sender{
    UIView* wrapper;
    if(sender == self.button1){
        wrapper = self.wrapper1;
    } else if(sender == self.button2){
        wrapper = self.wrapper2;
    } else if(sender == self.button3){
        wrapper = self.wrapper3;
    }
    
    BOOL visible = [wrapper q_visibleVertically:YES];
    [wrapper q_setVisibility:!visible isVertically:YES];
    
    if([wrapper q_visibleVertically:YES]){
        [sender setTitle:@"Hide" forState:UIControlStateNormal];
    } else {
        [sender setTitle:@"Show" forState:UIControlStateNormal];
    }
}

@end
```
可以看出，布局部分的代码所剩无几了（意味着程序员要烦恼的事情少了）

## 运行结果
跟之前的Demo的运行效果一致

## 更多关于:viewData的资料
- [:viewData的说明](https://github.com/Sody666/QuickVFL2/wiki/QuickVFL-%E6%8E%A7%E4%BB%B6%E5%B1%9E%E6%80%A7#viewdata-%E6%8E%A7%E4%BB%B6%E9%99%84%E5%B1%9E%E6%95%B0%E6%8D%AE)
- [:viewData支持的关键词说明](https://github.com/Sody666/QuickVFL2/wiki/QuickVFL%E6%8E%A7%E4%BB%B6%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)