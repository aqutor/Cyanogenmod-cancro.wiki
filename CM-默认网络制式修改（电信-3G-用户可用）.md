由于部分 CM 版本的默认网络参数出现问题，导致 CDMA/EVDO 无法正常使用网络，现给出思路和修改方式。

1. 在设置的开发者选项中开启供 Apps 使用的 Root 权限。
2. 修改 build.prop（位于 /system），找到 ro.telephony.default_network= 这一行（第 118 行），修改等号之后的值为 4（代表 CDMA and EvDo (auto mode, according to PRL），若需其他网络制式，可按下列内容类推。

`/* NETWORK_MODE_* See ril.h RIL_REQUEST_SET_PREFERRED_NETWORK_TYPE */`

`int NETWORK_MODE_WCDMA_PREF     = 0; /* GSM/WCDMA (WCDMA preferred) */`

`int NETWORK_MODE_GSM_ONLY       = 1; /* GSM only */`

`int NETWORK_MODE_WCDMA_ONLY     = 2; /* WCDMA only */`

`int NETWORK_MODE_GSM_UMTS       = 3; /* GSM/WCDMA (auto mode, according to PRL)`

                                        `AVAILABLE Application Settings menu*/`

`int NETWORK_MODE_CDMA           = 4; /* CDMA and EvDo (auto mode, according to PRL)`

                                        `AVAILABLE Application Settings menu*/`

`int NETWORK_MODE_CDMA_NO_EVDO   = 5; /* CDMA only */`

`int NETWORK_MODE_EVDO_NO_CDMA   = 6; /* EvDo only */`

`int NETWORK_MODE_GLOBAL         = 7; /* GSM/WCDMA, CDMA, and EvDo (auto mode, according to PRL)`

                                        `AVAILABLE Application Settings menu*/`

`int NETWORK_MODE_LTE_CDMA_EVDO  = 8; /* LTE, CDMA and EvDo */`

`int NETWORK_MODE_LTE_GSM_WCDMA  = 9; /* LTE, GSM/WCDMA */`

`int NETWORK_MODE_LTE_CMDA_EVDO_GSM_WCDMA = 10; /* LTE, CDMA, EvDo, GSM/WCDMA */`

`int NETWORK_MODE_LTE_ONLY       = 11; /* LTE Only mode. */`

`int NETWORK_MODE_LTE_WCDMA      = 12; /* LTE/WCDMA */`

`int NETWORK_MODE_TD_SCDMA_ONLY            = 13; /* TD-SCDMA only */`

`int NETWORK_MODE_TD_SCDMA_WCDMA           = 14; /* TD-SCDMA and WCDMA */`

`int NETWORK_MODE_TD_SCDMA_LTE             = 15; /* TD-SCDMA and LTE */`

`int NETWORK_MODE_TD_SCDMA_GSM             = 16; /* TD-SCDMA and GSM */`

`int NETWORK_MODE_TD_SCDMA_GSM_LTE         = 17; /* TD-SCDMA,GSM and LTE */`

`int NETWORK_MODE_TD_SCDMA_GSM_WCDMA       = 18; /* TD-SCDMA, GSM/WCDMA */`

`int NETWORK_MODE_TD_SCDMA_WCDMA_LTE       = 19; /* TD-SCDMA, WCDMA and LTE */`

`int NETWORK_MODE_TD_SCDMA_GSM_WCDMA_LTE   = 20; /* TD-SCDMA, GSM/WCDMA and LTE */`

`int NETWORK_MODE_TD_SCDMA_CDMA_EVDO_GSM_WCDMA  = 21; /*TD-SCDMA,EvDo,CDMA,GSM/WCDMA*/`

`int NETWORK_MODE_TD_SCDMA_LTE_CDMA_EVDO_GSM_WCDMA = 22; /* TD-SCDMA/LTE/GSM/WCDMA, CDMA, and EvDo */`

3. 修改保存后，恢复出厂设置（双清），即可正常使用对应的网络。

注意：第二步执行时请确认文件的读写权限没有发生变动，否则会导致开机卡屏的问题产生。