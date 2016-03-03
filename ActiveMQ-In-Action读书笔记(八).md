## Client高级特性

### Exclusive Consumers
queue消息如果只有一个消费者的话,是可以保证消息顺序的. 但一个消费者又不能解决failover的问题. 这可以通过exclusive consumers的方式来保证. 

如果混合标准consumers(standard consumer)和排他consumers(exclusive consumer)指向同一个queue destination, 则消息也只会发往排他consumer中的一个, 直到所有排他consumer都不可以用, 消息才会在标准consumers中做轮询.

配置为在创建queue时添加 `consumer.exclusive=true` 参数

exclusive consumer可用来实现分布式锁.

### Message Group
消息可以通过JMSXGroupID配置来进行分组, 相同组的消息被同一个consumer消费.
Message Group由producer在消息头中设置JMSXGroupID属性, consumer可通过消息的JMSXGroupFirstForConsumer属性来判断此消息是否是组的第一个消息或遇到了新的分组. 消息组默认会被broker均匀分配到consumer上.但如果broker上还有消息未被派发, 这种情况下消息组一般会被分配到第一个consumer上. 这可以通过consumersBeforeDispatchStarts和timeBeforeDispatchStarts等属性来改善.
关闭消息组可通过producer设置JMSXGroupID和JMSXGroupSeq为-1来实现.相应代码如下:
```
message.setStringProperty("JMSXGroupID", "TEST_GROUP_A");
message.setIntProperty("JMSXGroupSeq", -1);
```

### Stream
对应发送很大消息的情况下, 可以使用stream方式. producer会将消息数据采用outputstream的方式进行分块切割. consumer采用inputstream方式将流数据整合成消息.
stream一般结合exclusive consumer使用, 目的是保证消息流数据发往同一个consumer,保证消息的完整性

### Blob Message
Blob Message是另一种传输大数据消息的方式. BlobMessage并不存放大消息,只保存一个访问大数据消息的连接,由辅助方法从此连接通过流的形式来访问数据

### Scheduler Message
定时消息
