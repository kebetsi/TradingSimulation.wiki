Data gathered by the Fetchers and outputted by the MarketSimulator is saved permanently using [Persistance[T]](https://github.com/kebetsi/TradingSimulation/blob/master/src/main/scala/ch/epfl/ts/component/persist/Persistance.scala#L11) subclasses.

```scala
trait Persistance[T] {
  def save(t: T)
  def save(ts: List[T])
  def loadSingle(id: Int): T
  def loadBatch(startTime: Long, endTime: Long): List[T]
}
```

The project contains implementations of Persitors for [Orders](https://github.com/kebetsi/TradingSimulation/blob/master/src/main/scala/ch/epfl/ts/component/persist/OrderPersistor.scala), [Transactions](https://github.com/kebetsi/TradingSimulation/blob/master/src/main/scala/ch/epfl/ts/component/persist/TransactionPersistor.scala) and [Tweets](https://github.com/kebetsi/TradingSimulation/blob/master/src/main/scala/ch/epfl/ts/component/persist/TweetPersistor.scala). [Typesafe’s Slick ](http://slick.typesafe.com/doc/2.1.0/) database library is used in the Persistors implementation. Data can be saved to and loaded from the Persistors individually and in batch.

