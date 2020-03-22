# 开发平台介绍

## FPGA开发平台介绍

SEA的FPGA部分，属于xilinx芯片，采用Vivado系列软件进行开发。

### Vivado IDE介绍

![](/Images/Vivado-IDE.jpg)

Vivado IDE将寄存器传输级（Register-Transfer Level，RTL）的电路设计和基于IP核的系统级设计集成在一个设计环境中，并提供IP集成器和IP封装器等高效的设计工具，用户可以直接调用套件提供的IP核，也可以根据自身需求编写RTL代码，利用IP封装器封装后直接例化使用。

为方便用户设计，Vivado IDE支持MicroBlaze软处理器的总线接口和IP端口自动连接，编译综合后可直接生成PS配置文件和PL比特流文件。

### Vivado HLS介绍

![](/Images/Vivado-HLS.jpg)

Vivado HLS是一种算法级的设计工具，支持C或C++等高级编程语言。

该工具可将实现算法的高级编程语言转化为RTL级硬件电路。

### Xilinx SDK介绍

![](/Images/Xilinx-SDK.png)

SDK是基于Eclipse平台开发的软件设计工具。

SDK支持C或C++语言，为所有IP核提供驱动程序。

SDK内部配备各种软件调试工具，支持断点设置、单步调试以及内存监控等功能，可以与Vivado IDE内部的集成逻辑分析仪（Integrated Logic Analyzer，ILA）协同调试，提高了软硬件协同处理系统的设计效率。

## ESP32开发平台介绍

### Arduino IDE软件介绍

![](/Images/Arduino-IDE.jpg)

Arduino集成开发环境（Arduino IDE）包含了一个用于写代码的文本编辑器、一个消息区、一个文本控制台以及一个带有常用功能按钮和文本菜单的工具栏。

除了主要用于Arduino系列产品进行开发外，还支持ESP32等进行C语言开发。

Arduino IDE支持ISP在线烧，可以将新的“bootloader”固件烧入AVR芯片。有了bootloader之后，可以通过串口或者USB to Rs232线更新固件。可依据官方提供的Eagle格式PCB和SCH电路图简化Arduino模组，完成独立运作的微处理控制；可简单地与传感器，各式各样的电子元件连接（例如：红外线，超音波，热敏电阻，光敏电阻，伺服马达，…等）。支持多种互动程序，如：Flash、Max/Msp、VVVV、PD、C、Processing等。

### MicroPython平台介绍

MicroPython，是Python3编程语言的一个完整软件实现，用C语言编写，被优化于运行在微控制器之上。

MicroPython是运行在微控制器硬件之上的完全的Python编译器和运行时系统。提供给用户一个交互式提示符（REPL）来立即执行所支持的命令。除了包括选定的核心Python库，MicroPython还包括了给予编程者访问低层硬件的模块。

MicroPython可以在多种嵌入式硬件平台上运行,目前已经有STM32,ESP8266/ESP32、 CC3200、 dsPIC33、 MK20DX256、 nRF51/nRF52、 MSP432、XMC4700等多个平台。

目前，使用MicroPython进行ESP32开发的平台有很多，这里我们使用UpyCraft软件进行ESP32开发。
