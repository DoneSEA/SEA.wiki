# 主板介绍

## 主板实物图

![](Images/SEA.jpg)

## FPGA芯片资源

SEA主板，采用xc7s15ftgb196-1作为FPGA芯片。

* 100个IO管脚   
* 2000个逻辑 Slices，每个包含4个6输入LUT和8个触发器   
* 高达464MHz的内部时钟速度   
* 片上的模数转换器（XADC）   
* 360 Kbits(10块36K或20块18K)的Block RAM   
* 20个DSP48E单元   
* 3 个时钟管理单元，每一个都包含 MMCM 和 PLL   

## ESP32芯片资源

待补充......

## 外设资源

* Type-C接口(ESP32 烧写口)   
* JTAG下载接口   
* 1个SD卡座(可插 SD 卡，存储及 FPGA 代码保存)   
* Mini HDMI 接口   
* MIPI 摄像头接口   
* 2个普通LED和2个级联RGB LED(SK6805 芯片控制)   
* 2个可供使用的按键   
* 1个6轴传感器(LSM6DS3TR陀螺仪，提供姿态数据)   
* 1个ADC接口   
* 1个DAC接口   

## 外扩引脚

### Peripheral Pin

|	Peripheral Name	|	Peripheral Pin Name	|	Pin Description	|	I/O	|
| ----------------- | --------------------- | ----------------- | ----- |
|	Gyro(LSM6DS3TR)	|	FPGA_ESP_SDA	|	IIC interface data line	|	P13	|
|	Gyro(LSM6DS4TR)	|	FPGA_ESP_SCL	|	IIC interface time line	|	P12	|
|	Gyro(LSM6DS5TR)	|	IMU_INT2	|	Data interrupt request	|	L12	|
|	Gyro(LSM6DS6TR)	|	IMU_AD	|	Address selection	|	J14	|
|	DAC	|	DAC_SYNC	|	Low level enable	|	N1	|
|	DAC	|	DAC_SCLK	|	Clock	|	M1	|
|	DAC	|	DAC_DIN	|	Data input	|	L1	|
|	ADC	|	ADC_EN	|	Enable signal	|	J4	|
|	ADC	|	ADC_CLK	|	Clock	|	C5	|
|	ADC	|	ADC_D0	|	Data port D0	|	J3	|
|	ADC	|	ADC_D1	|	Data port D1	|	J2	|
|	ADC	|	ADC_D2	|	Data port D2	|	D12	|
|	ADC	|	ADC_D3	|	Data port D3	|	E12	|
|	ADC	|	ADC_D4	|	Data port D4	|	F12	|
|	ADC	|	ADC_D5	|	Data port D5	|	C11	|
|	ADC	|	ADC_D6	|	Data port D6	|	H11	|
|	ADC	|	ADC_D7	|	Data port D7	|	H12	|
|	LED	|	FPGA_LED1	|	Ordinary green LED	|	J1	|
|	LED	|	FPGA_LED2	|	Ordinary red LED	|	A13	|
|	LED	|	FPGA_DONE	|	Connect to ESP	|	/	|
|	LED	|	FPGA_RGB	|	RGB tri-color LED	|	N11	|
|	Mini HDMI	|	HDMI_TD2+	|	HDMI send data port DP2	|	D1	|
|	Mini HDMI	|	HDMI_TD2-	|	 HDMI send data port DN2	|	C1	|
|	Mini HDMI	|	HDMI_TD1+	|	HDMI send data port DP1	|	E2	|
|	Mini HDMI	|	HDMI_TD1-	|	HDMI send data port DN1	|	D2	|
|	Mini HDMI	|	HDMI_TD0+	|	HDMI send data port DP0	|	G1	|
|	Mini HDMI	|	HDMI_TD0-	|	HDMI send data port DN0	|	F1	|
|	Mini HDMI	|	HDMI_TCK+	|	HDMI transmit data DP road clock	|	G4	|
|	Mini HDMI	|	HDMI_TCK-	|	HDMI transmit data DN road clock	|	F4	|
|	Mini HDMI	|	FPGA_HDMI_SDA	|	/	|	F2	|
|	Mini HDMI	|	FPGA_HDMI_SCL	|	/	|	F3	|
|	MIPI Camera	|	FPGA_CAM_DN0	|	Camera data port DN0	|	J12	|
|	MIPI Camera	|	FPGA_CAM_DP0	|	Camera data port DP0	|	J11	|
|	MIPI Camera	|	FPGA_CAM_DN1	|	Camera data port DN1	|	P11	|
|	MIPI Camera	|	FPGA_CAM_DP1	|	Camera data port 口DP1	|	P10	|
|	MIPI Camera	|	FPGA_CAM_CN	|	Camera DN data output clock	|	F11	|
|	MIPI Camera	|	FPGA_CAM_CP	|	Camera DP data output clock	|	G11	|
|	MIPI Camera	|	FPGA_CAM_RST	|	Camera reset pin	|	M12	|
|	MIPI Camera	|	FPGA_CAM_GPIO1	|	Camera output pin	|	M11	|
|	MIPI Camera	|	FPGA_CAM_SCL	|	Camera initialization with IIC interface clock line	|	K11	|
|	MIPI Camera	|	FPGA_CAM_SDA	|	Camera initialization with IIC interface data cable	|	K12	|
|	MIPI Camera	|	FPGA_IO12	|	Camera N data	|	C10	|
|	MIPI Camera	|	FPGA_IO13	|	Camera P data	|	D10	|
|	Button	|	FPGA_IO10	|	Button One	|	C3	|
|	Button	|	FPGA_IO11	|	Button Two	|	M4	|

# 扩展板介绍

## 数电扩展板

### 实物图

### 模块

### 引脚

## 摇杆扩展板

### 实物图

### 模块

### 引脚