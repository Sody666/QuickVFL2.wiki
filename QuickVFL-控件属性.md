所有的属性名称都是以冒号开始的。这篇wiki就是要讲述所有的属性的用途。
## :layout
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