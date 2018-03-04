## 基本介绍

目前，入驻云市场的千余家优秀ISV遍布国内外，提供围绕云计算产品的软件应用及服务，包括基础软件、服务、安全、企业应用、建站、解决方案及数据八大类市场，商品数量达数千种。

其中包含了海量的API资源，提供丰富的数据服务。

※ [云市场官网](https://market.aliyun.com/data)

## 获取AppCode

AppCode阿里云API市场的简单授权方法，参考["使用 AppCode 调用"](https://help.aliyun.com/knowledge_detail/44816.html?spm=5176.730006-cmapi011252.102.9.507d5547ES7FIB)官方文档。在云市场购买API之后，云市场[已购买的服务](https://market.console.aliyun.com/imageconsole/index.htm)中能看到AppCode：

![](images/Snip20180301_5.png)

## 接入示例

1. **翻译插件**

   ```python
   # -*- coding: utf-8-*-
   import logging, json
   from src.plugins import is_all_word_segment_in_text
   import requests, sys
   from src.config import load_yaml_settings

   WORDS = ["用英文怎么说", "用英语怎么说", "翻译一下", "翻译"]
   PRIORITY = 11
   logger = logging.getLogger()

   def handle(text, mic, profile, iot_client=None,chatbot=None):
       text = ''.join(text)
       text = text.replace('翻译一下', '', 1)
       text =text.replace('翻译', '', 1)
       text =text.replace('用英语怎么说', '', 1)
       text =text.replace('用英文怎么说', '', 1)
       host = 'http://jisuzxfy.market.alicloudapi.com'
       path = '/translate/translate'
       method = 'GET'
       appcode = load_yaml_settings()['aliyun']['api_market']['appcode']
       querys = 'from=zh-CN&text=' + text + '&to=en&type=google'
       bodys = {}
       url = host + path + '?' + querys
       headers = {
           'Authorization': 'APPCODE ' + appcode,
           'Content-Type': 'application/x-www-form-urlencoded; charset=UTF-8'
       }
       r = requests.request(method=method, url=url, data=bodys, headers=headers)
       data = json.loads(r.content.decode('utf8'))
       if int(data['status']) == 0:
           mic.say(data['result']['result'])
       else:
           mic.say('阿里云接口调用出错，检查一下插件吧')

   def is_valid(text):
       return is_all_word_segment_in_text(WORDS, text)

   ```
   
2. **天气预报**

   ```python
   # -*- coding: utf-8-*-
   import logging, json
   from src.plugins import is_all_word_segment_in_text, plugin_output
   import requests, sys
   from src.config import load_yaml_settings

   WORDS = ['新闻', '今日头条']
   PRIORITY = 12
   logger = logging.getLogger()


   def handle(text, mic, profile, iot_client=None,chatbot=None):
       host = 'http://toutiao-ali.juheapi.com'
       path = '/toutiao/index'
       method = 'GET'
       appcode = load_yaml_settings()['aliyun']['api_market']['appcode']
       querys = 'type=top'
       bodys = {}
       url = host + path + '?' + querys
       headers = {
           'Authorization': 'APPCODE ' + appcode,
           'Content-Type': 'application/x-www-form-urlencoded; charset=UTF-8'
       }
       r = requests.request(method=method, url=url, data=bodys, headers=headers)
       data = json.loads(r.content.decode('utf8'))
       # print(data)
       if data['result']['stat'] == '1':
           # print(data)
           news = []
           news_ding = []
           for item in data['result']['data']:
               news.append(item['title'])
               news_ding.append('['+item['title']+']('+item['url']+')    ')
           plugin_output(text, mic, robot_says='。\n'.join(news), force_ding=True, ding_content=' | '.join(news_ding))
       else:
           mic.say('接口出错')



   def is_valid(text):
       return is_all_word_segment_in_text(WORDS, text)

   ```



