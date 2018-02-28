## 硬件支持

支持树莓派、Macbook、PC等硬件平台，支持Linux、macOS、Windows操作系统。

目前设备端暂不支持基于Docker的安装，

## 安装



## 运行

* 进行项目根目录，执行

  ```shell
  python run.py 
  python run.py --textmode
  python run.py --info --output
  ```

* 参数说明
  —info 输出调试信息（默认只输出到日志）
  —output 在终端输出调试信息
  — textmode 文本交互模式（默认为语音交互）

* 查看运行日志
  日志路径：data/log/kim.log