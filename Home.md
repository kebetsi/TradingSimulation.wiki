TradingSimulation is a framework for back-testing trading strategies, designed in a modular fashion. It was intended for usage in two main configurations Live and Replay. In Live mode, market data is fetched from external APIs. In Replay mode, past data is used as input to the system. The system is composed of multiple [components](https://github.com/kebetsi/TradingSimulation/wiki/Components) which do processing and send data on previously set up edges.

##Live
Live transactions and orders data are fetched from external APIs in a pull or push approach, depending on the API. This data is saved in a persistent storage to allow replays. These orders and transactions are distributed to various components such as the MarketSimulator, the indicators or directly to the traders. The MarketSimulator maintains its own order books and produces transactions and delta orders when orders are matched.

![Live mode](https://github.com/kebetsi/TradingSimulation/blob/master/wiki/figures/live.png)

##Replay
In Replay mode, past data is used as input to the system, it allows to test the system in multiple configurations on a given input. Orders and transactions are loaded from persistent storage by a Replay component with a time compression rate. It is connected to the MarketSimulator, Indicators and Traders in the same way as in live mode.

![Replay Mode](https://github.com/kebetsi/TradingSimulation/blob/master/wiki/figures/replay.png)