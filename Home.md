Welcome to the TradingSimulation wiki!

[intro here]

##Run

To compile and run the various use cases, [sbt](http://www.scala-sbt.org/) is used.

##Component

The framework is designed in a modular fashion on top of akka's [Actor](http://doc.akka.io/docs/akka/snapshot/scala/actors.html) definition, each block must extend the [Component](https://github.com/kebetsi/TradingSimulation/blob/master/src/main/scala/ch/epfl/ts/component/Component.scala) class. Each block must implement the `receiver` method which describes the processing done when receiving a message.  

##Fetchers

The framework provides interfaces for data fetchers for pull and push approaches.

##Replay

To back-test strategies on a particular set of data, the Replay module is used to load data from a persistor and forward it to other components with a certain time compression factor.

##Use Cases

Multiple examples were introduced to give a hindsight on how to use the framework.