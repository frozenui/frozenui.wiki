sass目录结构：

![frozenui-sass](https://cloud.githubusercontent.com/assets/582363/8204050/7536273c-1518-11e5-95cb-dced8a1980b4.png)


增加部分

    util/border 里增加圆角ui-border-radius，原来的ui-border改用背景的方式
    util/nowrap 
    util/placehold
    util/grid
    util/whitespace
    util/justify
    util/layout: 增加ui-header和ui-footer

2. 修改

 背景颜色用#f8f8f8
 searchbar改背景色和线框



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