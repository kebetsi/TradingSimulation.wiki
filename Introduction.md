#Introduction

TradingSimulation is a framework for back-testing trading strategies, designed in a modular fashion. It was intended for usage in two main configurations Live and Replay. In Live mode, market data is fetched from external APIs. In Replay mode, past data is used as input to the system.
[maybe add something about tweets and bitcoin and Kunal's project]

##Live
Live transactions and orders data are fetched from external APIs in a pull or push approach, depending on the API. This data is saved in a persistent storage to allow replays. these orders and transactions are distributed to various com- ponents such as the MarketSimulator, the indicators or directly to the traders. The market simulator maintains its own order books and produces transactions and delta orders when orders are matched.

![Live mode](https://github.com/kebetsi/TradingSimulation/blob/master/wiki/figures/live.png)

##Replay
In Replay mode, past data is used as input to the system, it allows to test the system multiple configurations on a given input. Orders and transactions are loaded from persistent storage by a Replay module with a time compression rate. It is connected to the MarketSimulator, Indicators and Traders in the same way as in live mode.

![Replay Mode](https://github.com/kebetsi/TradingSimulation/blob/master/wiki/figures/replay.png)

##Run

To compile and run the various use cases, [sbt](http://www.scala-sbt.org/) is used.

##Component

The framework is designed in a modular fashion on top of akka's [Actor](http://doc.akka.io/docs/akka/snapshot/scala/actors.html) definition, each block must extend the [Component](https://github.com/kebetsi/TradingSimulation/blob/master/src/main/scala/ch/epfl/ts/component/Component.scala) class. Each block must implement the `receiver` method which describes the processing done when receiving a message. To send an object to a method,

    class BackLoop (marketId: Long, p: Persistance[Transaction]) extends Component {
      override def receiver = {
        case t: Transaction => {
          send(t)
          p.save(t) }
        case la: LimitAskOrder => send(la)
        case lb: LimitBidOrder => send(lb)
        case d:  DelOrder      => send(d)
    } }

##Fetchers

The framework provides interfaces for data fetchers for pull and push approaches.

##Replay

To back-test strategies on a particular set of data, the Replay module is used to load data from a persistor and forward it to other components with a certain time compression factor.

##Use Cases

Multiple examples were introduced to give a hindsight on how to use the framework.