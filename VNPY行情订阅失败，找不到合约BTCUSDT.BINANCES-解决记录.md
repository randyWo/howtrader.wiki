在51bitquant大神fork的vnpy分支howtrader里，运行no_ui.py时获取合约时总是报错：


```
2022-01-10 10:45:15,861  INFO: double_ma_strategy: **行情订阅失败，找不到合约BTCUSDT.BINANCES**
2022-01-10 10:45:15,861  INFO: double_ma_strategy初始化完成
2022-01-10 10:45:25,856  INFO: double_ma_strategy: 策略启动
```

经过仔细排查发现是**合约符号**写的有问题，正确的写法是：

```vt_symbol = "HNTUSDT.BINANCE"```

整个配置文件内容（路径：C:\Users\Administrator\howtrader\cta_strategy_setting.json）：
```
{
    "double_ma_strategy": {
        "class_name": "DoubleMaStrategy",
        "vt_symbol": "BTCUSDT.BINANCE",
        "setting": {
            "fast_window": 5,
            "slow_window": 10
        }
    }
}
```
至此问题得到解决。

故此记录。继续学习