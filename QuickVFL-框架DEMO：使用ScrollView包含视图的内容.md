## 效果图
![效果图](https://github.com/Sody666/QuickVFL2/blob/master/WikiResources/ScrollWrapped.png)
## 产品说明
界面上有多个图片。往下来的时候，应该有滚动条展示
## 技术说明
快速、简单、无缝地在使用QuickVFL对长内容进行包装。这个场景基本上在所有的非UITableView domained的页面都会出现。
## QuickVFL 布局文件内容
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
### 重点要留意的内容
选项:scrollV。[看这里](https://github.com/Sody666/QuickVFL2/wiki/QuickVFL-%E6%8E%A7%E4%BB%B6%E5%B1%9E%E6%80%A7#scrollvscrollh-%E6%BB%9A%E5%8A%A8%E5%8C%85%E5%AE%B9)了解这个选项的说明。

## 源代码
```
#import "ScrollViewController.h"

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
### 重点要留意的QuickVFL API
对UIScrollView的延伸：
```
/**
 *  Refresh the content view.
 *  Make sure the orientation is set with q_prepareContentViewForOrientation:
 */
-(void)q_refreshContentView;
```

## 运行结果
上下滑动，能顺滑地看到屏幕外的内容。