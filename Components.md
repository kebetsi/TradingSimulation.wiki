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


- explain how to implement one
- the builder
- the edges
- run
- stop
- example