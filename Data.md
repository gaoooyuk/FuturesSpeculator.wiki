> 数据准备

数据的准备包括: 数据的收集, 清理和存储

我们通过以下数据源收集数据:

1. 新浪期货API

   1.1 获取某一商品在某一时间段内每天的期货数据

       `quote_daily(commodity_code, start_date, end_date)`

     a. 在实现中, 以下代码用于获取某一商品(commodity_code)以天为单位的期货数据:

     `http://stock2.finance.sina.com.cn/futures/api/json.php/IndexService.getInnerFuturesDailyKLine?symbol=期货代码`

     [Example (symbol=M0)](http://stock2.finance.sina.com.cn/futures/api/json.php/IndexService.getInnerFuturesDailyKLine?symbol=M0)

     b. 通过传入start_date和end_date可以只返回特定时间段的数据. 

     参数格式为 DT_FMT_DATE_ONLY = '%Y-%m-%d' (e.g. '2013-11-26') 

2. [新浪微博API](http://open.weibo.com/wiki/%E5%BE%AE%E5%8D%9AAPI) 
  
   2.1 [获取当前登录用户及其所关注用户的最新微博](http://open.weibo.com/wiki/2/statuses/friends_timeline)