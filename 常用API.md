QuickVFL2已经大规模减少了必须要掌握的API数目，目的是提高其易用性和自动化程度。

***

QLayoutResult 布局结果
```
/**
 *  使用名字获得视图
 **/
-(id)viewNamed:(NSString*)name;

/**
 *  使用名字获得视图数据
 **/
-(id)dataForViewNamed:(NSString*)name;
```
***

UIScrollView(constraint) 滚动视图
```
/**
 *  刷新滚动视图的内容
 *  务必此滚动视图在此之前掉用q_prepareContentViewForOrientation:准备好一切。
 */
-(void)q_refreshContentView;
```
***

UIView(constraint) 在指定方向上展示、隐藏视图
```
/**
 *  控制视图的可视性
 *
 *  @param visible   是否展示
 *  @param vertically 水平还是垂直方向
 */
-(void)q_setVisibility:(BOOL)visible isVertically:(BOOL)vertically;

/**
 *  获取视图的可视性
 *
 *  @param vertically 水平还是垂直方向
 */
-(BOOL)q_visibleVertically:(BOOL)vertically;
```