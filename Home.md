# TDownloadSDK简介

> &emsp;&emsp;整合应用宝的下载、App洗包监控和App省流量升级能力，提供App分发相关的基础能力组件。

## 基础能力
目前该项目包括以下4项基础能力：
&emsp;&emsp; **1) SDK内下载：** 基于哈雷下载SDK，提供App内稳定可靠的下载能力，而且本地下载器对APK下载场景进行深度定制，提供下载至安装全链路的数据报表服务。
&emsp;&emsp; **2) 应用宝下载：** 基于应用宝APP已有的外部跳转协议（Tmast协议），提供跳转至应用宝APP内进行下载和数据回传的能力，以此输出应用宝在厂商攻防方面所具备的能力（应用宝是工信部认可的应用商店，相比其他App，有更高的安装成功率）。
&emsp;&emsp; **3) 洗包监控能力：** 提供一套从下载至安装全链路上的Apk文件变化的监控服务，无论是下载过程中Apk被替换、下载完成后被替换、安装时被厂商安装器导流还是安装完成后被静默替换，该组件都能监控到，同时提供相应的报表服务，方便快捷分析各个厂商的拦截情况。
&emsp;&emsp; **4) 应用省流量升级：** 输出应用宝已有的增量更新能力，为所有在应用宝已上架的APP提供省流量更新服务。

## 目录
### 1.&nbsp;[使用前须知](https://git.oa.com/MobileAssistFEP/doc/wikis/1.%E4%BD%BF%E7%94%A8%E5%89%8D%E9%A1%BB%E7%9F%A5/)
### 2.&nbsp;[接入说明](https://git.oa.com/MobileAssistFEP/doc/wikis/2.%E6%8E%A5%E5%85%A5%E8%AF%B4%E6%98%8E/)
### 3.&nbsp;[下载SDK使用说明](https://git.oa.com/MobileAssistFEP/doc/wikis/3.%E4%B8%8B%E8%BD%BDSDK%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E/)
### 4.&nbsp;[洗包监控SDK使用说明](https://git.oa.com/MobileAssistFEP/doc/wikis/4.%E6%B4%97%E5%8C%85%E7%9B%91%E6%8E%A7SDK%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E/)
### 5.&nbsp;[外call SDK使用说明](https://git.oa.com/MobileAssistFEP/doc/wikis/5.%E5%A4%96Call_SDK%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E/)
### 6.&nbsp;[省流量更新SDK使用说明](https://git.oa.com/MobileAssistFEP/doc/wikis/6.%E7%9C%81%E6%B5%81%E9%87%8F%E6%9B%B4%E6%96%B0SDK%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E/)
### 7.&nbsp;[常见问题说明](https://git.oa.com/MobileAssistFEP/doc/wikis/7.%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%AF%B4%E6%98%8E/)
### 8.&nbsp;[常见接入异常解决方案](https://git.oa.com/MobileAssistFEP/doc/wikis/8.%E5%B8%B8%E8%A7%81%E6%8E%A5%E5%85%A5%E5%BC%82%E5%B8%B8%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88/)
### &nbsp;[附件](https://git.oa.com/MobileAssistFEP/doc/wikis/%E9%99%84%E4%BB%B6/)

## 接入案例
&emsp;&emsp; **1) 手Q：** 洗包监控
&emsp;&emsp; **2) 微视：** 洗包监控、SDK内下载、应用宝下载

## 接口人
&emsp;&emsp;产品：emmashi
&emsp;&emsp;后台/报表：nicknie/qiyyang
&emsp;&emsp;终端：careyjwang/nemoqjzhang/yuminghuang
