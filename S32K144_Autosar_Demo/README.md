# S32K144 AUTOSAR Demo

This is a cleaned IAR demo project extracted from the original learning project.

Open this file in IAR:

```text
ASR_S32K144_Start.eww
```

Contents kept:

- `Appl`
- `BSW`
- `Device`
- `MCAL`
- `ASR_S32K144_Start.ewp`
- `ASR_S32K144_Start.ewd`
- `ASR_S32K144_Start.eww`

Removed from this clean copy:

- old `IarStartApp` project files
- previous `Debug` output
- IAR dependency/cache files such as `.dep` and `.ewt`
- IDE local settings folder

Suggested first use:

1. Open `ASR_S32K144_Start.eww` in IAR.
2. Select the `Debug` configuration.
3. Run `Project -> Rebuild All`.
4. Use `Download and Debug`.

Useful CAN Tx breakpoints:

```text
Appl/Source/StartApplication.c: StartApplication_SendData
Appl/Source/StartApplication.c: StartApplication_SendCtrl
BSW/Com/Com.c: Com_SendSignal
BSW/Com/Com.c: Com_MainFunctionTx
Appl/GenData/PduR_Lcfg.c: PduR_ComTransmit
BSW/CanIf/CanIf.c: CanIf_Transmit
BSW/Can/Can.c: Can_Write
```

