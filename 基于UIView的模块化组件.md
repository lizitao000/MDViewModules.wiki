一、背景 
   有这么一个需求，需要做一个展示信息详情页，内容可能会比较多，超过一屏，最终还需要生成一张完整的详情页截图（UIImage），
如果我们直接基于UIScrollView（UITableView）去截屏，只会生成UIScrollView的frame的size大小的图片，不能生成contentSize大小的图片，所以，我们需要基于UIView去实施截图，有人可能会问，再UIView上再去放一个UIScrollView（UITableView），要知道截屏操作本身就是一个性耗比较大的操作，经测试验证，直接基于UIView去截屏性耗比最小。所以，需要采取UIScrollView+UIView去设计这个页面的层级。待内容页展示完成，可以直接对UIView去截屏。
   内容详情页页一般设计信息较多、布局复杂、开发工作量大，所以模块化划分这个页面十分有必要。按照已有的模块化思想，创建一个ViewCtroller统一管理它要展示的子模块，管理包括统一数据刷新、统一布局等；

二、方案的设计与实现
   截止这篇wiki开始，所有的代码都已经开发完成，并已经在公司的很多项目中实践，完整的组件代码在对应的code选项中，读者可以自己去下载并debug，下面我来简单介绍一下这个组件的原理与使用。
1、所有子模块统一操作：
`
- (NSArray *)loadContentViews
{
    return @[@"UGCPhotoPaperHeadView",
             @"UGCPhotoPaperUserInfoView",
             @"UGCPhotoPaperShopInfoView",
             @"UGCPhotoPaperCommentView",
             @"UGCPhotoPaperPhotosView",
             @"UGCPhotoPaperAddressView",
             @"UGCPhotoPaperQRCodeView",
             ];
}`