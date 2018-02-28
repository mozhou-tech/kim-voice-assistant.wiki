
### Wiki指南
本文档的宗旨，是帮助Kim的使用者快速上手项目，建议优先阅读。

### 项目指南

设备端地址：https://github.com/tenstone/kim-voice-assistant
> 设备端（IoT Client）可独立运行

远程会话端：https://github.com/tenstone/kim-voice-assistant-remotetalk
> 远程会话端（Remote Talk Server）需要依赖于设备端的运行

插件是扩展Kim功能的重要途径，Kim自身提供了一些内置插件，你也可以参照Wiki中的相关文档开发并贡献插件。


**内置插件**

| 插件名称   | 主要功能   | 唤醒热词                 | 其它说明                    |
| ---------- | ---------- | ------------------------ | --------------------------- |
| SpeakMyIp  | 设备IP地址 | ["IP地址", "IP", "网络地址", 'ip', 'ip地址']  |  |
| Joke       | 讲笑话     | ["讲个笑话", '说个笑话', '讲一个笑话'] | [笑话]                      |
| Weather    | 天气预报   | ["天气", "天气预报"]| [天气预报]                  |
| Chatbot    | 对话聊天   | 无                       | 当没有插件匹配到时唤醒      |
| ClearCache | 清空缓存   |  ["清空缓存", '清缓存']  |  清除tts缓存           |

### 视频指南

1. Kim设备端演示
1. Kim远程会话演示
1. 自定义插件开发
1. Kim架构介绍
