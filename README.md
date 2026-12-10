# Gimbal servo angle control — STM32F407VET6

机甲杯电控 E3：云台舵机角度控制。

## 功能
- TIM3 输出 50Hz PWM 驱动 MG995 舵机
- 角度 0~180° 映射脉宽 500~2500µs
- 10ms 中断限速推进，串口命令 S,ch,angle 设定角度

## 硬件
- MCU: STM32F407VET6, 168MHz
- TIM3: PSC=83, ARR=19999 → 50Hz；PA6(YAW) / PA7(PITCH)
- USART2 (PA2/PA3) 收命令，USART1 (PA9) 打印调试

## 文件
- app/servo.c, servo.h：舵机驱动
- app/config.h：脉宽/限位/限速参数
- snippets/：main.c 集成片段与 TIM3 配置

## 仓库地址
（push 后补上）
