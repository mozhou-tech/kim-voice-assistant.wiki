## 基本介绍

群机器人是钉钉群的高级扩展功能。群机器人可以将第三方服务的信息聚合到群聊中，实现自动化的信息同步。例如：通过聚合GitHub，GitLab等源码管理服务，实现源码更新同步；通过聚合Trello，JIRA等项目协调服务，实现项目信息同步。不仅如此，群机器人支持Webhook协议的自定义接入，支持更多可能性，例如：你可将运维报警提醒通过自定义机器人聚合到钉钉群。

## 应用方案

Kim大脑响应的消息，可能通过语音信息不能完整的展示，这个时候就会需要通过钉钉群推送。

请按官方文档配置：[自定义机器人](https://open-doc.dingtalk.com/docs/doc.htm?spm=a219a.7629140.0.0.eOUIIB&treeId=257&articleId=105735&docType=1)；配置成功后需要在setting.yaml文件中填写对应的token。

```Yaml
dingding:
  robot_token: "<你的钉钉机器人的Token>"
```

## 插件支持

插件中引入plugin_output函数：

```python
from src.plugins import is_all_word_segment_in_text, plugin_output
```

