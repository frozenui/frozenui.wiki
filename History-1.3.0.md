sass目录结构：

![frozenuisass](https://cloud.githubusercontent.com/assets/582363/8204142/f9408c34-1518-11e5-868d-b78da89b9e52.png)

除了vip部分的合并为frozen.css，橙色字的是精简的basic.css。
增加部分

    "base/rem", 
    "base/icon",
    "base/icon-full",
    "base/type",

    util/nowrap 
    util/placehold
    util/grid
    util/whitespace
    util/justify
    util/layout

   component/label
   component/select
   component/input
   component/actionsheet

2. 修改部分

   base/reset 背景颜色改用#f8f8f8，去掉对input，textarea等样式重置
   util/border 里增加圆角ui-border-radius，原来的ui-border改用背景的方式
   component/searchbar改背景色和线框

    component/badge 增加ui-badge-num
    "component/reddot" 修改红点颜色
    "component/avatar" 修改头像大小60，80，100，140
    "component/tag" 使用字体实现
    "component/btn-group" 修改底部按钮的样式
    "component/newstips" 修改名称，ui-tips-news改为ui-newstips
    "component/tooltips", 修改样式，增加关闭icon
    "component/table", 修改样式，使用背景实现1px
    "component/list", 增加ui-list-pure，增加ui-list-thumb-s，ui-list-icon，去掉:active状态，增加.active，使用js实现按压态，默认两边间距15px，320px及以下机型为10px
    "component/form",
    "component/checkbox",
    "component/switch",
    "component/radio",
    "component/select",
    "component/input",
    "component/searchbar",
    "component/slider", 
    "component/panel",
    "component/progress",
    "component/tab",
    "component/loading",
    "component/poptips", 
    "component/dialog",
    "component/selector",

### css代码修改
- [x] 背景颜色用#f8f8f8，searchbar背景色也不对
- [x] ui-list 纯文字的都是30px 带图片的如果是这种表单类的就是30px 其他的都是20px，增加ui-list-card
- [x] 增加卡片或者面板类
- [x] 增加ui-header和ui-footer
- [x] ui-border改为背景方式，另增加针对圆角使用scale方式
- [x] 新消息提示条样式修改
- [x] select样式
- [x] 增加栅格
- [x] ui-badge-num
- [x] 红点颜色
- [x] 头像大小
- [ ] ui-form修改，不重写原生的样式，增加ui-input，datetime-local 样式bug
- [x] 大面积的:active像list，slider，grid都改成.active
- [x] ui-btn-group的样式需要修改
- [x] searchbar修改，参考 http://xiaoqu.qq.com/mobile/#&page=entrance&loca=search
- [x] 增加actionsheet
- [ ] 增加左边菜单
- [x] 布局样式http://jsbin.com/zirohunuxo/1/edit

####  抽象variable和mixin

#### 业务vip部分
- [ ] 修改tag
- [ ] 修改selector
- [x] ui-btn-vip的大小要修改

### 图片部分
- [ ] 重新拼图
- [ ] iconfont

### 与js结合
- [ ] tab
- [ ] tips
- [ ] progress
- [ ] loading
- [ ] dialog
- [ ] swipe-down-refresh
- [ ] carousel整合