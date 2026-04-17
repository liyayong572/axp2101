# AXP Power PMIC 驱动项目 Wiki

## 1. 项目概述
本项目是基于 Linux 内核的 Allwinner (全志) AXP 系列电源管理芯片 (PMIC) 的底层驱动程序。主要适配 `AXP2101` 及同系列 PMIC（如 AXP20X, AXP22X, PMU1736 等）。该驱动负责管理芯片的各项核心电源管理功能，包括设备通信、中断分发、电压调节器 (Regulator)、电池充放电管理 (Charger/Battery)、按键 (Powerkey) 以及 GPIO 控制。

## 2. 项目整体架构
项目基于 Linux 的 **MFD (Multi-Function Device, 多功能设备)** 框架进行架构设计，将功能复杂的 PMIC 拆分为多个独立的子设备进行管理。

- **总线通信层**：对上提供统一的寄存器读写接口 (`axp_regmap`)，对下兼容 I2C 总线以及全志特有的 ARISC RSB / TWI 协处理器总线。
- **MFD 核心层**：负责芯片初始化、中断控制器 (IRQ Chip) 注册、休眠唤醒逻辑管理以及子设备 (mfd_cells) 的注册。
- **子设备驱动层**：
  - **Regulator 驱动**：接入 Linux Regulator 框架，管理多路 DCDC 和 LDO 输出。
  - **Charger 驱动**：接入 Linux Power Supply 框架，管理 AC/USB 供电输入和电池充放电状态。
  - **Powerkey 驱动**：接入 Linux Input 框架，上报电源键事件。
  - **GPIO/NMI**：提供引脚复用和不可屏蔽中断唤醒支持。

## 3. 主要模块职责

### 3.1 核心模块 (Core Module)
- **文件**：`axp-core.c`, `axp-core.h`, `axp2101/axp2101.c`
- **职责**：
  - 解析 Device Tree (设备树)，获取 PMIC 配置信息。
  - 封装底层通信协议 (`axp_regmap_write/read`)。
  - 注册中断处理函数，读取中断状态寄存器并分发给对应的子模块。
  - 统筹系统的电源域树 (`sys_pwr_domain`)。
  - 负责关机指令的下发 (`axp2101_power_off`)。

### 3.2 稳压器模块 (Regulator Module)
- **文件**：`axp-regulator.c`, `axp2101/axp2101-regu.c`
- **职责**：
  - 静态定义各路 DCDC (1-5) 和 LDO (1-11) 的电压范围、步进值及控制寄存器位 (`AXP2101_DCDC`, `AXP2101_LDO` 宏)。
  - 解析设备树中各路稳压器的限制条件 (Constraints，如 min_uV, max_uV, always_on)。
  - 提供 Sysfs 节点供用户空间切换 DCDC 的工作模式 (PWM/AUTO)。

### 3.3 充电与电池模块 (Charger & Battery Module)
- **文件**：`axp-charger.c`, `axp2101/axp2101-charger.c`
- **职责**：
  - 注册为 Linux 的 `power_supply` 设备 (Battery, AC, USB)。
  - 实时监测 USB/AC 的插入/拔出事件，自动设置输入限流 (ihold) 和限压 (vhold)。
  - 通过 ADC 或电量计 (Gauge) 读取电池电压、电流、剩余容量 (SOC) 及温度。
  - 基于设备树配置 (`bat_param`) 设置恒流/恒压充电参数及温度保护阈值。

## 4. 关键类与函数说明

### 4.1 关键数据结构
- `struct axp_dev`：PMIC 的核心上下文结构体，包含设备指针、寄存器映射 (`regmap`)、子设备列表 (`cells`) 和中断数据 (`irq_data`)。
- `struct axp_regmap`：总线抽象结构体，标识当前使用的总线类型 (I2C/RSB/TWI) 并持有对应的锁和客户端指针。
- `struct axp_charger_dev`：充电模块上下文，持有多个 `power_supply` 实例（交流、USB、电池），以及充电状态、定时器、工作队列等状态信息。

### 4.2 关键函数
- `axp_mfd_add_devices(struct axp_dev *axp_dev)`：核心初始化函数，调用 `mfd_add_devices` 将定义的子模块注册到内核平台总线。
- `axp_irq_chip_register(...)`：初始化 AXP 芯片的中断控制器，接管物理 IRQ，并允许子模块申请虚拟 IRQ (`axp_request_irq`)。
- `axp_power_supply_register(...)`：在 Charger 模块中调用，注册多个电源供应节点，并启动 `axp_charging_monitor` 轮询工作队列。
- `axp_charger_update_state(struct axp_charger_dev *chg_dev)`：读取硬件寄存器，更新电源插入状态和充放电方向。

## 5. 依赖关系

- **内核框架依赖**：
  - `CONFIG_MFD_CORE`：多功能设备核心框架。
  - `CONFIG_REGULATOR`：Linux 电源稳压器子系统。
  - `CONFIG_POWER_SUPPLY`：Linux 供电设备子系统。
  - `CONFIG_I2C`：I2C 总线驱动支持。
  - `CONFIG_OF`：Device Tree (设备树) 解析支持。
- **体系结构依赖**：
  - 依赖 Allwinner (全志) SUNXI 架构 (`CONFIG_ARCH_SUNXI`)。
  - 依赖全志 ARISC 协处理器通信接口 (`CONFIG_SUNXI_ARISC`，可选，用于非 I2C 方式控制 PMIC)。

## 6. 项目编译与运行方式

### 6.1 编译配置 (Kconfig)
该项目作为 Linux Kernel 的内置模块或可加载模块进行编译。在内核源码根目录执行 `make menuconfig`，进行如下配置：
1. 导航至 `Device Drivers` -> `Power supply class support`。
2. 启用 `AXP Power drivers` (`CONFIG_AW_AXP=y`)。
3. 选择对应的芯片驱动，例如启用 `AXP2101 driver` (`CONFIG_AW_AXP2101=y`) 和相应的 Power Supply 驱动 (`CONFIG_AXP2101_POWER=y`)。

### 6.2 设备树配置 (Device Tree)
系统启动需在 `.dts` 文件中配置相应的节点：
```dts
&i2c0 { // 或 &rsb 总线
    axp2101: pmic@34 {
        compatible = "axp2101";
        reg = <0x34>;
        interrupts = <GIC_SPI 32 IRQ_TYPE_LEVEL_LOW>; // 替换为实际的硬件中断
        
        regulators {
            compatible = "axp2101-regulator";
            dcdc1_reg: dcdc1 {
                regulator-name = "axp2101-dcdc1";
                regulator-min-microvolt = <1500000>;
                regulator-max-microvolt = <3400000>;
            };
            // 其他 DCDC 和 LDO 配置...
        };
        
        charger {
            compatible = "axp2101-charger";
            pmu_battery_cap = <4000>; // 电池容量
            // 其他充放电参数配置...
        };
    };
};
```

### 6.3 运行与调试
1. 编译内核并烧录至目标开发板。
2. 启动后，驱动会在 `sysfs` 中暴露接口。
3. 查看电源状态：`cat /sys/class/power_supply/battery/capacity` 等。
4. 查看 Regulator 状态：`/sys/class/regulator/regulator.*/` 目录下的节点。
5. 开启内核 AXP Debug 宏或查看 `dmesg | grep axp` 可获取驱动加载及运行时的日志信息。