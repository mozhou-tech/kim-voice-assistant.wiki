## 官方文档

```shell
pip install --upgrade homeassistant # 升级HomeAssistant
```

## 查找设备

```shell
pip install python-miio
mirobo discover # 查看局域网中可用智能设备
```

## 配置示例

https://github.com/arsaboo/homeassistant-config

※ [小米智能家居接入HA](https://github.com/tenstone/kim-voice-assistant/wiki/小米智能家居)

## 常用Hass命令

```shell
hass --open-ui --daemon # 在后台启动hass，启动后自动打开HA管理页面
hass --open-ui --daemon --config data/hass_config  # 使用作者的hass配置文件

hass --script check_config  # 检查配置
```