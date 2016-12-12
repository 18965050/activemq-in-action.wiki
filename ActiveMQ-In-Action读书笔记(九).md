## 性能提升

### 通用技巧
在允许消息丢失的情况下,有两个通用的方案
- 使用NONPERSISTENT消息: PERSISTENT消息需要broker先存储消息后,再发送ack给producer,这样producer才能发送下一条消息
- 使用批次消息事务: 默认情况下, 会话消息发送是非事务的.会话创建类似如下语句:
```
Session session = connection.createSession(false, Session.AUTO_ACKNOWLEDGE);
```
  在这种情况下, producer每发送一条消息, 都不需要等待broker给出ack. 我们可以使用事务批次(*transaction batch*)发送,这样producer在session.commit情况下才会真正将消息发送给broker.类似代码如下:
```
Session session = connection.createSession(true, Session.SESSION_TRANSACTED);
Topic topic = session.createTopic("Test.Transactions");
MessageProducer producer = session.createProducer(topic);
int count =0;
for (int i =0; i < 1000; i++) {
   Message message = session.createTextMessage("message " + i);
   producer.send(message);
   if (i!=0 && i%10==0){
      session.commit();
   }
}
``` 

### 使用Embed Broker
这是为了避免网络IO等待

### OpenWire调优
OpenWire是ActiveMQ4.x版本后默认的传输协议.有如下的参数可进行配置:
![openwire参数](attachment/img/9/openwire-parameter.png)

### TCP调优
TCP有如下调优参数:　socketBufferSize和tcpNoDelay

### producer调优
- 异步发送: 默认情况下producer必须等待broker给出的ack才能发送下一条消息, 但可以通过异步发送使producer不必等待.
```
ActiveMQConnectionFactory cf = new ActiveMQConnectionFactory();
cf.setUseAsyncSend(true);
```
- 流控制: 流控制在消息持久化情况下默认是启动的. 但对于消息异步发送情况下, 需要明确启动. 
```
ActiveMQConnectionFactory cf = new ActiveMQConnectionFactory();
cf.setProducerWindowSize(1024000);
```
当发送消息达到限制上限时, broker会阻塞消息继续发送. ActiveMQ中提供了另外两个参数用于通知producer: sendFailIfNoSpace和sendFailIfNoSpaceAfterTimeout

### consumer调优
- prefetch limit: prefetch指的是broker在发出多少消息给consumer后才需要等待ack
- 消息确认方式优化: consumer对应消息消费确认有以下方式
![consumer消息确认方式](attachment/img/9/consumer-message-ack-1.png)
![consumer消息确认方式](attachment/img/9/consumer-message-ack-2.png)