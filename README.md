# S32K1xx AUTOSAR 工程

基于 **NXP S32K144** 的 AUTOSAR 经典平台（Classic Platform）软件开发工程，适用于车载嵌入式 ECU 开发学习。

## 工程结构

```
├── S32K144_Autosar_Demo/   # IAR 应用示例工程
│   ├── Appl/               # 应用层代码（SWC）
│   ├── BSW/                # 基础软件层（Com/CanIf/Can/PduR 等）
│   ├── MCAL/               # 微控制器抽象层
│   ├── Device/             # 芯片启动与驱动
│   └── *.eww               # IAR 工作空间文件
├── DaVinci_Project/        # DaVinci Developer AUTOSAR 配置工程
│   ├── Config/             # BSW 配置
│   ├── Inputfiles/         # 输入文件（DBC 等）
│   └── *.dpa               # DaVinci 工程文件
└── Test/                   # 测试配置文件
    └── S32K_Demo_CAN_500K  # CAN 500K 波特率配置
```

## 开发环境

| 工具 | 说明 |
|------|------|
| **IDE** | IAR Embedded Workbench for ARM |
| **AUTOSAR 配置** | Vector DaVinci Developer |
| **目标芯片** | NXP S32K144（ARM Cortex-M4F） |
| **通信** | CAN 总线 |

## 快速开始

1. 使用 IAR EWARM 打开 `S32K144_Autosar_Demo/ASR_S32K144_Start.eww`
2. 选择 `Debug` 配置
3. 执行 `Project -> Rebuild All` 编译
4. 连接 S32K144 开发板，使用 `Download and Debug` 下载调试

## CAN 通信调试断点

调试 CAN 发送链路时，可参考以下断点位置：

```
Appl/Source/StartApplication.c  → StartApplication_SendData / SendCtrl
BSW/Com/Com.c                   → Com_SendSignal / Com_MainFunctionTx
BSW/CanIf/CanIf.c               → CanIf_Transmit
BSW/Can/Can.c                   → Can_Write
Appl/GenData/PduR_Lcfg.c        → PduR_ComTransmit
```

## 许可证

仅供学习交流使用。
