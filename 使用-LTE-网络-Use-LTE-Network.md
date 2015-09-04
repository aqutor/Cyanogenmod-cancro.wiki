目前暂时未在 ROM 包里面解决。因为此 ROM 为小米3编译，可能不会加入此功能。

如果你需要使用 LTE 网络，有下面两种方法（目前经过测试，重启后没有问题。如有疑问，可在 Issues 中反馈）：
方案一：进入了`*#*#4636#*#*`修改首选网络为相关联的 LTE 选项（例如：TD-CDMA/GSM/LTE），再进入设置-移动网络-网络运营商-系统查到4G后选下，重新启动，即可调用 LTE 网络。重启后依然有效。

方案二：进入设置-移动网络-首选网络，将网络类型改为2G，再进入了`*#*#4636#*#*`修改首选网络为相关联的 LTE 选项（例如：TD-CDMA/GSM/LTE）。重启后依然有效。

贡献者：[MI4LTER （在 AirScript 上）](https://www.airscr.com/archives/1354.html#comment-272) [aldin](https://cacm.airscr.com/?p=member/name/aldin) [xqv](https://cacm.airscr.com/?p=member/name/xqv) [緣溪遇見妳](https://cacm.airscr.com/?p=member/name/%E7%B7%A3%E6%BA%AA%E9%81%87%E8%A6%8B%E5%A6%B3)

***

We've not fixed it in ROM. This ROM is for MI3, maybe we won't add the option.

If you wanna connect LTE network, there are two ways for you( Everything goes well after our test. If you have any problems please reply us here ).

Option I: You can type `*#*#4636#*#*` in your dial. Choose Mobile Information. Set your preferred network as related option (such as TD-CDMA/GSM/LTE). And go setting- Mobile network-Network operators-choose LTE. Then you'll be able to connect LTE. It still works after rebooting.

Option II: Go setting - Mobile network-Network preference- 2G. Then type `*#*#4636#*#*` in your dial. Choose Mobile Information. Set your preferred network as related option (such as TD-CDMA/GSM/LTE). It still works after rebooting.

Contributor: [MI4LTER (On AirScript)](https://www.airscr.com/archives/1354.html#comment-272) [aldin](https://cacm.airscr.com/?p=member/name/aldin) [xqv](https://cacm.airscr.com/?p=member/name/xqv) [緣溪遇見妳](https://cacm.airscr.com/?p=member/name/%E7%B7%A3%E6%BA%AA%E9%81%87%E8%A6%8B%E5%A6%B3)