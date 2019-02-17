# 为什么“overflow:hidden”可以清除浮动？
## overflow：hidden 触发BFC规则

# BFC
BFC(Block Formatting Context),块级格式化上下文，它规定了内部的块级元素的布局方式，默认情况下只有根元素（Body）一个块级上下文。
## 1.BFC布局规则
1. 内部的块级元素会在垂直方向，一个接一个地放置；
2.块级元素垂直方向的距离由margin决定。属于同一个BFC的两个相邻的块级元素会发生margin合并，不属于同一个BFC的两个相邻的块级元素不会发生margin合并；
3.每个元素的margin box的左边，与包含的border box的左边相接触；
4.BFC的区域不会与float box重叠；
5.BFC就是页面上的一个隔离的独立容器，容器里面的子元素不会影响到外面的元素；外面的元素也不会影响内部；
6.计算BFC高度时，浮动元素也参数与计算；

## 创建一个BFC
满足以下条件之一：
1.float的值不为none;
2.overflow的只不为visible;
3.position的值为fixed/absolute;
4.display的值为table-cell/tab-capation/inline-block/flex/inline-flex;

## BFC应用
* 消除margin合并
* 包含浮动子元素
  清除浮动，除了给.parent设置"overflow:hidden"，我们还可以设置"display:inline-block"、"position:absolute"、"float:left"等方式来创建一个BFC，从而达到包裹浮动子元素的效果（具体使用哪种方法要看项目需求）：
 