#简介

An easy to use, powerful, and reliable system to process and distribute data.

Nifi是一个易用、强大和可靠处理和分发数据的系统。

通俗的理解：Nifi里面提供了很多现成的功能组件，还有一个简单易操作的Web UI,仅通过拖拽这些组件即可以完成数据流处理。并且各组件间的数据流通是通过queue来交互，通这个queue能够实现可靠性,可以为不同处理速度的组件buffer数据,实现back pressure特性。我觉得是一个非常不错的数据处理清洗的工具，也可做为ETL来用。

#基本概念
1. FlowFile 代表一个单位的数据流，即数据流的最小单位，系统内各组件之间流动的数据，Nifi会以KV的形式跟踪数据流动。FlowFile由两部分组成：属性和内容。属性是用来描述用户数据的KV对，而内容是用户的数据。
2. Processor 处理器，Nifi中最核心的组件，所有的数据流路由，转换，系统间适配等工作都是在processor中完成。Processor可以读取FlowFile属性和其Content stream,Processor在一次执行中可以处理零个或多个FlowFile,并且这次执行的结果要么commit，要么rollback.
3. Connection 用来连接两个Processor的管道，以队列的形式的来为不同的processor提供信息交换，因为这种队列的形式，就天然可以做为缓冲两个procesor以不同的速率工作。并且这些队列中的消息还可以动态调整优先级，可以设定Queue的上限，然后可以解决back pressure.
4. Controller Nifi后台控制中心，里面记录Process如何连接、管理、分配线程。
5.Process Group 定义一组Processer和connections,并且能过Input ports接受数据，Output port输出数据。借此可以通过将其他数据简单的组合的方式定义新的组件。

#Nifi 架构
![Nifi Architecture](http://nifi.apache.org/docs/nifi-docs/html/images/zero-master-node.png)
![Cluster Architeture](http://nifi.apache.org/docs/nifi-docs/html/images/zero-master-cluster.png)

# Nifi 特性
##Flow management
1.可靠传输，通过WAL与Conent repository实现，高速率事务，高效负载等
2.Data buffering w/Back pressure/Pressure release
通过队列实现数据缓冲，控制队列的容量来做反向压力，通过数据过期时间来做压力释放。
3.优先级队列，Nifi的缓冲队列支持定义不同的优先级来处理缓冲的消息，older first,newer first,或其他。
##易用
1.可视化操作界面
2.支持模板
3.数据回溯
##安全
1.系统间可能 通过SSl等加密
2.用户也可以SSL等 
3.多租户管理

##灵活扩展
1.scale-out 可以采用集群方式。
2.scaleup&down 通过控制线程并发数来实现



