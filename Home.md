# C#版CTP库使用说明

该项目是为了简化CTP接口调用而诞生的，顺便解决CTP查询接口的频率限制。如果你觉得自己能够更好地改进该项目，请联系我。

**类说明**

TradeApi       CTP交易接口类
MarketApi      CTP行情接口类
TradeAdapter   CTP交易适配器类，实现ITradeApi接口
MarketAdapter  CTP行情适配器类，实现IMarketApi接口

**接口文档**

接口方法和参数说明可以查看API.chm

**交易接口简单示例**

`string brokerID = "9999";`
`string frontAddr = "tcp://218.202.237.33:10002";`
`TradeAdapter adapter = new TradeAdapter();`
`adapter.Connect(new DataCallback((DataResult result) =>`
`{`
    `if (result.IsSuccess)`
    `{`
        `//登录操作`
    `}`
`}, brokerID, frontAddr);`

测试帐号可以自行到http://www.simnow.com.cn/注册，为了保证测试用例能够正常运行，请勿修改其中的帐号密码。
