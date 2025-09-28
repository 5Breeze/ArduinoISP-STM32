ArduinoISP-STM32 Project Introduction
1. Project Overview
The ArduinoISP-STM32 project, hosted in the GitHub repository 5Breeze/ArduinoISP-STM32, is designed to implement the Arduino ISP (In-System Programming) functionality on STM32 microcontrollers. It enables users to use an STM32 board as a programmer to program AVR microcontrollers, providing a flexible and cost-effective alternative to dedicated AVR programmers.
2. Project Structure
The repository consists of the following key folders and files, all of which were included in the "first commit" (initial code submission):
Name	Type	Description
Core	Folder	Contains the core code of the project, including the main logic for implementing the Arduino ISP protocol on STM32. This is the core part that enables the STM32 to communicate with and program AVR microcontrollers.
Drivers	Folder	Stores driver files for STM32. These drivers are essential for the STM32 to interact with its internal peripherals (such as GPIO, SPI, etc.) and external devices (AVR microcontrollers), ensuring the normal operation of the programming function.
MDK-ARM	Folder	Includes project files compatible with the MDK-ARM development environment (a commonly used tool for STM32 development). Users can directly open and compile the project in MDK-ARM, reducing the difficulty of project setup.
.mxproject	File	A configuration file gener  ated by STM32CubeMX (a tool for STM32 hardware initialization and code generation). It records the hardware configuration parameters of the project, facilitating later modifications and adjustments to the STM32's peripheral settings.
ArduinoAVRISP.ioc	File	The STM32CubeMX project file. Users can open this file with STM32CubeMX to reconfigure the STM32's pins, clocks, and peripherals according to their actual needs, and then regenerate the corresponding initialization code.
3.Attention
Please confirm the gpio pins (SPI) from the CUBEX file.
4. Key Note on Level Compatibility
When using this project to program AVR microcontrollers with STM32, there is a level difference between the two types of microcontrollers:
AVR microcontrollers typically use a 5V logic level.
STM32 microcontrollers use a 3.3V logic level.
Compatibility Performance
Direct programming is feasible: Due to the tolerance of most AVR microcontrollers to 3.3V input signals (the 3.3V level can be recognized as a high level by AVR), users can directly connect the STM32 and AVR microcontrollers for programming in emergency or simple test scenarios.
Recommended optimization method: Although direct connection works, it is highly recommended to add a level conversion module (such as using a dedicated level shifter chip or a resistor divider circuit) between STM32 and AVR. This can avoid potential risks such as unstable communication caused by level mismatch, and prevent damage to the 3.3V-sensitive pins of STM32 due to possible 5V backflow, thus ensuring the long-term stability and reliability of the system.
ArduinoISP-STM32 项目介绍
1. 项目概述
ArduinoISP-STM32 项目托管于 GitHub 仓库 5Breeze/ArduinoISP-STM32，旨在基于 STM32 微控制器实现 Arduino ISP（在线编程）功能。该项目允许用户将 STM32 开发板用作编程器，对 AVR 微控制器进行程序烧录，为用户提供了一种灵活且经济的专用 AVR 编程器替代方案。
2. 项目结构
仓库包含以下关键文件夹与文件，所有内容均来自 “first commit”（初始代码提交）：
名称	类型	说明
Core	文件夹	存放项目核心代码，包含在 STM32 上实现 Arduino ISP 协议的主要逻辑，是实现 STM32 与 AVR 微控制器通信并完成烧录功能的核心部分。
Drivers	文件夹	存储 STM32 相关的驱动文件。这些驱动是 STM32 与自身内部外设（如 GPIO、SPI 等）及外部设备（AVR 微控制器）交互的基础，保障烧录功能正常运行。
MDK-ARM	文件夹	包含适用于 MDK-ARM 开发环境（STM32 开发常用工具）的项目文件。用户可在 MDK-ARM 中直接打开并编译项目，降低项目搭建难度。
.mxproject	文件	由 STM32CubeMX（STM32 硬件初始化与代码生成工具）生成的配置文件，记录项目的硬件配置参数，便于后续修改和调整 STM32 的外设设置。
ArduinoAVRISP.ioc	文件	STM32CubeMX 项目文件。用户可使用 STM32CubeMX 打开该文件，根据实际需求重新配置 STM32 的引脚、时钟和外设，随后重新生成对应的初始化代码。
3. 使用注意事项
使用时请从CUBEMX文件中确认SPI管脚标号是否一致。
4. 电平兼容性关键说明
使用本项目通过 STM32 对 AVR 微控制器进行烧录时，两类微控制器存在电平差异：
AVR 微控制器通常采用 5V 逻辑电平。
STM32 微控制器采用 3.3V 逻辑电平。
兼容性表现
可直接烧录：由于多数 AVR 微控制器对 3.3V 输入信号具备耐受性（3.3V 电平可被 AVR 识别为高电平），在应急或简单测试场景下，用户可直接连接 STM32 与 AVR 微控制器进行烧录。
推荐优化方式：尽管直接连接可实现功能，但强烈建议在 STM32 与 AVR 之间增加电平转换模块（如使用专用电平转换芯片或电阻分压电路）。此举可避免因电平不匹配导致的通信不稳定等问题，同时防止可能的 5V 反流损坏 STM32 对 3.3V 敏感的引脚，保障系统长期稳定可靠运行。
