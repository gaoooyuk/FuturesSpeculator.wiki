> 数据准备

数据的准备包括: 数据的收集, 清理和存储

我们通过以下数据源收集数据:

1. 新浪期货API

   **1.1 获取某一商品在某一时间段内每天的期货数据**

       `quote_daily(commodity_code, start_date, end_date)`

     a. 在实现中, 以下代码用于获取某一商品(commodity_code)以天为单位的期货数据:

     `http://stock2.finance.sina.com.cn/futures/api/json.php/IndexService.getInnerFuturesDailyKLine?symbol=期货代码`

     [Example (symbol=M0)](http://stock2.finance.sina.com.cn/futures/api/json.php/IndexService.getInnerFuturesDailyKLine?symbol=M0)

     b. 通过传入start_date和end_date可以只返回特定时间段的数据. 

     参数格式为 DT_FMT_DATE_ONLY = '%Y-%m-%d' (e.g. '2013-11-26') 

   **1.2 获取某一商品最新(当天或最近一个交易日)的期货数据.此API可以用做日内交易,返回以M分钟为间隔的数据.**

       `quote_minutes(commodity_code, minutes_interval)`

     a. 在实现中, 以下代码用于获取某一商品(commodity_code)最新N天的M分钟期货数据.因为所返回的天数N不确定,所以只截取最近一天的交易数据:

     `http://stock2.finance.sina.com.cn/futures/api/json.php/IndexService.getInnerFuturesMiniKLine?symbol=期货代码`

     [Example (symbol=M0, 返回5分钟间隔数据)](http://stock2.finance.sina.com.cn/futures/api/json.php/IndexService.getInnerFuturesMiniKLine5m?symbol=M0)

     b. 可选的时间间隔minutes_interval为: 5/15/30/60 分钟

2. [新浪微博API](http://open.weibo.com/wiki/%E5%BE%AE%E5%8D%9AAPI) 
  
   2.1 [获取当前登录用户及其所关注用户的最新微博](http://open.weibo.com/wiki/2/statuses/friends_timeline)