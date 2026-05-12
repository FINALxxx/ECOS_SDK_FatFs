# ECOS_SDK_FatFs
A transplant from fatfs for ECOS Embedded System SDK.

## 项目介绍
本项目将FATFS移植到ECOS SDK中的ECOS板卡。

## 设备要求
使用该FATFS的ECOS板卡必须支持：SPI协议（软件/硬件）、Flash通信协议（SFUD库/其他协议）
- 若使用其他Flash通信协议，则必须在diskio.c中适配
ECOS板卡必须连接到一个外部Flash

## 注意
目前ECOS板卡GPIO的翻转速度并不快，因此如果使用GPIO模拟SPI（即软件SPI），效率非常慢。
在挂载好文件系统的flash上，读1KB大约需要6~9s。