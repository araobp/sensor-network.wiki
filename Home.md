Welcome to the blocks wiki!

# これまで発生した主な問題

## UART受信バッファのoverrun

#### 症状
Mini-PLCとしてRasPiの様なlinuxベースのものを使った場合に不具合発生。linuxはリアルタイム処理が出来ず、適切なタイミングでデータをschedulerへ送信できない。そうすると、scheduler側の他の割り込み処理の影響でUART受信バッファ溢れとなり、データ欠損が発生。本問題は、LCDのようなアクチュエータ制御時に深刻。

#### 対策
- Linuxを使わない。RTOS, mbedやOSレスなものを使う。
- I2C backplaneを2系統用意する。センサー系とアクチュエータ系。

## I2C slaveがACKを返さない

#### 症状
SSP1CON2のSENがenableされてなかったので、clock strechingが無効であった。従い、I2C slave側で時間がかかる処理を行うとI2Cのステートマシン崩れとなり、通信不能となる。

#### 対策
SSP1CON2のSEN(bit 0)を1に設定し clock stretching を有効にしたら、本問題は発生しなくなった。
