# ARDEP 电路说明资料包

本目录汇集 ARDEP 官方文档中与电路设计直接相关的说明页及其配图，便于离线查阅。

## 目录

- `mainboard/`
  - `power_scheme.rst`：主板 5–48 V 输入、USB/VIN 电源切换、3.3 V/5 V 电源轨和 LIN 供电。
  - `gpio_protection.rst`：GPIO 引脚图、ESD 与持续过压保护。
  - `can_and_lin.rst`：CAN/LIN 接口、DB-9 与端子引脚分配。
- `power-io-shield/`
  - `inputs.rst`：48 V 数字输入。
  - `outputs.rst`：IPS2050HQ-32 高边驱动及故障诊断。
  - `power_supply.rst`：12–48 V 供电、跳帽与保险丝。
  - `interface.rst`：MCP23017 I²C 扩展器与地址配置。
- `hv-shield/`
  - `analog_io.rst`：高压模拟输入、分压器、PGA 与 DAC 增益。
  - `high_voltage_digital_io.rst`：高压数字输入/输出。
  - `voltage_supply.rst`：I/O Bank 电源与 MOSFET 偏置。
  - `io_config_register.rst`：74HC595 配置寄存器。

`.rst` 为官方 Sphinx/ReStructuredText 源文档；同目录 PNG/JPG 是文档配图。可用 VS Code 的 reStructuredText 扩展或 Sphinx 打开/渲染。

## 来源与许可

资料来自 Mercedes-Benz ARDEP 官方文档与仓库，已保留在 `ardep/` 下并继续适用 Apache-2.0 许可证。在线版本：<https://mercedes-benz.github.io/ardep/>。
