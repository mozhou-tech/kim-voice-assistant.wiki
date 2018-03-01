## 硬件支持

支持树莓派、Macbook、PC等硬件平台，支持Linux、macOS、Windows操作系统。

目前设备端暂不支持基于Docker的安装，

## 安装

建议使用virtualenv安装Kim设备端，这样会产生一个独立的项目运行环境而不会对机器内安装的其它Python软件造成影响。

1. 安装前，请检查环境，Kim需要Python3.6

   ```shell
   $python --version  # 返回Python 3.6.x，其它版本需要另行编译安装
   ```

2. 安装virtualenv

   ```shell
   $pip install virtualenv
   ```

3. 进入安装目录，使用git下载代码

   ```shell
   $mkdir ~/app
   $cd ~/app
   $git clone https://github.com/tenstone/kim-voice-assistant.git
   ```

4. 待克隆完成后，进入目录，激活virtualenv

   ```shell
   $cd kim-voice-assistant
   $virtualenv --no-site-packages venv
   $source venv/bin/activate
   ```

5. 安装依赖

   ```shell
   $pip install -r requirements.txt
   ```

6. 更新自定义插件集（社区贡献）

   ```shell
   $git submodule update --remote
   ```


## 运行

* 进行项目根目录，执行下列命令

  ```shell
  $python run.py 
  $python run.py --textmode
  $python run.py --info --output
  ```

* 参数说明
  —info 输出调试信息（默认只输出到日志）
  —output 在终端输出调试信息
  — textmode 文本交互模式（默认为语音交互）

* 查看运行日志
  日志路径：data/log/kim.log