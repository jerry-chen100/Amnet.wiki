## Google Analytics自定义广告参数说明

作用：在网址添加参数以标识不同的广告渠道，用户点击这些链接时，这些参数将会被发送至 Analytics（分析），以便于您在报告中了解各个广告渠道的效果。

样式：
`http://www.xxxx.com?utm_source={source}&utm_medium={medium}&utm_term={term}&utm_content={content}&utm_campaign={campaign}`

>
字段说明：
#
广告系列来源 (utm_source),标识来源，使用 utm_source 来标识搜索引擎、简报名称或其他来源。示例：utm_source=amnet    
#
广告系列媒介 (utm_medium)	，标识媒体，使用 utm_medium 来标识媒介，比如电子邮件或每次点击费用。示例：utm_medium=youku    
#
广告系列字词 (utm_term)，一般用于付费搜索。使用 utm_term 来注明此广告的关键字。示例：utm_term=running+shoes     
#
广告系列内容 (utm_content)，用于 A/B 测试和按内容定位的广告。使用 utm_content 区分指向同一网址的广告或链接。示例：utm_content=logolink或utm_content=textlink    
#
广告系列名称 (utm_campaign)，用于关键字分析。使用 utm_campaign 来标识特定的产品推广活动或战略性广告系列。示例：utm_campaign=spring_sale
#

例如，某个广告主的做春季推广活动，通过amnet在优酷、腾讯、爱奇艺上投放了15秒的OTV广告，那么可设置如下：    
优酷     
`http://www.xxxx.com?utm_source=amnet&utm_medium=youku&utm_term=&utm_content=15s&utm_campaign=spring_sale`    
腾讯    
`http://www.xxxx.com?utm_source=amnet&utm_medium=tencent&utm_term=&utm_content=15s&utm_campaign=spring_sale`    
爱奇艺    
`http://www.xxxx.com?utm_source=amnet&utm_medium=iqiyi&utm_term=&utm_content=15s&utm_campaign=spring_sale`    

**注：**
* [网址构建工具](https://support.google.com/analytics/answer/1033867?hl=zh-Hans)
* 参数可以按任意顺序添加到网址中。
* Analytics（分析）会区别大小写，因此 utm_source=google 与 utm_source=Google 是不同的。大小写识别规则适用于您定义的每个值。