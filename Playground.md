> Playground

在Playground中, 我们使用Backtesting来对算法进行可行性验证和性能优化

我们通过以下数据源收集数据:

1. 新浪期货API

   **1.1 获取某一商品在某一时间段内每天的期货数据**

       `quote_daily(commodity_code, start_date, end_date)`