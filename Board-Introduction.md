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

### Arduino Compatible Interface Pin

|	FPGA Pin Name	|	FPGA Pin Number	|	Arduino R3 Interface	|
| ----------------- | ----------------- | ------------------------- |
|	AR_D0/Rx	|	A12	|	PD0/D0/Rx	|
|	AR_D1/Tx	|	C12	|	PD1/D1/Tx	|
|	AR_D2	|	A10	|	PD2/D2/INT0	|
|	AR_D3	|	B6	|	PD3/D3/INT1/PWM	|
|	AR_D4	|	A5	|	PD4/D4	|
|	AR_D5	|	B5	|	PD5/D5/PWM	|
|	AR_D6	|	A4	|	PD6/D6/PWM	|
|	AR_D7	|	A3	|	9D7/D7	|
|	AR_D8	|	B3	|	PB0/D8	|
|	AR_D9	|	A2	|	PB1/D9/PWM	|
|	AR_D10	|	B2	|	PB2/D10/SS/PWM	|
|	AR_D11	|	B1	|	PB3/D11/MOSI/PWM	|
|	AR_D12	|	H1	|	PB4/D12/MISO	|
|	AR_D13	|	H2	|	PB5/D13/SCK	|
|	AR_MISO	|	L5	|	SPI_MISO	|
|	AR_SCK	|	H13	|	SPI_SCK	|
|	AR_RESET	|	K4	|	SPI_REST	|
|	AR_MOSI	|	M5	|	SPI_MOSI	|

### Reserved IO Pin

|	Reserved IO Pin Name	|	I/O	|
| ------------------------- | ----- |
|	FPGA_IO0	|	N14	|
|	FPGA_IO1	|	M14	|
|	FPGA_IO2	|	C4	|
|	FPGA_IO3	|	B13	|
|	FPGA_IO4	|	N10	|
|	FPGA_IO5	|	M10	|
|	FPGA_IO6	|	B14	|
|	FPGA_IO7	|	D3	|
|	FPGA_IO8	|	P5	|
|	FPGA_IO9	|	E11	|

# 扩展板介绍

## 数电扩展板

### 实物图

后续补充....

### 模块

* 1个四位共阳数码管
* 7个红色LED
* 6个拨动开关
* 2个IIC接口的64k存储的EEPROM

### 引脚

后续补充....

## 摇杆扩展板

### 实物图

后续补充....

### 模块

* 1个HC-05蓝牙
* 2个模拟量输出摇杆
* 1个四输入12位精度ADC
* 4个方向按键
* 4个功能按键
* 2个特殊按键

### 引脚

后续补充....