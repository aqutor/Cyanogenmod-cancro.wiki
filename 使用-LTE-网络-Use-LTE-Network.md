首先感谢CM对米4进行支持，我使用的是米4移动4G版3g运存，对于无法使用4G的问题，我进入了*#*#4636#*#*修改了首选网络为TD-CDMA/GSM/LTE，重启不恢复，可以完美使用，希望这个做法对你们解决这个问题有帮助。

目前暂时未在 ROM 包里面解决。因为此 ROM 为小米3编译，可能不会加入此功能。

如果你需要使用 LTE 网络，可以直接进入了`*#*#4636#*#*`修改首选网络为相关联的 LTE 选项（例如：TD-CDMA/GSM/LTE），即可调用 LTE 网络。目前经过测试，重启后没有任何问题。如有问题，可在 Issues 中进行反馈。

贡献者：[MI4LTER （在 AirScript 上）](https://www.airscr.com/archives/1354.html#comment-272) 

***

We've not fixed it in ROM. This ROM is for MI3, maybe we won't add the option.

If you wanna connect LTE network, you can type `*#*#4636#*#*` in your dial. Choose Mobile Information. Set your preferred network as related option (such as TD-CDMA/GSM/LTE). Then you'll be able to connect LTE. After contributor‘s test, it still works after reboot. Any problems, please report at Issues.

Contributor: [MI4LTER (on AirScript)](https://www.airscr.com/archives/1354.html#comment-272) 

https://github.com/AirScr/Cyanogenmod-cancro/raw/master/module/CDMA_Lock.zip