# 使用说明

## 安全使用规范

* 使用扩展接口扩展电路应用前请关闭电路板总开关，避免损坏器件   
* 电路板建议在绝缘平台上使用，否则可能引起电路板损坏   
* 电路使用时应防止静电   
* 电源正负极、输入/输出端口定义时需谨慎，避免因接反引起开发板的损坏   
* 保持电路板的表面清洁   
* 小心轻放，避免不必要的硬件损坏   

## FPGA实验说明

* 为防止因版本不同带来的程序不兼容问题，FPGA 编程实验软件平台均统一为 VIVADO 2018.2 版本   
* 为与 SEA 开发板统一，实验选用芯片均为 xc7s15ftgb196-1   
* 为方便调试，FPGA指导教程下载部分均采用JTAG下载   
* 实验需要用到的附加外设包括：MIPI 摄像头 OV5647、Mini HDMI 转 VGA 线、显示器、示波器等   
* 实验需要用到的辅助工具包括:Matlab R2018a 等   

## USB驱动

通过Type-C线，将SEA连接至电脑，如果设备管理器中未找到该端口或未识别，则需要安装cp2102的驱动，目前只提供[windows版本的驱动](https://github.com/DoneSEA/SEA.github.io/tree/master/Downloads/USB-Drivers)。

## 固件烧写

如果需要更换ESP32的库文件或者是无法下载时(未烧写固件)，需要进行固件烧写。固件烧写，利用[flash_download_tools_v3.6.7.exe软件](https://github.com/DoneSEA/SEA.github.io/tree/master/Downloads/Softwares/Softwares-for-ESP32-firmware)，按照[SEA-Tutorial-Book]()的指导，进行固件烧写。

## FPGA的bit文件脱机下载

脱机下载(自启动)，由于板载FPGA未搭载Flash，每次开机需要进行bit文件烧写。

在进行FPGA调试时，可选择JTAG方式进行下载。

在进行应用测试时，需要用到ESP32，与FPGA通信，进行Bit文件的烧写。需要烧写的bit文件存放在SD卡中，SD卡的文件有一定格式，我们给出了[参考的SD卡文件格式](https://github.com/DoneSEA/SEA.github.io/tree/master/Downloads/Files-of-SD-card)。在开机上电时，ESP32通过读取SD卡文件，然后利用SPI接口将数据传输给FPGA进行bit文件加载，这样就完成了开机自启动。

具体的操作方式，也可参照[SEA-Tutorial-Book]()。



