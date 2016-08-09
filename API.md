## 声明

以下所有API均有**ONE一个**提供，由本人采用非正常手段获取，分享在此供大家学习交流使用。若**[一个团队](http://weibo.com/duchangtuanparty?is_hot=1)**认为此行为侵犯他们的权益。本人将及时删除此项目。

## API分析

一个的API以**JSON格式**输出，API的根地址为[http://v3.wufazhuce.com:8000](http://v3.wufazhuce.com:8000)。

返回值的通用格式如下。`res`为0表示返回成功，`data`是返回的数据。`res`为1表示返回失败，`msg`是错误原因。

```json
{
 "res":0,
 "data":...
}

{
"res": 1,
"msg": "wrong args"
}
```

### 1.获取首页图文ID列表
* 地址:`api/hp/idlist/0?`
* 请求方法:GET
* 返回值:
  
  ```json
  {
	"res": 0,
	"data": ["1430", "1428", "1416", "1427", "1425", "1424", "1426", "1422", "1423", "1418"]
}
  ```
 
### 2.获取首页图文详情
* 地址:`api/hp/detail/{id}`
* 请求方法:GET
* 参数说明:id为首页图文ID
* 返回值:

```json
{
"res": 0,
"data": {
"hpcontent_id": "1406",
"hp_title": "VOL.1383",
"author_id": "-1",
"hp_img_url": "http://image.wufazhuce.com/FloIkG8txg9qmEyc5XpCnPg51PNN",
"hp_img_original_url": "http://image.wufazhuce.com/FloIkG8txg9qmEyc5XpCnPg51PNN",
"hp_author": "枯树&Jingshu Zhu 作品",
"ipad_url": "http://image.wufazhuce.com/FpOUbmKEDybNY9hN5x-Bgt2Srsig",
"hp_content": "欣赏和喜欢你拥有的东西，而不是你没有的东西，你才能快乐。 by 伍迪·艾伦",
"hp_makettime": "2016-07-20 23:00:00",
"last_update_date": "2016-07-14 14:25:10",
"web_url": "http://m.wufazhuce.com/one/1406",
"wb_img_url": "",
"praisenum": 42134,
"sharenum": 5896,
"commentnum": 723
}
}
```

### 3.按月获取图文详情
* 地址:`api/hp/bymonth/{date}`
* 请求方法:GET
* 参数说明:date为`年－月－日％2000:00:00`，如`2016-06-01%2000:00:00`
* 返回值:
  
```json
  {
"res": 0,
"data": [
{
"hpcontent_id": "374",
"hp_title": "VOL.359",
"author_id": "-1",
"hp_img_url": "http://image.wufazhuce.com/FrBwNGOL_qCPLV164I0H8Iv1rqMV",
"hp_img_original_url": "http://image.wufazhuce.com/FrBwNGOL_qCPLV164I0H8Iv1rqMV",
"hp_author": "GameTime&摄影/Li Hui",
"ipad_url": "http://image.wufazhuce.com/FrBwNGOL_qCPLV164I0H8Iv1rqMV",
"hp_content": "我拥有的都是侥幸，失去的都是人生。from 张悬《关于我爱你》",
"hp_makettime": "2013-10-01 00:00:00",
"last_update_date": "2015-12-22 17:23:00",
"web_url": "http://m.wufazhuce.com/one/374",
"wb_img_url": "",
"praisenum": 940,
"sharenum": 24,
"commentnum": 23
},
...//返回当月天数个详情实例
}
```

### 4.获取图文详情页最新点赞评论分享数
* 地址:`/api/hp/update/1430/{time}`
* 获取方法:GET
* 参数说明:time为`年-月-日％20时:分:秒` 如`2016-08-08%2013:37:35`







