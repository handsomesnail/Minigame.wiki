# 程序Wiki

### 概览
项目整体上是mvc的设计，core文件夹内的脚本作为框架层是单独的程序集；Biz文件夹内的脚本是业务层，里面按模块划分文件夹。

### 实现一个模块
实现一个模块一般要分别实现xxxModel(继承自Model)、xxxView(继承自View)、xxxController(继承自Controller<,>)、和一组xxxCommand(继承自Command)。如果有些模块数据耦合比较大，则可以共用同一个Model，View也一样。如果模块不需要视图显示则Controller可以不指定View。Model和Controller都是lazyload且创建之后**不会销毁**。
* `Model`持有模块的数据，只能包含操作数据的方法。
* `View`引用模块的视图和依赖的资源，不能包含方法。
* `Controller`实现模块的行为，如维护Model的数据、更新View视图、实现对外接口。

### 模块间通信
不同模块只能通过Command通信(命令模式)，Command内包含需要传递的参数。CallerBehaviour提供Call(不带返回值)和Post(带返回值)方法向某个模块发送xxxxCommand，执行对应Controller中的OnxxxxCommand方法(反射匹配字符串"On"+Command名)，Command需要通过重写GetController方法来指定Controller，所有Controller都默认继承CallerBehaviour。

### 约定
* 以标准1080P为目标分辨率(16:9-2:1范围内) 多处部分黑色填充
* 碰撞方面，**【注意Ground层已废弃】Player只与MeltArea、MeltBarrier、Barrier, AlwaysBarrier几个层碰撞。MeltArea是触发器碰撞用于判断溶入，MeltBarrier只能在人物溶入状态下碰撞，Barrier只能在人物正常状态下碰撞，AlwaysBarrier可以在任何时候碰撞。
* 渲染顺序方面，在Layer层, 其它(GamingView中的Layer)<Input<Loading。在其它中的SortingLayer: Default<Background<Map<Player<Foreground