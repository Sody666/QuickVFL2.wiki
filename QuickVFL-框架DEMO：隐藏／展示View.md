## 效果图
![效果图](https://github.com/Sody666/QuickVFL2/blob/master/WikiResources/Visibility.png)
## 产品说明
界面山有三个不同颜色的Label。当点底下相应颜色的按钮的时候，相应的标签要隐藏或者展示。
## 技术说明
因为是用了约束进行布局，然后控件与控件之间有了空间上的依赖，因为不能简单地把控件抽调。在展示的时候，还有把之前的约束树恢复过来。
## QuickVFL 布局文件内容
```
{
    "wrapper1":{
        "label1_":"UILabel",
        ":layout":"V:|-(8@250)-[label1_]-(8@250)-|;H:|-[label1_]-|;"
    },
    "wrapper2":{
        "label2_":"UILabel",
        ":layout":"V:|-(8@250)-[label2_]-(8@250)-|;H:|-[label2_]-|;"
    },
    "wrapper3":{
        "label3_":"UILabel",
        ":layout":"V:|-(8@250)-[label3_]-(8@250)-|;H:|-[label3_]-|;"
    },
    "buttonWrapper_":{
        "button1":"UIButton",
        "button2":"UIButton",
        "button3":"UIButton",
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
### 布局文件说明
- 为什么要用wrapper把标签包一层？ 因为标签周围有padding。在隐藏的时候需要把这些padding去掉，因而包一层是最直接的解决方案。
- 为什么button的wrapper要声明为匿名容器？因为我们只在布局的时候用到它，代码里不需要见到它。
- 为什么标签的垂直方向的支撑要设定250的优先级？因为如果不设定优先级，则默认为1000（优先级不能高于1000）.当我们添加隐藏约束（隐藏约束设定为最高优先级）的时候，将会有冲突。也可以[看这里](https://github.com/Sody666/QuickVFL2/wiki/%E5%AD%A6%E4%B9%A0VFL#%E6%B3%A8%E6%84%8F%E6%98%BE%E5%BC%8F%E6%95%B0%E5%80%BC%E7%9A%84%E4%BD%BF%E7%94%A8)了解更多。

## 源代码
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

    QLayoutResult* result = [QLayoutManager layoutForFileName:@"VisibleViewController.json"
                                    				 entrance:self.view
                                      				   holder:self];
    
    UILabel* label = [result viewNamed:@"label1_"];
    label.text = @"Red Label";
    label.backgroundColor = [UIColor redColor];
    label.textColor = [UIColor whiteColor];
    
    label = [result viewNamed:@"label2_"];
    label.text = @"Green Label";
    label.backgroundColor = [UIColor greenColor];
    label.textColor = [UIColor whiteColor];
    
    label = [result viewNamed:@"label3_"];
    label.text = @"Blue Label";
    label.backgroundColor = [UIColor blueColor];
    label.textColor = [UIColor whiteColor];
    
    [self.button1 setTitle:@"Hide" forState:UIControlStateNormal];
    self.button1.backgroundColor = [UIColor redColor];
    [self.button1 addTarget:self
                     action:@selector(onButtonClicked:)
           forControlEvents:UIControlEventTouchUpInside];
    
    [self.button2 setTitle:@"Hide" forState:UIControlStateNormal];
    self.button2.backgroundColor = [UIColor greenColor];
    [self.button2 addTarget:self
                     action:@selector(onButtonClicked:)
           forControlEvents:UIControlEventTouchUpInside];
    
    [self.button3 setTitle:@"Hide" forState:UIControlStateNormal];
    self.button3.backgroundColor = [UIColor blueColor];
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
### 重点要留意的QuickVFL API
对UIView的延伸：
```
/**
 *  Control the visibility of the view.
 *
 *  @param visible   whether show the view
 *  @param vertically whether vertically, or horizontally
 */
-(void)q_setVisibility:(BOOL)visible isVertically:(BOOL)vertically;

/**
 *  Get the visibility of the view for the orientation.
 *
 *  @param vertically whether vertically, or horizontally
 */
-(BOOL)q_visibleVertically:(BOOL)vertically;
```

## 运行结果
点击对应按钮，相应的标签就会顺滑地展示／隐藏