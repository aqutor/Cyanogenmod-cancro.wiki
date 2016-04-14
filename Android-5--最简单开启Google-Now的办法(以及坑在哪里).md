基于 CM 13 的小米设备均可用。



著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。

来源：rlei (知乎 http://zhuanlan.zhihu.com/iobject/20111175 )



最近在 N5 (M preview) 和荣耀 7 (Android 5.0) 上反复尝试了不同的开 Google Now 的方法，发现最简单的方式如下：

1. 前提：已安装好 Play Services / Store / Google Now Launcher，Google Now Launcher工作正常。
   
2. 步骤：
   
3. 1. 手机可访问 Google 服务器（我试过美西和新加坡的都行）；系统语言设为英文；无需拨 SIM 卡，无需开飞行模式，无需 root，无需 fake GPS。
      
    2. 进 Apps，清除以下数据：
      
    3. 1. Google App ( "Manage Space" -> "Clear All Data" )
        2. Goolge Services Framework (找不到的话选 "Show system")
        3. 就以上两项。不需要清除 Play Services / Store 的数据
      
      
   4. 回桌面，如果 Google Now Launcher 没有动静，长按桌面 -> Settings -> Now cards -> 此时应该可以选择打开Now cards
   

就这么简单。如果一次不行，多尝试一两次。

不过这样可能会有一个副作用：Play Store 变成登录不能，始终显示 No connection。清除 Play service 数据也不行。

解决办法是去 Settings 里把你的 Google 账号删除。再回到 Now Launcher，会要求登录 Google 账号，完事以后就都OK了，系统语言可以切回中文。

欢迎在评论里回报你的开启结果，最好包括机型和 OS 版本。目前已知成功：

- Nexus 6P / 6.0
- Nexus 5 / 6.0
- Nexus 5 / 5.1
- 一加1 / CM 12S / 5.0.2
- 一加1 / CM 13 / 6.0
- 荣耀7 / 华为EMUI 3.1 / 5.0 (自行安装 Google 全家桶)
- 荣耀4X / 华为EMUI 3.1 / 5.1.1 (自行安装 Google 全家桶)
- 未知机型 / 4.4.4
- 小米3 / CM 13
- 小米4 / CM 13

失败报告:

- Nexus 4 / 5.1.1

其他方法：
johnsLTE4：http://www.coolapk.com/apk/com.czbix.nowenabler
XQV：http://www.coolapk.com/apk/com.ghostflying.locationreportenabler